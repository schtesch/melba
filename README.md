# MELBA — website

Source for <https://melba.methods-research.org>.

This landing page announces the guidance we are developing, lists the five
literature-based approaches it will cover (linking to their definitions in
TYPE-ME), and invites readers to get in touch. The header says "Guidance in
development". The page also announces the upcoming MELBA introduction at the
STEAM network meeting. It does not promise a release date.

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
| `CNAME` | Records the site's hostname (see *Publishing*) |
| `.github/workflows/site.yml` | Builds the site; publishes it from `main` |
| `.github/workflows/external-links.yml` | Weekly check of every link |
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

## Publishing

GitHub builds and publishes the site. Every push to `main` runs
`.github/workflows/site.yml`, which renders the site into `docs/` and hands it
to GitHub Pages. If a build fails, the previous version stays online. Do not
commit `docs/` or run `quarto publish gh-pages`. The `gh-pages` branch is left
over from a one-off publish on 30 November 2026 and you can delete it.

Pull requests get the same build as a check, without publishing anything.
Merging into `main` publishes. To publish again without a change, open the
**Actions** tab, choose **Build and publish site** and click **Run workflow**.

In **Settings → Pages**:

| Setting | Value |
| --- | --- |
| Source | **GitHub Actions** |
| Custom domain | `melba.methods-research.org` |
| Enforce HTTPS | ticked |

GitHub keeps the custom domain in these settings. The `CNAME` file only
records the hostname.

The workflows pin Quarto to the version used locally. After upgrading Quarto,
update `version:` in both workflows to match `quarto --version`.

### DNS

Cloudflare holds one DNS record for the site: `CNAME` `melba` →
`schtesch.github.io`, set to **DNS only** (grey cloud) so that GitHub can issue
and renew the HTTPS certificate.

## Link check

`.github/workflows/external-links.yml` builds the site and checks every link
on it each Monday. To check after changing links, open the **Actions** tab,
choose **External links** and click **Run workflow**. GitHub pauses scheduled
checks after 60 days without a push; the same page then offers
**Enable workflow**.

## Where to take it next

Obvious additions, roughly in order of usefulness:

- more detail on the planned guidance and how we will develop it
- the team and any collaborators
- funding, if any
- protocol, materials and data links (OSF or similar)
- publications, talks and posters as they come

Keep the style as it is: plain CSS, no framework, no tracking, short sentences,
active voice. Links to other sites need
`{target="_blank" rel="noopener noreferrer"}`.
