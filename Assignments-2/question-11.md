# Question 11 - Building a Feature Off main

**Level:** Easy

## Question

Anitha's team keeps `main` stable at all times. She needs to build a search feature for their shopping app on a separate branch so she can commit without affecting `main`.

Assuming a clean working directory on `main`, write the commands to:

- Create and switch to `feature/search` in one command.
- Print the current active branch name.
- List all local branches.

## Answer

```bash
git switch -c feature/search
git branch --show-current
git branch
```
