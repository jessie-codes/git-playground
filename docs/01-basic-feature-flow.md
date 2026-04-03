# Guide 01: Basic Feature Flow

The simplest and most common git workflow: create a branch, do your work, open a PR, merge to `main`.

## The Pattern

```
main ──────────────────────────────●── (merge)
        \                         /
         feature/add-pasta-recipe
```

## In This Repo

The branch `feature/add-pasta-recipe` demonstrates this pattern. It branches off `main` and adds a new recipe file, and its PR targets `main`.

Explore it:
```bash
git checkout feature/add-pasta-recipe
git log --oneline
git diff main
```

## Step-by-Step Exercise

Try this yourself in a fork:

**1. Create a feature branch**
```bash
git checkout main
git pull origin main
git checkout -b feature/add-your-recipe
```
Always branch off the latest `main` — pull first.

**2. Make your changes**

Create a new file in `recipes/` (e.g., `recipes/avocado-toast.md`) and add a row to `recipes/index.md`.

**3. Commit your changes**
```bash
git add recipes/avocado-toast.md recipes/index.md
git commit -m "Add avocado toast recipe"
```

Write commit messages in the imperative: "Add X", "Fix Y", "Update Z" — not "Added" or "Adding".

**4. Push the branch**
```bash
git push -u origin feature/add-your-recipe
```
The `-u` flag sets the upstream, so future pushes just need `git push`.

**5. Open a Pull Request**

Go to GitHub, navigate to your fork, and you'll see a prompt to open a PR from your new branch. Set the base to `main` and open it.

**6. Merge**

Once reviewed (or just for practice), merge the PR on GitHub. Then clean up locally:
```bash
git checkout main
git pull origin main
git branch -d feature/add-your-recipe
```

## Key Commands

| Command | What it does |
|---------|-------------|
| `git checkout -b <branch>` | Create and switch to a new branch |
| `git push -u origin <branch>` | Push branch and set upstream |
| `git branch -d <branch>` | Delete a branch locally (safe — only works if fully merged) |
| `git pull origin main` | Fetch and merge latest main into current branch |
