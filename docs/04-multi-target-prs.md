# Guide 04: Multi-Target PRs

Sometimes a fix needs to land in **two places at once** — typically `main` and an active release branch. GitHub lets you open multiple PRs from the same branch, each targeting a different base.

## The Scenario

`bugfix/fix-scrambled-eggs-typo` corrects a typo in `recipes/scrambled-eggs.md`. It needs to go to:
- **`main`** — so future branches get the fix
- **`release/may-release`** — so the upcoming release ships with it, without waiting for main to be merged

## How It Works

A PR is just a request to merge one branch into another. The source branch doesn't change — only the target does. You can open as many PRs from one branch as you like.

```
bugfix/fix-scrambled-eggs-typo
    ├──► PR #1 → main           (merged)
    └──► PR #2 → release/may-release  (open)
```

**See it on GitHub:**
- Find the open PR from `bugfix/fix-scrambled-eggs-typo` targeting `release/may-release`
- Compare it to the merged PR targeting `main` — same diff, different base

## How to Open a Second PR

1. Push your branch as normal: `git push -u origin bugfix/your-fix`
2. Open PR #1 on GitHub targeting `main`
3. On GitHub, go to the branch again → "New pull request"
4. Change the **base branch** dropdown to `release/may-release`
5. Open PR #2 — same source branch, different base

## What Happens After Merging Both

Once both PRs merge:
- The fix exists on `main` via a direct merge
- The fix exists on `release/may-release` via a direct merge
- When `release/may-release` eventually merges to `main`, git sees the changes already exist and skips them (no duplicate)

## Trade-offs vs Cherry-Picking

| | Multi-target PR | Cherry-pick |
|-|-----------------|-------------|
| Visibility | Two PRs — reviewable, trackable | One PR + one manual cherry-pick |
| Branch cleanup | One branch to delete | Original + demo branch |
| History | Two merge commits | Original commit + copy with new SHA |
| Best when | Fix is simple and reviewable | Release branch is tightly controlled |

See [Guide 05](05-cherry-picking.md) for the cherry-pick alternative to this exact scenario.

## Key Commands

| Command | What it does |
|---------|-------------|
| `git push -u origin <branch>` | Push branch and set upstream |
| (GitHub UI) | Change base branch when opening a PR |
