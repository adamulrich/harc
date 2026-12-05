# HARC Website Codex Handoff

## Project overview

This repository contains the static website for the Highline Amateur Radio Club (HARC), serving the Burien, SeaTac, Des Moines, Normandy Park, and North Highline areas.

- Repository root: `D:\repo\harc`
- Website root: `D:\repo\harc\website`
- Technology: static HTML, CSS, JavaScript, jQuery, and local image/document assets
- No build step or package manager is required

## Run locally

From the repository root, start a local HTTP server:

```powershell
py -m http.server 5502 --directory website
```

Then open:

```text
http://127.0.0.1:5502/index.html
```

Use an HTTP server rather than opening files with `file://`. Pages load `header.html`, `footer.html`, `banner.txt`, and `news.txt` dynamically, so browser security rules can block important behavior when using `file://`.

## Site structure

- `website/*.html` — individual pages
- `website/header.html` — shared header, navigation, date, social link, and current-menu logic
- `website/footer.html` — shared footer
- `website/styles/base.css` — base styles and the current visual system
- `website/styles/medium.css` — tablet and medium-width rules, including the horizontal navigation override
- `website/styles/large.css` — desktop rules
- `website/scripts/script.js` — banner/news loading and date/page helpers
- `website/scripts/weather.js` — weather widget behavior
- `website/banner.txt` — date-limited home-page notices
- `website/news.txt` — date-limited home-page news items
- `website/images/` — logos, activity photos, external graphics, and event assets

Most pages use jQuery to load the shared header and footer:

```html
<div data-load="header.html"></div>
<div data-load="footer.html"></div>
```

## Recent additions and maintenance notes

- `license.html` — license preparation resources, linked as **Get Licensed** in the main navigation.
- `silent-keys.html` — memorial page with native expandable `<details>` sections. Duplicate the details block when operator records are available. Keep entries in chronological order by death date, oldest first; place entries without a recorded death date at the end. Use consistent date language and formatting:
  - Summary: `Full Name — Callsign — Month D, YYYY`; use `Date of death not recorded` when the death date is unavailable.
  - Known birth and death dates: `<p><strong>Dates:</strong> Month D, YYYY – Month D, YYYY.</p>`.
  - Known death date only: `<p><strong>Date of death:</strong> Month D, YYYY.</p>`.
- `holiday-dinner.html` — temporary holiday dinner page using `images/activities/holiday/holiday-dinner-menu-2026.png`.
- `community-presentations.html` — includes the October 2026 Satellite Radio presentation by Gabe Emerson.
- `tools.html` — includes the Baofeng Web-Based Programmer link.
- `banner.txt` — currently contains the holiday dinner and WAS-250 notices.

## Banner system

Each line in `banner.txt` follows this format:

```text
MM/DD/YYYY,,<p>HTML message</p>
```

`script.js` displays a notice while the current date is less than or equal to the date in the line. The script now explicitly unhides the banner container when an active notice exists. Remove expired lines from `banner.txt` during routine maintenance.

Because the comparison uses midnight at the beginning of the listed date, use the day after the desired final display date when a notice should remain visible for an entire day.

Banner messages may contain HTML links, including `mailto:` and `tel:` links. Keep messages concise because multiple active notices are rendered together.

## Important caveats

- The supplied holiday image is named `holiday-dinner-menu-2026.png`, but the text printed inside the image says **Saturday Dec 5, 2025**. Verify and replace/correct the image before treating the event as a final 2026 announcement.
- The static site has no automated test suite. After edits, use `git diff --check` and inspect the affected page at mobile, tablet, and desktop widths.
- Do not remove the explicit `header nav ul.main-nav` rules in `medium.css` without checking the desktop navigation. A more general `header nav ul` rule sets column layout, so the responsive override is intentionally more specific and uses `!important`.
- Keep external links and user-supplied contact information scoped to the page where it is needed. Avoid adding personal information to shared templates unless it is intended to appear site-wide.
- The current visual refresh is CSS-only and intentionally preserves the existing HTML/page organization.

## Recommended workflow for future edits

1. Inspect the existing page and shared styles before changing markup.
2. Reuse the shared header/footer pattern and existing card classes.
3. For temporary notices, use `banner.txt` rather than hard-coding a banner into `index.html`.
4. Use semantic HTML such as `<details>`/`<summary>` for simple expandable content.
5. Run `git diff --check` after edits.
6. Preview through the local HTTP server at mobile, tablet, and desktop widths.
7. Confirm date-limited content and external links before publishing.
