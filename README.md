# Aziron UI mockups

Static HTML mockups of the Aziron studio app. Open `index.html` for a list of every page.

## How the files are organised

- One folder per feature (`dashboard/`, `agents/`, `harness/`, `invoice/`, …), one HTML file per page.
- Every HTML file is standalone: its Tailwind config, light/dark theme tokens, component classes, sidebar, header and scripts are all inside that file. Editing one page never affects another.
- `assets/` holds the only shared files: logo, wordmarks, favicons.
- `_template/page.html` is the blank shell. Copy it to start a new page.

## Editing a page

- Page content sits between the `PAGE CONTENT STARTS` and `PAGE CONTENT ENDS` comments.
- `data-nav-active` on `<body>` picks the highlighted sidebar entry (it matches a `data-nav` value on a sidebar link, e.g. `harness/requests`).
- Icons are lucide: `<i data-lucide="icon-name" class="h-4 w-4"></i>`.
- Tabs: `data-tabs` on the wrapper, `data-tab="x"` on triggers, `data-tab-panel="x"` on panels.
- Show/hide (dialogs, menus, sheets): `data-toggle="#element-id"` on the button.
- The sidebar is repeated in every file by design. A menu change has to be made in each file.

## Viewing

Open any file in a browser, or serve the folder:

```bash
python3 -m http.server 8765
```

Pages need an internet connection (Tailwind Play CDN, Google Fonts, lucide) and a recent browser (Chrome 119+, Safari 16.4+, Firefox 128+).

## Notes

- All names, emails, amounts, keys and records are invented sample data.
- Charts, the flow canvas, code editors and Canvas Studio are static look-alikes.
- Light and dark themes are included; the brand colour themes and Japanese locale are not.
