# Question 12 - Renaming and Deleting Branches

**Level:** Easy

## Question

Someone accidentally created `featur/login` with a typo, and it already holds login work. Meanwhile, `feature/signup` was merged into `main` last week and should be cleaned up both locally and on `origin`.

Starting from a clean `main` branch, what commands will:

- Rename `featur/login` to `feature/login`.
- Safely delete local `feature/signup` (only if already merged).
- Remove `feature/signup` from `origin`.

## Answer

```bash
git branch -m featur/login feature/login
git branch -d feature/signup
git push origin --delete feature/signup
```

Using lowercase `-d` prevents accidental deletion if `feature/signup` still has unmerged changes.
