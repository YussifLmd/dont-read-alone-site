# Don't Read Alone — website

One file, no backend needed: `index.html`.

## Put it online (pick one, all free)

**Netlify (easiest)**
1. Go to https://app.netlify.com/drop
2. Drag the whole `dontreadalone-site` folder onto the page
3. You get a live link in ~10 seconds (you can add a custom domain later)

**GitHub Pages**
1. Create a GitHub repo, upload these files
2. Settings → Pages → deploy from the main branch
3. Your site is live at `yourusername.github.io/reponame`

Either way, this is a **static site** — no monthly server cost.

## Adding a new story

1. Get the PDF ready, name it something simple like `stolen.pdf`
2. Put it in a `stories/` folder next to `index.html`
3. Open `index.html`, find the `STORIES` list near the bottom (search for `STORY DATA`)
4. Add a block like:
```js
{
  title: "Story Title",
  school: "School Name",
  region: "Region",
  year: "2025",
  excerpt: "One or two sentence teaser.",
  file: "stories/stolen.pdf"
}
```
5. Save, re-upload. Done — it shows up on the site automatically with search/filter working.

If you'd rather just send me the PDF + those five details each time, I'll do this step for you.

## Ad spots

There are two marked ad slots already in the page (search `ad-slot` in `index.html`) — one under the story grid, one lower on the page. Once you pick a network, you paste their script into those spots. Common options:

- **Google AdSense** — most common choice, but requires your site to be live for a bit and get approved first (they check for real content and traffic — you already have both from TikTok).
- **Direct sponsors** — a local business or edtech brand pays a flat fee for a banner. No approval process, you set the price.
- **Keep it to Selar** — skip ads entirely for now and just point people to your existing Selar store (already wired into the site) for premium/bonus content.
