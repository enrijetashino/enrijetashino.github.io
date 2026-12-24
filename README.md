# enrijetashino.github.io

Personal academic website of Enrijeta Shino, published with GitHub Pages at
<https://www.enrijetashino.com>. Both enrijetashino.com and the old address,
enrijetashino.github.io, forward there.

The `CNAME` file tells GitHub to serve the site at www.enrijetashino.com; don't delete it.
The domain is registered at GoDaddy, whose DNS has four A records for `@`
(185.199.108.153, .109.153, .110.153, .111.153), a CNAME for `www` pointing to
`enrijetashino.github.io`, and a TXT record `_github-pages-challenge-enrijetashino`
that verifies the domain for the enrijetashino GitHub account. Keep all of them.

The whole site is one page. Everything you might want to change is in one of these files:

| To change...                          | Edit                          |
|---------------------------------------|-------------------------------|
| The bio, CV path, or photo path       | `index.html` (top of the file) |
| Publications and book chapters        | `_data/publications.yml`      |
| Media coverage                        | `_data/media.yml`             |
| Teaching, contact details             | `index.html`                  |
| Email, Scholar/GitHub/X links         | `_config.yml`                 |
| Colors and fonts                      | `assets/style.css`            |

## Common updates

**New CV.** Upload it as `assets/cv_eshino.pdf`, replacing the old file. Keeping the
same file name means every link to the CV (on the site and anywhere you have shared it)
always opens the latest version.

**New publication.** Copy any entry in `_data/publications.yml`, paste it at the top of
the `articles` list, and edit it. Only `year`, `authors`, `title` and `journal` are
required; `volume`, `pages` and `doi` are optional. Your name is bolded automatically.

**New photo.** Replace `assets/enrijeta-shino.jpg` (portrait shape, about 720 x 900 pixels,
under 200 KB).

Edits made on github.com go live about a minute after you commit them.

## Search engines

The page carries structured data (the `application/ld+json` block in `index.html`)
that tells Google who the page is about and which other profiles are hers: Google
Scholar, the UA department page, Scholars@UA, Web of Science, GitHub and X. If her
title, affiliation or profiles change, update that block too, so it matches the page.
`robots.txt` points search engines to the sitemap, which GitHub Pages builds automatically.

