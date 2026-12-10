# hugo-openheart

Hugo theme component for [Open Heart](https://openheart.fyi) — emoji reactions on static sites.

Provides the interactive like button + social-reply stream for blog posts. The server-side endpoint is [`openheart-d1`](https://github.com/juanvisbal/openheart-d1) (Cloudflare Pages Functions + D1).

## Files

| Path | Purpose |
|---|---|
| `layouts/_partials/openheart/interactions.html` | Feedback row: like button + reply links + comment list |
| `layouts/_partials/openheart/heart-icon.html` | SVG heart icon (inline, inherits currentColor) |
| `assets/js/interactions.js` | Like/unlike fetch logic, Bluesky/Mastodon comment loader |
| `assets/stylesheets/interactions.css` | Like button, particle burst, comment tree styling |

## Usage

In your post template:

```hugo
{{ partial "openheart/interactions.html" . }}
```

Requires the post's front matter to have `bluesky` and/or `mastodon` blocks (set by [`hugo-crosspost`](https://github.com/juanvisbal/hugo-crosspost)).

## Server requirements

The heart endpoint must be deployed separately:

```sh
# Uses openheart-d1
wrangler d1 create openheart-d1
wrangler d1 execute openheart-d1 --remote --file migrations/0001_hearts.sql
wrangler d1 execute openheart-d1 --remote --file migrations/0002_heart_visitors.sql
```

Bind the database as `HEARTS` in your Cloudflare Pages project. The function at `functions/openheart/[[path]].js` handles `GET` (count), `POST` (add heart), and `DELETE` (unheart).

## CSS tokens

The component uses these CSS custom properties (set in your theme or site stylesheet):

```css
:root {
  --space-section: 2rem;    /* spacing around the interactions block */
  --surface: #f0f0f0;       /* hover background */
  --text: #000;              /* text color */
  --text-muted: #555;        /* muted text */
  --text-subtle: #6b6b6b;   /* subtle text (like count) */
  --border-strong: #d9d9d9; /* button border */
}
```
