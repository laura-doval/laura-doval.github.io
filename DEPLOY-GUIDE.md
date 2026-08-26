# Putting the site online — step by step

No command line, no software to install. Everything below happens in your
browser, by clicking and dragging.

Read this once before starting. Total time is about 40 minutes of clicking,
plus a wait of up to a day for the security certificate.

**A caution about timing.** Steps 1–6 are safe and reversible; nothing about
your current website changes. Step 7 is the switch, and step 9 is permanent.
Do steps 1–6 whenever. Do step 7 at least two days before your Squarespace
renewal date, because the certificate in step 8 can take up to 24 hours.

---

## Before you start: get the files ready

1. Download `laura-doval-site.zip` and double-click it. You'll get a folder
   called **site**.
2. Open it. You should see these items:

   ```
   _config.yml     _data      _includes    _layouts
   assets          files      img          CNAME
   index.html      research.html           teaching.html
   coldcall.html   README.md
   ```

3. **Add your PDFs now, before uploading.** Inside **site** there is a folder
   called **files** with three folders inside it. Copy your PDFs in, keeping
   the names exactly as they already are — no renaming.

   Into **files → syllabi** (4 files):

   `syllabus.pdf` · `ss205a_syllabus.pdf` · `ss211a.pdf` · `ec131syllabus.pdf`

   Into **files → papers** (4 files):

   `vpvot07_22_25.pdf` · `vot02_21_24.pdf` · `pwrevisionfinal.pdf` ·
   `chapter05_31_25.pdf`

   Into **files → slides** (8 files):

   `cmd-slides-ucsb.pdf` · `dsm-slides.pdf` · `ip-slides.pdf` ·
   `mr-toic-12_11_22.pdf` · `rplc-gerzensee-2_0.pdf` · `pb_slides_cmi.pdf` ·
   `sidparisworkshop.pdf` · `sidcontributiongame.pdf`

   That's 16 files. Just drag them in — the site already refers to them by
   these names. If you skip one, that single button on the site leads to a
   "404" page and nothing else breaks; you can add it later.

---

## Step 1 — Create the repository

1. Go to **github.com** and sign in as `laura-doval`.
2. Top right, click the **+** icon → **New repository**.
3. **Repository name:** type exactly

   ```
   laura-doval.github.io
   ```

   This exact name matters. It tells GitHub to serve the site from the top
   level. Any other name puts it in a subfolder and the site will load without
   any styling.
