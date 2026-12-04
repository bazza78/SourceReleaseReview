# Source Release Review

**A macOS desktop app for comparing source releases, reviewing dependencies, and inspecting what a browser observes on a website.**

Start with a folder you want to inventory. Add a second folder to review a release candidate. Source analysis and saved runs live on your Mac, and AI-assisted review uses an installed Ollama model.

[Compare releases](#compare-releases) · [Check dependencies](#check-dependencies) · [Inspect a website](#inspect-a-website) · [Run the app](#run-the-app)

## Compare releases

Select a baseline and candidate, then click **Analyse**. The file list shows additions, changes, and removals. Open a change to see its unified diff and the references to both archived originals.

![File Preview in Source Release Review showing a release-notes JavaScript diff between two synthetic snapshots](screenshots/snapshot-diff.png)

In this example, snapshot B updates the version and release summary in `src/release-notes.js`. The same comparison run can review dependencies in B and keep the results alongside the diff.

- **Big Hunt** sends bounded source excerpts to your installed model and checks its citations against the saved snapshot. Scope the review to related files or the whole snapshot. Resume a saved queue if interrupted.
- **Review results** lets you jump to the cited line, dismiss a false positive, confirm a fix, or recheck a finding with related source. The local source index helps connect common C# registrations, implementation types, and configuration keys.
- **Deep Hunt** creates a local packet with `REVIEW.txt` and `review.json`. It records decisions and can show whether cited code was introduced, already present, or removed in the candidate.
- **Check GitHub** looks up the tip of a public repository branch and opens a ZIP pinned to that commit. The saved revision can be associated with a snapshot.

## Check dependencies

**Package checks** reads npm and NuGet manifests and lockfiles. List dependencies from the snapshot offline, or check confirmed public packages against npm and NuGet.org for advisories, publisher warnings, and newer versions. Results link back to the declaration and show where checks were incomplete.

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
