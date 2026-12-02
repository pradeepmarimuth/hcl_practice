# Question 6 - Push Rejected: Syncing with Teammates

**Level:** Medium

## Question

Sneha and a teammate both work on `main` in a payroll project. She committed a local change and tried running `git push`, which got rejected because her teammate pushed new commits ahead of hers. Before merging, she wants to inspect what her teammate changed.

Assuming the remote is `origin`, she is on `main`, and there are no conflicts, write the commands to:

- Download the latest changes from `origin` without merging yet.
- Check which commits are on `origin/main` that aren't in her local `main`.
- Merge `origin/main` into her local `main`.
- Push the combined history back up.

## Answer

```bash
git fetch origin
git log --oneline main..origin/main
git merge origin/main
git push origin main
```
