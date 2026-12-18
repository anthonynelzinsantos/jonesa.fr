# jonesa.fr

Source of [jonesa.fr](https://jonesa.fr), the website of Joñesa: small apps for big adventures. Built with [Hugo](https://gohugo.io) (extended, 0.146 or later), plain CSS and no JavaScript of its own.

```bash
hugo server
hugo --gc --minify
```

## Content

- `content/apps/<slug>/index.<lang>.md`: one bundle per app or project (front matter model in `archetypes/apps.md`).
- `content/privacy/<slug>.<lang>.md`: the privacy section of an app, shown on `/privacy/` and on its own page.
- Interface strings live in `i18n/`, never in templates.
- Anything still to be filled in is marked `TO COMPLETE` or `À COMPLÉTER`; the deploy workflow refuses to publish while any remains.

## Deployment

Pushing to `main` runs `.github/workflows/publish.yml`: build with Hugo, refuse to publish while a placeholder remains, then upload `public/` over FTPS. The repository secrets `FTP_SERVER`, `FTP_USERNAME`, `FTP_PASSWORD` and `FTP_REMOTE_DIR` must be set.

## Licences

- Code: [EUPL 1.2](LICENCE.md).
- Icons, screenshots, logos, brand assets and written copy: © Joñesa, all rights reserved.
- Sarina (`static/fonts/`): SIL Open Font License 1.1, see `static/fonts/OFL.txt`.
- Barlow (`static/fonts/`): SIL Open Font License 1.1, see `static/fonts/OFL-Barlow.txt`.
