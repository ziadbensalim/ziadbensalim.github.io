---
title: "What I Learned Today: Adding a Security Scanner to a Build Pipeline"
date: 2026-12-01
description: "Build pipelines, CI vs CD, the different kinds of security scanners, and how I added Trivy to our projects as a GitHub Action."
tags: ["internship", "security", "ci/cd", "github actions", "trivy"]
---

## The task

Today at my internship I got a task: **"Add Trivy to the build pipeline."** Trivy had to run as a GitHub Action. On every push, it should scan the libraries our projects use for known security problems and produce a report with severity levels. Start with one project, then roll it out to the others once it works.

Before touching anything, I had to understand four things:

- What a build pipeline is
- What CI/CD means
- What kinds of security scanners exist (and where **Trivy** fits)
- What a GitHub Action is

This post is my notes, written the way I wish someone had explained it to me on day one.

## What is a build pipeline?

A build pipeline is the list of automatic steps code goes through between "I saved my changes" and "real users can use it." I picture a factory line: each station does one job, and the product only moves on if it passes.

A typical pipeline looks like this:

1. **Get the code**: a fresh copy of the latest version.
2. **Install** the libraries it needs.
3. **Build**: turn the code into something that can run.
4. **Test**: run automatic checks.
5. **Scan**: look for security problems. This is where **Trivy** goes.
6. **Deploy**: put it online.

Why automate it? Because people forget steps and miss things, especially when they are tired or in a hurry. A machine runs the same checks every single time, on every change.

## CI vs CD

**CI (Continuous Integration)** means every time someone pushes code, it gets checked automatically: built, tested, scanned. The goal is to catch problems early, while the change is still small and fresh in your head.

**CD (Continuous Delivery or Deployment)** means once the checks pass, the code is delivered automatically to a server where users can reach it.

The easiest way I found to remember it: CI answers "is this code OK?" and CD answers "OK, now ship it."

In the projects I worked on, CD already existed: the hosting platform deployed the apps automatically. But there was no CI, so nothing checked the code before it went out. My task was to add the first CI check.

## Types of security scanners, and where Trivy fits

**Trivy** is mainly an **SCA** tool: it checks the libraries a project uses, not the code we write ourselves. That was the most important thing I learned today.

First, two words I had to learn. A **known vulnerability** is a security bug that someone already found and published in a public list. Each one gets an ID, like `CVE-2026-12345`. A **dependency** is a library your project installs instead of writing that code itself. Scanners compare your dependencies' versions against those public lists.

| Scanner type | What it looks at | Example of what it catches | Does Trivy do it? |
| --- | --- | --- | --- |
| SAST (static analysis) | The code we write, without running it | A login function open to SQL injection | No |
| SCA (software composition analysis) | The libraries we install | A library version with a known vulnerability | **Yes, its main job** |
| Secret scanning | Every file in the repo | A password or API key committed by mistake | Yes, on by default |
| Misconfiguration (IaC) | Config files like Dockerfiles or Kubernetes files | A container set to run as the admin user | Yes |
| Container image scanning | A built Docker image | Outdated system packages inside the image | Yes |
| DAST (dynamic analysis) | The running app, attacked from outside | A page that leaks data when poked | No |

So a clean Trivy report does **not** mean the code is safe. It means the libraries we use have no known problems. Checking our own code would need a separate scan tool of type **SAST**.

## What is a GitHub Action?

GitHub Actions is GitHub's built-in way to run a pipeline. You write a recipe file, put it in the folder `.github/workflows/`, and GitHub follows it by itself. No file in that folder means nothing runs.

The words I had to learn:

- **Workflow**: the whole recipe file.
- **Event**: what starts it (the `on:` part). For example `push` runs on every push, `workflow_dispatch` adds a "Run workflow" button, and `schedule` runs on a timer.
- **Runner**: a fresh, temporary computer GitHub lends you to run the recipe (`runs-on:`). It is deleted when the job ends, files included.
- **Job**: a group of steps that run together on one runner.
- **Step**: one instruction. `uses:` means a ready-made action someone else built; `run:` means a command I write myself. `with:` passes settings to a ready-made action.

