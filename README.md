# Free Resume Builder — GitHub Pages site

A free, single-tool site: type your details, watch your resume update live,
pick a template, and print it or save it as a PDF.

## Files
- `index.html` — home page introducing the free resume builder and how it works
- `styles.css` — shared stylesheet (matches the Free US Calculators look: dark navy header, system-ui font, #f8fafc background, 760px main), plus resume preview templates and print CSS
- `resume-builder.html` — the tool: form + live preview, Modern and Classic templates, Print / Save as PDF button
- `README.md` — this file

## The tool
- **Form fields:** full name, job title, email, phone, city/state, professional summary, work experience (3 job slots to start, "Add another job" up to 6 — each with job title, company, dates, 2 bullet points), education (school, degree, year), skills (comma-separated).
- **Live preview:** updates on every keystroke (`input` events) — no submit button. Empty fields show friendly placeholder text, never blank or "undefined".
- **Templates:**
  - *Modern* — clean sans-serif, blue accent, large bold name, skills as pill tags.
  - *Classic* — serif headings, centered name and contact line, traditional single-column layout, ATS-friendly (no tables, no graphics in the text).
- **Print / Save as PDF:** button calls `window.print()`. Print CSS (`@media print` in `styles.css`) hides the header, form, template switcher, buttons, and footer, and shows only the resume preview, cleanly formatted.

## Privacy
Plain static HTML + CSS + JavaScript. No build step, no server, no tracking,
no sign-up, no user data stored or sent anywhere. Your information never
leaves your browser.

## How to publish (only after Aria approves — local files only for now)
1. Upload all files in this folder to the root of a GitHub Pages repository
   (or the root of any static host).
2. Open `index.html` — no build step needed. To preview locally, open
   `index.html` in a browser or run a local server, e.g.
   `python3 -m http.server` from inside this folder.

## Notes
- Sample placeholder text in the form (e.g. "Jordan Smith") is placeholder
  only — no fake person is presented as real.
- The resume preview uses its own fonts/colors inside the preview area;
  the rest of the site matches the Free US Calculators design.
