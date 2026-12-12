---
title: "Security Scanning in Your Pipeline: 9 Things I Wish Every Developer Knew"
date: 2026-12-01
lastmod: 2026-12-12
description: "Expert tips for adding dependency scanning to CI: understand the pipeline, know what the scanner can't see, pin your actions, keep the report, read past the green tick, prove it on one repository, and only block builds once the backlog is clean."
tags: ["security", "ci-cd", "github actions", "trivy"]
---

Here's a setup I see a lot: every push is deployed automatically, but nothing checks the code first. Shipping is automated, quality control isn't. So whatever gets pushed goes live, including libraries with known security holes.

I added the first automatic check to five repositories: a scan of every push for known vulnerabilities, using **Trivy** as a **GitHub Action**. These are the things I'd tell anyone doing the same.

## 1. Understand the pipeline before you add to it

A build pipeline is a factory line for code. Each station does one job, and the code only moves on if it passes:

**get the code → install → build → test → scan → deploy**

Why automate it? Because people skip steps when they're in a hurry. A pipeline runs the same checks every time, on every change.

Two words you'll hear a lot:

- **CI** (Continuous Integration) asks: *is this code OK?* It builds, tests and scans every push.
- **CD** (Continuous Delivery or Deployment) says: *then ship it.*

A project with CD but no CI ships whatever was pushed. That's exactly the gap a scanner starts to close.

## 2. Know what your scanner can and can't see

First, two terms in plain words. A **dependency** is a library you install instead of writing that code yourself. A **known vulnerability** is a security flaw that someone already found and published, with an ID like `CVE-2026-12345`. A dependency scanner compares your library versions with those public lists.

There are several kinds of security scanners, and each one looks at something different:

| Scanner type | Looks at | Trivy? |
| --- | --- | --- |
| **SCA** (composition analysis) | the libraries you install | **yes, its main job** |
| Secret scanning | passwords or keys committed by mistake | yes |
| Configuration scanning | Dockerfiles and other config files | yes |
| **SAST** (static analysis) | your own code | no |
| **DAST** (dynamic analysis) | the running app, attacked from outside | no |

**Rule:** a clean Trivy report means *your libraries have no known problems*. It does **not** mean your app is safe. Your own code needs other tools.

## 3. Most of your risk lives in code you never chose

Every library you install brings its own libraries, which bring theirs. You never picked most of them, but they're all installed. The complete list, with exact versions, is in `package-lock.json`, and that's the file scanners read.

So don't be surprised when a critical finding is in a package you've never heard of. The fix is often to upgrade the library **you** chose, the one that brought it in. (More on that in [the next post](../fixing-every-critical-vulnerability/).)

## 4. Pin every action to a commit, not a tag

A workflow uses ready-made actions, such as "check out the code" or "run Trivy". You can point at them by tag (`v0.36.0`) or by commit:

```yaml
- uses: aquasecurity/trivy-action@ed142fd0673e97e23eac54620cfb913e5ce36c25 # v0.36.0
```

A tag can be moved to point at different code later. A commit ID can't. For a **security** tool running inside your pipeline, that difference matters. Keep the version as a comment so people can still read it.

## 5. Keep the report, because the machine forgets everything

GitHub runs your workflow on a fresh, temporary machine, and destroys it when the job ends, files and all. So save the report: write it as **JSON** and upload it as an **artifact**, a file kept on the run page (90 days by default).

Use both formats: a **table** in the log for humans, and **JSON** for tools and dashboards.

## 6. A green tick does not mean "no vulnerabilities"

By default, Trivy **reports** problems but doesn't **fail** the run. So a green tick only means *the scan ran*. Open the log and read it.

The most useful column is **Fixed Version**: the version that fixes each problem. That column is your to-do list. Work from the top of the severity list down: CRITICAL, HIGH, MEDIUM, LOW.

## 7. Prove it on one repository, then roll it out

The first repository is where the surprises are. Get it fully working there, then roll the same file out to the others **one at a time**, checking each run before moving on. The rest should be quick and boring, which is exactly what you want.

And commit only the workflow file, staged by its exact path, so no unrelated local change rides along.

## 8. Tell the story in the pull request

Don't make the reviewer dig through logs. Put the result in the description: totals per severity, the critical findings, and the versions that fix them. They see the risk at a glance and can approve with confidence.

On my rollout, three of the five repositories had **critical** findings, mostly in the web framework and the login libraries. Every single one already had a fixed version available.

## 9. Block the build only after the backlog is clean

It's tempting to make the scan fail the build on day one. Don't. With 17 criticals waiting, every build turns red, and people quickly learn to ignore red.

Fix the backlog first. **Then** make the scan strict:

```yaml
severity: CRITICAL
ignore-unfixed: true   # only fail when a fix actually exists
exit-code: "1"
```

Add branch protection that requires this check, and a pull request that brings in a fixable critical vulnerability can no longer be merged.

## The short version

- A pipeline is a factory line: **CI checks it, CD ships it**.
- Trivy mainly checks your **libraries**. A clean report isn't a safe app.
- Most risk sits in **indirect** libraries you never chose.
- **Pin actions to commits**, not tags.
- **Save the JSON report** as an artifact; the machine forgets everything.
- **Green means "the scan ran"**. Read the report, and use "Fixed Version" as your to-do list.
- Prove it on **one repository**, then roll out one by one.
- Put the results **in the PR description**.
- **Fail the build on CRITICAL** only once the backlog is clean.
