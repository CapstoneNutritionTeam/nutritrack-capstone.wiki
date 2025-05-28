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
