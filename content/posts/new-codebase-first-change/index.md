---
title: "Getting Productive in a New Codebase and Shipping Your First Change"
date: 2026-11-30
description: "How I map an unfamiliar codebase quickly (apps, APIs, status codes, ports, Next.js routing, environment variables) and the Git and pull-request workflow I use to ship every change safely."
tags: ["git", "github", "workflow", "next.js", "web architecture"]
---

## Two things to master first

Whenever I start on a new product, I focus on two things before writing any feature code:

1. **A map of the system**: which apps exist, how they talk to each other, and where each kind of code lives.
2. **The team's change workflow**: how a change travels from my laptop to the main branch, reviewed and traceable.

With these two in place, you can navigate thousands of files and contribute safely from the first week. This guide covers both, the way I apply them in practice.

## Part 1: Map the system

### A product is several apps

What users see as "one website" is usually **several separate applications**, each in its own repository:

- **Front-end apps** run in the browser: pages, forms, buttons. In modern stacks they are typically written in TypeScript with React.
- **Back-end apps** (APIs or services) run on a server. They authenticate users, apply business rules and read or write the **database**.

The front end never talks to the database directly. It sends an HTTP **request** to its back end ("save this form", "give me my profile"), and the back end returns a **response**, usually as **JSON**.

The first thing I write down in a new team is the pairing: **which front end talks to which back end, and which database each back end owns.** Not every front end talks to every back end, and knowing the pairs is what makes debugging fast.

> **Triage example.** A user fills in a form, clicks "Publish", and the item never appears. I open exactly two places: the **front end** that owns the page, to confirm the request was actually sent, and the **back end** behind it, to confirm the data was saved. The other apps are not involved, so I don't look there. Knowing where *not* to look saves as much time as knowing where to look.

### Read the status code first

Every response carries a three-digit **HTTP status code**. The first digit tells you which side to investigate:

| Code | Meaning | Where to look |
| --- | --- | --- |
| **2xx** (200, 201) | Success | Nothing to fix |
| **3xx** (301, 302) | Redirect | Usually expected behaviour |
| **4xx** (400, 401, 403, 404) | Bad request: invalid data, not logged in, not allowed, not found | Usually the client side |
| **5xx** (500, 502, 503) | The server failed or could not be reached | The server side |

A **500** or **502** means the problem is on the server, not in the user's account, so resetting a password will not help. A **502** in particular often means one server could not reach the next one in the chain.

### localhost and ports

During development, each app runs on your own machine and is opened at an address like:

```
http://localhost:3000
```

- **localhost** means "this computer". The request never leaves your machine, which is why a `localhost` link is useless to anyone else.
- **3000** is the **port**. Think of the computer as a building and the port as the apartment number. Each running app needs its own.

Two apps cannot listen on the same port at the same time. When a team regularly runs several front ends side by side, I give each one a **fixed port** in its `package.json`, so they never collide:

```json
"scripts": {
  "dev": "next dev -p 3001",
  "start": "next start -p 3001"
}
```

### In Next.js, folders are routes

With the Next.js **App Router**, the folder structure *is* the list of pages. Once you know the rules, you can find any page in seconds:

- Everything under `app/` can become a URL.
- A folder becomes a page **only if it contains a `page.tsx` file**.
- Folder names joined with `/` give the path.

```
src/app/page.tsx                    →  /
src/app/about/page.tsx              →  /about
src/app/blog/page.tsx               →  /blog
src/app/blog/[slug]/page.tsx        →  /blog/anything-here
```

- **`[slug]`** is a **dynamic segment**: the page receives the value from the URL (`/blog/my-post` gives `slug = "my-post"`), so one file serves thousands of pages.
- A folder in **parentheses**, like `(home)`, is a **route group**: it organises files but does not appear in the URL. `src/app/(home)/pricing/page.tsx` is simply `/pricing`.
- **`layout.tsx`** wraps every page below it, for shared parts such as the header and footer.

So the page at `/shop/products/42` lives in something like `src/app/shop/products/[id]/page.tsx`, with `id = "42"`.

### Where the rest of the code lives

Outside `app/`, most React codebases follow the same pattern:

- **`components/`**: reusable interface pieces. `components/ui/` holds the small building blocks: buttons, inputs, dialogs.
- **`lib/`**: non-visual helpers: date utilities, roles and permissions, API clients and configuration.
- **`modules/`** or **`features/`**: larger blocks of logic grouped by feature, such as payments or notifications.

