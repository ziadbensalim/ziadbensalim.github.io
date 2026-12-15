---
title: "Publish Without Code: 12 Checks Before You Trust a Self-Service Form"
date: 2026-12-15
description: "Expert tips for letting non-developers publish on a live site: test the whole life of a record, never trap people in a step, keep reminders on screen, clean or refuse bad input, never wait forever, catch example text, protect other people's records on delete, report every answer, clear old copies, and check what search engines really see."
tags: ["forms", "ux", "testing", "seo", "web architecture"]
---

"Can someone add a new programme from the website, publish it and find it in search, without a developer?" It sounds like a yes-or-no question. It isn't. The form can work perfectly and the honest answer can still be no.

Here are the checks I run before I say "yes, anyone can publish this". The examples come from adding a programme to a study catalogue through its admin form, publishing it, and deleting it again.

## 1. Test the whole life of a record, not just the form

A form is only the first day in a record's life. After that it gets published, found, shared, changed, and one day deleted. Each of those steps can break on its own.

**Example:** creating and publishing worked. Deleting the test programme then showed two real problems: the delete would have erased every application students had sent for that programme, and the deleted page stayed online.

**Try this:** make one test record with an obvious name ("TEST, do not use") and take it all the way: create, publish, search for it, open its public page, delete it, check it's gone everywhere. Then remove anything it left behind.

## 2. Only the "next" button may stop people

Checks are good. Checks that lock the door are not. If every way out of a step runs the check, one bad value traps the user until they reload the page and lose their work.

**Example:** a saved programme without a teaching language locked the editor on that step. Previous, the side menu and the back arrow all refused to move.

**Try this:** let Continue check and stop. Every other way out lets the user leave, removes the step's tick and leaves a visible mark that leads back to it.

## 3. A reminder that disappears isn't a reminder

A pop-up message (a *toast*) is gone after a few seconds. If that's the only place a problem is mentioned, people miss it, and the step quietly stays unfinished.

**Try this:** keep problems on screen until they're fixed. Two colours are enough: amber for "saved, but still missing something", red for "not saved". Put the mark on the step, its section and the overview, and list everything that's still open before someone publishes.

## 4. Clean what you can, refuse what you can't

Some wrong input has an obvious meaning: `example.org` is a website, `My Page!` wants to become the address `my-page`, and `1.10` is the 1st of October. Other input has no meaning at all: `abc` as an image address, or a contact with only a phone number and no name.

**Try this:** quietly fix the first kind and show the result. Refuse the second kind with a message that says how to fix it, for example "Enter the full website address, for example https://www.example.org."

## 5. Nothing should wait forever

When a server never answers, "Saving…" stays on screen forever. The user can't tell whether to wait, reload or start again.

**Example:** one slow save even froze the whole page when someone clicked the step that was still saving.

**Try this:** give every request a time limit a bit longer than the server's own, then say what happened: "The server took too long to answer." And when a click has to wait for a save, wait once. Never let it call itself again and again.

## 6. Example text is content too

Editors often fill new blocks with example text so the layout looks right: "New topic", "Add an introduction to this section." It's meant to be replaced. Sometimes nobody does.

**Example:** two published pages showed "Add an introduction to this section." to real visitors.

**Try this:** keep a list of every example text your editor creates, and warn before publishing if any of it is still there.

## 7. A delete must not take other people's records with it

A database can delete the "children" of a record together with it (a *cascade*). That's handy for a programme's own details. It's dangerous for things that belong to other people, like the applications students sent.

**Try this:** for every table that points at the one you delete from, ask "whose data is this?". If it's someone else's, refuse and say why: "This programme cannot be deleted because it has 2 applications. Unpublish it instead." Make the database refuse too, so a check forgotten somewhere else can't do the damage. And keep history: mark old records as *archived* instead of erasing them.

## 8. Every button must report what the server said

A button that reloads the page "whatever happens" looks successful even when it failed.

**Try this:** wait for the answer. Show "Deleting…" and block a second click. On failure, show the server's reason and leave the page as it is. Reload only after a real success.

## 9. Publishing and deleting must clear the old copies

Fast websites keep copies of pages (a *cache*): the page itself, the search results, the sitemap (the list of pages for search engines). If nothing clears them, a deleted page can stay online for hours, and a new one may not show up in search.

**Try this:** after publish, unpublish and delete, clear every copy that shows the record. Then check from the outside: open the page, the search and the sitemap.

## 10. Check what search engines really see

Search engines read the HTML the server sends. Content that only appears after JavaScript runs in the browser may be missed.

**Try this:** fetch the page without a browser and look for: a title and description, the main heading, the real content, structured data (here: a description of the course), a canonical link (the page's "official" address), links to the other language versions, a sitemap entry, and robots rules that allow it. Also check that a missing page answers with the status "not found" (404), not with "OK" (200).

## 11. Every language version must agree on its own address

A translated page should say "I am the German page" everywhere. If its canonical link says `/de/page` but its sharing address (`og:url`, read by social sites) says `/page`, you send mixed signals.

**Try this:** compare the canonical link and `og:url` on one page in each language. They should be the same address.

## 12. A public page makes promises, so check the words too

The data can be right while the sentence around it is wrong.

**Example:** the deadlines covered only some groups of applicants, but the page said "The same dates apply to all applicants". One group had no deadline at all.

**Try this:** read the public page as the person who will act on it, and ask "who does this sentence apply to?". If it's not everyone, name the groups.

## The short version

- Take one clearly named test record through create, publish, find, share and delete. Then clean up.
- Only "next" may stop people. Every other exit lets go and leaves a mark.
- Keep reminders on screen until they're fixed: amber for missing, red for not saved.
- Clean obvious input. Refuse meaningless input with a how-to-fix message.
- Give every request a time limit and say what happened.
- Warn before example text gets published.
- Never cascade-delete other people's records. Refuse, explain, archive.
- Buttons report the server's answer. No silent reloads.
- Clear the page, search and sitemap copies after publish and delete.
- Check the server's HTML like a search engine, and make missing pages return 404.
- Canonical link and og:url must match in every language.
- Read the public sentences, not just the data.
