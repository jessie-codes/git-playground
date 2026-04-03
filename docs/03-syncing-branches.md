# Guide 03: Syncing Branches

When you're working on a feature branch, other changes land on `main`. Your branch **falls behind** — it no longer contains the latest commits. Before merging, you need to sync those changes in.

There are two ways to do this: **merge** and **rebase**. They produce the same final file content but different git histories.

## The Scenario

In this repo, `feature/add-soup-recipe` was created from `main`, then a bugfix (`bugfix/fix-index-formatting`) landed on `main` while the soup feature was still in progress. The soup branch is now behind.

Visualize the divergence:
```bash
git log --oneline --graph main feature/add-soup-recipe
```

## Option 1: Merge (git pull)

`git pull origin main` fetches the latest `main` and merges it into your branch, creating a **merge commit**.

```
main    ──A──B──C (bugfix)
              \       \
soup           D──E────M (merge commit)
```

The merge commit `M` ties together the two histories. Your branch's commits (`D`, `E`) stay exactly where they are.

**See it in this repo:**
```bash
git checkout demo/sync-with-merge
git log --oneline --graph
```

**To do it yourself:**
```bash
git checkout feature/add-soup-recipe
git pull origin main
# resolve any conflicts, then commit
```

**When to use:** On shared branches that others have already pulled. Rewriting history on a shared branch is disruptive — merge preserves it.

## Option 2: Rebase

`git rebase main` replays your branch's commits **on top of** the latest `main`, creating a **linear history**.

```
main    ──A──B──C (bugfix)
                  \
soup               D'──E' (replayed commits, new SHAs)
```

The original commits `D` and `E` are replaced by `D'` and `E'` — same changes, new commit hashes.

**See it in this repo:**
```bash
git checkout demo/sync-with-rebase
git log --oneline --graph
```

**To do it yourself:**
```bash
git checkout feature/add-soup-recipe
git rebase main
# resolve any conflicts per-commit, then `git rebase --continue`
```

**When to use:** On your own local/personal branches before opening a PR. Produces cleaner history.

## Side-by-Side Comparison

```bash
# Merge result — notice the merge commit
git log --oneline --graph demo/sync-with-merge

# Rebase result — notice the linear history
git log --oneline --graph demo/sync-with-rebase
```

Both branches have the same files in the end. The difference is purely in the history shape.

## The Golden Rule

> **Never rebase a branch that other people are working on.**

When you rebase, commits get new SHAs. If someone else has pulled those old commits, their history diverges from yours and you'll have a painful mess to untangle. Rebase is safe for branches that only you are pushing.

## Conflict Resolution

Both merge and rebase can produce conflicts. The process is the same:

1. Git stops and marks the conflicted files
2. Open the files, look for `<<<<<<<`, `=======`, `>>>>>>>` markers
3. Edit the file to the desired result and remove the markers
4. `git add <file>` to mark it resolved
5. For merge: `git commit` to complete it
5. For rebase: `git rebase --continue` to proceed to the next commit

## Key Commands

| Command | What it does |
|---------|-------------|
| `git fetch origin` | Download remote changes without merging |
| `git pull origin main` | Fetch + merge main into current branch |
| `git rebase main` | Replay current branch commits on top of main |
| `git rebase --continue` | Continue rebase after resolving a conflict |
| `git rebase --abort` | Cancel the rebase and return to original state |
