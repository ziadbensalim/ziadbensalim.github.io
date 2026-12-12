---
title: "Long Forms People Actually Finish: 12 Rules for Step-by-Step Editors"
date: 2026-12-09
lastmod: 2026-12-12
description: "Expert tips for turning a long, tiring form into small steps people trust: every exit saves, only changes are sent, a tick is a promise, nobody waits for the server, and failures are easy to fix."
tags: ["ux", "forms", "react", "next.js", "web architecture"]
---

Long forms are where good products lose people. A page full of fields, one **Save** button at the top, and one forgotten click means an hour of work gone.

I recently turned a form like that into a step-by-step editor. It was a form where schools publish their study programmes: four tabs, each one a long page of fields. It became fourteen short parts, and every **Continue** saves. Along the way I collected the rules that matter most. Here they are, so you can skip the mistakes I had to find the hard way.

## 1. Small steps beat one long page

People think about one thing at a time: *where are the classes?*, *what does it cost?*, *which documents do I need?* A long page mixes all of that, hides how far you are, and makes it easy to forget Save.

**Try this:** group fields by the question the user is answering, with a handful of fields per part. Give them an overview with progress, a side list of the parts in the current section, and **Previous** / **Continue** at the bottom. On phones, turn the side list into a menu.

## 2. Copy the good screen before you build a new one

If your app already has a screen that works the way you want, don't rebuild it from scratch. In my case the profile editor already had steps, ticks and a side list.

So my first change did **nothing visible**: it only moved the profile editor's pieces into shared components, and I checked that the profile still looked and worked exactly the same. Only then did I build the new editor on top. Later, a third editor took very little work, because the pieces were already there.

**Try this:** when someone says "make it like that page", first make that page's parts reusable, in a separate change. Both screens then stay alike by design, not by copy-paste.

## 3. Never lose an edit: every exit must save

"Save when the user clicks Continue" sounds like one button. It isn't. People leave a screen in many ways: Continue, Previous, the side list, the phone menu, the back arrow in the header, a reload, closing the tab.

Every one of these must either **save** or **stop and say why** (for example, "the programme needs a name"). I forgot the back arrow at first, and only my own final check caught it.

**Try this:** before you write the save, list every way out of the screen. Then warn before a reload or closing the tab while there are unsaved edits.

## 4. Send only what changed

Saving the whole record on every click is slow, and it's risky: you might overwrite a field a colleague changed a minute ago. Instead, each part sends **only its own fields**, and only if they changed.

The trick is a snapshot: when a part opens, remember its values. On Continue, compare.

```ts
if (JSON.stringify(currentValues) === snapshot) return goNext(); // nothing changed, nothing sent
```

The result: walking through all fourteen parts without editing anything sends **zero** requests. And an edit you type and then undo counts as no change, which is exactly what users expect.

## 5. Hidden is not gone

When the user moves to another part, **hide** the old one instead of removing it. Some parts hold their own little editors, like a half-filled list of dates, and removing them throws that away.

Also keep the user's place in the address, like `?step=admissions&part=deadlines`. A reload or a shared link then opens the same part. Update it with `history.replaceState`, not new history entries, so the browser's Back button still leaves the editor instead of stepping through fourteen parts.

## 6. Decide when the record is born, and say it out loud

You can't save part five of something that doesn't exist yet. So ask: *what is the minimum the server needs to create it?* Here it was a name, a university and a teaching language.

Until those are filled in, Continue only checks the part. Continuing from the part that completes them creates the programme as a **draft**, and a short hint above the form tells the user exactly that. No surprises.

The same question shaped the second editor, for universities. Its logo, photos and address are all saved against its ID, so "Add a university" first asks only for the names and website, then opens the full editor.

**Bonus rule:** if users must create something in the middle of a flow (say, the university is missing from the list), give them a round trip. Save their draft, let them create the missing item, then bring them back with everything restored and the new item already selected.

## 7. A tick is a promise

