# laura-doval.com

A plain Jekyll site. GitHub Pages builds it on push — there is nothing to
install and no build command to run.

## Pages

- `index.html` — the front page: name, position, CV/Scholar/Email, then the
  research list with filters.
- `teaching.html` — courses and syllabi.
- `about.html` — the bio and the photo with Pancho (`img/laura-and-pancho.jpg`).
- `cv.html` — the CV page, reached from the CV button (not in the menu).
- `research.html` — only sends the old `/research/` address to the front page.
- `coldcall.html` — the cold-call tool; unlisted.

## Adding or editing a paper

Everything in the research list on the front page comes from `_data/papers.yml`. One block per
paper. Copy an existing block, change the fields, commit. The filter counts,
the group it lands in, the buttons and the abstract toggle all follow from the
data — no HTML to touch.

A button only appears if its field exists, so a paper with no slides simply has
no Slides button rather than a dead link.

Coauthor names and homepages live once each in `_data/people.yml` and are
referenced by key. Vasiliki Skreta appears on five papers and her URL is typed
in one place.

Courses come from `_data/teaching.yml`. Your email, CV path and Scholar link
come from `_config.yml`.

The CV page (`/cv/`) takes positions, editorial roles, honors and talks from
`_data/cv.yml`. Its download button opens the Dropbox CV set as `cv` in
`_config.yml`.

## Files to drop in

Sixteen PDFs, under the names you already use. No renaming — just copy them in.

- `files/syllabi/` — `syllabus.pdf`, `ss205a_syllabus.pdf`, `ss211a.pdf`,
  `ec131-syllabus.pdf`
- `files/papers/` — `vp-vot-07.22.25.pdf`, `vot-02.21.24.pdf`,
  `pw-revision-final.pdf`, `chapter-05.31.25.pdf`
- `files/slides/` — `cmd-slides-ucsb.pdf`, `dsm-slides.pdf`, `ip-slides.pdf`,
  `mr-toic-12.11.22.pdf`, `rplc-gerzensee-2.0.pdf`, `pb_slides_cmi.pdf`,
  `sid-paris-workshop.pdf`, `sid-contribution-game.pdf`

Dropbox links end in `raw=1` rather than `dl=0`, so the PDF opens directly in
the browser instead of on Dropbox's preview page. When you paste a new Dropbox
link, change the `dl=0` at the end to `raw=1`.

The photo is already in place at `img/laura-doval.jpg`, and the social preview
card at `img/og.png`. The CV, Google Scholar link, and most paper PDFs point at
Dropbox or publisher URLs, so they need nothing from you.

If you ever rename a PDF, change the matching path in `_data/papers.yml` or
`_data/teaching.yml` — those are the only places the filenames appear.

## Deploying

**Name the repository `laura-doval.github.io`.** This matters: with that exact
name GitHub serves it as a user site at the root of the domain. Any other name
makes it a project site served from `/reponame/`, and every path in this site
(`/assets/css/site.css`, `/research/`, `/files/...`) is written from the root,
so the CSS would 404 and the pages would come up unstyled until the custom
domain was attached. With the right repo name you can check your work at
`https://laura-doval.github.io` before touching DNS.

1. Create `laura-doval.github.io` on GitHub, push these files, then
   Settings → Pages → Source: `main`, folder `/ (root)`.
2. Open `https://laura-doval.github.io` and confirm it renders with styling,
   the photo loads, the filters work, and a few PDF links resolve.
3. Settings → Pages → Custom domain → `laura-doval.com`, then Save. The `CNAME`
   file in this repo already contains that value.
4. Squarespace **domains** dashboard → DNS settings. Remove the existing A and
   CNAME records pointing at Squarespace, then add:

   | Type | Host | Value |
   |---|---|---|
   | A | @ | 185.199.108.153 |
   | A | @ | 185.199.109.153 |
   | A | @ | 185.199.110.153 |
   | A | @ | 185.199.111.153 |
   | CNAME | www | laura-doval.github.io |

   Check those four IPs against GitHub's Pages documentation on the day —
   they have been stable for years but they are GitHub's to change.
5. Wait for propagation, then tick **Enforce HTTPS** in Settings → Pages once
   the certificate has been issued. Give this a day; the certificate cannot be
   requested until DNS resolves to GitHub.
6. Only once `https://laura-doval.com` loads correctly, cancel the Squarespace
   **website** subscription. The domain registration is a separate line item
   and must stay active.
7. `coldcall.html` deploys at `/coldcall.html`. It carries `noindex, nofollow`
   and is not linked from the nav. Bookmark it on laptop and phone using the
   page's *Copy bookmark link* button.

## Local preview (optional)

Not required — GitHub builds the site. If you ever want it:
`gem install bundler jekyll && jekyll serve`
