---
title: "Your First Week in a Big Codebase: Find Your Way, Then Ship Safely"
date: 2026-11-30
lastmod: 2026-12-12
description: "Expert tips for a new codebase: draw the map before you code, know where not to look, let status codes point you, read the folder tree as a site map, keep secrets out of Git, and a simple Git routine that keeps every change safe."
tags: ["git", "workflow", "next.js", "web architecture"]
---

Joining a team with thousands of files feels like being dropped into a new city without a map. Here's the good news: you don't need to read all of it. You need two things: a **map** of the system, and a **safe way** to make changes. These are the habits I use in every new codebase.

## Part 1: Find your way

### 1. A product is several apps, so draw the map first

What users see as "one website" is usually several separate apps:

- **Front ends** run in the browser: pages, forms, buttons.
- **Back ends** run on a server: they log people in, apply the rules, and read and write the **database**.

The front end never touches the database directly. It sends a request to its back end ("save this form"), and the back end answers.

**Try this:** on day one, write down **which front end talks to which back end, and which database each back end owns.** Not every front end talks to every back end, and knowing the pairs is what makes debugging fast.

### 2. Know where *not* to look

Say a user clicks **Publish** and the item never appears. With the map, I open exactly two places: the front end that owns that page (was the request even sent?) and the back end behind it (was it saved?). Every other app is innocent, so I don't waste time there.

Knowing where not to look saves as much time as knowing where to look.

### 3. Let the status code point you

Every answer from a server carries a three-digit status code. The first digit tells you which side to investigate:

| Code | Meaning | Look at |
| --- | --- | --- |
| **2xx** | It worked | Nothing to fix |
| **3xx** | Redirect | Usually expected |
| **4xx** | Bad request: wrong data, not logged in, not allowed, not found | The request, usually the front end |
| **5xx** | The server failed or couldn't be reached | The server |

Two tips from experience: with a **500**, resetting the user's password won't help, because the problem isn't their account. And a **502** often means one server couldn't reach the next one in the chain.

### 4. One app, one port

While developing, apps run on your own computer at addresses like `http://localhost:3000`. **localhost** means "this computer" (which is why a localhost link is useless to anyone else), and **3000** is the **port**. Think of the computer as a building and the port as the apartment number.

Two apps can't live in the same apartment. If your team runs several front ends side by side, give each one a **fixed port** in its start script, like `next dev -p 3001`, so they never fight.

### 5. In Next.js, the folder tree is the site map

With the Next.js App Router, folders *are* the pages. Learn four rules and you can find any page in seconds:

- A folder becomes a page **only if it contains `page.tsx`**.
- A folder in **square brackets**, like `[id]`, is a part of the URL that changes. One file serves thousands of pages.
- A folder in **round brackets**, like `(home)`, organises files but doesn't appear in the URL.
- **`layout.tsx`** wraps every page below it, for shared parts like the header.

So the page at `/shop/products/42` lives in `app/shop/products/[id]/page.tsx`. Read the URL like a path.

### 6. Learn the neighbourhoods

Outside the pages, most React projects follow the same pattern:

- **`components/ui/`**: small building blocks such as buttons, inputs and dialogs.
- **`lib/`**: helpers that aren't visual, like dates, roles and permissions, and the code that calls the API.
- **`modules/`** or **`features/`**: bigger chunks of logic, one folder per feature.

A button looks wrong everywhere? `components/ui/`. A permission rule is wrong? `lib/`. One feature misbehaves? Its module.

### 7. Settings live in environment variables, and secrets never travel

Server addresses and keys aren't written in the code. They live in a `.env` file on each machine, so the same code runs on your laptop and in production with different values.

Two rules I never break:

- **Secrets never go into Git.** Anyone with access to the repository could read them.
- In Next.js, anything starting with **`NEXT_PUBLIC_`** is sent to the browser. **Never** put a secret there.

## Part 2: Ship safely

Every change, from a one-word typo fix to a big feature, should travel the same road. Here's the whole routine:

```bash
git checkout main && git pull          # start from the latest version
git checkout -b fix/short-clear-name   # one task, one branch
git status                             # what does Git see?
git add path/to/the/file               # stage exactly what you mean
git commit -m "fix: what and why"
git push -u origin fix/short-clear-name
```

And the habits that make it work:

### 8. Pull before you branch

Your computer doesn't update itself. If you branch from an old `main`, you build on an old version of the project and invite conflicts later.

### 9. One task, one branch, a name that says what it is

Start branch names with the kind of change: `feat/` for a feature, `fix/` for a bug, `docs/` for documentation, `chore/` for maintenance. Reviewers know what to expect before they open it.

### 10. Make `git status` a reflex

Run it before and after every step. It costs nothing and prevents most mistakes.

### 11. Stage files by name, not with `git add .`

Staging exists so you can choose. `git add .` grabs everything, including generated files and that unrelated edit you forgot about. Name the files that belong to the task.

### 12. Check where you are before changing anything

Teams often have several repositories that look alike, and Git will happily let you commit to the wrong one. Before you start: `pwd` (which folder?), `git remote -v` (which repository?), `git branch` (which branch?).

### 13. Write pull requests a reviewer can approve without questions

Say **what** changed, **why**, and **how you checked it**. A reviewer who doesn't have to ask questions approves faster, and in six months that description will explain the change to someone else.

### Why all this is worth it

- **`main` stays stable**: half-finished work never lands there.
- **Every change gets a second pair of eyes** before users see it.
- **Every change is explained**, so anyone can see what, who and why.
- **Every change can be undone** on its own.

## The short version

- Draw the map: **which front end talks to which back end**, and which database each owns.
- Know **where not to look**.
- Read the **status code** first: 4xx points at the request, 5xx at the server.
- **One app, one port.**
- In Next.js, **folders are pages**: `page.tsx` makes a page, `[brackets]` change, `(brackets)` are invisible.
- Secrets live in `.env`, **never in Git**, and never in `NEXT_PUBLIC_`.
- Pull, branch, `git status`, stage by name, and write PRs that answer the reviewer's questions in advance.