This is the rule I care about most. A green tick tells the user: *this part is saved and done*. If a tick appears while they're still typing, or stays after a failed save, it lies. And once one tick lies, people stop trusting all of them.

These are the rules I wrote down and applied to all three editors:

- **Ticks come only from saved data**, never from typing.
- **Optional parts** tick once the user pressed Continue on them and nothing saved there is incomplete.
- **A section** ticks only when all of its parts do.
- **A failed save removes the tick** until a save works.
- **Messages follow the data.** "Unsaved changes" goes away when the edit is undone, an error goes away when its cause is fixed, and no old message follows the user to the next part.

If the server also stores a "complete" flag, compute it from the **same** rules, so the screen and the server can never disagree.

**Try this:** test your promises at the moments they break: after an undo, after an error, after a reload.

## 8. Don't make people wait for the server

A slow connection shouldn't freeze the form. The trick is to do the checking first and the saving later:

1. **Check the part in the browser, right away**: required fields, date formats, a document without a type.
2. **If it's fine, open the next part immediately**, and save in the background. The header shows "Saving…", then "Saved."

This is called *optimistic* saving: you tell the user "done" before the server answers. That's a positive promise, and three rules keep it honest:

- **Keep saves in order.** Put them in a queue, so a later part never reaches the server before an earlier one.
- **Make failures loud and easy to fix.** Remove the tick, name the part ("Contacts couldn't be saved"), and offer one click back. Keep the user's edits in the form, so pressing Continue again sends them.
- **Wait only where it truly matters**: before Publish, before leaving the editor, before closing the tab, and when creating a new record (the next parts need its ID).

One detail bit me: when a save failed, I rolled everything back, including the fact that the user had pressed Continue. So the retry saved fine, but the tick never came back. Roll back the **data**, keep the **confirmation**.

## 9. Where a field sits on screen doesn't tell you where it's stored

The **Images** field sat right there in the programme form. But the server saved those images on the programme's **university**, whose photos are shared by all its programmes. A brand-new programme sent an empty image list, so **creating a programme wiped its university's photos**.

I only found this because I tested the whole flow and then looked at the related data, not just the programme I'd edited. The photos were restored, the form now sends images only when someone actually changed them, and the server side was reported to the owner.

**Try this:** after any test that writes data, read back the **related** records too.

## 10. Measure before you blame

During testing, Continue sometimes said "Not saved: unexpected error", yet the database dashboard was all green. Before touching any code, I timed each hop:

- a plain network connection to the database host: about 0.1 seconds
- a real database connection through the pooler: 1 to 15 seconds
- the database client's patience: 5 seconds

So the code was fine and the database was fine. The network path was slow, and the requests that timed out never arrived, which is why the dashboard had nothing to complain about. The back end now waits longer to connect, keeps its connection alive, and retries at startup.

**Try this:** a green dashboard only proves that the requests which *arrived* were fine. Measure the path first.

## 11. Test failures without breaking real data

How do you test "the server is slow" or "the save fails" on a shared database? You don't touch the database. You fake the network at its edge: in a separate browser tab, wrap `fetch` so writes answer after a chosen delay, with success or an error.

Now you can test slow saves, failed saves and quick double-clicks whenever you want, with zero risk. Afterwards, a read-only query confirms that no real record changed.

## 12. Do the last pass as the reviewer

Test against the **original request**, not against your own list of changes. Walk every part, press every button, try a narrow screen, reload, open a shared link. The reviewer will try the paths you didn't think about, so try them first. My last pass found two more bugs, including the back arrow from rule 3.

## The short version

- Small parts, an overview, visible progress.
- Make the good screen reusable before building a new one.
- Every way out saves or stops with a reason.
- Send only what changed. Nothing changed, nothing sent.
- Hide parts instead of removing them, and keep the place in the URL.
- Know when the record is born, and tell the user.
- **A tick is a promise**: only from saved data, gone when a save fails.
- Check first, move on, save in the background, in order.
- After a test, read back the related data too.
- Measure the path before blaming the code.
- Fake the network to test failures.
- Finish with a pass as the reviewer.
