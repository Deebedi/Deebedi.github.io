# Deepak Bedi — Engineering ePortfolio (ENGR 499)

A three-page static website: no build step, no backend, no API keys.

```text
engineering-portfolio/
  index.html          About Me
  capstone.html       Capstone Project (single continuous page)
  reflection.html     Reflection (300-word body)
  assets/
    css/styles.css    All styling
    images/           Original figures from the ISSC-I32 design brief (unchanged files)
  .nojekyll           Tells GitHub Pages to serve files as-is
  README.md
```

The Capstone figures are the original image files from the team report, copied without any editing. Clicking a figure opens the full-resolution file. The site uses no JavaScript. Fonts come from Google Fonts, and the site falls back to system fonts if they don't load.

---

## 1. Preview locally

Any static server will do. From inside the `engineering-portfolio` folder:

```bash
python3 -m http.server 8000
```

Then open <http://localhost:8000>. Opening `index.html` by double-clicking also works.

## 2. Add your photo (optional)

1. Save a portrait as `assets/images/headshot.jpg` (around 440 × 550 px).
2. In `index.html`, change `<div class="intro">` to `<div class="intro has-photo">`, then uncomment the `<img ...>` line just below the introduction. The introduction then switches to two columns, with the text on the left and the photo on the right.

## 3. Edit content

All text is plain HTML in the three page files. Search for the sentence you want to change and edit it in place. Colours, fonts and spacing are set as variables at the top of `assets/css/styles.css`.

**Reflection word count.** If you edit the reflection, recount the four paragraphs before submitting. Run this from the site folder:

```bash
python3 -c "import re,html;s=open('reflection.html').read();m=re.search(r'<main.*?</main>',s,re.S).group(0);print(sum(len(html.unescape(p).split()) for p in re.findall(r'<p>(.*?)</p>',m,re.S)))"
```

It should print `300`.

## 4. Update milestones and figures

- **Replacing a figure.** Put the new image in `assets/images/`, then update both the `href` and `src` in `capstone.html`, plus the `width`/`height` values, which should be the image's pixel size.
- **Progress.** Edit the Completed / In progress / Planned paragraphs under "Current progress and next steps". If the team makes a newer Gantt chart, replace `Figure_III_Project_Gantt_Chart.png` and update the date in its caption.
- **Measured results.** When you have real measurements, add them in a short new section with the test conditions. Only change a "Target" in Table 1 once it has actually been measured.

## 5. Deploy

### Option A: Netlify Drop (quickest, no account setup beyond sign-in)
1. Go to <https://app.netlify.com/drop>.
2. Drag the whole `engineering-portfolio` folder onto the page.
3. Netlify gives you a URL like `https://random-name.netlify.app`. You can rename it under **Site configuration → Change site name**.

### Option B: GitHub Pages
1. Create a new public repository, for example `engineering-portfolio`.
2. Upload the *contents* of this folder (so that `index.html` is at the repository root) and commit.
3. Open **Settings → Pages**, set **Source** to *Deploy from a branch*, and choose branch `main` and folder `/ (root)`. Save.
4. After a minute or two the site is live at `https://<your-username>.github.io/engineering-portfolio/`.

Because every page is a real `.html` file, direct links and browser refreshes work on both hosts.

## 6. Get the final public URL
- Netlify: the site URL is shown at the top of the site's dashboard.
- GitHub Pages: the URL is shown under **Settings → Pages** once deployment finishes.

Submit the URL of the About Me page, which is the site root.

## 7. Test it as a TA would
1. Open a private or incognito window, which has no logins or cookies.
2. Paste the URL. All three pages should load without asking you to sign in.
3. Click every navigation link, refresh on each page, and try it on your phone.

## 8. Search engines
Each page already includes this line in its `<head>`:

```html
<meta name="robots" content="noindex, nofollow">
```

Delete that line from all three pages if you ever want the site indexed. **Note:** `noindex` only asks search engines not to list the site. It doesn't password-protect anything, and anyone with the link can still open the pages.

## 9. Unpublish after grading
- Netlify: **Site configuration → Delete this site**.
- GitHub Pages: **Settings → Pages → Unpublish site**, or make the repository private (on free plans this takes Pages offline) or delete it.

## Privacy checklist
- No phone number, student numbers or home address appear anywhere in the site.
- The design brief, résumé and meeting minutes are **not** included. Keep them out of this folder and out of the repository.
- The only report material included is the six figures in `assets/images/` (cleared with ESS). No schematics, PCB layouts, datasheets or meeting minutes are included.
- `Figure_1_APx555B.jpg` has no GPS or camera metadata. It only stores the image orientation.
