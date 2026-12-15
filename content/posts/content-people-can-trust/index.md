---
title: "Content People Can Trust: 11 Rules for Filling a Catalogue"
date: 2026-12-14
description: "Expert tips for putting real content into a live catalogue: agree on what done means, a tick is not proof, copy from the official page, write what the reader must do, change text and translations together, read back what you saved, and fix the tool when it fights you."
tags: ["content", "data quality", "translation", "testing", "web architecture"]
---

Filling a catalogue sounds like typing. It's not. People will plan their year around the dates you enter: when to send documents, which test to book, when to travel. One wrong date and someone misses a deadline.

Here are the rules I use whenever I enter content that people will act on, plus the traps to watch out for. The examples come from adding preparatory colleges to a study catalogue in four languages.

## 1. Agree on what "done" means before you start

"Make sure everything is complete" can mean twenty entries or two thousand. If you guess, you either do too little or waste days on work nobody asked for.

**Example:** "all programmes" looked like about 2,600 entries. The owner meant only the 23 preparatory colleges. A bulk import was already planned by then.

**Try this:** when a task says "all", ask *which list* and *how many*. Write the answer into the ticket, so nobody has to remember it.

## 2. A tick is not proof

Many tools show a score like "3 of 4 sections complete". That score only checks that fields are **filled in**. It can't know whether they're **right**.

**Example:** entries with a perfect 4/4 still had a start date a week off, a college listed with a winter start only (it also takes students in summer), and missing contacts.

**Try this:** treat the score as your to-do list, not as the finish line. For each entry, check the dates, start terms and contacts against the source.

## 3. Copy from the official page, not from a summary

Comparison sites, forums and old PDFs copy from each other, mistakes included. Only the institution's own page changes when its rules change.

**Try this:** keep the link next to every fact you enter. When two sources disagree, the official one wins, and on that page the newest date wins.

## 4. Write what the reader must have or do, never how your side works

Source text was written for a different reader. Copy it as it is and you may tell your users to go around you, or show how your service works behind the scenes. Neither belongs on a public page.

**Example:** an FAQ answer said "email the college with your application number". True, but on a site whose job is to handle that step for the student, it sent them somewhere else. It became "tell us by 30 September".

**Try this:** public text says what the reader must **have** or **do**: documents, levels, tests, dates, costs. Before you publish, search your pages for words like *upload*, *portal*, *apply directly*, *email the office*. Keep the facts, rewrite the process.

## 5. Change the text and its translations together

Many sites find a translation by looking up the **exact original sentence**. Change one word in the original, and the other languages quietly show the original again. No error, no warning.

**Try this:** treat a text change and its translation changes as one piece of work, and open one page per language afterwards. If you design the system yourself, give each text a fixed name (a *key*) instead of using the sentence itself as the key. Then fixing a typo doesn't break the translations.

## 6. Check every page in every language, with a script

Clicking through a few sample pages feels thorough, but the mistakes hide in the pages you didn't open.

**Example:** a short script opened all 92 pages (23 colleges × 4 languages) and listed every contact title still in English. It found 21, some of them freshly written.

**Try this:** let a script open every page and compare what's visible against a list of words that shouldn't be there. It takes minutes and catches what your eyes skip.

## 7. Read back what you saved, not what you see

The screen shows what the editor **thinks** it has. The database (where the data is actually stored) is what visitors get. Those two can differ.

**Example:** an editor added its own placeholder text, "Add details for this section.", to the end of pasted content. Another time, pasting into a text box put the new text *next to* the old one instead of replacing it. Both looked fine on screen.

**Try this:** after each save, read the stored record (only read, never write) and compare it with what you meant to enter. "Saved" on the screen isn't the end of the check.

## 8. Small pieces, each checked, then the next

On a live database the whole team uses, there's no "undo everything". A big batch that goes wrong is a big mess that's hard to find.

**Try this:** work in pieces small enough to check fully: one entry or one fix. Save it, read it back, note it down, then start the next. And never delete anything on shared data without asking first.

## 9. When the tool fights you, fix the tool

If saving keeps failing, it's tempting to find a workaround: type it differently, skip the section. But the next person runs into the same wall.

**Example:** saving page content failed with "request validation failed". The editor was sending temporary IDs and section names the server didn't accept. A small fix in the editor solved it for everyone, not just for one entry.

**Try this:** when the same error comes back, stop typing and look at what the tool actually sends (your browser's network tab shows it). The bug is often in the tool, and fixing it is part of the job.

## 10. Test your scraper with real pages from today

A *scraper* is a script that reads data from someone else's website. Websites change their layout without telling you, and a scraper doesn't crash when that happens. It just quietly finds nothing.

**Example:** an importer returned **zero** programmes with no error, because the site had added one extra wrapper around each title. Even after that fix it read an expired deadline's "extended until" date as the real deadline, and gave winter-only programmes a summer start.

**Try this:** save a few real pages as test files and write down what each one should produce. When the site changes, a failing test warns you, instead of a silent zero.

## 11. Leave a trail: what changed, and why

Sooner or later someone asks: "Did you actually change content, or just click until everything was complete?" A good answer is a table, not "I think so".

**Try this:** keep a short note for each piece: what you changed, where it came from, how you checked it. It costs a minute and makes every later question easy.

## The short version

- Ask what "all" means before you start.
- A tick means "filled in", not "correct".
- Copy from the official page and keep the link.
- Write what the reader must have or do, never how your side works.
- Change text and translations together. Better: give texts fixed keys.
- Check every page in every language with a script.
- Read the stored data, not the screen.
- Small pieces, each checked, on shared data.
- If the tool keeps failing, fix the tool.
- Give your scraper real sample pages and tests.
- Write down what changed and why.
