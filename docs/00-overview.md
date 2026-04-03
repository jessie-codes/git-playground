# Overview

This repository is a teaching playground for common git workflows. It uses a fictional "Community Recipe Book" as its project — the files are simple enough to focus on git, not the code.

## Prerequisites

- Git installed locally (`git --version`)
- A GitHub account
- Basic familiarity: `git clone`, `git add`, `git commit`, `git push`

## How to Use This Repo

1. **Read the guides** in this `docs/` folder in order.
2. **Explore the branches** to see real examples of each concept.
3. **Fork the repo** and recreate each scenario yourself for hands-on practice.

Run this command after cloning to see the full branch history at a glance:

```bash
git log --all --oneline --graph
```

## Branch Map

```
main
├── feature/add-pasta-recipe          ← Path 1: open PR targeting main
│
├── release/may-release               ← Path 2: open, not yet merged to main
│   ├── ← feature/add-soup-recipe     (merged in)
│   ├── ← feature/add-cookie-recipe   (merged in, had a conflict)
│   └── ← bugfix/fix-scrambled-eggs-typo (open PR targeting release)
│
├── ← bugfix/fix-index-formatting     (merged into main)
├── ← bugfix/fix-scrambled-eggs-typo  (merged into main)
│
├── demo/sync-with-merge              ← what `git pull` (merge) looks like
├── demo/sync-with-rebase             ← what `git rebase` looks like
└── demo/cherry-pick-hotfix           ← alternative to the multi-target PR
```

## Recommended Learning Order

| Step | Guide | Concept |
|------|-------|---------|
| 1 | [01 - Basic Feature Flow](01-basic-feature-flow.md) | Feature branch → PR → main |
| 2 | [02 - Release Branch Flow](02-release-branch-flow.md) | Batching features into a release |
| 3 | [03 - Syncing Branches](03-syncing-branches.md) | Keeping your branch up to date |
| 4 | [04 - Multi-Target PRs](04-multi-target-prs.md) | One branch, two PR targets |
| 5 | [05 - Cherry-Picking](05-cherry-picking.md) | Copying individual commits |
