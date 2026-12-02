# Question 3 - Committing Only Finished Work

**Level:** Easy

## Question

Divya is building an attendance tool. She wrapped up the attendance report feature, while `notes.txt` still just has rough scratch notes she doesn't want committed yet.

Current working directory state (all files in the project root, with `notes.txt` already tracked):

| File | Status |
|---|---|
| `attendance.py` | Modified |
| `report.py` | New (untracked) |
| `notes.txt` | Modified |

Write the commands to:

- Stage only `attendance.py` and `report.py`.
- Commit them with the message `Add attendance report`.
- Check `git status` to verify `notes.txt` stays modified and uncommitted.

## Answer

```bash
git add attendance.py report.py
git commit -m "Add attendance report"
git status
```

After the commit, `notes.txt` remains modified in the working tree without being staged or committed.
