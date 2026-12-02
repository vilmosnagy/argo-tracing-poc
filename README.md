# Argo Workflows: starting a workflow from a traced application

This repo demonstrates a proposed Argo Workflows change that connects a submitted Workflow's trace to the
OpenTelemetry span that submitted it: by a span link (the default) or by continuing the caller's trace. The Java/Spring apps in it are throwaway demo consumers: any language or framework with an
OpenTelemetry SDK would do, and nothing about them is part of the proposal.

The Argo change lives on
[`vilmosnagy/argo@feat/otel-trace-context-annotations`](https://github.com/vilmosnagy/argo/tree/feat/otel-trace-context-annotations)
(on top of `main`), proposed upstream in [argoproj/argo-workflows#17118](https://github.com/argoproj/argo-workflows/pull/17118)
for issue [#17117](https://github.com/argoproj/argo-workflows/issues/17117).

## The problem

Argo v4 already traces workflows: the controller creates a `workflow` span with `node` spans under it, and gives every
pod a `TRACEPARENT` env var, so `argoexec` and the user's own container join the workflow's trace. But
`RecordStartWorkflow` always starts a **new root trace**. A service that submits a Workflow can't connect it to its own
trace, so the caller → workflow → whatever-the-steps-call chain ends up split into separate traces.

## The change

The submitter sets W3C trace context fields as annotations, one annotation per field, prefixed with
`otel.workflows.argoproj.io/` (`traceparent` is required, `tracestate` is optional):

```yaml
metadata:
  annotations:
    otel.workflows.argoproj.io/traceparent: 00-0af7651916cd43dd8448eb211c80319c-b7ad6b7169203331-01
```

When the controller starts the workflow span, the new `tracing.traceContext` setting in the
`workflow-controller-configmap` decides what it does with a valid `traceparent`:

| `traceContext` | Workflow span | Trace ID of the workflow, its pods' `TRACEPARENT` and `workflows.argoproj.io/trace-id` | Sampling |
|---|---|---|---|
| `link` (default) | root, with a span link to the caller's span | the workflow's own (deterministic, as before) | the controller's sampler |
| `parent` | child of the caller's span | the caller's | the caller's flag in `traceparent` |
| `off` | root, annotations ignored | the workflow's own | the controller's sampler |

A missing or malformed `traceparent` gives a root span in every mode, exactly as before. Everything below the workflow
span follows automatically: node spans, `createWorkflowPod`, the pods' `TRACEPARENT` env vars and `argoexec`'s spans.
No change was needed in the executor.

`link` is the default because the workflow isn't a synchronous part of the caller's request (it can run for days, and
be resubmitted), and because in `parent` mode anyone who can create a Workflow picks its trace ID and sampling
decision. This follows the kube-apiserver, which only lets privileged callers parent its spans and links for
everyone else.

### Code

| File | Change |
|---|---|
| `config/config.go` | `Config.Tracing.TraceContext`: `link` (default), `parent` or `off`, validated when the config loads. |
| `util/telemetry/builder/` | A span can declare `links: true` in `values.yaml`; its generated `Start…` function then takes `links []trace.Link`. The `Workflow` span does, so `StartWorkflow` takes links (regenerated `traces_list.go`). |
| `workflow/tracing/workflow.go` | `RecordStartWorkflow(ctx, name, namespace, annotations, mode)` extracts the caller's span context with the stock `propagation.TraceContext{}` into a fresh `context.Background()`, then links to it or parents under it. Node and phase span IDs now also hash the workflow's name, namespace and creation time, so two workflows in one trace (`parent` mode) can't produce duplicate span IDs. |
| `workflow/controller/operator.go` | Passes the annotations and the configured mode to `RecordStartWorkflow`. |
| `workflow/common/common.go` | `AnnotationKeyTraceParent`, `AnnotationKeyTraceState`. |
| `*_test.go` | Every mode against missing, wrong-prefix, malformed and valid annotations, pinning trace ID, span ID, tracestate and link; sampling per mode; the shared-trace span IDs; a controller test per mode down to the pod's `TRACEPARENT`. |

### Behaviour worth knowing

- **Sampling only follows the caller in `parent` mode.** There, if the caller's `traceparent` says "not sampled"
  (flags `00`), the whole workflow isn't recorded, and neither are the pods' spans.
- **Nothing goes into `status`.** The annotations stay on the object, and the controller reads them when it creates the
  workflow span (the first reconcile of a new workflow).
- **`argo resubmit` copies the annotations,** so the resubmitted workflow links to (or joins) the same caller span.
- **A controller restart** loses the in-memory workflow span: later reconciles and pods start new traces, in any mode.

## How a workflow step joins the trace

Argo already gives every container a `TRACEPARENT` env var. In the main container it belongs to that step's
`runMainContainer` span, so every step has a different parent span. A step can use it in two ways:

- **Calling another service:** forward it as an HTTP header, e.g. `curl -H "traceparent: $TRACEPARENT" ...`. The
  receiving service's normal OTel instrumentation continues the trace.
- **Doing the work in-process:** read it from the environment as the parent of the step's own spans. This is the
  OpenTelemetry [environment-variable carrier](https://opentelemetry.io/docs/specs/otel/context/env-carriers/)
  convention (the propagator's field names, upper-cased). Most SDKs don't do it automatically, so it usually takes a
  few lines of code.

On the submitting side, the caller injects its current span context with its SDK's propagator into a map, prefixes
the keys with `otel.workflows.argoproj.io/`, and puts them in `metadata.annotations`. It works the same through argo-server's
REST/gRPC API or `kubectl create`, because the controller only looks at the Workflow object.

## The demo

The workflow is Argo's [`dag-diamond`](https://github.com/argoproj/argo-workflows/blob/main/examples/dag-diamond.yaml)
example, with steps that call services instead of `echo`
(`caller/src/main/resources/diamond.yaml`):

| Step | Template | What it does |
|---|---|---|
| A | `curl` container, `count: 20` | HTTP call to `callee`, forwarding `TRACEPARENT` and `?count=`; the request finds the first `count` primes, one per second (~20 s) |
| B, C | in parallel after A | B: the same as A, with `count: 10` (~10 s). C: runs the `worker` image as the main container with `--count=20`; it continues `TRACEPARENT` in-process and computes 20 Fibonacci numbers, one per second (~20 s) |
| D | `curl` container, after B and C | HTTP callback to `caller` ("workflow finished") |

A `caller` service starts it: it opens a span, writes the span's context into `otel.workflows.argoproj.io/traceparent`,
and submits the Workflow through argo-server.

With `TRACE_CONTEXT=link` (the default), the result in Tempo is two traces. The callback in step D is part of the
workflow's trace, because it's called with the step's `TRACEPARENT`:

```
Trace 1: the caller's
[caller] POST /jobs/{job}
  └ [caller] submit-workflow            ← its span ID is in the otel.workflows.argoproj.io/traceparent annotation

Trace 2: the workflow's own (its ID is in workflows.argoproj.io/trace-id)
workflow                                ← a root, with a span link to [caller] submit-workflow in trace 1
  ├ node (A) → … → runMainContainer → [callee] POST /steps/A → …
  ├ …
  └ node (D) → … → runMainContainer → [caller] POST /callbacks/finished
```

With `TRACE_CONTEXT=parent`, the result in Tempo is one trace. Span names are Argo's; app spans are in brackets:

```
[caller] POST /jobs/{job}
  └ [caller] submit-workflow                      ← its span ID is in the otel.workflows.argoproj.io/traceparent annotation
      └ workflow                                  ← workflow-controller, now a child of the caller's span
          ├ workflowPhase, reconcileWorkflow, persistUpdates, ...
          ├ node (A) → createWorkflowPod
          │              ├ runInitContainer, runWaitContainer        ← argoexec
          │              └ runMainContainer → [callee] POST /steps/A → its own child spans (~20 s)
          ├ node (B) → … → runMainContainer → [callee] POST /steps/B → its own child spans (~10 s)
          ├ node (C) → … → runMainContainer → [worker] worker-run → its own child spans (~20 s)
          └ node (D) → … → runMainContainer → [caller] POST /callbacks/finished
```

## Running it

Prerequisites: `git`, `go`, `kind`, `kubectl`, `curl`, `jq`, `podman` or `docker`, plus Java 25 and Maven to build the
demo apps.

```bash
./up.sh            # ~5 min the first time; TRACE_CONTEXT=parent ./up.sh for one trace
./run.sh           # or ./run.sh my-job
kubectl --context kind-argo-poc -n argo port-forward svc/grafana 3000:3000
# http://localhost:3000/explore → Tempo → paste the trace ID printed by run.sh
```

Both scripts only use the `kind-argo-poc` kubectl context. `kind create cluster` makes it your current context.
Tear down: `kind delete cluster --name argo-poc` (with `KIND_EXPERIMENTAL_PROVIDER=podman` when using podman).

### How Argo is built and deployed

`up.sh`:

1. Gets the Argo source (see the table below) and builds `cmd/workflow-controller` and `cmd/argoexec` as static
   linux binaries for the host's architecture. They're wrapped in small images (`argo/Containerfile.*`) instead of the
   repo's Dockerfile, so the UI doesn't have to be built.
2. Builds the demo app images and loads everything into kind (`imagePullPolicy: Never`).
3. Applies the Argo checkout's own `manifests/quick-start-telemetry.yaml`: controller, argo-server, MinIO, plus
   OTel collector → Tempo → Grafana (the same stack as `make start PROFILE=telemetry`).
4. Patches it:
   - `workflow-controller-configmap` gets `tracing: traceContext: $TRACE_CONTEXT`.
   - `workflow-controller` uses the locally built image, with
     `--executor-image localhost/argo-poc/argoexec:dev --executor-image-pull-policy Never`.
   - `argo-server` runs with `--auth-mode server --secure=false`, so the caller needs no token or TLS. PoC only.
   - argo-server stays the stock `quay.io/argoproj/argocli:latest`: only the controller changed.

| Variable | Default | |
|---|---|---|
| `ARGO_SRC` | *(unset)* | Build from this existing argo-workflows checkout, as is. |
| `ARGO_REPO` | `https://github.com/vilmosnagy/argo.git` | Cloned when `ARGO_SRC` is unset. |
| `ARGO_REF` | `feat/otel-trace-context-annotations` | Branch or tag to check out. |
| `CONTAINER_TOOL` | `podman` if installed, else `docker` | |
| `TRACE_CONTEXT` | `link` | `tracing.traceContext` in the `workflow-controller-configmap`: `link`, `parent` or `off`. |

Without `ARGO_SRC`, the script makes a shallow clone into `$TMPDIR/argo-tracing-poc-<hash>/argo-workflows`, where
`<hash>` comes from this directory's absolute path. Reruns from the same directory reuse it, and each run updates it to
the latest `ARGO_REF`. To try local, unpushed Argo changes, point `ARGO_SRC` at your checkout. To compare against stock Argo, try
`ARGO_REPO=https://github.com/argoproj/argo-workflows.git ARGO_REF=main` (not tested here): the workflow should then
become a separate root trace.

## What to look for

`run.sh` prints the evidence:

- **Workflow annotations:** `otel.workflows.argoproj.io/traceparent` as submitted, and `workflows.argoproj.io/trace-id`.
  In `parent` mode the trace ID equals the one inside `traceparent`; in `link` mode it's the workflow's own.
- **Each step pod's `TRACEPARENT`:** the workflow's trace ID, a different span ID per step.
- **The log lines** of the callee, the worker and the caller's callback have the workflow's trace ID.
- **The mode and both trace IDs** at the end, with a TraceQL query for the link in `link` mode:
  `{ link:traceID = "<caller's trace ID>" }` finds the `workflow` span from the caller's trace.
- **Grafana/Tempo:** in `parent` mode, one trace with a single root span, as in the tree above. In `link` mode, the
  `workflow` span is a root, and its span details list the link to the caller's `submit-workflow` span.
- **Searching without the trace ID:** the demo apps put the workflow name, step and job on their spans, so TraceQL
  finds the trace from the Argo side, e.g. `{ span.argo.workflow = "diamond-abcde" }` or
  `{ span.argo.step = "B" && span.job = "my-job" }`.

## Layout

| Path | What |
|---|---|
| `up.sh`, `run.sh` | Build and deploy everything; run one job and print the evidence. |
| `argo/` | Containerfiles for the locally built `workflow-controller` and `argoexec`. |
| `caller/src/main/resources/diamond.yaml` | The workflow. |
| `caller/`, `callee/`, `worker/` | The demo apps (throwaway consumers, see the top of this file). |
| `k8s/apps.yaml` | Deployments and services for `caller` and `callee`. The worker only runs as a workflow step. |
