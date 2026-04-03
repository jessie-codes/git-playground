# Guide 02: Release Branch Flow

When multiple features are developed in parallel and need to ship together, teams use a **release branch** to collect and stabilize them before merging to `main`.

## The Pattern

```
main ──────────────────────────────────────────────────●── (release merged)
      \                                               /
       release/may-release ──────────────────────────
            \           /         \               /
             feature/1 ──          feature/2 ────
```

Features merge into the release branch (not directly to `main`). When the release is ready, the release branch merges to `main` as a single unit.

## Why Use Release Branches?

- **Stability**: `main` stays deployable while features are still being finished
- **Batching**: multiple features ship at once, easier to coordinate testing
- **Isolation**: a broken feature doesn't block others from going out

## In This Repo

The `release/may-release` branch collects two features:
- `feature/add-soup-recipe` (merged cleanly)
- `feature/add-cookie-recipe` (merged with a conflict in `recipes/index.md`)

Explore the release branch history:
```bash
git checkout release/may-release
git log --oneline --graph
```

Compare it to `main`:
```bash
git log --oneline --graph main release/may-release
```

## The Conflict

When `feature/add-cookie-recipe` was merged into `release/may-release`, both the soup feature (already merged) and the cookie feature had added a row to `recipes/index.md`. Git couldn't automatically decide the final order, so a conflict had to be resolved manually.

Look at the merge commit to see how it was resolved:
```bash
git log --oneline release/may-release
# find the merge commit hash, then:
git show <merge-commit-hash>
```

## Step-by-Step Exercise

Simulate merging `release/may-release` into `main` locally:

```bash
git checkout main
git merge --no-ff release/may-release
# review the result, then reset (don't push)
git reset --hard HEAD~1
```

The `--no-ff` flag ("no fast-forward") creates an explicit merge commit, preserving the history that a release branch was involved.

## Naming Conventions

Release branches are typically named by date or version:
- `release/may-2025`
- `release/v2.1.0`
- `release/2025-05-01`

Choose a convention and stick to it — consistency matters more than which convention you pick.

## Key Commands

| Command | What it does |
|---------|-------------|
| `git merge --no-ff <branch>` | Merge with an explicit merge commit |
| `git log --oneline --graph` | Visualize branch history |
| `git show <commit>` | Show what changed in a specific commit |
