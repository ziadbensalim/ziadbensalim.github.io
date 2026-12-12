---
title: "Find What's Wrong with a Form Before Your Users Do"
date: 2026-12-07
lastmod: 2026-12-12
description: "Expert tips for auditing a form: test it with one real record, write every finding the same way, look for seven common traps (from \"empty became zero\" to \"no review step\"), and check your fixes the same way you found the problems."
tags: ["ux", "forms", "testing", "data quality"]
---

A form that only your own team uses can get away with rough edges, because the team knows the workarounds. A form that strangers fill in on their own can't. Every unclear label turns into a support ticket, or worse, into wrong data that nobody notices.

I audited a form where institutions publish their study programmes by themselves. One real programme, entered from start to finish, gave me **16 findings**. Here is the method I used, and the traps I now look for in every form I touch.

## 1. Test with one real record, not with test data

Test data is shaped to fit the form. You type "Test 1" and "100" into the fields that exist, and everything looks fine. Real data doesn't care which fields exist.

My real programme was run by one university but taught on a partner university's campus, in another city. The form had no way to say that: a programme's city always came from its university. No made-up entry would ever have shown this.

**Try this:** pick one real record, take its data from an official source (a brochure, a web page), and enter **all** of it, through every step, the way the real user would.

## 2. Come in through the front door

Start where the real user starts: the real **Add** button, not a URL you happen to know. If the form is hard to find, that's your first finding.

## 3. Write the note the moment you're confused

Five minutes later you've already adapted, and you've forgotten you were ever stuck. That moment of confusion is the most valuable data you'll get. Catch it live.

## 4. Write every finding the same way

"The documents part is messy" is impossible to act on. I write every finding in the same five parts:

| Part | Question it answers |
| --- | --- |
| **Where** | Which screen, step and field? |
| **What happened** | What did I do, and what did the form do? Facts only. |
| **Why it matters** | What goes wrong for the user or for the data? |
| **Suggestion** | One concrete improvement. |
| **Severity** | Blocker, Major or Minor |

The severity rules are simple:

- **Blocker**: the user can't finish, or sees an error.
- **Major**: the user finishes, but is likely to store something wrong.
- **Minor**: annoying, but nothing ends up wrong.

Here's a real one:

> **Where:** step 2, application deadlines.
> **What happened:** adding a second intake created another *winter* intake, so I saved two winter intakes without noticing.
> **Why it matters:** applicants would see wrong deadlines.
> **Suggestion:** make the second intake the other semester, and warn when two intakes share one.
> **Severity:** Major

The same format makes findings easy to sort, discuss and fix in the right order.

## 5. The seven traps to look for in every form

My 16 findings fell into seven patterns. I now check every form for these.

### Trap 1: the screen and the server disagree

Clicking **Next** showed *"An unexpected error occurred."* But the programme had been saved. What happened: when the server created the programme, it also created some default settings in the background. The page still held its old, empty list, tried to create the same settings again, and the database refused the duplicates. So the user sees an error for something that worked, and probably creates it a second time.

**Rule:** when the server creates data on its own, the page must reload it, or the save must be safe to send twice. A common way is an *upsert*: update the row if it exists, create it if it doesn't.

### Trap 2: empty quietly became zero

The source didn't mention a fee, so I left the field empty. After saving, it said **0.00**. The page would have told applicants the programme is free, when really nobody knew.

**Rule:** "unknown" and "zero" are different answers. Store *nothing* (`null`) when nobody entered a value, and only store a number that someone actually typed.

### Trap 3: a default nobody chose

The second-intake example above. A default is a decision the user didn't make, so make it the **most likely right answer**, not just the first item in the list.

### Trap 4: text that doesn't match the screen

The footer said *"Save changes saves everything"*. There was no Save changes button on that screen. Help text must describe what is actually there.

### Trap 5: something needed from elsewhere, found out halfway

Accepted language certificates were set up per university, somewhere else entirely. A new university had none, so the step showed an empty box with no hint where to add them.

**Rule:** if a step depends on something set up elsewhere, say so early, and better still, let the user add it right there.

### Trap 6: too many choices

The document-type list had **86 options**, unsorted, with near-duplicates. The most common document hid under an unexpected name.

**Rule:** long lists need type-to-search, the common choices first, and no duplicates. Quick-add buttons for the usual few help even more.

### Trap 7: publish without a review

**Publish** was available from the very first step, and there was no summary at the end.

**Rule:** end with a review step: a checklist of what's missing, each with a "Fix" link, and a summary of every step with "Edit" buttons. Show Publish only there.

## 6. Fix in the right order

First, fix what **blocks or misleads**: the crash, the fake "free", the bad default, the wrong text. Then the rest. One fix per change, each with its own test, and each checked against the goal of the whole task: *can institutions add their programmes by themselves?*

Some fixes were small (the upsert, storing `null` for an unknown fee). Others were real features: a review step, a searchable document picker, a separate teaching city for each programme, and adding certificates right inside the form. In the end, all 16 were fixed.

## 7. Check your fixes the same way you found the problems

I checked every fix through the real screen, with the same kind of record as in the audit. That found a bug in **my own fix**.

To show the teaching city in lists, I changed what a display field contained. But the editor also read the **university's** address from that same field, and saving the programme wrote it back to the university. One save would have quietly moved the whole university to the partner's city. I caught it because I looked at the stored data after the first save, before anything was overwritten.

**Rule:** a field made for **showing** data must never be the source for **saving** data. When you change what a display field means, find every place that writes it back.

The same check found three smaller problems, which each got their own fix.

## 8. Be a good guest on shared data

The development database was shared with the whole team. So I only created what the task needed, and I removed everything I had added just for testing.

## The short version

- Audit a form with **one real record** from an official source, entered end to end.
- Come in through the **real entry point**, and write notes **the moment** you're confused.
- One format for every finding: where, what happened, why it matters, suggestion, severity.
- Check for the seven traps: **screen vs server**, **empty became zero**, **bad defaults**, **wrong text**, **late dependencies**, **too many choices**, **no review step**.
- Fix what blocks or misleads first, one fix per change.
- Check fixes through the real screen, and **read back the stored data**. Display fields never feed a save.
- On shared data, create only what you need and clean up after.
