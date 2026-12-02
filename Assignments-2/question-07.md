# Question 7 - Ignoring Passwords and Build Output

**Level:** Medium

## Question

A team working on a C application has source files, an environment file holding the database password, a compiler build folder, and log files in the project root. Only the source files should be committed, except `audit.log`, which auditors still need tracked.

| Path | Track in Git? |
|---|---|
| `main.c`, `utils.c` | Yes |
| `config.env` (DB password) | No |
| `build/` (compiler output) | No |
| `debug.log`, `error.log` | No |
| `audit.log` | Yes (exception) |

Assuming the repo is initialized with no commits yet, provide the `.gitignore` rules and the Git commands to:

- Verify `git status` only shows `main.c`, `utils.c`, `audit.log`, and `.gitignore` as untracked.
- Stage and commit them with the message `Add source files and gitignore`.

## Answer

Add these rules to `.gitignore` in the repo root:

```gitignore
/config.env
/build/
/*.log
!/audit.log
```

The negation pattern `!/audit.log` un-ignores `audit.log` while ignoring all other root-level `.log` files. Next, verify the status, stage the files, and commit:

```bash
git status --short
git add .gitignore main.c utils.c audit.log
git commit -m "Add source files and gitignore"
```
