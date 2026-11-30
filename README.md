# MELBA — website

Source for <https://melba.methods-research.org>.

**This is a starting point, not a finished site.** It says what MELBA is, lists
the literature-based approaches it covers (linking to their definitions in
TYPE-ME), and gives talks and a contact. The header says "Site under
development" so visitors know.

MELBA (Methods research using literature-based approaches) is an initiative of
the [Methods Research Lab](https://lab.methods-research.org) at the University
of Basel.

## Contents

| Path | What it is |
| --- | --- |
| `index.qmd` | The page |
| `assets/melba.css` | All styling |
| `assets/melba-logo.svg` | Full logo with subtitle (hero on wide screens) |
| `assets/melba-wordmark.svg` | Name only (hero on narrow screens) |
| `assets/favicon.svg` | Light square M icon |
| `assets/og-image.png` | 1200 × 628 preview image for links shared on social media and chat |
| `brand/` | The complete logo system and its usage notes (`brand/README.txt`). Source files only; the site does not serve them. |
| `_quarto.yml` | Site config and metadata |
| `CNAME` | Custom domain for GitHub Pages |
| `docs/` | Build output. Not committed; GitHub Actions builds it. |

The three SVGs in `assets/` are unaltered copies of `brand/melba_primary.svg`,
`brand/melba_wordmark.svg` and `brand/melba_icon_light.svg`. If the logo
changes, copy the new files over them.

## Brand in the stylesheet

Colours come from `brand/README.txt`. The gradient stops (`#CA8050` to
`#D44962`) are too light for text on white, so the site uses them only for
the logo, the band across the top and the short stroke above each heading.
Links use `#B23A52`, a darker shade of the last stop (5.8:1 on white). Body
text uses the brand's subtitle colour `#303138`.

The brand face is Inter. The page asks for Inter but does not load it, so
visitors without it see their system sans-serif. That keeps the site free of
third-party requests.

Below about 560 px the subtitle inside the full logo becomes too small to read.
As the brand notes advise, the page then shows the wordmark and sets the
subtitle as ordinary text.

## Preview and render

```bash
quarto preview
quarto render
```

Quarto is the only dependency.

## Deployment

Pushing to `main` renders the site and publishes it to GitHub Pages via
`.github/workflows/deploy.yml`.

One-time setup in the GitHub repository:

1. **Settings → Pages → Source: GitHub Actions.**
2. **Settings → Pages → Custom domain:** `melba.methods-research.org`, then
   tick *Enforce HTTPS*.

### DNS

At Cloudflare, in the `methods-research.org` zone, add one record:

| Type | Name | Value | Proxy | TTL |
| --- | --- | --- | --- | --- |
| `CNAME` | `melba` | `schtesch.github.io` | DNS only | Auto |

Leave the proxy off (grey cloud) so GitHub can issue the HTTPS certificate.
The `CNAME` file in this repository holds the same hostname and is copied into
the build, so GitHub Pages keeps the custom domain across deployments.

## Where to take it next

Obvious additions, roughly in order of usefulness:

- the aims of MELBA and the planned outputs, in plain language
- the team and any collaborators
- funding, if any
- protocol, materials and data links (OSF or similar)
- publications, talks and posters as they come

Keep the style as it is: plain CSS, no framework, no tracking, short sentences,
active voice. Links to other sites need
`{target="_blank" rel="noopener noreferrer"}`.
