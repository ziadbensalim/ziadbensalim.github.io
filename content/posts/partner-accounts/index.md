---
title: "Partner Accounts: 16 Rules Before Outsiders Manage Their Own Corner of Your Site"
date: 2026-12-19
description: "Expert tips for giving outside organisations their own accounts: link access by ID not by name, give roles inside each partner, keep one copy of each fact, close every door the normal account inherits, keep drafts private, test the server and not just the screens, handle invitations safely on every way in, and test with two fake partners on real data without breaking anything."
tags: ["permissions", "security", "authentication", "testing", "web architecture"]
---

The ticket was one sentence: *"Partners should only be able to manage their own institution: edit their page and add their own programmes. Create a fake partner and check they can only do what they're allowed to do."*

It sounds like one feature. It's really a promise about **every** page, button and server route on the site, including the ones nobody thought about when partners were added. On a study platform where universities get their own accounts, I checked that promise end to end and found 20 problems. Here are the rules I took away, so you can check your own partner accounts.

A few words I'll use:

- A **partner** is an outside organisation (here, a university) with its own login on your site.
- The **server** is the part of the site that stores data and decides what's allowed. The **screens** (pages, forms, buttons) only ask the server.
- A **route** is one address on the server that does one job, for example "save this programme" or "delete this event". Every button calls a route.

## Part 1: Design the link between a partner and its things

### 1. Link access to an ID, never to a name

Names change. People rename things, fix typos, translate them. If "this partner owns that university" is worked out by comparing two names, the link breaks the day someone edits one of them.

**Example:** partners could add a programme but never find it again. Their list showed programmes whose university name matched the partner's organisation name, and the two were written differently. On top of that, universities had two names: an official one (often in German) and an English display name. After an admin renamed the university, adding a programme failed completely.

**Try this:** give every record a fixed number that never changes (an **ID**) and store the link as its own small table: partner ID, university ID, role. This kind of table is called a **membership**. Then rename the university in your test and check that nothing changes for the partner.

### 2. Give roles inside each partner, and test each one

One person at a university may run the page; another should only look. That's what **roles** are for. Here there were three: **Owner** and **Editor** can change things, **Viewer** can only read.

The safe habit is **least privilege**: each role gets only what it needs. And the check belongs on the server, in one place: "is this person an Owner or Editor of this university?". Not "is this person a partner?".

**Try this:** for every action that changes something, write down which roles may do it. Then test with a Viewer and make sure every change is refused. If you can't create a Viewer by hand, write an automatic test that pins the rule.

### 3. One fact, one place

A copy of a fact (a name saved when the partner was invited, for example) is correct on the day it's made and drifts away afterwards.

**Example:** after a university was renamed, the admin's partner list kept showing the old name, because it showed a copy saved at invite time. Searching for the new name didn't find the partner.

**Try this:** for each value you show, ask "where does this come from?". If it's a copy, read the original instead (the university's current name, through the membership). If you really need the copy, update it whenever the original changes. Developers call this keeping a **single source of truth**.

### 4. Some fields belong to you, not the partner

A partner should edit their page, but not everything on it. Some fields are your decisions: the official name, the account type, who can be invited.

**Try this:** mark each field "partner can edit" or "only we can edit". Lock the second kind **on the server**, with a clear reason: *"Only we can change the official name. Change the display name instead."* Show it read-only in the form, so nobody types into a field that will be refused.

One small trap: check required fields **after** removing spaces at the start and end (this is called **trimming**). Otherwise a name made of three spaces counts as "filled in", and you get a university with an empty name.

## Part 2: Close every door

### 5. A new role inherits every door of the old one

Partner accounts are usually built on top of the normal user account. That means they quietly get everything a normal user can do, unless you close it.

**Example:** university partners could open the student pages, start an application to a programme and even reach the payment page for a student plan.

