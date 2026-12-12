---
title: "One Account, Two Websites: 14 Sign-up Rules I'd Give Any Developer"
date: 2026-12-11
description: "Expert tips for sign-up and email verification when two websites share one account: copy the form that works, show password rules while typing, make every error readable, remember where each user came from, brand every email, find every sender, and trust the server, not the browser, about who is signed in."
tags: ["authentication", "ux", "forms", "email", "web architecture"]
---

My task sounded small: *"fix the sign-up form on our second website, and make it like the first one."*

Then I found out the two websites share **one account system**. Sign up on one, and the same email and password work on the other. So the sign-up form was only the front door of a whole house: verification emails, links, sign-in pages, reminders. Here's what I learned about making sign-up work properly, especially when two sites share accounts.

## Part 1: The form itself

### 1. Don't invent a second sign-up form. Copy the one that works

The first site already had a good form: first name, last name, email, password, confirm password, clear messages and visible password rules. The second site had its own, weaker version.

Make them the same: same fields, same messages, same rules. People who know one site already know the other, and the team maintains **one** set of rules instead of two.

### 2. Show the password rules while people type

"Password too weak" after clicking Sign up is a guessing game. Instead, show the rules right under the field: at least 12 characters, an uppercase letter, a lowercase letter, a number, a symbol, no spaces. Each one is grey before typing, turns green with a tick when it's met, and red when it's missing. Sign-up stays blocked until all of them are green.

People fix their password as they go, instead of guessing. One more detail: show the field errors only **after** the first try, then update them live. Nobody likes being told off before they've started.

### 3. Every error must be readable

This was most likely the bug behind the original report. The server sent errors as an object, something like `{ error: { code, message } }`. The form tried to show that whole object as text. React can't do that, so instead of a message, the form broke. (Elsewhere, the same mistake showed up as the famous `[object Object]`.)

**Rule:** always pull out the **message**, and keep a fallback like "Sign-up failed." for when there isn't one.

### 4. A "this email exists" error should say what to do next

"Email already registered" is a dead end. Compare it with: *"This email already has an account. It works on both sites, so sign in instead."* Same fact, but now the user knows the way out.

## Part 2: When two sites share one account

### 5. Remember where each user came from

The database didn't record **which site** someone signed up on. Without that, you can't send the right email, or bring people back to the right place. So I added it.

The catch: it must be saved **everywhere** an account is born, not just in the email sign-up. In my case that was email sign-up, Google, another social login, and two kinds of invitations. I missed the invitations at first; searching the code for every place that creates a user found them.

Older accounts have no value, so they count as the original site, and nothing changes for them.

**Architecture tip:** when you add a column to a live database, make it **optional** (it may be empty). The old code keeps working, the new code can use it, and you can add it before the new code goes live.

### 6. Every email should look like the site the user chose

Imagine signing up on a language-learning site and getting an email with the **other** site's name, logo and signature. It's confusing, and it looks like phishing.

Brand each email for the site of sign-up: subject line, logo, colours, footer, sender name and signature. Both versions also say clearly that one account works on both sites.

### 7. Find every sender before you call it fixed

That verification email was sent from **three** places: the sign-up, the "Resend" link, and an admin's "Resend verification" button. I fixed two of them. A tester then got the old email, from the third.

**Rule:** fixing two senders out of three means it's still broken. Before saying "done", search the code for **every** caller of that email.

### 8. Links must bring people back where they started

The verification link always opened the first site's sign-in page, even for people who signed up on the second site. Now it opens the sign-in page of the site where they signed up, with an "Email verified" message.

And think about the safe default. If the setting with the second site's address is ever missing in production, the link falls back to the second site's real address, **never** quietly to the other site.

**Rule:** settings can go missing. Decide what the safe fallback is, before it happens.

### 9. Tell people the account is shared, everywhere

If nobody tells them, people create a second account, or think they can't sign in. Say it wherever they might wonder: on sign-up, on sign-in, in the sign-in pop-up that appears when they click "Apply", in the emails, and right after verifying ("You can now sign in, here or on the other site").

### 10. Send reminders only to the people they're meant for

"Finish your profile" reminders were going to **everyone**, including people who only came to learn and never needed a profile. Now they only go to people who signed up on the site where that profile matters.

I tested the filter on the real data, **read-only**: of 26 accounts due a reminder, exactly the one from the other site dropped out, and everyone else still got it.

### 11. Help people who are stuck between sign-up and sign-in

Two small things make a big difference:

- **After clicking the link:** a clear "Email verified, you can sign in now" message.
- **Signing in before verifying:** say so plainly, and offer a **"Resend verification email"** button. Put a sensible limit on it (for example, one every 5 minutes), and tell the user what the limit is.

## Part 3: The bug that hid in the browser

### 12. Trust the server, not the browser, about who is signed in

A tester clicked the verification link. The sign-in page said *"You are already signed in"* and sent them to a page where they were... signed out. The same happened right after Create account.

What was going on: the browser still held a saved login for an account that had since been deleted. The sign-in page saw "there's a saved login" and redirected, without asking the server. The header did ask the server, got "no", and correctly showed "signed out". So the visitor bounced between two pages that disagreed, and could never reach the form.

The fix: before redirecting, the sign-in page asks the server *"is this login still valid?"*

- **Yes:** redirect, as before.
- **No:** clear the old login and show the form.
- **The server can't be reached:** just show the form. Clear nothing.

**Rule:** a saved login in the browser is a **claim**, not a fact. Any decision that matters should be checked with the server.

## Part 4: How to test sign-up for real

### 13. Test with real inboxes, every path, both sites

Gmail ignores anything after a `+` in an address, so `yourname+test1@gmail.com` and `yourname+test2@gmail.com` are two different accounts that land in **your** inbox. That gives you unlimited real test accounts.

Then walk **every** path: sign up, verify, resend, the admin resend, signing in before verifying, signing in on the other site, an email that already exists, Google sign-in. Open the actual emails and check the logo, the text and where each link goes. When you're done, delete the test accounts.

### 14. Bot-check test keys show a warning, and that's fine

Sign-up forms often have a "are you human?" check, like Cloudflare Turnstile. Locally, your real keys may be rejected, so you use the provider's **test keys**, which always pass but show a red *"For testing only"* line.

That line is not a bug on your site. Just never ship the test keys, and check that the live site shows the normal box.

## The short version

- **Copy the form that works**: same fields, messages and rules on both sites.
- Show **password rules live**, green as they're met.
- **Errors must be readable**: show the message, with a fallback.
- "Email exists" should say **what to do next**.
- **Save where each user signed up**, at every place an account is created.
- **Brand every email** for the site of sign-up.
- **Find every sender** of an email before calling it fixed.
- Links bring people **back where they started**, with a safe fallback.
- Say **"one account for both"** everywhere people might wonder.
- Send reminders **only to the people they're for**.
- After verifying, **say so**. Before verifying, offer a **resend button**.
- **Trust the server, not the browser**, about who is signed in.
- Test with **real inboxes** and plus-addresses, on every path, then clean up.
- A test-key warning is fine locally. **Never ship test keys.**
