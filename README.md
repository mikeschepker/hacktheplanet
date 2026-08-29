# Hack the Planet

A retro-90s [Micro.blog](https://micro.blog) theme inspired by the movie *Hackers* (1995) — phosphor-green CRT text, a scanlined terminal masthead, neon poster accents (cyan, magenta, acid green), and post cards styled like terminal windows, complete with traffic-light dots.

This is an original design *inspired by* the aesthetic of the film and its poster (terminal green, neon graffiti color-pops, stencil type) — no movie stills, logos, or trademarked artwork are included.

## Screenshot

![Screenshot of the Hack the Planet theme homepage](screenshot/home.png)

## Features

* Scanlined, glowing terminal masthead with a CRT-green site title, a blinking-cursor subtitle prompt, and neon nav buttons
* Post list rendered as terminal-window cards — each with a colored glow (green/cyan/magenta/acid) and macOS-style title-bar dots
* Monospace timestamp and category tags styled like log output
* A `$ ` command-prompt prefix on every section heading, with a green/cyan/magenta gradient underline
* Full support for Micro.blog conversation/reply plugins ([Reply by Email](https://github.com/sod/plugin-reply-by-email), [Conversation on Micro.blog](https://github.com/svendahlstrand/plugin-conversation-on-mb)), IndieAuth/Micropub/Webmention endpoints, RSS/JSON/podcast feeds, and the `plugins_css` / `plugins_js` / `plugins_html` hooks
* Two modes instead of the usual light/dark: **Terminal** (phosphor-green on black, the default) and **Printout** (dot-matrix cream paper with dark ink), auto-detected via `prefers-color-scheme` plus a manual 🖥️/🖨️ toggle in the masthead (remembered per-visitor via `localStorage`)
* Styled **Archive** (`/archive/`) and **Photos** (`/photos/`) pages — a compact, year-grouped log and a scanned-photo grid — linked from the footer
* Post excerpts via a custom `<!--excerpt-->...<!--more-->` tag, same convention used by other Micro.blog themes
* "Older"/"Newer" post navigation at the bottom of each post, styled as a pair of terminal-window links
* A "back to top" button that fades in once you've scrolled
* Favicon and apple-touch-icon, sourced automatically from your Micro.blog avatar

## SEO

* Per-page `<meta name="description">`, Open Graph, and Twitter Card tags — each post uses its own summary (or a `description` front matter field), not a repeated site-wide description
* Open Graph/Twitter image and `schema.org` `image` prefer a post's own photo (`photos`/`images` front matter) over the site avatar
* Self-referencing `<link rel="canonical">` on every page
* Enriched `schema.org` `BlogPosting` microdata on posts (`image`, `author`, `publisher`, `mainEntityOfPage`, `dateModified`), on top of the existing `h-entry` microformats
* A single `<h1>` per page (the page/post title — the site name in the masthead is a logo link, not a heading), and in-content Markdown headings (`##`, `###`) get real hierarchy and styling instead of falling back to unstyled browser defaults
* RSS/JSON feeds, sitemap, and `robots.txt` come from Micro.blog's platform-level templates, not this theme — they're included automatically regardless of theme

## Theme options

Configurable from the plugin's settings screen on Micro.blog (or directly as `params.*` in `config.json`):

* **Subtitle** / **Description** — `params.subtitle`, `params.description`
* **Posts per page** — `params.posts_per_page` (defaults to 10)
* **Custom `<head>` code** — `params.custom_head_html`, raw HTML/meta tags/tracking scripts inserted before `</head>`
* **Custom footer code** — `params.custom_footer`, Markdown (raw HTML allowed) inserted at the end of the footer. Uses the same param as Micro.blog's official [Custom footer](https://github.com/microdotblog/plugin-footer) plugin, so the two are interchangeable.
* **Show full posts** — `params.show_full_posts`, boolean, defaults to off. When on, the home/archive/category lists show the complete post instead of a "Keep reading" excerpt for long posts. A manual `<!--more-->` cut, or the `<!--excerpt-->` tag below, always wins regardless of this setting — it's only for automatic truncation.

## Customizing colors

All the theme's colors live as CSS custom properties near the top of `static/css/style.css`:

```css
:root {
  --color-green: #39ff14;
  --color-cyan: #00fff2;
  --color-magenta: #ff00c8;
  --color-acid: #d4ff00;
  --color-red: #ff2a3c;
  --color-blue: #0b0f1e;

  --bg: #050705;      /* page background (Terminal mode) */
  --surface: #0d130d; /* card/panel background */
  --text: #39ff14;    /* body text — phosphor green */
}
```

Change these (or override them from your blog's Custom CSS field) to retheme the accent palette without touching any markup. The "Printout" (light) mode palette lives just below it in the same file.

## Fonts

* **Headings & the masthead title** — [Black Ops One](https://fonts.google.com/specimen/Black+Ops+One), a bold stencil display face
* **Everything else** — [Share Tech Mono](https://fonts.google.com/specimen/Share+Tech+Mono), a terminal-style monospace face

Both load from Google Fonts in `layouts/partials/head.html`; swap the `<link>` there (and the `--font-display` / `--font-body` variables in `style.css`) to use different faces.

## Installing on Micro.blog

1. In your Micro.blog design settings, set the built-in template to **Blank** and remove any other theme plugins.
2. Install this theme as a plugin (point Micro.blog at this GitHub repo).
3. Once installed, set your **Subtitle** and **Description** from the plugin's settings screen — these map to `params.subtitle` and `params.description` in `config.json`.

## Local development

This is a standard [Hugo](https://gohugo.io) theme, structured the way Micro.blog expects (`theme.toml`, `config.json`, `plugin.json`, `layouts/`, `static/`). To preview locally, drop this repo into `themes/hacktheplanet` inside a Hugo site and run:

```sh
hugo server -t hacktheplanet
```

## License

MIT — see [LICENSE.md](LICENSE.md).
