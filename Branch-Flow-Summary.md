# Branch Workflow Summary

**Branch flow:**  
`feature → bugfix → dev → main`

---

## When to use:

### Rebase  
- Use on your own branch (feature or bugfix) to update it with the latest changes from its upstream branch.  
- Keeps your history clean and avoids conflicts.  
- **Example:** Updating your feature branch with the latest changes from bugfix.

### Feature → Bugfix  
- Use **Merge** when your feature is done and ready to be integrated into `bugfix`.  
- `bugfix` acts as a checkpoint for big chunks of work (multiple features).

### Bugfix → Dev  
- For the **first merge** of `bugfix` into `dev`, use **Merge** to preserve full commit history.  
- For **subsequent small fixes or tweaks** from `bugfix` to `dev`, use **Squash** to keep `dev`’s history clean.

### Dev → Main  
- Use **Merge** to release fully tested `dev` changes into `main`.  
- Keep `main` stable and clean, no direct commits.

---

*This workflow helps keep history clean, maintain stability, and support smooth collaboration.*
