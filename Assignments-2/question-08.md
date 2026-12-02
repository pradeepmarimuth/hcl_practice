# Question 8 - Removing an Already-Committed Password File

**Level:** Medium

## Question

Rahul accidentally committed and pushed `config.env` (containing a database password). Realizing his mistake, he added `config.env` to `.gitignore`, yet `git status` still shows modifications whenever he edits it. He needs Git to stop tracking the file without deleting his local copy since the app still needs it to run.

Assuming `origin` and `main`, write the commands and answers for the following:

- Untrack `config.env` without deleting it from disk.
- Commit with the message `Stop tracking config.env` and push to `origin main`.
- Explain briefly (1-2 sentences) why adding it to `.gitignore` didn't stop Git from tracking it.
- State in one sentence what Rahul should do about the password that was already pushed.

## Answer

```bash
git rm --cached config.env
git commit -m "Stop tracking config.env"
git push origin main
```

`.gitignore` only keeps untracked files from getting staged; it doesn't stop Git from tracking files that are already in the index. Because the password is still visible in earlier commits on GitHub, Rahul should immediately rotate or revoke that database password.
