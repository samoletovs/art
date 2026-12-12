# art

A small gallery of single-file HTML pages, hosted on `art.naurolabs.com`.

Each piece is a single HTML file — no build step, no framework, no backend. Push to `main` and it's live within a minute.

## Solution flow

The submission form makes files; it does not upload them. A piece reaches the
gallery only after a contributor adds the page and its gallery link to the repo.

```mermaid
flowchart TD
    Form["Fill out the form in a browser"] --> Files["Download the HTML and copy its gallery link"]
    Files --> Commit["Commit the page and link to the repo"]
    Manual["Alternatively write the piece by hand"] --> Commit
    Commit --> Pages["GitHub Pages serves the gallery"]
    Pages --> Visit["Visitor opens the standalone artwork"]
```

Follow the [file generator](submit.html) and the [gallery](index.html).

## How to add a new piece

### Option A — use the submission form

Open [`submit.html`](submit.html) (locally or at `art.naurolabs.com/submit.html`), fill in a title, meta line, description, and optional content, then hit **Generate files**. It gives you:

- a downloadable, self-contained HTML file for the piece
- a ready-to-paste `<a class="piece">` card for `index.html`

Everything runs client-side in your browser — nothing is uploaded. Drop the downloaded file in the repo root, paste the card into `index.html`, commit, and push.

### Option B — by hand

1. Save the page as a `.html` file in this folder (e.g. `rooftop-rain.html`)
2. Open `index.html` and either:
   - Remove the "No pieces yet" empty-state block once the first piece exists, **or**
   - Copy the example `<a class="piece">` block (it's commented in the file) and edit:
     - `href="rooftop-rain.html"` — the filename you just added
     - `<div class="title">…</div>` — what you want shown on the card
     - `<div class="meta">…</div>` — year + short description
     - `data-tags="rain, ambient, generative"` — comma-separated discovery tags
3. Commit and push. GitHub Pages publishes automatically.

```powershell
git add .
git commit -m "add: rooftop rain"
git push
```

## How to view it locally before publishing

Just open `index.html` in any browser — there's no server needed. Or, if a piece links to other files relatively and you want it to behave like the live site, run a tiny static server:

```powershell
# from this folder
python -m http.server 8000
# then open http://localhost:8000
```

## Hosting

- **Repo:** [`samoletovs/art`](https://github.com/samoletovs/art)
- **Live URL:** [`https://art.naurolabs.com`](https://art.naurolabs.com)
- **Hosting:** GitHub Pages, custom domain via the `CNAME` file
- **Cost:** free
- **Auth / accounts:** none — pages are public to anyone with the URL

## Conventions

- One file per piece. No bundlers, no node_modules, no JSX.
- Inline CSS (or `<style>` tags) so each piece is self-contained and travels well.
- File names: `kebab-case.html` (lowercase, dashes between words).
- Keep external dependencies minimal — fonts via `system-ui` / `serif` stack are best.
- If a piece has assets (images, audio), put them in a folder named after the piece, e.g. `rooftop-rain/cover.jpg`.

## Inspired by

The companion repo [`samoletovs/playground`](https://github.com/samoletovs/playground) uses the same pattern for the kids' games at `playground.naurolabs.com`. Both are intentionally "off the platform path" (no Azure, no SWA, no Functions) — for static hand-written pages, GitHub Pages is the simplest thing that could possibly work.

---

built by nauroLabs
