# Common Commands

Quick command reference for developing **Catch a Monster Labs (CAM Lab)**.

Use this page when you know what you want to do but forget the exact command.

> For branch management, merges, feature branches, and publishing changes, see [[Git Workflow]].

---

## Development

### Start the Development Server

```powershell
npm run dev
```

Starts CAM Lab locally for development.

Usually available at:

```text
http://localhost:3000
```

---

### Install Dependencies

```powershell
npm install
```

Installs the dependencies listed in `package.json`.

Useful after cloning the project or when dependencies change.

---

### Production Build

```powershell
npm run build
```

Builds CAM Lab for production and catches build-related errors.

Good to run before publishing major changes.

---

## Game Data Importer

### Import CSV Data

```powershell
node app/scripts/import-csv.mjs
```

Runs the CAM Lab data importer after updating game data such as monsters, skills, skill effects, passives, achievements, monster-skill relationships, or source/location data.

Example successful output:

![CAM Lab CSV importer example](https://raw.githubusercontent.com/jjeastside/catch-a-monster-labs/main/docs/images/importer-example.png)

### Typical Data Update

```powershell
node app/scripts/import-csv.mjs
npm run dev
```

Run the importer first, then verify the updated data in the site.

Before publishing larger data changes:

```powershell
node app/scripts/import-csv.mjs
npm run build
```

---

## Git Quick Commands

### Check Current State

```powershell
git status
git branch
```

### Save and Push Current Work

```powershell
git add .
git commit -m "Describe the change"
git push
```

For the complete branching and merge process, see **[[Git Workflow]]**.

---

## Useful Git Checks

### View Recent Commits

```powershell
git log --oneline
```

### View Uncommitted Changes

```powershell
git diff
```

### View Local Branches

```powershell
git branch
```

---

## Restore an Uncommitted File

```powershell
git restore path/to/file
```

Example:

```powershell
git restore app/compare/page.tsx
```

> Warning: this discards your uncommitted changes to that file.

---

## Typical Development Session

Start working:

```powershell
npm run dev
```

When finished:

```powershell
git status
git add .
git commit -m "Describe the change"
git push
```

For switching branches or publishing `dev` to `main`, see **[[Git Workflow]]**.

---

## Quick Reference

### Run CAM Lab

```powershell
npm run dev
```

### Build CAM Lab

```powershell
npm run build
```

### Import Game Data

```powershell
node app/scripts/import-csv.mjs
```

### Check Git Status

```powershell
git status
```

### Save Work

```powershell
git add .
git commit -m "Describe the change"
git push
```

---

## Related Wiki Pages

- [[Git Workflow]]
- [[Home]]
