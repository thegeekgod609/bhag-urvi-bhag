# Bhag Urvi Bhag

A static running journal built from a Strava data export. Plain HTML, CSS and JS in a single file, no build step.

## Publish with GitHub Pages
1. Create a repository (for example `bhag-urvi-bhag`) and push these files to the `main` branch.
2. In the repository go to Settings, then Pages. Under "Build and deployment" choose "Deploy from a branch", branch `main`, folder `/ (root)`.
3. After a minute the site is live at `https://<your-username>.github.io/<repository-name>/`.

## Things you will want to edit (all inside `index.html`)
- `NEXT`: the next race (name, date and time, label) that drives the countdown.
- `START`: the date the Dashboard and Training diaries start counting from (26 November 2025).
- `PICKS`: the Strava activity ids shown in the Running Journey.
- `ENTRIES` and `PHOTOS`: hand-written journey entries and photo captions.
- `TAGS`: the one-line comments under individual run cards.

## Privacy notes
- Photos were re-encoded so their location metadata is removed.
- Route outlines are shown only for races, never for everyday runs.
- GitHub Pages sites on the free plan come from public repositories, so the page source, including the embedded photos, is readable by anyone.
