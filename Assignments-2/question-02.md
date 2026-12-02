# Question 2 - Setting Your Identity and Making the First Commit

**Level:** Easy

## Question

Arjun just installed Git on a new laptop and initialized a repo for his college site, which currently has `index.html` and `style.css`. Before committing, he needs to configure his name and email so his commits are attributed properly.

From inside the repo, write the commands to:

- Set `Arjun Kumar` and `arjun@example.com` as his global Git user name and email.
- Stage both `index.html` and `style.css`.
- Make the first commit with the message `Add initial landing page`.

## Answer

```bash
git config --global user.name "Arjun Kumar"
git config --global user.email "arjun@example.com"
git add index.html style.css
git commit -m "Add initial landing page"
```

Using `--global` saves these details for all repositories on his machine unless a specific repo overrides them locally.
