Sure! Here's a clean step-by-step `.md` document you can use for your workflow:

````markdown
# How to Clean Your Git Branch History and Push Only Selected Changes

This guide shows you how to rewrite your branch history locally to keep only the commits you want, then push those changes to GitHub so your PR includes only the files and commits you intend.

---

## Prerequisites

- You have a remote branch you want to base your changes on (e.g., `origin/main`).
- You are on the branch you want to clean up (e.g., `feature-branch`).

---

## Steps

### 1. Reset branch history but keep all your changes staged

```bash
git reset --soft origin/main
````

> This moves your current branch history to match `origin/main`, but **keeps all your changes staged and your files intact**.

---

### 2. Unstage everything (optional — if you want to pick specific files to commit)

```bash
git reset
```

> This unstages all changes, so you can selectively add only the files or folders you want to include.

---

### 3. Add only the files you want in your new clean commit

```bash
git add path/to/file1 path/to/folder2/
```

> Replace with the files/folders you want included.

---

### 4. Commit your selected changes

```bash
git commit -m "Your clean commit message with selected changes"
```

---

### 5. Force push your cleaned commit history to update the remote branch

```bash
git push --force
```

> This overwrites the branch on GitHub with your new clean history.

---

## What happens after this?

* Your branch history on GitHub will now show **only the commit(s) you just made**.
* When you create or update a Pull Request, GitHub will display **only the changes included in your new commit(s)**.
* Old commits and unwanted changes are no longer part of the branch history.

---

## Important Notes

* **Force pushing rewrites history**, so coordinate with teammates if others are working on the same branch.
* Make sure you are on the correct branch before performing these operations.
* You can preview differences with `git diff origin/main` before committing or pushing.

---

That's it! Your branch is now clean, focused, and ready for a precise Pull Request.

```

Let me know if you want me to add anything else!
```
