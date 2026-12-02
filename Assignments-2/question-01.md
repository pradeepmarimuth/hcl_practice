# Question 1 - Starting Version Control for a Billing Project

**Level:** Easy

## Question

Meera is a first-year student working on a C billing project inside a folder called `billing-app`. Right now it has three untracked files (`billing.c`, `utils.c`, and `README.md`) and isn't a Git repository yet.

Assuming Git is installed and her terminal is already inside `billing-app`, what commands should she run to:

- Initialize a new Git repository with `main` as the initial branch.
- Check the status so all three files show up as untracked.

## Answer

```bash
git init -b main
git status
```

Running `git status` right after initialization will show `billing.c`, `utils.c`, and `README.md` under untracked files.
