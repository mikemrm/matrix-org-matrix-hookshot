# Fork automation

This fork of [matrix-org/matrix-hookshot](https://github.com/matrix-org/matrix-hookshot) publishes the hookshot Helm chart, with fork patches applied, to `oci://ghcr.io/mikemrm/matrix-org-matrix-hookshot/hookshot`.

```yaml
dependencies:
  - name: hookshot
    repository: oci://ghcr.io/mikemrm/matrix-org-matrix-hookshot
    version: '7.6.2' # chart version == matrix-hookshot version
```

## How it works

[`fork-release.yml`](../workflows/fork-release.yml) runs daily and can also be started by hand.

1. **Sync main.** `main` is rebuilt as `upstream/main` plus one generated commit. That commit removes upstream's workflows, so they don't build images or deploy docs from the fork, and keeps the fork-owned files: this directory and `fork-release.yml`. The job force-pushes `main` whenever upstream moves. Don't commit anything else to `main`.
2. **Release.** When upstream publishes a release that has no `chart-<version>` release here yet, the job:
   - checks out the upstream tag,
   - cherry-picks the commits from each branch in `PATCH_BRANCHES` (default `support-secrets`) that aren't in `upstream/main`, and skips any upstream already contains,
   - sets the chart `version` and `appVersion` to the hookshot version and the default config to the release's `config.sample.yml`,
   - lints and packages the chart, pushes it to ghcr.io, tags the commit `chart-<version>`, and creates a GitHub release.

   The release notes include the install snippet, the fork patches that were applied, and the upstream `CHANGELOG.md` sections for every version since the previous chart release.

## Patches

| Branch | Upstream PR |
| --- | --- |
| `support-secrets` | [#973](https://github.com/matrix-org/matrix-hookshot/pull/973) helm: Add support for mounting config from secret |

To change a patch, commit to its branch. To add one, push a branch and add it to `PATCH_BRANCHES` in `release.sh`. If a patch stops applying, the release fails. Rebase the branch onto `upstream/main` and rerun the workflow.

## Manual runs

- **Rebuild a version:** run the workflow with `version` set and `force` checked.
- **Choose the release-notes range:** set `since`.
- **Test locally:** `DRY_RUN=true VERSION=7.6.2 SINCE=7.1.0 OUT=/tmp/out .github/fork/release.sh release` builds the chart and notes into `OUT` without pushing anything.

## Required secrets

- `MRBOTM_GITHUB_TOKEN`: PAT with `contents` and `workflows` write access to this repo.

The chart is pushed to ghcr.io with the workflow's own `GITHUB_TOKEN` (`packages: write`), so no registry secret is needed.
