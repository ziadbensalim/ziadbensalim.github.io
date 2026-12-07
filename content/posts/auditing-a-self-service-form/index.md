---
title: "Auditing a Self-Service Form by Entering One Real Record"
date: 2026-12-07
description: "How I evaluate a multi-step data-entry form before external users rely on it: enter one real record from an official source, document every friction point in a fixed format, rank by severity, and fix root causes in small, scoped pull requests."
tags: ["ux", "forms", "testing", "prisma", "next.js"]
---

## The goal

A form that only your own team uses can afford rough edges: the team knows the workarounds. A **self-service** form is different. When external users, such as partner organisations, enter their own data, every unclear label, misleading default or silent error becomes either a support ticket or, worse, wrong data that nobody notices.

The task here was a multi-step form in which institutions publish their programmes on a platform. The goal was stated in one sentence: *institutions should be able to add their programmes by themselves.* Before improving anything, I needed to know what actually stands in the way.

## Method: one real record, entered end to end

The most reliable way I know to evaluate a form is to **use it for real**: pick one genuine record, take the data from an official source document, and enter all of it, through every step, as the target user would.

Why a real record and not test data?

- **Test data is shaped to fit the form.** You type "Test 1" and "100" into the fields that exist, and the form looks fine. Real data does not care what fields exist.
- **Real data brings real edge cases.** In my case, the programme was offered by one university but taught on the campus of a partner university in another city. The form had no way to express that: a programme's location always came from its university. No dummy entry would have revealed it.
- **The source shows what is missing.** If the official document says nothing about fees, what should the form store? That question uncovered a data bug, described below.

Two rules while doing it:

1. **Use the same entry point as the target user.** Start from the real "Add" button, not from a URL you know. Navigation problems are findings too.
2. **Write the note at the moment of friction.** Five minutes later you have adapted and forgotten that you were confused.

## A fixed format for every finding

Unstructured notes ("the documents part is messy") are hard to act on. I write every finding in the same five parts:

| Part | Question it answers |
| --- | --- |
| **Where** | Which screen, step and field? |
| **What happened** | What did I do, and what did the form do? Facts only. |
| **Why it matters** | What goes wrong for the user or for the data? |
| **Suggestion** | One concrete improvement. |
| **Severity** | 🔴 Blocker, 🟠 Major or 🟢 Minor |

Severity follows simple rules:

- **Blocker**: the user cannot finish, or the product shows an error.
- **Major**: the user can finish, but is likely to make a mistake or store wrong data.
- **Minor**: friction or inconsistency, with no wrong outcome.

An example:

> **Where:** step 2, application deadlines.
> **What happened:** adding a second intake created another *winter* intake, so I saved two winter intakes without noticing.
> **Why it matters:** wrong terms mean wrong deadlines shown to applicants.
> **Suggestion:** default the second intake to the other semester; warn when two intakes share a term.
> **Severity:** 🟠 Major

## What the audit found

One programme entered from a single source document produced **16 findings: 1 blocker, 9 major and 6 minor**. They fell into a few patterns that I now look for in every form.

### 1. Client state that drifts from the server

Clicking **Next** on the first step of a new programme showed *"An unexpected error occurred."* The back-end log explained why: a **unique constraint** failed.

When a programme is created, the server also inserts a set of default display settings. The page, however, still held the empty list it had loaded *before* creation, so it tried to create the same settings again, and the database rejected the duplicates. The programme was saved; the user was told it was not, and would likely create it a second time.

**Lesson:** whenever the server creates data as a side effect, the client either reloads it or the write must be **idempotent**, meaning that sending it twice gives the same result as sending it once.

### 2. "Unknown" silently stored as a value

The source document mentioned no fee, so I left the fee field empty. After saving, the field showed **0.00**. The new-programme form started with a fee of `0` instead of "not recorded", so *unknown* became *free*, and applicants would have been told the programme costs nothing.

**Lesson:** an empty field and the value zero mean different things. Store `null` for "not known", and only store a number that someone actually entered.

### 3. Defaults that create mistakes

The second-intake example above. A default is a decision the user did not make. It should be the most likely correct answer, not just the first item in a list.

### 4. Wording that contradicts the screen

While creating a programme, the footer said that *"Save changes"* saves everything. There was no Save changes button on that screen.

### 5. Dependencies discovered too late

Accepted language certificates are configured once per university, not per programme. A new university has none, so the programme step showed an empty box, and nothing said where to add them. The user only learns about this halfway through the form.

### 6. Choice overload

The document-type dropdown had **86 options**, unsorted, with near-duplicates. The most common document was only findable under an unexpected name.

### 7. No review before publishing

**Publish** was available from the first step, and the last step had no summary of what had been entered.

## Fixing: root causes, small scope

With the findings ranked, I fixed the ones that block or mislead the target user, each in a small pull request with its own tests. Every fix had to pass one check first: **does it serve the stated goal?** Polishing screens that only internal administrators see did not, so it stayed out.

**The crash** became an upsert on the setting's unique key: update the row if it exists, create it otherwise. The client can now send the same settings any number of times.

```ts
return prisma.sectionSetting.upsert({
  where: { programId_key_locale: { programId, key, locale } },
  update: values,
  create: { programId, key, locale, ...values },
});
```

A unit test calls the endpoint for a key that already exists and checks that it updates instead of failing.

**The fee** is now stored only when one was actually recorded:

```ts
tuitionCents: form.feeRecorded ? form.tuitionCents : null,
```

**The intake default** now picks the semester that is not covered yet:

```ts
const used = new Set(intakes.map((i) => i.term));
const term = used.has("WINTER") && !used.has("SUMMER") ? "SUMMER" : "WINTER";
```

**The wording** now matches the screen: while creating, the footer says that Next creates the programme as a draft; while editing, it describes the buttons that are really there. **The empty certificates box** now says exactly where certificates are added.

Every fix was verified the same way as the audit itself: through the real interface, with a throwaway record that was deleted afterwards. The development database was shared with the team, so I only created what the task needed and touched nothing else.

## Results

| | Count |
| --- | --- |
| Findings from one real record | **16** (1 blocker, 9 major, 6 minor) |
| Fixed completely | 2, including the blocker |
| Fixed partly | 3 |
| Pull requests | 3, across front end and back end, each with tests |
| Documented backlog | the remaining findings, ranked by severity |

The rest, such as a searchable document picker, a final review step and programme-specific locations, needs product decisions or data-model changes. Each is written down with a concrete suggestion, ready to plan.

## Checklist

- Audit a form by **entering one real record** from an official source, end to end, as the target user.
- Start from the **real entry point**, and write each note **at the moment of friction**.
- Use a **fixed format**: where, what happened, why it matters, suggestion, severity.
- Look for the patterns: **state drift**, **unknown stored as a value**, **bad defaults**, **contradicting wording**, **late dependencies**, **choice overload**, **no review step**.
- Make side-effect writes **idempotent**; store **`null`**, not `0`, for "unknown".
- Fix what blocks or misleads the target user first, **one concern per pull request**, and check every fix against the goal.