4. Set it to **Public**. (Private repositories can't publish a free website.)
5. Leave every checkbox unticked — no README, no .gitignore, no license.
6. Click **Create repository**.

---

## Step 2 — Upload the files

You'll land on a page with setup instructions. Ignore all of it.

1. Find the line that reads *"uploading an existing file"* and click that link.
   (If you can't see it, go to
   `https://github.com/laura-doval/laura-doval.github.io/upload/main`.)
2. Open your **site** folder in a separate window.
3. Select **everything inside** the site folder — on a Mac, click into the
   folder and press ⌘A. Drag that selection onto the GitHub upload area.

   > **This is the step people get wrong.** Drag the *contents* of the site
   > folder, not the site folder itself. If you see a folder named `site` in
   > the file list on GitHub afterwards, that's wrong — see Troubleshooting.

4. Wait for the uploads to finish. It may take a minute or two; the PDFs are
   the slow part.
5. Scroll to the bottom, leave the message box as it is, and click
   **Commit changes**.
6. You should now see your files listed: `_config.yml`, `_data`, `assets`,
   `files`, `img`, `index.html`, `research.html`, `teaching.html`, `CNAME`.

---

## Step 3 — Turn on the website

1. In your repository, click **Settings** (the tab along the top, far right).
2. In the left sidebar, click **Pages**.
3. Under **Build and deployment** → **Source**, choose **Deploy from a branch**.
4. Under **Branch**, choose **main** and folder **/ (root)**. Click **Save**.
5. Wait 2–3 minutes. GitHub is building the site.

---

## Step 4 — Check your work

Go to:

```
https://laura-doval.github.io
```

You should see your name in the serif font, your photo, the dusty red rule.
Click through to Research and check that the filter buttons work, a title
opens an abstract, and one or two PDF buttons open the right document.

**If the page looks like plain unstyled text**, stop and see Troubleshooting.
Do not continue to the DNS steps until this page looks right.

---

## Step 5 — Tell GitHub about your domain

1. Still in **Settings → Pages**.
2. Under **Custom domain**, type `laura-doval.com` and click **Save**.
3. GitHub will say the DNS check is in progress and show a warning. That's
   expected — you haven't changed DNS yet. Carry on.

---

## Step 6 — Find your DNS settings at Squarespace

1. Sign in at **squarespace.com**.
2. Go to the **Domains** area and click **laura-doval.com**.
3. Find **DNS** / **DNS Settings**.
4. **Before changing anything, screenshot this page.** If something goes wrong
   you'll want a record of what was there.

---

## Step 7 — Switch the DNS

This is the switch. Your site becomes unreachable for a few minutes to a few
hours while it propagates.

1. **Delete** the existing records that point at Squarespace's own servers:
   any **A** record whose Host is `@`, and any **CNAME** record whose Host is
   `www`.

   Leave alone anything to do with **email** — records of type `MX`, and `TXT`
   records containing things like `google-site-verification` or `v=spf1`.
   Deleting those would break your mail.

2. **Add** these five records, one at a time:

   | Type | Host | Value |
   |---|---|---|
   | A | @ | 185.199.108.153 |
   | A | @ | 185.199.109.153 |
   | A | @ | 185.199.110.153 |
   | A | @ | 185.199.111.153 |
   | CNAME | www | laura-doval.github.io |

   The CNAME value ends with a dot in some interfaces — `laura-doval.github.io.`
   Either form is fine.

   Those four IP addresses are GitHub's. They've been stable for years, but
   confirm them on the day at
   `https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site`

3. Save.

Now wait. Try `https://laura-doval.com` after 30 minutes. If it doesn't work,
try again in a few hours. Up to 48 hours is normal, though it's usually much
faster.

---

## Step 8 — Turn on HTTPS

Once `laura-doval.com` loads your new site:

1. Go back to **Settings → Pages** on GitHub.
2. The **Enforce HTTPS** checkbox should now be available. If it's greyed out
   and says a certificate is being provisioned, wait — this can take up to
   24 hours. Check back.
3. When you can, tick **Enforce HTTPS**.

Don't skip this. Without it, visitors get a "not secure" warning.

---

## Step 9 — Cancel Squarespace (last, and only when ready)

Only after `https://laura-doval.com` loads correctly, with the padlock:

1. In Squarespace, cancel the **website** subscription.
2. **Do not cancel the domain registration.** It's a separate item, and you
   need it — it's the only thing you're still paying for.

---

## Changing the site later

To fix a typo or add a paper: go to your repository, click into `_data`, click
`papers.yml`, click the **pencil** icon, edit, then **Commit changes** at the
bottom. The site rebuilds itself in about a minute.

To add a PDF: click into `files`, then the right folder, then **Add file →
Upload files**.

---

## Troubleshooting

**The page has no styling — black text on white, no fonts, no colours.**
Almost always the repository name or the folder structure. Check that the
repository is named exactly `laura-doval.github.io`, and that when you open
the repository you see `index.html` right there in the list. If instead you
see a single folder called `site`, click into it, select all the files, and
move them up a level — or delete the repository and start again from Step 1,
being careful to drag the *contents* of the site folder.

**404 on the whole site.** Settings → Pages: confirm Source is "Deploy from a
branch", branch `main`, folder `/ (root)`. Wait three minutes and refresh.

**One PDF button gives a 404.** That file wasn't uploaded, or its name doesn't
match. Names are case-sensitive: `IO-Topics.pdf` is not `io-topics.pdf`.

**Squarespace won't let me delete a record.** Some registrars lock the default
records. Look for a "use custom DNS" or "advanced" toggle first.

**laura-doval.com shows the old Squarespace site.** DNS hasn't propagated, or
your browser cached it. Try a private window, or your phone on cellular data.

**GitHub says "domain does not resolve to the GitHub Pages server".**
Normal in the gap between Step 5 and Step 7 finishing. If it persists more than
a day after the DNS change, re-check the four A records for typos.

---

## If you get stuck

Tell me which step number, what you clicked, and what you saw — paste the
error text. Nothing in steps 1–6 can damage anything, and step 7 is reversible
by putting the old records back from your screenshot.
