---
title: "What I Learned Today: Finding My Way in a Real Codebase"
date: 2026-11-29
description: "My first days on a real software team: how a product is split into apps, how they talk to each other, what localhost and ports are, and how folders turn into web pages."
tags: ["internship", "web development", "beginners", "next.js"]
---

## The task

On my first days as an intern I did not write any code. My task was simpler and harder at the same time: **understand the project.** It was the first time I opened a codebase that I did not write myself, built by a real team, used by real people. At university my projects had maybe 10 files. Here there were thousands.

I decided to learn it piece by piece, and to test myself after each piece with small questions like "if this breaks, where would I look first?". This post is my notes from those days.

## A product is not one app

The first surprise: what users see as "one website" is really **several separate apps**, each one in its own repository (its own folder of code with its own history).

There are two kinds:

- **Front-end apps**: what runs in the user's browser. The pages, the buttons, the forms. Mostly written in TypeScript with React.
- **Back-end apps** (also called **APIs** or **services**): what runs on a server. They check who you are, apply the rules, and read or write the **database**.

The front end never talks to the database directly. It sends a **request** to the back end ("save this form", "give me my profile"), and the back end answers with a **response**, usually in **JSON**, a simple text format for data.

One important detail: not every front end talks to every back end. Each front end is paired with its own back end, and each back end has its own database. Knowing **which app talks to which** is the first map you need.

### My test question

> A user fills in a form and clicks "Publish", but the new item never shows up. Which apps would you open?

My answer: the **front end** where the page lives, to check that it really sent the request, and the **back end** that page talks to, to check that it actually saved the data in its database. Not the other apps, because they are not connected to this page at all. Choosing *where not to look* saves as much time as knowing where to look.

## Reading HTTP status codes

When the front end sends a request, the back end answers with a three-digit **status code**. I learned to read the first digit:

| Code | Meaning | Whose problem? |
| --- | --- | --- |
| **2xx** (200, 201) | Success | Nobody's, all good |
| **3xx** (301, 302) | Go somewhere else (redirect) | Normal behaviour |
| **4xx** (400, 401, 403, 404) | The request was wrong: bad data, not logged in, not allowed, not found | Usually the client side |
| **5xx** (500, 502, 503) | The server failed or could not be reached | The server side |

So when a page shows an error **500** or **502**, there is no point in asking the user to reset their password: the problem is on the server. I look at the **back end** first. A 502 in particular often means one server could not even reach the next one.

## localhost and ports

To work on an app, you run it **on your own computer**. You start it with a command like `npm run dev`, and then open it in the browser at an address like:

```
http://localhost:3000
```

- **localhost** means "this computer". The request never leaves your machine.
- **3000** is the **port**. If the computer is a building, the port is the apartment number. Each running app needs its own port.

Two things I understood from this:

1. **localhost only works for me.** If someone else types `localhost:3000`, it points to *their* computer, where my app is not running. That is why the real users use a real domain name, on a real server.
2. **Two apps cannot use the same port at the same time.** If I want to run two front ends side by side, one of them must move, for example to port `3001`. A few days later I actually made this change for one of our apps: one line in its `package.json`, `next dev -p 3001`, so it never fights with the other one again.

## Folders become pages

Our front ends use **Next.js**, a framework built on React. In Next.js (with the "App Router"), **the folder structure *is* the list of pages**. This was the "aha" moment that made the codebase readable for me.

The rules are simple:

- Everything inside the `app/` folder can become a URL.
- A folder becomes a page **only if it contains a file called `page.tsx`**.
- The folder names, joined with `/`, give the address.

For example:

```
src/app/page.tsx                    →  /
src/app/about/page.tsx              →  /about
src/app/blog/page.tsx               →  /blog
src/app/blog/[slug]/page.tsx        →  /blog/anything-here
```

That last one is a **dynamic route**. The square brackets mean "this part of the URL can be anything, and give me its value". If you open `/blog/my-first-post`, the page receives `slug = "my-first-post"` and loads the right post. One file can serve thousands of pages.

Two more conventions I met:

- A folder in **parentheses**, like `(home)`, is only for organising. It does **not** appear in the URL. `src/app/(home)/pricing/page.tsx` is just `/pricing`.
- `layout.tsx` wraps all the pages below it, for things that stay the same, like the header and the footer.

### My test question

> Which file shows the page at `/shop/products/42`?

Answer: something like `src/app/shop/products/[id]/page.tsx`, with `id = "42"`. Once you know the rule, you can find any page in seconds, without searching.

## Where the rest of the code lives

Outside `app/`, the folders follow a pattern that most React projects share:

- **`components/`**: reusable pieces of interface. A sub-folder like `components/ui/` holds the small building blocks: buttons, inputs, dialogs.
- **`lib/`**: helper code that is not interface: functions for dates, roles and permissions, the address of the back end, and so on.
- **`modules/`** or **`features/`**: bigger blocks of logic grouped by feature, for example everything about payments or notifications.

So if a button looks wrong everywhere, I look in `components/ui/`. If a permission rule is wrong, I look in `lib/`. If one feature misbehaves, I look in its module.

## Environment variables

One last thing that confused me at first: some values are **not in the code**. Addresses of servers, secret keys and similar settings live in a file called `.env` on each computer and on the server. The code only reads them by name, like `process.env.SOMETHING`.

Why? Because the same code runs in different places: my laptop, a test server and the real production server, and each needs different addresses and secrets. And secrets must **never** be committed to Git, where anyone with access to the repository could read them.

In Next.js, a variable whose name starts with `NEXT_PUBLIC_` is sent to the browser, so it must never contain a secret.

## What I will remember

- A product is several apps. Learn **which front end talks to which back end** before anything else.
- The front end asks, the back end answers, and only the back end touches the database.
- Status codes tell you where to look: **4xx** is usually the request, **5xx** is the server.
- `localhost` is my own computer, and every running app needs its own **port**.
- In Next.js, **folders are URLs** and `page.tsx` makes a folder a page. `[brackets]` are dynamic, `(parentheses)` are invisible.
- Secrets live in `.env`, never in Git.

The best advice I got in these first days: don't try to understand everything. Understand the map, and then zoom in only where your task is.