**Try this:** list everything a normal user can do and decide, one by one, whether a partner should. Close the "no" ones on the server first, with a clear message (*"Partner accounts can't apply to programmes"*). Then hide them in the menus. Stop a payment **before** the payment provider is even contacted, so nobody pays for something they can't use.

### 6. Pages need a lock too, not just the data

Even when the server refuses everything, a page that opens is confusing: an empty list, or a full form that fails when you press Save.

**Example:** partners could open the admin's "Add partner" page. The server refused to send the list, so it showed "No partners match your filters", which hid the real reason.

**Try this:** decide for each page who may open it, and send everyone else somewhere useful (a partner goes to their own workspace). Check it on every language version of the address too, like `/de/admin/...`.

### 7. Don't show a button the server will refuse

The opposite mistake is just as confusing: a button that's there but always fails.

**Example:** the partner's programme list reused the admin's table, so it showed a Delete button. Deleting is admin-only, so every click ended in an error.

**Try this:** for each button a partner sees, check that the server would say yes. If it never would, don't show it. And the other way round: hiding a button is about comfort, not safety. The server must refuse anyway.

### 8. Drafts are private until published

"Unpublished" must mean nobody outside can read it, not just that it isn't in the menu.

**Example:** a draft programme wasn't linked anywhere, but programmes are numbered one after another (2745, 2746, 2747...). Anyone who tried the next number could read the draft through the server.

**Try this:** create a draft, sign out and open it by its address and through the server. Do the same signed in as another partner. Both should get **404 "not found"**, not 403 "forbidden": "forbidden" already tells a stranger that something exists at that address.

## Part 3: Test the server, not just the screens

### 9. Attack every route with the partner's login

A hidden button isn't protection. Anyone can copy the request the button would send and send it themselves, with a different number in it. The real rule lives on the server, so that's where you test it.

**Example:** I listed every route a partner could misuse (about 140) and called each one signed in as the partner, using only test data. None of them let the partner change something that wasn't theirs.

**Try this:** for each route that reads or changes something, ask "what if a partner calls this with **someone else's** ID?". The answers you'll see are numbers called **status codes**:

- **401**: "who are you?". Not signed in.
- **403**: "I know you, and no". The answer you want.
- **404**: "nothing here". Also fine, especially for drafts.
- **400**: "your request is badly filled in". **Not** proof of anything (see the next rule).
- **200 / 201**: "done". If you see this on someone else's data, you've found a hole.

### 10. A 400 isn't a 403: check the order in the code

A server often checks the form ("is every field filled in correctly?") **before** it checks permission. So a sloppy test request gets 400, and you learn nothing about whether a correct one would get through.

**Try this:** when you get a 400, either send a correctly filled request (only on test data), or read the code and confirm that the permission check runs **before anything is written**. "The first thing this function does is check you're an admin" is the sentence you're looking for.

### 11. Permissions should be read fresh, not baked into the login

After sign-in, the browser keeps a **token**: a signed note from the server saying "this is user 66", which lasts a couple of hours. If the token also says "and they own university 29", a removed partner keeps that power until the token runs out.

**Example:** the token here lasts two hours. Every partner check reads the membership from the database on each request, so a deleted partner lost access at once.

**Try this:** keep "who you are" in the token, and look up "what you may do" in the database on every request. Then test it: remove a partner while they're signed in, and check that their next click is refused.

## Part 4: Invitations

### 12. Decide what happens when the invited email already has an account

Partners usually don't sign up themselves. You invite them: the site creates an account **without a password** and emails a one-time link to set one. But what if `staff@uni.example` already signed up as a normal user last year? Reuse the account? Delete it? Refuse?

Each choice has a cost. Reusing it mixes a student's applications into a partner account. Deleting it can destroy someone's data or a paid plan.

**Try this:** write the rules down before coding, and agree them with whoever owns the product. Mine were:

- Delete the old account only if it was never really used.
- If it has real data, show the admin exactly what will be lost and ask for confirmation.
- If it pays for something, or it's an admin, refuse.
- If the email is already a partner, or already invited, refuse and point to "Resend invite".

