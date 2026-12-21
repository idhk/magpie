# sync-upstream

This branch only holds `.github/workflows/sync-upstream.yml`, which keeps
`main` in step with [yetone/magpie](https://github.com/yetone/magpie) every
6 hours (or on demand from the Actions tab).

Setup, once:
1. Settings → General → Default branch → `sync-upstream`.
2. Actions tab → enable workflows for this fork.
3. Optional but recommended: add secret `UPSTREAM_SYNC_TOKEN`, a fine-grained
   PAT for this repo with Contents: write and Workflows: write. Without it,
   a sync fails whenever upstream changes a workflow file.

Keep your own work on other branches; commits on `main` stop fast-forwards.
