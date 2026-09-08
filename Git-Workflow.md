# Git Workflow

CAM Lab uses a simple development branch workflow.

## Branches

### `main`

Stable, production-ready code.

Changes should only be merged into `main` when they are tested and ready to publish.

### `dev`

Active development branch.

Most normal development should happen here.

### Feature Branches

Optional branches for larger or experimental features.

Examples:

```text
feature/team-calculations
feature/home-page
feature/compare-polish
```

These should normally branch from `dev`.

---

## Normal Development Workflow

Start on `dev`:

```powershell
git checkout dev
git pull
```

Make changes to the project.

Then:

```powershell
git status
git add .
git commit -m "Describe the change"
git push
```

### What these commands do

- `git status` shows changed, staged, and untracked files.
- `git add .` stages all current changes for the next commit.
- `git commit -m "..."` creates a local snapshot with a message.
- `git push` uploads your commits to the tracked GitHub branch.

---

## Publishing Dev to Main

When the current development work is stable:

```powershell
git checkout main
git pull origin main
git merge dev
git push origin main
git checkout dev
```

### What These Commands Do

#### `git checkout main`

Switches the local project to the `main` branch.

#### `git pull origin main`

Updates local `main` with the latest version currently stored on GitHub.

This makes sure you are merging `dev` into the newest `main`.

#### `git merge dev`

Brings the completed work from `dev` into the currently checked-out `main` branch.

If `main` and `dev` changed the same lines differently, Git may report a merge conflict that needs to be resolved manually.

#### `git push origin main`

Uploads the updated `main` branch to GitHub.

#### `git checkout dev`

Returns to the active development branch.

---

## Switching Between Branches

Check which branch you are currently on:

```powershell
git branch
```

Example:

```text
* dev
  main
```

The branch with `*` is the active branch.

Switch to `dev`:

```powershell
git checkout dev
```

Switch to `main`:

```powershell
git checkout main
```

Before switching branches, it is usually best to commit your current work.

Check for uncommitted changes with:

```powershell
git status
```

---

## Feature Branch Workflow

For a larger feature, create a temporary feature branch from `dev`.

First make sure `dev` is current:

```powershell
git checkout dev
git pull
```

Create the feature branch:

```powershell
git checkout -b feature/example-name
```

Example:

```powershell
git checkout -b feature/team-calculations
```

Develop and commit normally:

```powershell
git status
git add .
git commit -m "Add team calculations"
```

The first time you push a new feature branch:

```powershell
git push -u origin feature/team-calculations
```

After the upstream branch is configured, future pushes can use:

```powershell
git push
```

---

## Merge a Feature Branch Back Into Dev

When the feature is ready:

```powershell
git checkout dev
git pull
git merge feature/example-name
git push
```

Example:

```powershell
git checkout dev
git pull
git merge feature/team-calculations
git push
```

After the feature branch is no longer needed, it can be deleted.

Delete the local branch:

```powershell
git branch -d feature/team-calculations
```

Delete the GitHub branch:

```powershell
git push origin --delete feature/team-calculations
```

---

## Merge Conflicts

A merge conflict happens when Git cannot safely decide how to combine overlapping changes.

For example, if both `main` and `dev` changed the same line differently, this command may report a conflict:

```powershell
git merge dev
```

Check the conflicted files with:

```powershell
git status
```

Open the affected files, choose the correct final code, then stage the resolved files:

```powershell
git add .
```

Complete the merge with:

```powershell
git commit
```

Then push normally:

```powershell
git push origin main
```

---

## Useful Git Commands

### Check repository status

```powershell
git status
```

### View local branches

```powershell
git branch
```

### View remote branches

```powershell
git branch -r
```

### View all branches

```powershell
git branch -a
```

### View recent commits

```powershell
git log --oneline
```

### View unstaged code changes

```powershell
git diff
```

### View staged changes

```powershell
git diff --staged
```

### Restore one unstaged file

```powershell
git restore path/to/file
```

Example:

```powershell
git restore app/compare/page.tsx
```

This discards uncommitted changes to that file, so use it carefully.

---

## Recommended CAM Lab Flow

```text
Idea
 ↓
GitHub Issue
 ↓
Project Board: Todo
 ↓
Project Board: In Progress
 ↓
dev / feature branch
 ↓
Implementation
 ↓
Testing / validation
 ↓
Commit and push
 ↓
Project Board: Done
 ↓
Merge dev into main when stable
 ↓
Release when appropriate
```

---

## Typical CAM Lab Development Session

```powershell
git checkout dev
git pull
npm run dev
```

Work on the site.

When finished:

```powershell
git status
git add .
git commit -m "Describe the change"
git push
```

---

## Typical Data Update Session

When updating monster, skill, passive, achievement, or other imported game data:

```powershell
git checkout dev
git pull
node app/scripts/import-csv.mjs
npm run dev
```

Verify the imported data in the site.

Then run a production build:

```powershell
npm run build
```

If everything looks correct:

```powershell
git status
git add .
git commit -m "Update game data"
git push
```

---

## Before Merging Into Main

Check:

- [ ] Feature works as expected
- [ ] No known major regressions
- [ ] Production build succeeds
- [ ] Relevant calculations are verified
- [ ] UI is checked at appropriate screen sizes
- [ ] GitHub issue is updated or closed
- [ ] Changelog is updated when appropriate
- [ ] `git status` does not show unexpected files

Run:

```powershell
npm run build
```

Then publish:

```powershell
git checkout main
git pull origin main
git merge dev
git push origin main
git checkout dev
```

---

## Quick Reference

### Normal development

```powershell
git checkout dev
git pull
npm run dev
```

### Commit and push

```powershell
git status
git add .
git commit -m "Describe the change"
git push
```

### Import CSV data

```powershell
node app/scripts/import-csv.mjs
```

### Production build

```powershell
npm run build
```

### Publish dev to main

```powershell
git checkout main
git pull origin main
git merge dev
git push origin main
git checkout dev
```

### Branch structure

```text
feature branches
       ↓
      dev
       ↓
     main
       ↓
 production
```

- `feature/*` = optional isolated work for larger features
- `dev` = active development
- `main` = stable / production-ready
