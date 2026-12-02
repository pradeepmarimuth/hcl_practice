# Question 14 - Merging Parallel Work with a Merge Commit

**Level:** Medium

## Question

Vikram and Lakshmi worked at the same time on different files: after common ancestor `C2`, Vikram committed `C3` directly on `main` for a tax fix, while Lakshmi added `C4, C5` on `feature/reports`. The team wants an explicit merge commit recorded in history.

Assuming both branches exist locally with a clean working directory and no conflicts, write the commands to:

- Switch to `main`.
- Merge `feature/reports` while forcing a merge commit with the message `Merge feature/reports into main`.
- Check the graph log to verify the merge commit.

## Answer

```bash
git switch main
git merge --no-ff -m "Merge feature/reports into main" feature/reports
git log --oneline --graph --decorate
```

`--no-ff` guarantees Git records a two-parent merge commit even when a fast-forward merge could otherwise happen.
