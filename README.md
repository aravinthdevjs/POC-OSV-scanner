# POC-OSV-scanner

A small sandbox to validate that [`google/osv-scanner-action`](https://github.com/google/osv-scanner-action) can be used as a **PR-level CVE gate** on a Node.js repo.

## Goal

Prove that the scanner will:
1. Pass cleanly on a PR with no vulnerable deps.
2. **Fail** the PR check when the PR introduces a dep with a known CVE/GHSA.

## What's in here

- `package.json` — minimal manifest with one safe dep (`lodash@4.17.21`).
- `package-lock.json` — committed because OSV-scanner reads the lockfile, not `package.json`.
- `.github/workflows/osv-scanner-pr.yml` — runs on every PR; diffs against base; fails if the PR adds a vuln.

> Pinned to `google/osv-scanner-action@v2.2.4`. For production use, pin to a SHA instead of a tag.

## Test plan

### Step 1 — Baseline (clean main)
Commit + push the current state to `main`. Nothing runs (workflow is PR-only); this just establishes a clean baseline.

### Step 2 — Open a clean PR
Branch off `main`, change something trivial (e.g. README), open PR.

Expected: `OSV-Scanner PR Scan` runs → passes.

### Step 3 — Open a vulnerable PR (the real test)
```bash
git checkout -b test/vuln-lodash
# Edit package.json: "lodash": "4.17.4" (has CVE-2019-10744 etc.)
npm install
git add package.json package-lock.json
git commit -m "test: introduce CVE-laden lodash"
git push -u origin test/vuln-lodash
gh pr create --fill
```

Expected: `OSV-Scanner PR Scan` runs → **fails**, with annotations naming the lodash CVEs.

### Step 4 — Promote to required gate
After Step 3 successfully fails:
- Settings → Branches → branch protection on `main` → require status check `scan-pr`.
- Re-run the vulnerable PR's check; merge button should be hard-blocked.

Close the test PR without merging.

