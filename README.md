# helm-charts

IMPROBABILItea's shared Helm charts, for its workloads and those of the GitHub organizations it
works in. Argo CD reads them straight from this repository, at a release's tag.

| Chart | What it is |
|---|---|
| [`microservice`](charts/microservice) | A stateless, single-container workload: an HTTP API or a worker, with its migration Job |

Public on purpose, as [`actions`](https://github.com/improbabilitea/actions): everything here is
generic, no secret, no credential, nothing about a particular product or client. What differs
between workloads is in their values, in their GitOps repository.

## Using a chart

In the Argo CD Application: the chart at a tag, never at a branch, and the values from the GitOps
repository ([an example](charts/microservice/README.md#argo-cd)). The Argo CD project lists
`https://github.com/improbabilitea/helm-charts.git` among its `sourceRepos`.

A new version reaches a workload only when its GitOps repository changes the tag.

## Layout

```
charts/<name>/
  Chart.yaml           its version is written at the release
  CHANGELOG.md         written at the release
  values.yaml          every option, with its reason
  values.schema.json   an unknown key fails the render
  templates/
  tests/               helm-unittest
  ci/*-values.yaml     examples, linted and validated by CI
```

## Working on it

The tools are pinned in [`mise.toml`](mise.toml), the same locally and in CI:

```bash
mise trust && mise install
mise run check    # lint and schemas, unit tests, workflows
```

## Releases

[release-please](https://github.com/googleapis/release-please), one version per chart, from the
[Conventional Commits](https://www.conventionalcommits.org) that touch its folder: `fix:` a
patch, `feat:` a minor, `!` or `BREAKING CHANGE:` a major; the other types none. A value removed
or renamed, or a default that changes what is rendered, is a breaking change.

Each push to `main` updates the chart's release pull request; merging it tags
`<chart>-<version>` (`microservice-1.0.0`) and creates the GitHub Release.

`main` changes only through a squash-merged pull request whose checks passed, and a tag is never
moved or deleted: Argo CD Applications pin them.

A new chart: its folder under `charts/`, and its entry in `release-please-config.json`.
