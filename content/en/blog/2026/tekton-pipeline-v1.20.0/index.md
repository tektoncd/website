---
title: "Tekton Pipelines v1.20.0: StepActions go v1, per-namespace config"
linkTitle: "Tekton Pipelines v1.20.0"
date: 2026-12-24
author: "Vincent Demeester, Red Hat"
description: >
  Tekton Pipelines v1.20.0 promotes StepAction to tekton.dev/v1, adds per-namespace controller configuration (TEP-0085), introduces the Artifacts API (TEP-0192/0193), and ships several resolver and TaskRun fixes.
---

We're excited to announce the release of [Tekton Pipelines v1.20.0 "Christmas Sphynx Bender"](https://github.com/tektoncd/pipeline/releases/tag/v1.20.0)!

🎉 *StepActions go v1, per-namespace config, Artifacts* 🎉

## StepAction is now `tekton.dev/v1`

`StepAction` is promoted to the `tekton.dev/v1` API ([#11174](https://github.com/tektoncd/pipeline/pull/11174)). Existing `v1beta1` StepActions keep working, and an upgrade test covers the transition. Local StepActions referenced from a cluster-resolved Task are now also resolved in that Task's namespace ([#8784](https://github.com/tektoncd/pipeline/pull/8784)).

## Per-namespace controller configuration (TEP-0085)

Controller configuration can now be overridden per namespace, following [TEP-0085](https://github.com/tektoncd/community/blob/main/teps/0085-per-namespace-controller-configuration.md) ([#9517](https://github.com/tektoncd/pipeline/pull/9517)).

## Artifacts API (alpha)

The alpha Artifacts API (TEP-0192) lands on Task, Pipeline, StepAction and TaskRun status, along with the `config-artifact-storage` ConfigMap and an OCI storage provider (TEP-0193) ([#10992](https://github.com/tektoncd/pipeline/pull/10992)).

## Fixes

- Hardened resolver secret handling
- TaskRuns with a custom task `kind` but no `apiVersion` in `taskRef` are now rejected
- Bare step result references are kept as strings
- Cancelled-step status handling consolidated

## Get Started

```shell
kubectl apply -f https://infra.tekton.dev/tekton-releases/pipeline/previous/v1.20.0/release.yaml
```

Check out the full [release notes](https://github.com/tektoncd/pipeline/releases/tag/v1.20.0) and [documentation](https://github.com/tektoncd/pipeline/tree/v1.20.0/docs) for more details.

---

*Have questions or feedback? Join us on [Tekton Slack](https://github.com/tektoncd/community/blob/main/contact.md#slack) or open an issue on [GitHub](https://github.com/tektoncd/pipeline/issues).*
