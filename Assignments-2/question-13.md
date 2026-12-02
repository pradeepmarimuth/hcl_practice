# Question 13 - Fast-Forward Merging a Feature

**Level:** Medium

## Question

The search feature is ready. Since Anitha branched `feature/search` off `main`, no new commits have landed on `main` (`main` has `C1, C2` and `feature/search` has `C1, C2, C3, C4`). The team lead wants history kept as a straight line with no merge commit.

Assuming a clean working tree, write the commands to:

- Switch back to `main`.
- Merge `feature/search`, failing if a fast-forward isn't possible.
- View the commit history as a one-line graph.

## Answer

```bash
git switch main
git merge --ff-only feature/search
git log --oneline --graph
```

`--ff-only` moves `main` straight ahead to `C4` and stops with an error instead of creating a merge commit if `main` had diverged.
