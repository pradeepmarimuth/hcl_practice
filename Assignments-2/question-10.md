# Question 10 - Fixing the Last Commit Before Pushing

**Level:** Hard

## Question

Sneha just committed her login page with the typo message `Add loginn page`, and she also forgot to include the new untracked file `login.css`. Fortunately, she hasn't pushed yet, so the commit is only on `main` locally.

Write the commands to include `login.css` in that same latest commit, fix the message to `Add login page`, and inspect the last two commits to verify.

Also explain in a sentence or two why you shouldn't do this after a commit has been pushed to a shared branch.

## Answer

```bash
git add login.css
git commit --amend -m "Add login page"
git log --oneline -2
```

Amending replaces the commit with a brand-new commit hash. Doing this on a pushed shared branch rewrites history that teammates might already be building on, forcing everyone else to reconcile diverged commits.
