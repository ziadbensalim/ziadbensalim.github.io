---
title: "From One Long Form to Small Steps: Saving on Every Continue"
date: 2026-12-09
description: "Redesigning a long editing form into a step-by-step editor that saves each small part on Continue: reusing an existing pattern, sending only what changed, deciding when a new record is created, and a test that uncovered a hidden write to shared data."
tags: ["ux", "forms", "react", "next.js", "testing"]
---

## Context

After [auditing the form](/posts/auditing-a-self-service-form/) in which institutions publish their programmes, and [fixing what the audit found](/posts/after-the-audit-search-catalogue-fixes/), the form worked correctly. It was still tiring to use. It had four tabs, each one a long page of fields, and a single **Save changes** button at the top. If you forgot that button, your work was lost.

The reviewer's request was short:

- creating and editing should feel more natural, with **more steps and no long forms**
- **every click on Next should update the database**
- it should look and work like the **profile editor**, which already did this well

## 1. Reuse the pattern before rebuilding it

The profile editor already had what was asked for:

- an overview of the sections with progress and ticks
- one section at a time, with a side list of its parts
- Previous and Continue buttons at the bottom
- a menu instead of the side list on phones

That code lived inside the profile page. So my first pull request changed **no behaviour at all**. It only moved those pieces into shared components and made the profile page use them. I checked that the profile looked and worked exactly as before, and only then started on the programme editor.

**Lesson:** if the request is "make it like that page", first make that page's parts reusable, in a separate change that changes nothing visible. The second change then only has to use them, and both pages stay alike by construction.

## 2. Split long sections into small parts

Each of the four sections became a few short screens:

| Section | Parts |
| --- | --- |
| Essentials | Basics · Where classes take place · Languages · Duration & fees · Course details · Premium listing |
| Admissions | At a glance · Requirements · Deadlines & intakes · Application documents |
| Public page | Website & images · Brochure · Contacts · Page content |
| Review & publish | a checklist and a summary, with a link to the exact part for every gap |

Editing an existing programme opens on the overview. A new programme starts directly at Basics.

Two details mattered more than expected:

- **Hidden parts stay mounted.** Some parts contain their own editors with unsaved state, such as the list of intakes. They are hidden, not removed, so switching parts never loses anything.
- **The place is kept in the address** (`?step=admissions&subsection=deadlines`). A reload or a shared link opens the same part. I used `history.replaceState`, not new history entries, so the browser's Back button still leaves the editor instead of stepping through every part.

## 3. Save on Continue, but only what changed

"Save on every Next" sounds simple, but saving the whole programme on every click would send everything every time. It would also risk overwriting a field that someone else changed in the meantime. Instead, each part saves **only its own fields**, and only when they changed.

The server already kept any field that is missing from the request, so a part can send a small payload:

```ts
function partPayload(part: string) {
  switch (part) {
    case "languages":
      return { general: { languages, required_german_level, required_english_level } };
    case "contacts":
      return { general: { contacts } };
    // … one case per part
  }
}
```

To know whether a part changed, the editor remembers its payload as JSON when the part is first opened, and compares it on Continue:

```ts
const snapshot = JSON.stringify(partPayload(activePart));
if (snapshot === savedSnapshots[activePart] && !hasRelatedChanges(activePart)) {
  return true; // nothing changed: no request, just move on
}
```

Related records, such as intakes, application windows and documents, already had their own diff logic. I split that logic by part, so that "Deadlines" writes only intakes and "Documents" writes only documents.

Then I made sure **every way out of a part** goes through the same save:

- Continue and Previous
- the side list and the phone menu
- the back arrow in the header

If the part is invalid, for example with an empty programme name, the move is blocked and the error is shown. While there are unsaved edits, the browser asks before a reload or closing the tab. An edit that is typed and then undone counts as no change.

**Lesson:** "save on Next" really means "never lose an edit, and never send more than the edit". Find every way a user can leave a screen, not only the button you were asked about.

## 4. When should a new record exist?

A new programme cannot be saved part by part before it exists, and the server needs a name, a university and a teaching language to create one. So:

- Inside Essentials, up to and including **Languages**, Continue only checks the open part. You can move freely between those parts.
- Continuing **from Languages** creates the programme as a **draft**. The address switches from `/programs/new` to the programme's own edit page.
- From then on, every Continue saves the open part.

The hint above the form says exactly this, so the user knows when the draft appears.

## 5. The test that changed data it should not have

To test the whole flow end to end, I created a clearly named test programme. I filled every part with one Continue each, checked everything after a reload, and deleted it afterwards.

While watching the requests, I saw that the "Website & images" part sent `images: []`. I checked the server code to see where that goes. The programme form's **Images** field is not stored on the programme. The server writes it onto the programme's **university**, whose photos are shared by all of that university's programmes. A new programme's form starts with an empty list. So **creating a programme emptied its university's card photos.** It had just happened to the university I tested with.

I checked this in the database with a read-only query. This also showed that the old form had the same problem: it sent the images on every create. I did three things:

1. **Restored the photos.** The original image addresses were still in my earlier work notes, and the image files were still on the server. I confirmed the restore in the database.
2. **Fixed the form.** It now sends `images` only when they were changed in the Images field. A new programme can no longer empty its university's photos.
3. **Reported the server side** to the owner in the pull request. A programme save should not be able to change shared university data at all. That fix belongs in the back end, as its own change.

**Lesson:** a field's place in a form does not tell you where it is stored. When an end-to-end test writes to shared data, read back the **related** records too, not only the one you edited.

## 6. A final check as the reviewer would do it

Before handing over, I went through the request point by point as if I were the reviewer, using a request logger in the browser:

- walked all **14 parts** with Continue and back with Previous: **0 requests** when nothing changed
- an empty name blocks Continue, the side list and the back arrow, and nothing is sent
- `/programs/new` always starts at Basics and creates nothing before the required facts are there
- reload, shared links, the phone menu and both footer buttons on a narrow screen
- the profile editor still works the same with the shared components
- type check, lint, unit tests and a **production build**

This found two more things, and I fixed both:

- **The back arrow** left without saving.
- **Review's "Edit" buttons** opened a section at its last part instead of its first.

**Lesson:** test against the original request, not against your own list of what you changed. The reviewer will try the paths you did not think about.

## Results

| | |
| --- | --- |
| Long tabs replaced | 4 → 14 short parts with an overview, a side list and a phone menu |
| Saving | each part on Continue, only the fields that changed, through every way out |
| Requests when nothing changed | 0 |
| Shared code | the profile and programme editors use the same step components |
| Hidden bug found by testing | programme saves could wipe the university's shared photos: restored, fixed in the form, back end reported |
| Verification | end-to-end test on a draft that was deleted afterwards, a full walk-through with a request logger, and a production build |

## Checklist

- "Make it like that page": **extract that page's parts first**, in a change with no visible difference.
- Split long forms into **small parts** and keep hidden parts **mounted**, so their unsaved state survives.
- Save **only the open part**, and only if its payload **differs from a snapshot**.
- Make **every exit** save or block: Next, Previous, the side list, the menu and the back arrow. Warn before a reload.
- Create a new record **at the first point it can exist**, and tell the user when that is.
- Keep the user's **place in the address** with `replaceState`.
- After an end-to-end test on shared data, **read back related records** too.
- Do a final pass **against the original request**, as the reviewer would.
