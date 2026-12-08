# Source Release Review

**My private macOS app for reviewing code before release and tracing what I see after deployment back to the source.**

I use it on my own deployments to capture browser evidence, investigate the code behind it, and keep track of what has been tested but what I may have missed. The screenshots use synthetic projects and disposable local websites.

[Inspect a deployment](#inspect-a-deployment) · [Review authorization coverage](#review-authorization-test-coverage) · [Compare releases](#compare-releases) · [Build local test helpers](#build-local-test-helpers) · [Review the evidence](#review-the-evidence-together)

## Inspect a deployment

The updated **Guided review** groups the workflow into **Review & Research**, **Live Observation**, and **Active Checks**. I can work from saved evidence locally and choose when to start a live visit or a single-service reachability check.

![Guided review showing the three work areas and shortcuts to saved evidence](screenshots/guided-review-areas.png)

**Quick visit** captures what a fresh Chromium session sees. I use it to review browser-facing security controls, such as framing restrictions, using the headers Chromium actually received. I can search **Visit evidence** for a response, header, or browser event. For a longer flow, I use **Guided visit** and click **Mark step** just before an action such as **Save**, so I can review the observations for that step later.

![An active guided visit in the app with Save marked as step 2 and Mark step and Finish visible](screenshots/guided-visit.png)

I can save a completed visit as a workflow and repeat its steps manually on the same site after a change. In **Rechecks**, I can see which steps were recorded or skipped, compare coverage, and trace findings back to the observations from each visit.

![A repeat of the synthetic Release settings workflow, showing a skipped Account step and a recorded Save step](screenshots/guided-workflow-recheck.png)

**Link source snapshot** connects the visit to the release I reviewed. In the release-notes demo, Chromium receives `X-Frame-Options: SAMEORIGIN`. The source-linked answer opens the corresponding configuration lines and shows how the setting changed between snapshots.

<details>
<summary>See the browser observation and the source-linked answer</summary>

![The saved loopback visit filtered to response headers](screenshots/website-inspection.png)

![The app comparing a captured response header with archived baseline and candidate source](screenshots/linked-website-evidence.png)

</details>

I can also review **Local evidence** from saved packet captures, Nmap XML reports, and Active Directory membership exports. I link relevant reports to the matching source snapshot so they are available in later reviews. The synthetic comparison below shows one service explicitly changing from closed to open and another whose candidate state is untested.

![Offline comparison of synthetic saved reports showing a newly reachable service and an untested port](screenshots/offline-network-evidence.png)

## Review authorization test coverage

I compare authorization declarations across releases to spot access rules that changed or were removed. In **Authorization test coverage**, I select an ASP.NET Core controller action to see which tests the app can link to it and which assertions it recognises. In this synthetic example, a test calls the action directly and checks the view name. To verify the access rule end to end, I would need evidence from a test that goes through the application’s HTTP authorization pipeline.

![The app's Authorization test coverage view for a synthetic controller action and its matching test](screenshots/authorization-coverage-demo.png)

I can open the cited source or turn the evidence into a check in my **Personal test library**. That gives me a place to record the expected behaviour, freeze the same test inputs for both revisions, and attach the .NET test results I produce with my test runner.

## Compare releases

I can compare two local folders or import two pinned revisions of a public GitHub repository. The file view shows diffs and groups uniquely matched, byte-identical moves. **Review changes** uses local Ollama to review changed and related files, and I can open a finding at its cited line, recheck it, or carry it into the next release.

Note: I have URLs set up pointing to Repos, when there is a change in the code the application lets me know it has a new change and downloads the latest version, this is where it starts to compare the old code to the new, once that has been completed it then runs through the codebase to determine if that has left any gaps, created any issues etc..

**Packages → Changes since A** compares npm and NuGet dependency versions offline. I can check eligible public versions for known vulnerabilities, see which advisories apply to the candidate, and review gaps in the baseline evidence. For JavaScript deployments, I can match a captured asset’s SHA-256 digest to my build inventory and cross-check the exact package version against saved advisories. - Basically the code checks what vulnerabilities have not been covered and then marks this as an unknown, this is during my discovery phase, then during a research target phase it will check if any of the vulnerabilities apply to the code by checking how the code is written in the codebase - if there is a hit it records this for me to manually explore in Chat 2

<details>
<summary>See the source diff, review findings, and dependency comparison</summary>

![Baseline-to-candidate diff for the synthetic ReleaseNotes.cs file](screenshots/snapshot-diff.png)

![A scripted finding with its citation checked against the candidate snapshot](screenshots/review-results.png)

![Offline package comparison with added, upgraded, and removed dependencies](screenshots/package-comparison.png)

</details>

For a service that becomes reachable, I can open a **Service follow-up**, attach saved package advisory evidence when I’ve verified the deployed component, and close the item after a later report explicitly shows the same service closed.

## Build local test helpers

I use **Local chat** to work through findings and plan authorised penetration tests. In **Chat 2**, I can create new small local tools on the fly to help me get further information I want, I use an abliterated model for this. I review the proposed file diff, **Apply** it, and run the checks manually on systems I own or have permission to test.

![Chat 2 previewing a scripted smoke-test checklist in a disposable project](screenshots/local-chat.png)

## Review the evidence together

**Release overview** brings the source findings, package checks, imported SARIF and .NET TRX results, and linked website visits together. It helps me prioritise weaknesses that could be exploitable, check what the evidence supports, and track fixes and regression tests. I can export the report or open a fresh local Ollama chat with a short brief to help prioritise the follow-up.

**Evidence import history** keeps earlier reports alongside the current evidence, with dates and optional build labels. When I link a regression test by its exact name, I can see the imported .NET test outcome alongside the saved source assertion.

![Release overview showing a demo source finding, an unverified required test, and a linked visit](screenshots/release-overview.png)
