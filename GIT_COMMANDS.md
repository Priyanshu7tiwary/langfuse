# Git Commands Reference

## Initial Setup

```bash
git config --global user.name "Your Name"
git config --global user.email "your@email.com"
```

## Initialize a Repository

```bash
git init                        # Initialize a new local repo
git clone <url>                 # Clone a remote repo locally
git clone <url> <folder-name>   # Clone into a specific folder
```

## Staging & Committing

```bash
git status                      # Show working tree status
git add <file>                  # Stage a specific file
git add .                       # Stage all changes
git add -p                      # Interactively stage chunks
git commit -m "message"         # Commit staged changes
git commit -am "message"        # Stage tracked files and commit in one step
```

## Branching

```bash
git branch                      # List local branches
git branch -a                   # List all branches (local + remote)
git branch <name>               # Create a new branch
git checkout <name>             # Switch to a branch
git checkout -b <name>          # Create and switch to a new branch
git switch <name>               # Switch branch (modern syntax)
git switch -c <name>            # Create and switch (modern syntax)
git branch -d <name>            # Delete a branch (safe)
git branch -D <name>            # Force delete a branch
```

## Remote Repositories

```bash
git remote -v                           # List remotes
git remote add origin <url>             # Add a remote named origin
git remote set-url origin <url>         # Change remote URL
git push -u origin <branch>            # Push and set upstream
git push                                # Push to tracked remote branch
git push origin <branch>               # Push a specific branch
git push --all                          # Push all branches
git pull                                # Fetch + merge from upstream
git pull origin <branch>               # Pull a specific branch
git fetch                               # Fetch without merging
git fetch --prune                       # Fetch and remove stale remote refs
```

## Merging & Rebasing

```bash
git merge <branch>              # Merge branch into current branch
git merge --no-ff <branch>      # Merge with a merge commit (no fast-forward)
git rebase <branch>             # Rebase current branch onto another
git rebase --abort              # Abort an in-progress rebase
git rebase --continue           # Continue after resolving conflicts
```

## Viewing History

```bash
git log                         # Full commit log
git log --oneline               # Compact one-line log
git log --oneline --graph       # Log with branch graph
git log --oneline -10           # Last 10 commits
git diff                        # Unstaged changes
git diff --staged               # Staged changes
git diff <branch1>..<branch2>   # Diff between branches
git show <commit>               # Show a specific commit
```

## Undoing Changes

```bash
git restore <file>              # Discard unstaged changes in a file
git restore --staged <file>     # Unstage a file
git reset HEAD~1                # Undo last commit, keep changes staged
git reset --soft HEAD~1         # Undo last commit, keep changes staged
git reset --hard HEAD~1         # Undo last commit, discard all changes
git revert <commit>             # Create a new commit that undoes a commit
```

## Stashing

```bash
git stash                       # Stash current uncommitted changes
git stash push -m "description" # Stash with a label
git stash list                  # List all stashes
git stash pop                   # Apply latest stash and remove it
git stash apply stash@{n}       # Apply a specific stash (keep it)
git stash drop stash@{n}        # Delete a specific stash
git stash clear                 # Delete all stashes
```

## Tags

```bash
git tag                         # List all tags
git tag v1.0.0                  # Create a lightweight tag
git tag -a v1.0.0 -m "Release"  # Create an annotated tag
git push origin v1.0.0          # Push a specific tag
git push origin --tags          # Push all tags
git tag -d v1.0.0               # Delete a local tag
```

## Typical Workflow: Adding Code to Git

### 1. First-time project setup
```bash
git init
git remote add origin https://github.com/user/repo.git
```

### 2. Day-to-day workflow
```bash
git status                          # Check what changed
git add <file>                      # Stage specific files
# OR
git add .                           # Stage everything
git commit -m "feat: describe change"
git push origin main
```

### 3. Feature branch workflow
```bash
git checkout -b feature/my-feature  # Create feature branch
# ... make changes ...
git add .
git commit -m "feat: add my feature"
git push -u origin feature/my-feature
# Open a Pull Request on GitHub/GitLab
git checkout main
git merge feature/my-feature       # After PR is approved
git branch -d feature/my-feature   # Clean up local branch
```

### 4. Sync with remote before pushing
```bash
git fetch origin
git pull origin main               # or rebase: git pull --rebase origin main
git push origin main
```

## Commit Message Convention (Recommended)

```
<type>: <short summary>

Types:
  feat      New feature
  fix       Bug fix
  docs      Documentation changes
  style     Formatting, no logic change
  refactor  Code restructure, no behavior change
  test      Adding or updating tests
  chore     Build process, dependencies, config
```

Example:
```
feat: add Langfuse tracing to inference pipeline
fix: resolve Docker port conflict on startup
docs: add git commands reference
```
