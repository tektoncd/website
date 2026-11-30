---
title: "Tekton Pipelines v1.19.0: Named Matrix Runs, Leaner Entrypoint"
linkTitle: "Tekton Pipelines v1.19.0"
date: 2026-11-30
author: "Vincent Demeester, Red Hat"
description: >
  Tekton Pipelines v1.19.0 lets you name matrix-generated TaskRuns and PipelineRuns after their include entries, slims down the entrypoint binary by isolating SPIRE dependencies, and updates the OpenTelemetry SDK (action required for OTLP HTTP endpoints).
---

We're excited to announce the release of [Tekton Pipelines v1.19.0 "Munchkin Metal Sonic"](https://github.com/tektoncd/pipeline/releases/tag/v1.19.0)!

🎉 *Named matrix runs, a leaner entrypoint* 🎉

## Action Required: OTLP HTTP Endpoints

The OpenTelemetry SDK was bumped and aligned with `knative.dev/pkg` semantic conventions ([#10825](https://github.com/tektoncd/pipeline/pull/10825)). Pathless endpoint URLs now target `/`, following OpenTelemetry endpoint behavior.

If you use `http/protobuf` in the `config-observability` ConfigMap and your collector exposes the standard OTLP routes, add the signal path to pathless URLs:

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: config-observability
  namespace: tekton-pipelines
data:
  metrics-endpoint: "http://otel-collector.observability:4318/v1/metrics"
  tracing-endpoint: "http://otel-collector.observability:4318/v1/traces"
```

The OTLP HTTP configuration documentation has also been simplified to describe complete URLs.

## Named Matrix Runs

`TaskRuns`, `PipelineRuns` and `Runs` fanned out from a `Matrix` used to be named with a numeric suffix (`<pipelineRunName>-<pipelineTaskName>-0`, `-1`, ...), which made it hard to tell which combination a child corresponds to ([#10297](https://github.com/tektoncd/pipeline/pull/10297)).

For include-only matrices, the `matrix.include[].name` is now used as the suffix:

```yaml
tasks:
  - name: integration
    matrix:
      include:
        - name: default-config-macro
          params:
            - name: test-case
              value: default-config-macro
        - name: robots-txt
          params:
            - name: test-case
              value: robots_txt
```

This produces `<pipelineRunName>-integration-default-config-macro` and `<pipelineRunName>-integration-robots-txt`.

This applies automatically when **all** of these hold: the `Matrix` has `include` but no `params`, every entry has a `name`, every `name` is a valid DNS label, and the names are unique. Otherwise Tekton falls back to numeric indexing, so the change is backward compatible. Long names are truncated or hashed to stay within the 63-character limit. See the [matrix documentation](https://github.com/tektoncd/pipeline/blob/v1.19.0/docs/matrix.md) for the details.

## Leaner Entrypoint

The `entrypoint` binary runs in every step, so its size and startup time matter. SPIRE workload identity and result signing were separated from controller dependencies, reducing binary size, memory usage and startup time ([#11011](https://github.com/tektoncd/pipeline/pull/11011)). Sidecar log reading was likewise separated from the controller ([#11009](https://github.com/tektoncd/pipeline/pull/11009)), and new tests guard the entrypoint's size and forbidden dependencies against regressions.

## Fixes and Maintenance

- Remote resolution references are now all submitted before the reconciler requeues ([#10643](https://github.com/tektoncd/pipeline/pull/10643))
- Conformance tests and docs aligned with status description stripping ([#10790](https://github.com/tektoncd/pipeline/pull/10790))
- Image performance checks use a merge checkout ([#11047](https://github.com/tektoncd/pipeline/pull/11047))
- `go-jose` upgraded from v3 to v4 ([#10972](https://github.com/tektoncd/pipeline/pull/10972))
- Plus the usual dependency and CI updates

## Get Started

Install or upgrade to v1.19.0:

```shell
kubectl apply -f https://infra.tekton.dev/tekton-releases/pipeline/previous/v1.19.0/release.yaml
```

Check out the full [release notes](https://github.com/tektoncd/pipeline/releases/tag/v1.19.0) and [documentation](https://github.com/tektoncd/pipeline/tree/v1.19.0/docs) for more details.

---

*Have questions or feedback? Join us on [Tekton Slack](https://github.com/tektoncd/community/blob/main/contact.md#slack) or open an issue on [GitHub](https://github.com/tektoncd/pipeline/issues).*
