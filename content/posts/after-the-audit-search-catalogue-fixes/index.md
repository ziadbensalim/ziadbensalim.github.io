---
title: "Don't Let Your Screens Lie: 6 Lessons from Search Results and Listings"
date: 2026-12-08
lastmod: 2026-12-12
description: "Expert tips for showing data honestly: look for your data like a visitor, give three-state values three labels, keep one address per task, build filters from the whole catalogue, complete records from official sources, and check where images may come from."
tags: ["search", "data quality", "ux", "web architecture"]
---

Fixing a form is only half the job. The other half is every place where that data shows up again: search results, cards, filters, profile pages.

After [fixing a form](/posts/auditing-a-self-service-form/) where institutions publish their study programmes, I published one real programme and then went looking for it like a visitor would. Nothing crashed. But four screens showed things that weren't true. Each one taught me a rule worth keeping.

## 1. Look for your data the way a visitor would

Don't stop at "it saved". Search for it. Filter for it. Open its card. Open its page. That's exactly where all four of my problems were hiding, and none of them would ever have shown up in the form itself.

## 2. Three answers need three labels

In the form, I had already made "we don't know the fee" honest: it was stored as *nothing* (`null`) instead of `0`. But the search cards still turned "nothing" into **"Free"**. And a university whose public-or-private status nobody had entered showed up as **"Private"**.

A value that can be *yes*, *no* or *unknown* needs a label for each:

| Stored value | What the card shows |
| --- | --- |
| a number | the fee |
| `0` | Free |
| nothing (`null`) | Not recorded |

For public or private: yes shows "Public", no shows "Private", and unknown shows nothing at all. I also added the missing field to the university editor, so people can set it, change it and clear it on purpose.

**Rule:** when you make your stored data honest about "unknown", follow that value to **every** screen that shows it. One forgotten card is enough to tell visitors something false.

## 3. One task, one address

Admins and institutions edited programmes with the same form, but under two different addresses, one per role. That split everything: links, help texts and bookmarks, plus two pages that had to be kept in sync by hand.

I moved the form to **one address** that checks the user's role by itself, and added permanent redirects from the old addresses, so no existing link or bookmark breaks.

**Rule:** the role should decide what someone is *allowed to do*, not which URL they have to know. This is a good habit for any app with several kinds of users.

## 4. A filter must know the whole catalogue, not just the current page

A visitor reported this one: typing a city that clearly had programmes said *"No universities or cities found"*, but only on page 2 of the results.

The cause: the filter built its list of options from the results **already loaded in the browser**. Results come in pages, so on page 2 the filter only knew the cities on page 2. Everything else in the catalogue simply didn't exist for it.

There was a second gap too. A programme can now be taught in a different city than its university. The search itself already matched both cities, but the filter only offered one.

The fix: the options now come from the server, for the **whole** catalogue, built by the **same code** that builds the search itself. That way the filter can never offer something the search can't find, or miss something it can. If loading the options fails, the filter still works the old way.

**Rule:** when data comes in pages, anything built from "what's loaded" is built from a **sample**. Totals, counts and filter options need the full picture, so ask the server.

**Architecture tip:** let the search and its filter options share one function that turns the user's choices into database conditions. Two copies of that logic will drift apart sooner or later.

## 5. Complete a record by comparing it with good ones

The university I had added earlier looked bare: no logo, no photos, no address. The others had all of these. So I compared it field by field with three complete universities and wrote down every gap.

Then I took every missing value from the university's **official pages**: address, founding year, the page for international applicants, accepted language certificates, who may certify documents, and the right contact. I showed the full list to the reviewer **before** changing anything, and only applied it after approval.

On the way, I found a mistake of my own: an earlier save had stored the programme's contact as the university's contact. I fixed it and said so. Owning your own mistakes openly is part of the job, and it builds trust.

**Rule:** to complete a record, compare it with good ones to find the gaps, take each value from an official source, get approval, then read the stored data back.

## 6. Check where images are allowed to come from

The front end only shows pictures from a short list of approved hosts. A link to a photo anywhere else would have shown a broken card. So the logo and photos went in through the platform's own upload, which stores them on an approved host. And I only used freely licensed images.

**Rule:** before you link any picture, find out which image hosts your front end allows.

## The short version

- After publishing real data, **find it like a visitor**: search, filter, open.
- A three-state value needs **three labels**. "Unknown" is not "free", and not "private".
- **One address per task.** Let the role decide permissions, and redirect old addresses.
- Paged data is a sample. **Filter options come from the server**, built by the same code as the search.
- Complete records by **comparing with good ones**, using **official sources**, with approval first.
- Check the **allowed image hosts** before linking a picture.
