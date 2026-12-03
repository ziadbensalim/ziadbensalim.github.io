---
title: "What I Learned Today: My First Pull Request"
date: 2026-11-30
description: "Branch, commit, push, pull request: the Git workflow every team uses, explained step by step through my very first contribution."
tags: ["internship", "git", "github", "beginners"]
---

## The task

My first real assignment as an intern looked tiny: **create a new branch, change the README, commit, push, and open a pull request.** The README is just the text file that explains a project on its GitHub page.

The change itself took one minute. But the goal was not the README. The goal was to learn the **workflow** that every change in the team follows, from a one-word typo fix to a big new feature. And I had to type every Git command myself, in the terminal inside VS Code, so that I would really understand it.

## First, the words

- **Repository (repo)**: a project folder whose whole history is tracked by Git. Every change ever made is saved, with who made it and why.
- **Local vs remote**: the copy on my laptop is the **local** repository. The copy on GitHub, shared by the whole team, is the **remote**. Its default name is `origin`.
- **Branch**: a separate line of work. `main` is the official version. When I want to change something, I create my own branch, work there, and `main` stays untouched until my change is approved.
- **Commit**: a saved snapshot of my changes, with a message that explains them.
- **Push**: sending my commits from my laptop to GitHub.
- **Pull request (PR)**: a request to the team: "I made these changes on my branch, please review them and merge them into `main`."

## Step 1: start from an up-to-date main

```bash
git checkout main
git pull
```

`git checkout main` moves me to the `main` branch. `git pull` downloads the latest changes that my teammates pushed to GitHub.

Why first? Because my laptop does not update itself. If I start from an old `main`, my branch is built on an outdated version of the project. Later, my changes can conflict with work that already happened, and the team gets confused about which version is the right one. **Always pull before you branch.**

## Step 2: create my branch

```bash
git checkout -b docs/update-readme
```

`-b` means "create a new branch and switch to it". The name follows a common convention: a **prefix** that says what kind of change it is, then a short description.

- `docs/` for documentation
- `feat/` for a new feature
- `fix/` for a bug fix
- `chore/` for maintenance (updating libraries, configuration)

A question I was asked here: *is the new branch different from main?* No. At this moment it is an exact copy of `main`. It only becomes different when I commit something on it.

## Step 3: make the change and check it

I edited the README in VS Code, then asked Git what it sees:

```bash
git status
```

Git answered that `README.md` was **modified**, shown in red. Red means "changed, but not selected for the next commit yet".

## Step 4: stage and commit

```bash
git add README.md
git commit -m "docs: update README"
```

Committing is a two-step process, and this was new for me:

1. `git add` puts a file in the **staging area**: the list of changes that will go into the next commit. After `git add`, `git status` shows the file in green.
2. `git commit` takes everything in the staging area and saves it as one snapshot, with my message.

Why two steps? Because I don't always want to commit everything I changed. Maybe I edited three files but only two belong to this task. Staging lets me choose. That is why I prefer `git add <file>` with the exact path over `git add .`, which adds everything.

Then I ran `git status` again. Before pressing Enter I predicted the answer: *"nothing to commit, working tree clean"*, because everything I changed was now inside the commit. I was right, and that small prediction game helped me a lot to understand what each command really does.

## Step 5: push the branch

```bash
git push -u origin docs/update-readme
```

This sends my branch and its commit to GitHub (`origin`). The `-u` flag connects my local branch to the remote one, so next time a simple `git push` is enough.

Then `git status` said: *"Your branch is up to date with 'origin/docs/update-readme'"*. In other words: GitHub has exactly what I have.

## Step 6: open the pull request

On GitHub, a yellow banner appeared: *"docs/update-readme had recent pushes"*, with a button **Compare & pull request**. A pull request needs:

- A **base** branch (where the change should go): `main`.
- A **compare** branch (where the change comes from): my branch.
- A clear **title** and a **description**: what I changed and why.

You can also do this from the terminal with the GitHub CLI: `gh pr create`.

After that, a teammate **reviews** the PR. They read the changes line by line, comment, ask questions, and when everything is fine, they **merge** it into `main`. Only then is my change officially part of the project.

## The mistake I almost made

The team has several repositories, and they all look similar in the terminal. At one point I was about to edit the README in the **wrong repository**. Git would not have stopped me: it would have happily created the branch, the commit and even the PR, just in the wrong project.

Now, before I change anything, I check where I am:

```bash
pwd             # which folder am I in?
git remote -v   # which GitHub repository is this?
git branch      # which branch am I on?
```

## Why this workflow is worth it

At first, six steps for a README change felt like too much. Then I understood what they protect:

- **`main` stays stable.** Nobody's half-finished work breaks it.
- **Every change is reviewed.** A second pair of eyes catches mistakes before users do.
- **Every change is explained.** Months later, anyone can see what changed, who changed it and why.
- **Changes can be undone.** If something goes wrong, one commit can be reverted without touching the rest.

## What I will remember

- `git pull` on `main` **before** creating a branch.
- One task = one branch, with a clear prefix like `docs/`, `feat/` or `fix/`.
- `git status` is free. Run it before and after every step.
- `git add` chooses, `git commit` saves, `git push` shares.
- A pull request is a conversation with the team, not just a button.
- Check which repository you are in before you change anything.

Every bigger task I did after this one, from adding a security scanner to upgrading libraries, followed exactly these six steps.
