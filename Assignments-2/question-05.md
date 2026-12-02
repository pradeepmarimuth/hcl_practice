# Question 5 - Pushing a Local Project to GitHub

**Level:** Medium

## Question

Karthik has been working on a library app locally inside `library-app` and already has three commits on `main`, with no remote configured yet. He created an empty GitHub repository at `git@github.com:karthik/library-app.git` and wants to push his code up.

From inside `library-app`, what commands should he run to:

- Add the GitHub repo as `origin`.
- Push `main` and link it to its upstream remote branch.
- Verify the configured remotes.

## Answer

```bash
git remote add origin git@github.com:karthik/library-app.git
git push -u origin main
git remote -v
```

Passing `-u` sets `origin/main` as the upstream tracking branch for local `main`, so future `git push` and `git pull` commands don't need extra arguments.
