# Question 9 - Switching from HTTPS to SSH

**Level:** Hard

## Question

Rahul is tired of getting prompted for credentials whenever he pushes over HTTPS, especially since GitHub no longer accepts account passwords for Git operations. His team lead told him to switch to SSH. Right now, `origin` in his payroll repo points to `https://github.com/rahul/payroll.git`.

Assuming he's on Linux or macOS, using the default key path, and will paste the public key into GitHub himself, what commands does he need to:

- Generate an ed25519 SSH key pair with the comment `rahul@example.com`.
- Start `ssh-agent` and load the new private key.
- Print the public key so he can copy it into GitHub.
- Test the SSH connection to GitHub.
- Switch `origin` to `git@github.com:rahul/payroll.git` and verify it updated.

## Answer

Generate the key (accepting the default path and setting a passphrase if wanted), start the agent, add the key, and print the public key:

```bash
ssh-keygen -t ed25519 -C "rahul@example.com"
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519
cat ~/.ssh/id_ed25519.pub
```

Once the public key is added to GitHub, test the connection and update the remote URL:

```bash
ssh -T git@github.com
git remote set-url origin git@github.com:rahul/payroll.git
git remote -v
```

Note that GitHub says shell access isn't supported even when authentication works; that's completely normal.
