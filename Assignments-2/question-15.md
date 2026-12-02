# Question 15 - Fixing a Merge Conflict in the Page Title

**Level:** Medium

## Question

Vikram edited the title line in `index.html` on `main`, and Lakshmi edited the exact same line on `feature/footer`. When Vikram merges `feature/footer` into `main`, Git hits a conflict in `index.html`. The team agreed the title should be `TechSoft Student Portal`.

Provide:

- The command to start the merge and the command to list conflicted files.
- The final `<title>` line that should remain in `index.html`.
- The commands to mark the conflict resolved and finish the merge commit.

## Answer

Start the merge and check which files have conflicts:

```bash
git merge feature/footer
git diff --name-only --diff-filter=U
```

Edit `index.html` to remove the `<<<<<<<`, `=======`, and `>>>>>>>` conflict markers and keep the agreed title:

```html
<title>TechSoft Student Portal</title>
```

Stage the file and commit the merge:

```bash
git add index.html
git commit -m "Merge feature/footer into main"
```
