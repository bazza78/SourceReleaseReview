# Source Release Review

**A macOS desktop app I use to investigate security questions after deployment and relate what I observe to the source.**

I can start with one source folder or compare the source for a deployed version with an earlier snapshot. A review keeps archived source, findings, and follow-up work together. When a browser visit raises a question, I can link it to the source snapshot I reviewed and go back to the relevant lines. The screenshots use synthetic release files and a disposable local website.

[Release overview](#bring-release-evidence-together) · [Compare code](#compare-source-snapshots) · [Review findings](#review-findings-at-the-source) · [Check dependencies](#check-dependency-changes) · [Trace deployment evidence](#trace-deployment-evidence-back-to-code)

## Bring release evidence together

During an investigation, I can open **Release overview** to see what evidence I already have. It brings together local readiness checks, saved source findings and package advisories, imported SARIF analyzer results and .NET TRX test results, and website visits linked to the reviewed snapshot. The saved report groups decisions, shows gaps in the evidence, and lets me open cited source.

For example, I could require a `MissingTitleUsesFallback` test in the demo project's `.release-checks.json`. After importing the candidate's TRX, I can see the reported result beside that expectation. Missing, skipped, or ambiguous results are marked unverified.

**Summarize in new local chat** opens a fresh Ollama conversation with a short brief from the overview so I can ask what to look at first. The full report stays available when Ollama is offline.

![Release overview for the demo, showing a source finding, an unverified required test, and evidence from a linked website visit](screenshots/release-overview.png)

The **Guided review** tab gives me a route through source review, package checks, website inspection, and the final overview. I can open each part of the workflow directly from that tab.

## Review authorization test coverage

After deployment, I use this view to answer a narrow question about the source: what did the tests actually check? A test can call a controller directly and verify the redirect it returns. That leaves open who can reach the action through the deployed application. A missing test match is a limit of the available evidence. Establishing an access-control flaw requires independent evidence of behaviour that violates the intended permission rule.

I select a controller action to see what the baseline and candidate tests actually check. The summary shows direct action calls, assertions it can identify, and possible helper links. When both snapshots have the same matched evidence, I see it once. **Show source evidence** opens the cited lines.

I use this private tool to investigate systems I have permission to probe after deployment. If the tests leave an access rule unverified, I have a question worth investigating: could that rule fail in a way I can exploit? The coverage gap alone doesn’t answer that. I can record the question in my personal test library and attach a local .NET test report to document what I observed.

![Illustrated authorization test coverage summary for a synthetic controller action](screenshots/authorization-test-coverage.png)

## Build test helpers in local chat

I use **Local chat** to review findings and plan penetration tests for my own deployments, with Ollama running on my Mac. I start from an attacker’s perspective: what can someone outside the application observe, and which assumptions about access or input are worth testing?

In **Chat 2**, I can build and adapt small local test tools as the review unfolds. If a check raises a new question, I can change the tool to capture a different response detail or compare what a signed-out visitor sees with what an authorised user sees. That helps me investigate information the interface doesn’t surface directly but an attacker could still observe.

I review proposed changes before applying them, run the tools manually on systems I own or have permission to test, and turn confirmed issues into fixes and regression tests.

Chat 2 previews proposed file changes as a diff. I choose **Apply** or **Discard** and run the checks separately.

![Chat 2 previewing a scripted example checklist in a disposable project, with Apply and Discard visible](screenshots/local-chat.png)

## Compare source snapshots

I choose the **Baseline folder** and, when I have one, a **Candidate folder**. **Compare files only** opens the changes without a model. **Review changes** compares the folders and reviews changed and related files with my selected local Ollama model. For a single folder, I can list the files and review just the ones I select.

![Redesigned Source Release Review window showing the baseline-to-candidate diff for ReleaseNotes.cs](screenshots/snapshot-diff.png)

The demo candidate changes how a release title is formatted. I can filter the file list by path or change type, and open either archived original. The comparison also groups a uniquely matched, byte-identical move under both paths. When reviewing a public GitHub project, I can import two revisions from **Source options** and compare snapshots pinned to their commit IDs.

## Review findings at the source

In **Review results**, I check the cited line before deciding what to do. I can open it in the saved snapshot, run a focused local recheck, mark a false positive, or confirm a fix. **Continue review** resumes a saved review, and **Export review packet** saves the evidence and decisions as text and JSON.

![Review results showing a cited candidate finding and the quoted source in ReleaseNotes.cs](screenshots/review-results.png)

The screenshot uses a scripted finding about the demo's missing-title fallback. The app checked the quote against the candidate snapshot. On my own releases, I can carry a finding forward and link a regression-test assertion so the next review shows whether that assertion is still present in source. Execution status comes from the test runner.

## Check dependency changes

**Packages → Changes since A** shows which npm and NuGet dependencies changed and where each version came from. This comparison works offline. I can also check eligible public versions in both snapshots and look for advisories that apply only to the candidate, when there is enough baseline evidence.

![Offline dependency comparison showing an added package, a removed package, and both versions of is-number](screenshots/package-comparison.png)

The demo candidate upgrades `is-number`, adds `kleur`, and removes `once`.

## Trace deployment evidence back to code

I use **Quick visit** to capture what a fresh Chromium session sees, then search **Visit evidence** for the response, header, or browser event I want to inspect. For a multi-step flow, I use **Guided visit**. I pick a label such as **Sign in** or **Save** and click **Mark step** just before taking that action. When I click **Finish**, the saved report groups the captured requests and browser observations by step, so I can see what happened when I clicked Save. Both workflows save the evidence locally for later review.

![Redesigned Website inspection tab filtered to a response header from the loopback demo](screenshots/website-inspection.png)

![Active guided visit with the Save step marked and the Mark step and Finish buttons visible](screenshots/guided-visit.png)

With **Link source snapshot**, I can ask where a captured setting appears in my code or whether it changed between snapshots. In the demo, Chromium saw `X-Frame-Options: SAMEORIGIN` on a disposable page running on the same Mac. The answer cites that response and compares the declarations in `deploy/nginx.conf` on both sides. I can open the cited line directly from **Supporting evidence**.

![Website evidence answer comparing the observed header with baseline and candidate source citations](screenshots/linked-website-evidence.png)

The source link records the snapshot I selected. The captured response shows what the browser received. Supported rechecks can compare the deployed result with a saved visit.

<details>
<summary>Running the app from an existing checkout</summary>

On macOS, open **Launch Source Release Review.command** or run `python3 app.py`. The app requires Python 3.9 or later with Tkinter and SQLite JSON support. For model-assisted source review, choose an installed Ollama model in **Review settings**.

Website inspection uses an optional Playwright environment alongside `app.py`.

```sh
python3 -m venv .website-inspection
.website-inspection/bin/python -m pip install playwright==1.60.0 tldextract==5.3.0
.website-inspection/bin/python -m playwright install --only-shell chromium
```

For **Guided visit**, also run `.website-inspection/bin/python -m playwright install chromium`.

</details>
