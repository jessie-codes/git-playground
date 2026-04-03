# Guide 05: Cherry-Picking

Cherry-picking lets you copy a **single commit** from one branch and apply it to another — without merging the whole branch.

## The Scenario

`bugfix/fix-scrambled-eggs-typo` was merged into `main`. The `release/may-release` branch was cut before this fix existed, so it doesn't have it. We can't merge all of `main` into `release/may-release` (it has other unrelated changes), so we cherry-pick just the one commit.

```
main    ──A──B──C──[fix]──D
                    ↓
release             [fix'] ← cherry-picked copy
```

`[fix]` and `[fix']` have the **same diff** but **different commit hashes** (SHAs).

## See It in This Repo

The branch `demo/cherry-pick-hotfix` shows the result of cherry-picking the typo fix onto `release/may-release`.

```bash
# Find the original commit on main
git log --oneline main | grep "parsley"

# Look at the cherry-picked result on the demo branch
git log --oneline demo/cherry-pick-hotfix

# Compare the diffs — they're identical
git show <original-sha>
git show <cherry-picked-sha>
```

## How to Cherry-Pick

**1. Find the commit hash you want**
```bash
git log --oneline main
# copy the hash of the commit you need
```

**2. Switch to the target branch**
```bash
git checkout release/may-release
```

**3. Cherry-pick it**
```bash
git cherry-pick <commit-hash>
```

If there are no conflicts, git applies the commit automatically and creates a new commit with a new SHA.

**4. Resolve conflicts if needed**

If conflicts occur:
```bash
# edit conflicted files, then:
git add <file>
git cherry-pick --continue
```

Or to bail out:
```bash
git cherry-pick --abort
```

## Important: Duplicate Commits

Cherry-picking **creates a copy** of the commit — it does not move or link the original. When `release/may-release` eventually merges to `main`, git may try to apply the fix a second time. In most cases it's smart enough to skip it (the content is already there), but it can occasionally cause confusing conflicts.

**Best practice:** If you're cherry-picking often, consider using the multi-target PR approach (see [Guide 04](04-multi-target-prs.md)) instead — it avoids the duplicate commit issue.

## When Cherry-Pick Makes Sense

- The fix is a single, self-contained commit (easy to isolate)
- You can't open a second PR to the release branch (e.g., the branch is locked)
- You need the fix urgently and the full merge would pull in unrelated, unreviewed changes
- You're backporting a fix to an older release that has long since diverged from main

## Key Commands

| Command | What it does |
|---------|-------------|
| `git cherry-pick <sha>` | Apply a single commit to the current branch |
| `git cherry-pick --continue` | Continue after resolving conflicts |
| `git cherry-pick --abort` | Cancel and restore original state |
| `git log --oneline <branch>` | Find commit hashes on a branch |
| `git show <sha>` | Show the diff of a specific commit |
