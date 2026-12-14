# Duskfire Labs website

Source for the Duskfire Labs company website, published with GitHub Pages. It's a plain Jekyll site with no theme and no plugins, so GitHub builds it as is.

**This repository is public.** Only put public company information here: no tax IDs, formation paperwork, home or mailing addresses, or personal details.

## Layout

| Path | What it is | Live link |
| --- | --- | --- |
| `index.html` | Home page | `/` |
| `apps/index.html` | List of all apps | `/apps/` |
| `support/index.md` | Contact and support | `/support/` |
| `privacy/index.md` | Privacy policy for the website itself | `/privacy/` |
| `apps/<slug>/index.md` | One app's page | `/apps/<slug>/` |
| `apps/<slug>/privacy.md` | That app's privacy policy | `/apps/<slug>/privacy/` |
| `apps/<slug>/terms.md` | That app's terms of use | `/apps/<slug>/terms/` |
| `_data/apps.yml` | Name, tagline, status and store link for each app | |
| `_config.yml` | Company name, description and contact emails | |
| `_app-template/` | Starting files for a new app (not published) | |
| `assets/img/` | Logos from the brand guide | |

## Adding an app

1. Pick a short slug, such as `night-notes`. It becomes part of the app's links, so keep it once you've given it to App Store Connect.
2. Copy `_app-template/` to `apps/<slug>/` and replace `APP-SLUG` and `APP NAME` in all three files.
3. Add an entry for the app to `_data/apps.yml`.
4. Fill in every `[TO CONFIRM: ...]` in the app's privacy policy and terms.
5. In App Store Connect, use `https://duskfirelabs.com/apps/<slug>/privacy/` as the Privacy Policy URL and `https://duskfirelabs.com/support/` as the Support URL.

## Before going live

Search the site for `[TO CONFIRM` and `PLACEHOLDER` and fill in each one. The privacy policies and terms are general drafts, not legal advice, so check them against how each app really works.

## Turning on GitHub Pages

In the repository's **Settings > Pages**, set **Source** to **Deploy from a branch**, then choose `main` and `/ (root)`.

## Custom domain (later)

Once Pages is on, add `duskfirelabs.com` under **Settings > Pages > Custom domain**, add the DNS records GitHub lists at the domain registrar, and turn on **Enforce HTTPS** once it's offered. Verifying the domain for the organization (**Organization settings > Pages**) stops anyone else from using it on GitHub.

## Previewing locally

```sh
gem install jekyll kramdown-parser-gfm webrick
jekyll serve
```
