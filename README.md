# sync-upstream

This branch holds only `.github/workflows/sync-forks.yml`: once a day it
syncs every fork of this account with its upstream (GitHub's "Sync fork").
It lives here, in a public fork, because public repositories run Actions
jobs free of the account's billing.

Setup, once:
1. Settings → General → Default branch → `sync-upstream`.
2. Actions tab → "I understand my workflows, go ahead and enable them".
3. Settings → Secrets and variables → Actions → secret `FORK_SYNC_TOKEN`:
   a fine-grained PAT, All repositories, Contents + Workflows read/write.
4. Actions → Sync forks → Run workflow, to check it once.