If a button looks wrong everywhere, I go to `components/ui/`. If a permission rule is wrong, `lib/`. If one feature misbehaves, its module.

### Configuration lives in environment variables

Server addresses, API keys and other settings are not hard-coded. They live in a `.env` file on each machine and server, and the code reads them by name (`process.env.SOMETHING`). The same code then runs on a laptop, a staging server and production, each with its own values.

Two rules I never break:

- **Secrets never go into Git.** Anyone with access to the repository could read them.
- In Next.js, any variable starting with **`NEXT_PUBLIC_`** is sent to the browser, so it must never contain a secret.

## Part 2: Ship a change with the Git workflow

Every change, from a one-word typo fix to a large feature, follows the same path. Here it is with a small documentation change as the example.

### The vocabulary

- **Repository (repo)**: a project folder whose full history is tracked by Git.
- **Local vs remote**: the copy on your machine vs the shared copy on GitHub, called `origin` by default.
- **Branch**: an isolated line of work. `main` is the official version; every change happens on its own branch.
- **Commit**: a saved snapshot of changes, with a message explaining them.
- **Push**: sending your commits to GitHub.
- **Pull request (PR)**: a request to review your branch and merge it into `main`.

### Step 1: start from an up-to-date main

```bash
git checkout main
git pull
```

Your machine does not update itself. Branching from an outdated `main` builds your work on an old version of the project and invites conflicts later. **Always pull before you branch.**

### Step 2: create a branch with a clear name

```bash
git checkout -b docs/update-readme
```

`-b` creates the branch and switches to it. A prefix tells reviewers what kind of change to expect:

- `docs/` for documentation
- `feat/` for a new feature
- `fix/` for a bug fix
- `chore/` for maintenance, such as dependency updates or configuration

A new branch starts as an exact copy of `main`. It only diverges once you commit something on it.

### Step 3: make the change and check what Git sees

```bash
git status
```

Modified files appear in red: changed, but not yet selected for the next commit. I run `git status` before and after every step. It costs nothing and prevents most mistakes.

### Step 4: stage exactly what you mean, then commit

```bash
git add README.md
git commit -m "docs: update README"
```

Committing is a two-step process on purpose:

1. `git add` places files in the **staging area**, the list of changes for the next commit (shown in green).
2. `git commit` saves everything staged as one snapshot.

Staging lets you choose. If you touched three files but only two belong to the task, only those two go in. That is why I stage explicit paths instead of `git add .`, which picks up everything, including generated files and unrelated local edits.

After committing, `git status` should report *"nothing to commit, working tree clean"*.

### Step 5: push the branch

```bash
git push -u origin docs/update-readme
```

`-u` links the local branch to the remote one, so later pushes only need `git push`. Git then confirms: *"Your branch is up to date with 'origin/docs/update-readme'"*.

### Step 6: open the pull request

On GitHub, choose **Compare & pull request** (or run `gh pr create` from the terminal):

- **Base** branch: `main`, where the change should go.
- **Compare** branch: your branch, where the change comes from.
- A clear **title**, and a **description** that explains what changed, why, and how it was verified.

A teammate reviews the PR line by line, comments, and merges it into `main` once it is right. Only then is the change officially part of the product.

### One guardrail: check where you are

Teams often have several similar-looking repositories, and Git will happily create a branch, a commit and a PR in the wrong one. Before changing anything, I check:

```bash
pwd             # which folder am I in?
git remote -v   # which GitHub repository is this?
git branch      # which branch am I on?
```

### Why the workflow is worth it

- **`main` stays stable.** Half-finished work never lands there.
- **Every change is reviewed.** A second pair of eyes catches problems before users do.
- **Every change is explained.** Months later, anyone can see what changed, who changed it and why.
- **Every change can be undone.** A single commit can be reverted without touching the rest.

## Checklist

- Map **which front end talks to which back end**, and which database each back end owns.
- Read the **status code** first: 4xx points to the request, 5xx to the server.
- Give every local app its own **port**.
- In Next.js, **folders are routes**: `page.tsx` makes a page, `[brackets]` are dynamic, `(parentheses)` are invisible.
- Keep secrets in `.env`, never in Git, and never in a `NEXT_PUBLIC_` variable.
- `git pull` before branching, one task per branch, stage explicit paths, and describe every PR clearly.