This is the workflow I wrote:

```yaml
name: Trivy security scan

on:
  push:
  workflow_dispatch:

jobs:
  trivy:
    runs-on: ubuntu-latest
    steps:
      - name: Get the code
        uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1

      - name: Scan dependencies with Trivy
        uses: aquasecurity/trivy-action@ed142fd0673e97e23eac54620cfb913e5ce36c25 # v0.36.0
        with:
          scan-type: fs
          scan-ref: .
          format: table

      - name: Scan again and save the report as JSON
        uses: aquasecurity/trivy-action@ed142fd0673e97e23eac54620cfb913e5ce36c25 # v0.36.0
        with:
          scan-type: fs
          scan-ref: .
          format: json
          output: trivy-report.json

      - name: Save the JSON report on the run page
        uses: actions/upload-artifact@cf430e030ddbb5b0abf93d22962f4752f3646cd9 # v7.0.2
        with:
          name: trivy-report
          path: trivy-report.json
```

The first step matters most: the runner starts empty, so without "Get the code" there is nothing to scan. `scan-type: fs` means scan files on disk, and `scan-ref: .` means start from the current folder. The long codes after `@` pin each action to one exact version, so nobody can swap in different code behind the same name.

## What I did, step by step

I typed every command myself in the VS Code terminal. The steps, in order:

1. Created a new branch for the change, so the main code stayed untouched.
2. Created the workflow file in `.github/workflows/trivy.yml`.
3. Committed and pushed it. The push itself started the first scan, because the workflow listens for `push`.
4. Opened the **Actions** tab on GitHub and read the report in the run's log.
5. Opened a pull request and wrote the findings in its description: the totals per severity, the critical ones, and which versions fix them.
6. Once the first project worked, copied the same file to the other projects, **one at a time**, and checked each run before moving on.
7. Added a JSON export. The table is for humans; JSON is for tools. Because the runner is deleted after the job, a second step uploads the file as an **artifact**, a downloadable file kept on the run page for 90 days.

Three practical lessons:

- **A green checkmark does not mean no vulnerabilities.** By default Trivy only reports; it does not fail the run. I have to open the log and read it.
- **Only commit the files you meant to change.** One project had an unrelated, uncommitted change on my machine. I used `git add` with just my file's path, so that change stayed out.
- **Start small, then roll out.** Proving it on one project first meant the other projects were quick and boring, which is exactly what you want.

## How to read the Trivy report

Each row in Trivy's table is one problem in one library. The columns that matter:

- **Library**: which package has the problem.
- **Vulnerability**: its public ID, like `CVE-…` or `GHSA-…`.
- **Severity**: how bad it is, from worst to least bad: CRITICAL, HIGH, MEDIUM, LOW, UNKNOWN.
- **Installed version**: what we have now.
- **Fixed version**: the version that fixes it. This is the most useful column, because it tells you exactly what to upgrade to.

**Direct vs indirect libraries.** The libraries we choose are listed in `package.json`. But each of them uses other libraries, which use others, and so on. All of them get installed, and the full list with exact versions is in `package-lock.json`. That is why Trivy scans the lockfile. When the problem is in an indirect library, the fix is often to upgrade the direct library that pulled it in.

## What I found thanks to the Trivy report

Yes, the projects had critical vulnerabilities. Most were in the web framework and in the login libraries of the front-end apps, and every one already had a fixed version available. One project came back with zero. Fixing them means upgrading libraries and then testing the apps, so that is a separate follow-up task.

## What Trivy cannot see

Bugs in the code we write ourselves (that needs **SAST**), and problems that only show up when the app is running (that needs **DAST**).

## What I will remember

- A build pipeline is a factory line for code. CI checks the code, CD ships it.
- **Trivy** is mainly SCA: it checks our libraries, plus secrets and config files. It does not check our own code.
- A green checkmark only means the scan ran. Read the report.
- The "Fixed version" column is the to-do list.
- Prove it on one project, then roll it out.
- Commit only the files you meant to change.

The next step for the team is to fix the CRITICAL findings as soon as possible. After that, the team should decide whether a CRITICAL finding should fail the build and block merging, instead of only being reported.
