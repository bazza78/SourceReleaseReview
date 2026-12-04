# Source Release Review

**A macOS desktop app for comparing source releases, reviewing dependencies, and inspecting what a browser observes on a website.**

I use Source Release Review to test my own software and deployments. It lets me compare a release candidate with the previous version, check dependency changes, and revisit open findings. After deployment, I can inspect what Chromium sees and recheck supported findings against a saved visit.

Start with a folder you want to inventory. Add a second folder to review a release candidate. Source analysis and saved runs live on your Mac, and AI-assisted review uses an installed Ollama model.

[Compare releases](#compare-releases) · [Carry findings forward](#carry-findings-forward) · [Check dependencies](#check-dependencies) · [Inspect a website](#inspect-a-website) · [Run the app](#run-the-app)

## Compare releases

Select a baseline and candidate folder, then click **Analyse**. For a public GitHub repository, **Compare revisions** takes two branches, tags, or commit IDs, resolves each to an exact commit, and imports both as local snapshots. The app starts the comparison and keeps the snapshots available for reopening the run.

![File Preview in Source Release Review showing a release-notes JavaScript diff between two synthetic snapshots](screenshots/snapshot-diff.png)

In the screenshot above, snapshot B updates the version and release summary in `src/release-notes.js`. In **Files**, use **Path** and the change-type filter to narrow the list. A **Moved** row records both paths when one deleted file and one added file have uniquely matching contents. Search by either path or open the archived original from either side.

![Files tab filtered to Moved, showing lib/format.js moving to src/format.js](screenshots/moved-files.png)

- **Big Hunt** sends bounded source excerpts to your installed model and checks its citations against the saved snapshot. Scope the review to related files or the whole snapshot. Resume a saved queue if interrupted.
- **Review results** lets you jump to the cited line, dismiss a false positive, confirm a fix, or recheck a finding with related source. The local source index helps connect common C# registrations, implementation types, and configuration keys.
- **Deep Hunt** creates a local packet with `REVIEW.txt` and `review.json`. It records decisions, shows whether cited code was introduced, already present, or removed, and can retain both citation locations when evidence moves with a file.
- **Check GitHub** looks up the tip of a public repository branch and opens a ZIP pinned to that commit. The saved revision can be associated with a snapshot.

### Check what changed in endpoint access

**Endpoint authorization changes** compares access declarations for supported literal ASP.NET Core controller routes. In this example, the release candidate switches the policy declared on a draft release-notes endpoint from `Makers` to `ReleaseEditors`. The app cites both snapshots and lets me open the exact line before deciding what to verify in the deployed build.

![Endpoint authorization comparison showing baseline and candidate citations and highlighting the candidate's ReleaseEditors policy](screenshots/endpoint-authorization.png)

### Carry findings forward

Choose **Follow up next release** on a finding to add it to the project’s local follow-up list. In a later run for the same project, **Project follow-ups** shows the original citation and what the app found in the current snapshot. After reviewing both, use **Record outcome** to close the item or **Reopen** to bring it back for another release.

When a finding has a regression test, **Link regression test** records the assertion line and what it checks. A later comparison shows whether the linked assertion is still present in the candidate source. Test execution status comes from the test runner.

## Check dependencies

**Package checks** reads npm and NuGet manifests and lockfiles. List dependencies from the snapshot offline, or check confirmed public packages against npm and NuGet.org for advisories, publisher warnings, and newer versions. Results link back to the declaration and show where checks were incomplete.

In a two-snapshot run, **Changes since A** compares dependency versions offline and shows the source evidence on both sides. In this example, `is-number` is upgraded, `kleur` is added, and `once` is removed.

![Changes since A showing npm versions in the baseline and candidate, with evidence for the is-number upgrade](screenshots/package-comparison.png)

Use **Check advisories in A and B** to compare advisories for eligible public versions. A result is marked **Candidate only** when baseline evidence supports that conclusion. The view shows whether each side was checked and reports coverage gaps.

### Registry results for one snapshot

![Package Checks tab showing two public npm packages, the selected version, and dependency evidence for Lodash](screenshots/package-checks.png)

The demo candidate declares Lodash and is-number. The registry check lists the two detected versions and shows the evidence and published advisories for the selected package. Registry results can change over time.

## Inspect a website

**Quick visit** opens a fresh Chromium session and records evidence from one signed-out visit. Review captured network activity, security headers, browser diagnostics, cookies, and storage. The app groups observations and flags items that need manual confirmation. You can reopen saved reports and ask an installed Ollama model to summarise the evidence.

![Website Inspection tab showing the response evidence for a preference cookie on a test page served on loopback](screenshots/website-inspection.png)

The screenshot comes from a disposable website running at `127.0.0.1` on the same Mac. The inspector saved the response evidence for missing headers and a harmless preference cookie declared without `HttpOnly`. The address is local to the machine running the demo.

<details>
<summary>See the local Ollama assessment of the same visit</summary>

![Local AI assessment of the demo visit generated with Gemma 4 through Ollama](screenshots/local-ai-assessment.png)

The assessment summarises the saved visit. Select a concern in the app to inspect the browser observations that support it.

</details>

- **Browse and inspect** lets you mark steps as you manually move through your own site, so observations have context.
- **Track test value** uses a generated dummy email to show where a test value appears in requests or browser storage during a guided visit.
- **Recheck after deployment** compares supported findings with a saved visit. With a build inventory, you can match JavaScript asset hashes to exact package versions and link the package-check report.

## Run the app

This repository contains the walkthrough and screenshots. From an application checkout on macOS, double-click **Launch Source Release Review.command**, or run:

```sh
python3 app.py
```

The app requires Python 3.9+ with Tkinter and SQLite JSON support. For AI-assisted review, install an Ollama model locally and choose it using **Find installed models**.

For website inspection, set up the browser environment alongside `app.py`:

```sh
python3 -m venv .website-inspection
.website-inspection/bin/python -m pip install playwright==1.60.0 tldextract==5.3.0
.website-inspection/bin/python -m playwright install --only-shell chromium
```

For **Browse and inspect**, also run `.website-inspection/bin/python -m playwright install chromium`.

### Try a loopback visit

Run this in a terminal, then open **Inspect website → Quick visit** and enter `http://127.0.0.1:8000/`. Press Ctrl+C in the terminal when you finish.

```sh
python3 - <<'PY'
from http.server import BaseHTTPRequestHandler, HTTPServer

class DemoPage(BaseHTTPRequestHandler):
    def do_GET(self):
        self.send_response(200)
        self.send_header("Content-Type", "text/html; charset=utf-8")
        self.send_header("Set-Cookie", "demo_theme=light; SameSite=Lax; Path=/")
        self.end_headers()
        self.wfile.write(b"<!doctype html><title>Release demo</title><h1>Release demo</h1>")

HTTPServer(("127.0.0.1", 8000), DemoPage).serve_forever()
PY
```

Look under **Needs manual confirmation** for the preference cookie and the header checks. Open an item to see the evidence that led to the finding.
