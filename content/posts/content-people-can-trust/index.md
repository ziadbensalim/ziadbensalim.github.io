---
title: "Content People Can Trust: 11 Rules for Filling a Catalogue"
date: 2026-12-14
description: "Expert tips for entering real content into a live catalogue: agree on what done means, copy from the official page, write what the reader must do, change the original and its translations together, read back what you saved, and fix the tool when it fights you."
tags: ["content", "data quality", "translation", "testing", "web architecture"]
---

"Add a few entries and make sure everything is complete." That sounds like an afternoon of typing. It isn't.

My task was to add preparatory colleges to a study catalogue. Each college got its admission rules, deadlines, documents, contacts and a few pages of useful text, in four languages, on a live database the whole team uses. Here are the rules I'd give anyone who has to fill a catalogue with content that people will act on.

## 1. Agree on what "done" means before you start

The task said: *make sure all our programmes and universities are complete*. "All" turned out to mean about 2,600 entries. I had already planned a bulk import when the owner clarified: only the preparatory colleges, 23 of them.

One question at the start would have saved a day of planning.

**Try this:** when a task says "all", ask which list it means and how many items that is. Write the answer into the ticket.

## 2. A green tick only shows that the fields are filled in

The catalogue shows a score like "3 of 4 sections complete". Getting to 4/4 was easy. The real question was whether the information behind it was *correct*.

When I checked each college against its own website, I found one start date a week off, colleges listed with only a winter intake that also take students in summer, and missing contacts. Every one of those entries already had its ticks.

**Try this:** treat the score as a list of what to check, not as proof. For every entry, compare dates, intakes and contacts with the official source.

## 3. Copy from the official page, not from someone's summary

Aggregator sites, forums and old PDFs repeat each other's mistakes. The college's own page is the only source that changes when the rules change.

**Try this:** for each fact, keep the link you took it from. When two sources disagree, the official one wins, and the newest date on that page wins over older ones.

## 4. Write what the reader must have or do, nothing about how you work behind the scenes

Public text is easy to copy from the source as it is. But the source was written for a different reader. One FAQ answer I had written told students to email the college with their application number. That was true, but on our site it sent students around the service they came to use.

The rule I now follow: **say what the reader must have or do** (documents, levels, tests, dates, costs). **Never say how our side handles it.** "Tell us by 30 September" instead of "Email this office with your file number."

**Try this:** before publishing, scan every page for words like *upload*, *portal*, *apply directly*, *email the office*. Each hit is either a fact the reader needs, or how somebody's process works. Keep the first and rewrite the second.

## 5. Change the original and its translations together

The site's translations are looked up by the **exact English sentence**. Change one word in English and the German, Spanish and Arabic pages quietly fall back to English. No error, no warning.

**Try this:** whenever you change source text, change its translation entries in the same piece of work, and check one page in each language afterwards.

## 6. Search every page in every language for leftovers

After the content was in, I loaded all 92 pages (23 colleges × 4 languages) and listed every contact title still in English. There were 21, including a few I had written myself.

You won't find these by clicking around. A script that opens each page and compares the visible text against a list finds them in minutes.

**Try this:** check every page, not three sample pages. Anything you didn't look at is the thing that's still wrong.

## 7. Read back what you saved

Twice the screen looked right while the saved data wasn't:

- The editor added its placeholder text ("Add details for this section.") to the end of what I pasted.
- A paste into a rich-text field added the new text *next to* the old one instead of replacing it.

Both looked fine at a glance. Both were obvious when I read the saved record.

**Try this:** after each save, read the record from the database (read-only) and compare it with what you meant to enter. Don't stop at "Saved".

## 8. One piece at a time, verified, then the next

On a shared live database there's no "undo all". So I worked in small pieces: one college or one fix, save, read back, report, then ask before the next. It felt slow, but it meant that nothing I broke was ever more than one piece wide.

**Try this:** make your pieces small enough that you can check each one completely. Never delete anything on shared data without asking first.

## 9. When the tool fights you, fix the tool

Halfway through, saving page content failed with "request validation failed". I could have found a workaround, like typing it differently or skipping that section. Instead I looked at what the editor sent: it gave new sections temporary IDs and section types the server didn't accept.

A small fix to the editor helped everyone who uses it after me, not just my entries.

**Try this:** if the same error comes back during data entry, stop typing and read the request. The bug is often in the tool, and fixing it is part of the job.

## 10. Test your scraper against today's real pages

I wanted to fill some fields from a public study database. The importer reported **zero** results without any error, because the site had changed its HTML a little (an extra wrapper and comment markers). After that fix, the importer still made mistakes:

- an expired deadline's "extended until" date was read as the real deadline;
- university-wide deadlines gave winter-only programmes a summer intake.

**Try this:** save a few real pages as test files and write tests that say what each one should produce. When the site changes, a failing test tells you, instead of a quiet zero.

## 11. Leave a short trail of what changed and why

At the end, someone will ask: *did you only click Continue until everything was 4/4, or did you change content?* I could answer exactly: three colleges changed, here's what and why, the other twenty were already right.

**Try this:** keep a running note per piece: what you changed, the source, how you checked it. It turns "I think so" into a table.

## The short version

- Ask what "all" means before you start.
- A tick means "filled in", not "correct". Check against the source.
- Copy from the official page and keep the link.
- Write what the reader must have or do, never how your side works.
- Change source text and its translations together.
- Check every page in every language with a script.
- Read the saved record, not the screen.
- Small pieces, each checked, on shared data.
- If the tool keeps failing, fix the tool.
- Give your scraper real sample pages and tests.
- Write down what changed and why.
