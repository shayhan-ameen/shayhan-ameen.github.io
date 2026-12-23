# Website maintenance guide: shayhan-ameen.github.io

This file explains exactly how the site is built and what to change for each kind of update.
It is written so that any person or AI assistant (for example a new Claude session) can
make updates from scratch. Give the assistant this file and the repo, and answer the
questions in Section 6.

Site: https://shayhan-ameen.github.io
Repo: https://github.com/shayhan-ameen/shayhan-ameen.github.io (branch `master`)
Stack: Jekyll + AcademicPages template (Minimal Mistakes). GitHub Pages rebuilds the site
automatically 1 to 2 minutes after every push to `master`. No build step is needed locally.

---

## 1. File map (what lives where)

| What you see on the site | File to edit |
|---|---|
| Everything on the home page: bio, Research Interests, News, Selected Publications, Research Projects, Experience, Education, Honors, Teaching, Service, Skills, "Last updated" | `_pages/about.md` |
| Sidebar: name, bio line, location, email, Google Scholar, LinkedIn, GitHub, ORCID, (ResearchGate, commented out) | `_config.yml`, block `author:` (around lines 80 to 110) |
| Site title and SEO description | `_config.yml`, lines `title:` and `description:` near the top |
| Top menu (Publications, CV) | `_data/navigation.yml` |
| CV page (embeds the PDF) | `_pages/cv.md` |
| The CV PDF itself | `files/cv.pdf` (replace the file, keep the name) |
| Profile photo | `images/profile.png` (replace the file, keep the name; square crop works best) |
| Publication thumbnails | `images/pubs/` (`taffc.gif`, `kbs.png`, `scirep.png`, `access.png`, `sivp.gif`) |
| Fonts, colors, badges, publication card layout, justified text | `assets/css/main.scss`, the block after `/* ---- Custom styling` at the bottom |
| Base font size per screen width (16 / 15 / 15 / 17 px) | `_sass/_reset.scss`, the `html {` block |
| Link colors (green #0E710E) and font families | `_sass/_variables.scss`, lines `$serif`, `$sans-serif`, `$link-color*` |
| Google Fonts link and stylesheet cache-busting | `_includes/head.html` |

Do not edit anything under `_site/` (it is generated) and do not edit `_includes/`,
`_layouts/`, or `_sass/` for content changes.

Style conventions already in place:
- Fonts: Roboto (body, weight 300), Roboto Slab is not used.
- Links: green `#0E710E`, no underline, underline on hover.
- Venue names in publications: dark red `.venue` / `.pub-tag`.
- Journal badges: `<span class="if-badge">IF 11.3 &middot; Q1</span>`.
- Text is justified except the News block (`p.news`) and the publication cards.
- No em dashes anywhere; use commas or "to".

---

## 2. How to make a change (three options)

A. GitHub web editor (simplest): open the file on github.com, click the pencil, edit,
   "Commit changes". Wait 1 to 2 minutes, reload the site.

B. Locally: `git clone https://github.com/shayhan-ameen/shayhan-ameen.github.io`,
   edit, `git add -A && git commit -m "message" && git push`.

C. With an AI assistant that has GitHub access: attach the repo, tell it which section
   of this guide applies, let it edit and push. If its push is refused, install the
   assistant's GitHub App on the `shayhan-ameen` account and grant it this repo.

After any style or image change, reload once; the site already appends a version
query to `main.css` and to the thumbnail images so caching is not a problem.

---

## 3. Recurring updates: exact instructions

### 3.1 Add a news item
File: `_pages/about.md`, section `## News`, inside `<p class="news">`.
Add one line at the TOP of the list (newest first), in this exact format:

```
<strong>Mon YYYY</strong> One sentence, under about 100 characters, venue in <span class="accent">...</span>.<br>
```

Keep each item to one line on a laptop screen. Move items older than about two years into
the `<details class="old-news">` block below (same line format).

### 3.2 Add a paper to Selected Publications
File: `_pages/about.md`, section `## Selected Publications`, inside `<div class="pub-list">`.
Copy one existing `<div class="pub"> ... </div>` block and change:
1. `pub-tag` text: short venue name (for example `IEEE TAFFC`, `KBS`, `CVPR`).
2. `img src`: `/images/pubs/<name>.png?v={{ site.time | date: "%s" }}` (or `.gif`).
   Put the image in `images/pubs/`, 600 x 400 px, white background, under 500 KB.
   Crop a key figure from the paper; avoid dataset face images where possible.
3. `pub-title`: the paper title.
4. Authors: full names, with `<span class="pub-me">Shayhan Ameen Chowdhury</span>` for yourself.
5. `pub-venue`: journal or conference in full, then volume, pages, year.
6. `if-badge`: `IF x.x &middot; Qn` (take IF and quartile from Google Scholar / JCR). For a
   conference, use the rank instead, for example `CORE A*` or `CCF A`, or remove the badge.
7. PAPER button: `https://doi.org/<DOI>`.
8. BIB button and `<pre class="pub-bib" id="bibN">`: use a new unique id (`bib5`, `bib6`, ...)
   in BOTH the `onclick` and the `<pre id=...>`; paste the BibTeX inside the `<pre>`.
Order: newest first, or by importance. Keep the list to about 5 to 7 papers; the full list
is on Google Scholar (link at the end of the section).

### 3.3 Update the CV
Replace `files/cv.pdf` with the new PDF (same file name). Then check that `_pages/about.md`
still agrees with the CV: publications, awards, reviewer list, project roles, dates.
Note: the CV currently includes phone numbers (yours and the referees'). It is publicly
downloadable; remove them from the PDF if that is not wanted.

### 3.4 Change email, location, or sidebar links
File: `_config.yml`, block `author:`.
- `email`: currently `shayhan@khu.ac.kr`.
- `location`: currently `Suwon, South Korea`.
- `bio`: currently `PhD Candidate, Data and Knowledge Engineering Lab, Kyung Hee University`.
- `linkedin`: `shayhan-ameen` (only the slug after linkedin.com/in/).
- `googlescholar`, `orcid`, `github`: full URL or handle as already set.
- `researchgate`: commented out; remove the `#` to show it again.
Also update the same facts in `_pages/about.md` first paragraph and in `_config.yml`
`description:`.

### 3.5 Change the profile photo
Replace `images/profile.png`. Use a square image (for example 600 x 600 px). The CSS
gives it slightly rounded corners (`.author__avatar img { border-radius: 6px; }`).

### 3.6 Add or remove a section
File: `_pages/about.md`. Sections are `## Heading` lines. Lists use `<ul class="pubs">`
(spaced entries) or `<ul class="plain">` (compact). The Publications menu link points to
the anchor `/#selected-publications`; if you rename that heading, update
`_data/navigation.yml`.

### 3.7 Change the "Last updated" line
Last line of `_pages/about.md`: `Last updated: Month YYYY`. Update it with every content change.

---

## 4. Big update when the postdoc starts (March 2027)

Do all of these together:
1. `_config.yml`: `author.bio` -> new title and lab (for example
   `Postdoctoral Researcher, <Lab>, <Institution>`); `location`; `email`; `description`.
2. `_pages/about.md` first paragraph: replace "I am a Ph.D. candidate ... expect to graduate
   in February 2027" with the new position, institution, advisor or PI (with link), and
   start month. Keep one sentence about the PhD (KHU, Prof. Young-Koo Lee, Feb 2027).
3. `## Experience`: add the postdoc entry at the top; change the KHU entry to
   `Mar. 2022 - Feb. 2027`.
4. `## Education`: change `Mar. 2022 - Feb. 2027 (expected)` to `Mar. 2022 - Feb. 2027`.
5. `## News`: add `Mar 2027 Started as a Postdoctoral Researcher at ...` and
   `Feb 2027 Defended my Ph.D. dissertation ...` (with the real dates).
6. `## Research Interests`: revise if the new position shifts the focus.
7. `files/cv.pdf`: upload the new CV.
8. Google Scholar citation numbers in the CV and anywhere on the page.
9. Remove or update any sentence that says "available from March 2027" (already removed).

---

## 5. Known open items (as of 23 Dec 2026)

- TAFFC GIF (`images/pubs/taffc.gif`): the emotion labels (Happiness, Sadness, Anger,
  Disgust, Surprise, Fear) follow the order the paper's text discusses Fig. 9. Verify
  against the original figure; regenerate if a column is mislabeled.
- TAFFC and SIVP thumbnails show faces from expression datasets (CASME II, SAMM, AFEW,
  CAS(ME)3). Dataset licenses often restrict redistribution of face images outside the
  paper. If in doubt, replace with an architecture crop (the earlier `taffc.png` used the
  two-stream block from Fig. 1).
- Only KBS, Scientific Reports, and IEEE Access have static thumbnails; TAFFC and SIVP are
  animated. Decide whether to animate the other three.
- IEEE Xplore page URLs for the TAFFC and IEEE Access papers are not on the page (HTML
  buttons were removed). Only the DOI links are used.
- Google Scholar stats on the CV say "October 2026". Refresh when the CV is updated.
- `_config.yml` still contains template leftovers (analytics, comments, staticman) that
  are unused; harmless.
- The old template collections (`_talks`, `_teaching`, `_portfolio`, `_posts`) still exist
  but are not linked. They can be deleted.

---

## 6. Questions to answer before the next update

Give these answers to whoever updates the site (copy, fill in, paste):

1. New email address to show in the sidebar (currently shayhan@khu.ac.kr): ____
2. Keep the Gmail address anywhere on the site? (currently not shown) yes / no
3. New location line (currently "Suwon, South Korea"): ____
4. New position title and institution (for the sidebar bio and first paragraph): ____
5. New lab or group name and its URL: ____
6. New PI or supervisor name and URL: ____
7. Postdoc start month: ____  PhD defense date: ____
8. Fellowship to mention (InnoCORE: start date, funder wording to use): ____
9. New papers to add (title, venue, year, DOI, IF, quartile, which figure for the thumbnail): ____
10. News items to add, with month: ____
11. Papers to remove from Selected Publications, if any: ____
12. New CV PDF attached? yes / no. Remove phone numbers from it? yes / no
13. Correct emotion order for the six columns of TAFFC Fig. 9 (left to right): ____
14. Keep dataset face images in the thumbnails? yes / no
15. Updated Google Scholar numbers (citations, h-index, i10): ____
16. New reviewer or service roles to add: ____
17. Awards or nominations to add, with year: ____
18. Anything to remove from the IIUC teaching or supervision lists? ____
19. LinkedIn slug still `shayhan-ameen`? yes / no
20. Should ResearchGate be shown again? yes / no

---

## 7. Quick checklist after every change

- [ ] Reloaded the live site and the change is visible.
- [ ] No em dashes in new text.
- [ ] News item fits on one line.
- [ ] New publication has a unique `bibN` id and a working PAPER link.
- [ ] "Last updated" line changed.
- [ ] `_pages/about.md` still matches `files/cv.pdf`.
