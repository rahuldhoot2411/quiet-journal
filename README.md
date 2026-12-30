# Quiet Journal

A personal journal for connecting daily notes to longer-term goals. Record a lesson, rate your mood and set tomorrow's plan. At the end of the month, review what you learned alongside your writing streak and mood chart.

## Run locally

From this folder, run

```sh
python -m http.server 8000 --bind 127.0.0.1
```

Open [Quiet Journal](http://localhost:8000/quiet-journal.html) in a regular browser window. Create a password on first use. Return with the same browser profile and address to find your journal. Python serves the HTML file. All journal processing happens in the browser.

## Features

- Save one entry per date and link it to multiple goals.
- Browse a calendar or filter entries by keyword, tag, mood and date range.
- Review weekly reflections and generate rule-based monthly, yearly or custom recaps with a Canvas mood chart.
- Lock manually or after five minutes of inactivity. Export and restore encrypted JSON backups in Settings.

## Storage and privacy

The single HTML file contains the CSS and vanilla JavaScript. Web Crypto derives a key with PBKDF2-SHA-256 (600,000 iterations) and encrypts the journal with AES-256-GCM before saving it in IndexedDB. The theme preference also lives in localStorage.

Use **Save entry** and wait for confirmation before closing. Pending draft edits can be lost. Clearing site data can remove your journal. Keep backups outside the repository and remember the password used for each backup. Import replaces the local journal. There is no password recovery or cloud sync.

This personal project has no independent security audit. Locking hides the interface and drops the active key reference. Previously displayed text can remain in hidden page elements. Close the tab before handing over a shared device. Printed PDFs are outside the journal's encryption.

## Development

I defined the daily writing and review workflow, used the journal locally and reported an inactivity timer issue when switching fields. ChatGPT generated the initial implementation and helped revise the timer logic.
