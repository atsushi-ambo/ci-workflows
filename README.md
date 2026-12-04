# Shared CI workflows

Reusable secret scanning and opt-in auto-merge for repositories owned by `atsushi-ambo`. Keep project-specific tests, deployment jobs and credentials in each project's own workflows.

## Adopt in a project

From the target repository root, run the adoption script from your local checkout of this repository:

```sh
/path/to/ci-workflows/scripts/adopt.sh
```

The script prepares callers for the secret scan and, when it can identify the project's pull-request CI, auto-merge. Use `--ci <workflow file>` when choosing the CI explicitly (repeatable), or `--branch <default branch>` to override detection. It adds weekly Dependabot updates for GitHub Actions and may create the remote `automerge` label when the caller is present. Review the local changes and submit them through the project's usual pull-request process.

Callers pin a reviewed release by commit SHA. Update through Dependabot or rerun the script after the next reviewed release. Before requiring secret scanning in an existing repository, review any historical findings and revoke exposed credentials. Use [the security workflow](.github/workflows/security.yml) to check scan scope and permissions.

## Operate auto-merge

Apply the `automerge` label only after the owner authorizes merging the PR. The reusable workflow has write permissions for the merge and for dispatching checks afterward. Its [workflow definition](.github/workflows/automerge.yml) specifies which PR and CI results qualify. The same workflow names must be used for the completion trigger and CI checks. If a workflow can skip a PR due to path filters, its success may be unavailable.

GitHub skips normal push workflows, including deploy-on-push jobs, when the merge uses the workflow token. The workflow can dispatch CI explicitly when the project enables it. A manual push to the default branch between the up-to-date check and merge remains possible. Projects should choose their branch-protection policy based on who can push and which checks must run.

Run `./tests/adopt_test.sh` to exercise the generated callers with a stub GitHub CLI.