### 13. Every way in must know about invitations

Remember: an invited person has an account with no password until they open the link. Every way into an account must notice that.

**Example:** an invited partner who clicked **"Continue with Google"** instead of the email link was signed in as a normal student. The invitation was skipped completely. With Google sign-in (a **social login**), Google confirms "this person owns this email", and the site then links Google to the account with that email. Nobody had told that code about invitations. Sign-up with the same email gave the wrong advice too: "sign in instead", to someone with no password.

**Try this:** list every way into an account: sign-up, password sign-in, each social login, password reset. Try each one with an invited email. Each should say *"open your invitation email, or ask us to send it again"*.

And word it carefully. *"This email has a pending invitation"* is fine. *"This email belongs to a partner"* is not: anyone could type emails into your sign-up form and find out which ones are partners. Experts call this **account enumeration**.

### 14. Say what the invitation is for, and make links single-use

"Activate your account" isn't enough. People want to know what they're joining before they set a password.

**Try this:** name the organisation and the role on the invitation page: *"You're joining Example University as a university partner."* Make each link work **once** and expire (here after 48 hours). "Resend invite" should create a new link and turn the old one off. Then test that the old link really is dead.

### 15. A refusal must be visible and true

Getting the permission right isn't enough. People need to understand what happened.

**Example:** an admin added a partner, the invitation email failed to send, and the page still said "Invitation sent". Elsewhere, a refusal appeared in a small pop-up that vanished after four seconds (a **toast**), so the person thought nothing had happened.

**Try this:** keep refusals on screen until the person does something, use the server's real reason, and never show success before the server has confirmed it. If an email couldn't be sent, say so, and offer "Resend".

## Part 5: How to test it for real

### 16. Two fake partners, real data, nothing broken

With one test partner, you can only prove they **can** do things. You can't prove they **can't** touch someone else's things, because there's nothing else to touch.

**Try this:**

- **Make two.** Create two fake partners with clearly named data ("TEST University One", "TEST University Two"), each with a programme. Sign in as One and try to read, change, upload to and delete everything of Two.
- **Use plus-addresses.** Gmail ignores anything after a `+`, so `you+partner1@gmail.com` and `you+partner2@gmail.com` are separate accounts that both land in **your** inbox. Real invitation emails, no extra mailboxes. (One limit: Google sign-in always uses the main address, so to test social login you need a second real Google account.)
- **Be careful on shared data.** If your test database is also the live one, only change your own test records, read everything else without changing it, and send one request at a time.
- **Keep a test list.** Every test gets a line with what you expect and a ✅ or ❌ once it's done. Re-run the whole list after each fix, and once more on the live site after it's released.
- **Clean up.** Delete the test partners, their programmes, events and files at the end, and check in the database that nothing was left behind.

## The short version

- Link partners to their things **by ID**, through a membership table. Never by name.
- Give **roles** (Owner, Editor, Viewer) and check them on the server. Test the weakest one.
- **One fact, one place.** Show the original, not a copy.
- Lock **your** fields on the server, explain why, and **trim** before checking.
- Close every door the normal account **inherits**. Stop payments before the payment provider.
- Lock **pages**, not only data. Send people somewhere useful.
- Don't show buttons the server will refuse. Hiding is comfort, not safety.
- **Drafts** answer 404 to everyone outside, by address too.
- Call **every route** with the partner's login and someone else's ID. Only 403/404 mean "no".
- A **400** proves nothing. Check that permission comes before any write.
- Read permissions **fresh** on each request, not from the login token.
- Write the **"email already has an account"** rules before coding.
- **Every way in** must respect a pending invitation, without revealing who is a partner.
- Invitations **name** the organisation, work **once** and expire.
- Refusals **stay on screen** and tell the truth.
- Test with **two fake partners** and plus-addresses, keep a test list, then clean up.
