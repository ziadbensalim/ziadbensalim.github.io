---
title: "Adding Dependency Scanning to Your CI Pipeline with Trivy and GitHub Actions"
date: 2026-12-01
description: "Build pipelines, CI vs CD, the main types of security scanners, and a step-by-step rollout of Trivy as a GitHub Action across several repositories, including JSON reports and how to read the results."
tags: ["security", "ci-cd", "github actions", "trivy"]
---

## The situation

A setup I see often: the hosting platform deploys every push automatically, but nothing checks the code before it goes out. Deployment is automated, quality control is not.

On a recent rollout across five repositories, the goal was to add the first automatic check to that path: **scan every push for known vulnerabilities in third-party libraries with Trivy, running as a GitHub Action, and produce a report with severity levels.** This guide explains the concepts behind it and the exact rollout I used.

## What a build pipeline is

A build pipeline is the sequence of automatic steps code goes through between "I saved my changes" and "users can use it". Picture a factory line: each station does one job, and the product only moves on if it passes.

1. **Get the code**: a fresh copy of the latest version.
2. **Install** the dependencies.
3. **Build**: turn the source into something that runs.
4. **Test**: run the automated checks.
5. **Scan**: look for security problems. This is where **Trivy** fits.
6. **Deploy**: put it online.

Automation matters because people forget steps and miss things, especially under time pressure. A pipeline runs the same checks every time, on every change.

## CI vs CD

**CI (Continuous Integration)**: every push is checked automatically (built, tested, scanned) so problems are caught while the change is still small and fresh.

**CD (Continuous Delivery or Deployment)**: once the checks pass, the code is shipped automatically to a server where users can reach it.

A simple way to keep them apart: CI answers *"is this code OK?"*, CD answers *"then ship it"*. A project with CD but no CI ships whatever is pushed, which is exactly the gap a scanner closes.

## Types of security scanners, and where Trivy fits

Two terms first. A **known vulnerability** is a security flaw that has already been found and published in a public database, with an ID such as `CVE-2026-12345`. A **dependency** is a library your project installs instead of writing that code itself. Scanners compare your dependency versions against those databases.

| Scanner type | What it looks at | Example finding | Does Trivy do it? |
| --- | --- | --- | --- |
| SAST (static analysis) | Your own code, without running it | A login function open to SQL injection | No |
| SCA (software composition analysis) | The libraries you install | A library version with a known vulnerability | **Yes, its main job** |
| Secret scanning | Every file in the repository | A password or API key committed by mistake | Yes, on by default |
| Misconfiguration (IaC) | Dockerfiles, Kubernetes and other config files | A container running as the admin user | Yes |
| Container image scanning | A built Docker image | Outdated system packages inside the image | Yes |
| DAST (dynamic analysis) | The running app, probed from outside | A page that leaks data when attacked | No |

The key point: **Trivy is primarily an SCA tool.** A clean Trivy report means your libraries have no known problems. It does **not** mean your own code is safe; that needs a SAST tool.

## GitHub Actions in five terms

GitHub Actions runs pipelines defined in files under `.github/workflows/`. No file in that folder, no pipeline.

- **Workflow**: the whole recipe file.
- **Event**: what starts it (the `on:` block). `push` runs on every push, `workflow_dispatch` adds a manual "Run workflow" button, `schedule` runs on a timer.
- **Runner**: a fresh, temporary machine that executes the workflow (`runs-on:`). It is destroyed when the job ends, files included.
- **Job**: a group of steps that run together on one runner.
- **Step**: one instruction. `uses:` runs a ready-made action, `run:` runs your own command, and `with:` passes settings to an action.

## The workflow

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

What matters in it:

- **"Get the code" comes first.** The runner starts empty; without the checkout there is nothing to scan.
- `scan-type: fs` scans the files on disk, and `scan-ref: .` starts from the repository root.
- **Every action is pinned to a full commit SHA**, with the version as a comment. A tag like `v0.36.0` can be moved to point at different code; a commit SHA cannot. For a security tool in your pipeline, that difference matters.
- The **second scan writes JSON**. The table is for humans reading the log; JSON is for tools and dashboards.
- Because the runner is destroyed after the job, the last step **uploads the JSON as an artifact**, a downloadable file kept on the run page (90 days by default).

## The rollout, step by step

1. Create a branch for the change, so `main` stays untouched.
2. Add the workflow as `.github/workflows/trivy.yml`.
3. Commit and push. The push itself triggers the first scan, because the workflow listens for `push`.
4. Open the **Actions** tab and read the report in the run's log.
5. Open a pull request with the findings in its description: totals per severity, the critical findings, and the versions that fix them.
6. Once the first repository works, roll the same file out to the others **one at a time**, checking each run before moving on.

Three rules I follow on every rollout like this:

- **A green checkmark does not mean "no vulnerabilities".** By default Trivy reports but does not fail the run. Read the log.
- **Commit only the files you mean to change.** Stage the workflow file by its exact path, so unrelated local changes never ride along.
- **Prove it on one repository, then roll out.** The first one is where the surprises are; the rest should be quick and boring.

## Reading the report

Each row is one vulnerability in one library:

- **Library**: the affected package.
- **Vulnerability**: its public ID (`CVE-…` or `GHSA-…`).
- **Severity**: from worst to least: CRITICAL, HIGH, MEDIUM, LOW, UNKNOWN.
- **Installed Version**: what you have now.
- **Fixed Version**: the version that fixes it. This column is your to-do list.

**Direct vs indirect dependencies.** The libraries you choose are listed in `package.json`. Each of them pulls in others, which pull in others, and all of them are installed. The complete list with exact versions is in `package-lock.json`, which is why Trivy scans the lockfile. When a finding is in an indirect library, the fix is often to upgrade the direct library that brought it in.

## What the first scans showed

Three of the five repositories had **critical** findings, mostly in the web framework and the authentication libraries of the front-end apps. Every one of them already had a fixed version available. Resolving them is a separate, careful piece of work (upgrade, then verify), which I cover in [the next article](../fixing-every-critical-vulnerability/).

## What Trivy cannot see

Bugs in your own code (that needs **SAST**) and problems that only appear while the app is running (that needs **DAST**). Dependency scanning is one layer of defence, not the whole wall.

## The next step: make criticals block the build

Once the existing criticals are fixed, the scan should stop being only informative. Trivy can fail the job when it finds what you choose:

```yaml
with:
  scan-type: fs
  scan-ref: .
  severity: CRITICAL
  ignore-unfixed: true
  exit-code: "1"
```

With branch protection requiring this check, a pull request that introduces a critical vulnerability with an available fix can no longer be merged.

## Key takeaways

- A build pipeline is a factory line for code: **CI** checks it, **CD** ships it.
- **Trivy is mainly SCA**: it checks your libraries, plus secrets and configuration files, not your own code.
- Pin actions to commit SHAs, and keep a **JSON artifact** of every report.
- A green checkmark only means the scan ran. **Read the report**, and use the "Fixed Version" column as the to-do list.
- Prove it on one repository, then roll it out.
- Once the backlog is clean, **fail the build on CRITICAL**.
