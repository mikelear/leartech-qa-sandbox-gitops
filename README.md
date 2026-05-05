# leartech-qa-sandbox-gitops

Sandbox GitOps repo for **leartech QA system validation** — used by `~/leartech/qa-architecture/` Session 0 spike to exercise the end-to-end gate / promotion / Lighthouse-trigger flow without disturbing real GitOps repos.

**This is not a real GitOps repo.** It does not deploy anything to any cluster. Promotion PRs are opened against this repo to fire `leartech-gate` Lighthouse checks; the merge action is observable but doesn't affect any deployment.

## What's in the box

```
helmfiles/
  staging/
    helmfile.yaml         — minimal helmfile listing only leartech-qa-canary
.lighthouse/jenkins-x/
  triggers.yaml           — Lighthouse triggers including leartech-gate (added in Session 0 step 6)
OWNERS                    — gates merges to mikelear
```

## Companion repos

- `mikelear/leartech-qa-canary` — the test fixture service. Promotion PRs in this sandbox bump its version.
- `mikelear/leartech-qa-management` — required-tests + gate-metadata that `leartech-gate` reads to make verdicts.
- `mikelear/leartech-gate` — the gate binary itself. Posts PR check + comment.
- `mikelear/qa-architecture` — design docs + Session 0 brief + lessons file.

## How it's used in the spike

1. PR opens on `leartech-qa-canary` → end2end-ui runs → results.json lands in GCS keyed by SHA.
2. A second PR opens against THIS repo — bumps `leartech-qa-canary`'s version in `helmfiles/staging/helmfile.yaml` to that SHA.
3. Lighthouse fires presubmits on this PR, including `leartech-gate`.
4. Gate reads results from GCS, evaluates the `shift-left-tests` quill, posts a check + PR comment.
5. Validation: green when results pass, red when missing or failing, `/override leartech-gate` flips red to passed.

See `~/leartech/qa-architecture/session-0-brief.md` for the full validation procedure.
