---
title: "Partner Accounts: 12 Rules Before Outsiders Manage Their Own Corner of Your Site"
date: 2026-12-19
description: "Expert tips for giving outside organisations their own accounts: link access to IDs not names, test with two fake partners, attack the server not just the screens, close every inherited door, keep drafts private, handle existing accounts on invite, guard every sign-in door, and keep one copy of each fact."
tags: ["permissions", "security", "testing", "web architecture", "ux"]
---

"Partners should only manage their own institution." One sentence in a ticket. It sounds like one feature. It's really a promise about every page, every button and every server route of your site, including the ones nobody thought about.

Here are the rules I check before I say "yes, partners can only do what they're allowed to". The examples come from a study platform where universities get their own accounts to edit their page and add their own programmes.

## 1. Link access to an ID, never to a name

Names change. People rename things, fix typos, translate them. If "this partner owns that university" is worked out by comparing two names, the link breaks the day someone edits one of them.

**Example:** partners could add a programme but never see it again. Their list was filtered by matching the university's name to the partner's organisation name, and the two were spelled differently. After an admin renamed the university, creating a programme failed completely.

**Try this:** store the link as a row with two IDs (partner ID, university ID, role). Then rename the university in your test and check that nothing changes for the partner.

## 2. Test with two fake partners, not one

With a single test partner, you can only prove they can do things. You can't prove they can't touch someone else's things, because there's nothing else to touch.

**Try this:** create two fictive partners with clearly named test data ("TEST University One", "TEST University Two"), each with a programme. Sign in as One and try to read, edit, upload to and delete everything that belongs to Two.

## 3. Attack the server, not just the screens

A hidden button isn't protection. Anyone can send the request the button would have sent. The real rule lives on the server, so that's where you test it.

**Example:** I listed every server route a partner could misuse and called each one with the partner's sign-in, on test data only. None of them let a partner change something that wasn't theirs. A few answered "bad request" (400) instead of "forbidden" (403), so I read the code to check that the permission check runs before anything is written.

**Try this:** for each route, ask "what if a partner calls this with someone else's ID?". A 403 is the answer you want. Anything else needs a look at the code before you call it safe.

## 4. A new role inherits every door of the old one

Partner accounts are usually built on the normal user account. That means they quietly get everything a normal user can do, unless you close it.

**Example:** university partners could open the student pages, start an application to a programme and even reach the checkout for a student plan.

**Try this:** list everything a normal user can do and decide, one by one, whether a partner should. Close the "no" ones on the server first, then hide them in the interface.

## 5. Don't show a button the server will refuse

The opposite mistake is just as confusing: a button that's there but always fails.

**Example:** the partner's programme list reused the admin table, so it showed a Delete button. Deleting is admin-only, so every click ended in an error.

**Try this:** for each button a partner sees, check the server would say yes. If it never would, don't show it.

## 6. Drafts are private until published

"Unpublished" must mean nobody outside can read it, not just that it isn't in the menu.

**Example:** a draft programme wasn't listed anywhere, but anyone who guessed its number could read it through the server.

**Try this:** create a draft, sign out and open it by its address and through the server. Then do the same signed in as the other test partner. Both should get "not found".

## 7. Decide what happens when the invited email already has an account

You invite `staff@uni.example`, but that person signed up as a normal user last year. Now what? Reuse the account? Delete it? Refuse?

**Try this:** write the rules down before coding. Mine: delete the old account only if it's unused; if it has real data, warn and ask; if it pays, or is an admin, refuse. If the email is already a partner, or already invited, refuse and point to "Resend invite".

## 8. Every way in must know about invitations

An invited person has an account with no password until they open the invitation. Every way in must notice that.

**Example:** an invited partner who clicked "Continue with Google" instead of the email link was signed in as a normal student, skipping the invitation completely. Sign-up with the same email also gave the wrong advice: "sign in instead", for someone with no password.

**Try this:** list every way into an account (sign-up, password sign-in, each social login, password reset) and try each one with an invited email. Each should say "open your invitation email".

## 9. Say what the invitation is for

"Activate your account" isn't enough. People want to know what they're joining before they set a password.

**Try this:** name the organisation and the role on the invitation page: "You're joining Example University as a university partner."

## 10. One fact, one place

A copy of a fact (a name saved at invite time, say) is correct on the day it's made and drifts away afterwards.

**Example:** after a university was renamed, the admin's partner list kept showing the old name, and searching for the new name didn't find its partner.

**Try this:** for each value you show, ask "where does this come from?". If it's a copy, read the original instead, or update the copy whenever the original changes.

## 11. Some fields belong to you, not the partner

A partner should edit their page, but not everything on it. Some fields are your decisions: the official name, the account type, who can be invited.

**Try this:** mark each field "partner can edit" or "only we can edit". Lock the second kind on the server with a clear reason ("Only we can change the official name; change the display name instead") and show it read-only in the form. Also trim spaces before checking a required field: a name made only of spaces is an empty name.

## 12. A refusal must be visible and true

Getting the permission right isn't enough. People need to understand what happened.

**Example:** an admin added a partner, the invitation email failed, and the page still said "Invitation sent". Elsewhere, a refusal flashed for four seconds and was gone.

**Try this:** keep refusal messages on screen until the person acts, use the server's real reason, and never show success before the server has confirmed it.

## The short version

- Link people to records by ID, never by name. Rename in your test.
- Use two fake partners and attack each other's data.
- Test the server directly. Only a 403 proves "no"; read the code for anything else.
- Close every door the base account gives that partners shouldn't have.
- Don't show buttons the server will refuse.
- Drafts must be unreadable from outside, by address too.
- Write the "email already has an account" rules before coding.
- Every way in (sign-up, sign-in, social, reset) must respect a pending invitation.
- Name the organisation and role on the invitation.
- Show the original value, not a stale copy.
- Lock your fields on the server and explain why. Trim before you check.
- Refusals stay on screen and tell the truth.
