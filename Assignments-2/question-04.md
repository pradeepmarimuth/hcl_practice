# Question 4 - Cloning a Team Repository

**Level:** Easy

## Question

Priya just joined TechSoft and needs a local copy of their inventory project from `https://github.com/techsoft/inventory-system.git`. Instead of using the default repository folder name, she wants it cloned into a folder named `inventory`.

Write the commands to:

- Clone the repo into a local `inventory` directory.
- Move into that directory.
- View the commit history in compact one-line format.

## Answer

```bash
git clone https://github.com/techsoft/inventory-system.git inventory
cd inventory
git log --oneline
```
