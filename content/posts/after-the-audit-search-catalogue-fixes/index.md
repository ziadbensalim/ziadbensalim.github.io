---
title: "After the Audit: A Filter That Only Knew One Page, and Other Catalogue Fixes"
date: 2026-12-08
description: "Follow-up work on a programme catalogue: labels that turned 'unknown' into a claim, two addresses for one form, a search filter whose options came only from the current page, and completing an institution's profile from official sources."
tags: ["search", "pagination", "data quality", "nestjs", "next.js"]
---

## Context

After [auditing the form](/posts/auditing-a-self-service-form/) in which institutions publish their programmes, I published one real programme through it. Looking for that programme the way a visitor would brought up four more problems. None was a crash, and each one showed visitors something that was not true.

## 1. Labels that turn "unknown" into a claim

The audit had changed the fee field so that "not recorded" is stored as `null` instead of `0`. The search cards, however, still showed **"Free"** for any programme without a fee. In the same way, a card showed **"Private"** when nobody had said whether the university was public or private.

The fix was the same in both places: a value with three states needs three labels.

| Stored value | Label |
| --- | --- |
| a number | the fee |
| `0` | Free |
| `null` | Not recorded |

For public or private: `true` shows "Public", `false` shows "Private", and `null` shows nothing. I also added the missing "Public or private" field to the university editor, so that `null` can be set, changed and cleared on purpose.

**Lesson:** when you make storage honest about "unknown", follow the value all the way to every place it is shown.

## 2. One form, one address

Administrators and institutions used the same programme form under two different addresses, one per role. Links, help texts and bookmarks were split between them, and both pages had to be kept in sync by hand.

I moved the form to a single address that checks the role itself, and added permanent redirects from the old addresses, so that no existing link or bookmark breaks. Every button now points to the new address.

**Lesson:** the role decides what a user may do, not which URL they have to know.

## 3. A filter that only knew the current page

The search has a **City / Institution** filter with type-to-search. A visitor reported that typing a city that clearly had programmes showed *"No universities or cities found"*, but only on the second page of results.

### The cause

The filter built its list of options from the programmes **already loaded in the browser**. Results come in pages, so on page 2 the filter knew only the cities and universities of page 2. Anything elsewhere in the catalogue did not exist for the filter.

A second gap came from the earlier work: a programme can now be taught in a different city than its university. The search itself already matched **both** cities, but the options did not include both.

### The fix

The options now come from the server, for the **whole catalogue**, using the same filters as the search itself:

```ts
// The search and the options share one where-clause builder,
// so the filter can never offer an option the search cannot find.
async searchLocationOptions(options: ProgramSearchFilterOptions) {
  const where = await this.buildSearchWhere(options);
  const rows = await this.prisma.programs.findMany({ where, select: { /* city fields */ } });
  // add the university's city AND the programme's teaching city,
  // remove duplicates, sort alphabetically
}
```

- I first moved the existing filter logic into its own function, `buildSearchWhere`, and made the search call it. That way the search and the options always agree.
- A new endpoint returns every matching university and city, with both cities for each programme.
- The front end loads the full option list once and merges it with what it has already loaded. If the request fails, the filter still works as before.
- A university can be found by its display name and by its official name.

Both sides have unit tests: the back end returns both cities and every university, and the front end merges and removes duplicates correctly.

### Verification

I checked the exact case from the report: page 2, typing the city's name. The university and the city now both appear, and choosing either shows the programme.

**Lesson:** if data comes in pages, anything built from "what is loaded" is built from a sample. Filters, counts and option lists need the full set from the server.

## 4. Completing a profile from official sources

The university I had added earlier showed no logo, no photos and no address, while the other universities had all of them. I compared it field by field with three complete records and listed every gap. Then I took each value from the university's **official pages**:

- the street address
- the founding year
- the page for international applicants
- the accepted German language certificates and their minimum levels
- which offices may certify copies of documents, taken from the university's own information sheet
- the official contact for applicants

I put the full list to the reviewer before changing anything, and applied it only after approval.

Two things were worth learning on the way.

**The platform only shows images from approved hosts.** The front end uses an image component that only loads pictures from a short list of hosts. A link to an openly licensed photo on another host would have broken the card. So the logo and photos went through the platform's own upload, which stores them on an approved host. I used freely licensed images.

**I corrected my own earlier mistake.** An earlier save had stored the programme's contact as the university's contact. The completed profile replaces it with the university's real contact, and I checked the stored data afterwards.

The admin editor covers most fields. A few, such as the photos shown on cards, have no field in the editor. For those I wrote a short script limited to that one record, and the change was run with the owner's approval.

**Lesson:** to complete a record, compare it with good records to find the gaps, take every value from an official source, and read the stored data back after saving.

## Results

| | |
| --- | --- |
| Problems found by searching for one real record | 4 |
| Pull requests | 5 (front end and back end), one concern per commit |
| Tests | new back-end and front-end unit tests for the filter |
| Profile completed from official sources | every missing field, plus logo and two photos |
| Verification | every fix checked in the real interface, including the exact case from the bug report |

## Checklist

- After you publish real data, **look for it as a visitor would**: search, filter and open it.
- Give a three-state value **three labels**; "unknown" is not "free" and not "private".
- **One address per task**; check the role on the page and redirect old addresses.
- Never build filter options from the **current page** of results; get them from the server with the **same filters** as the search.
- Share **one where-clause builder** between a search and its options.
- Complete records by **comparing with good ones**, take values from **official sources**, get approval, then **read the stored data back**.
- Check which **image hosts** the front end allows before you link any picture.
