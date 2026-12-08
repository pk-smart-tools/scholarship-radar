# Scholarship Radar

Scholarships, exchanges and internships for Pakistani students, matched to your profile, sorted by deadline, and re-checked by a robot every week.

## What it does
- You enter your level, field, CGPA, age and work experience. Nothing leaves your device.
- It shows what you can apply for, what you cannot, and the exact reason for each.
- Deadlines count down in days, with a checklist of documents and an "add to calendar" button.
- Every date says how sure it is (Announced, Reported, Expected, Not open yet) and where it came from.
- Every Monday a GitHub job opens each official page and flags pages that changed, so you know when to re-check a deadline.

## Use it
Open https://pk-smart-tools.github.io/scholarship-radar/ on any phone or laptop. It can be installed as an app: tap "Install app" (Android and laptops) or use Safari's Share › Add to Home Screen (iPhone).

## Files
- `index.html`: the website
- `opportunities.json`: the list of opportunities, with rules, documents and sources
- `status.json`: written by the weekly robot
- `.github/workflows/weekly-check.yml`: the weekly robot
- `manifest.webmanifest`, `sw.js`, `icon-192.png`, `icon-512.png`: make it installable as an app
- `serve.ps1`: optional local web server (http://localhost:8770)
- `MISTAKES.md`: what went wrong and how it was caught

## Adding an opportunity
Add an entry to `opportunities.json` with an official link, a source for the date, and an honest status.
