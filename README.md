# Jude Marly L. Villaruel - Portfolio

Single-page portfolio hosted on GitHub Pages at https://yeon-sec.me

## Files
- `index.html` - the whole site (HTML, CSS, JS)
- `data/content.json` - posts, photos, certificates, skills, experience and recommendations. Written by owner mode; edit by hand only if you must.
- `CNAME` - custom domain for GitHub Pages
- `.nojekyll` - tells GitHub Pages to serve the files as they are

## Deploy
1. Repo Settings > Pages > Deploy from a branch > `main` / root.
2. Same page: Custom domain `yeon-sec.me`, tick Enforce HTTPS once the certificate is ready.
3. At the registrar, set DNS for `yeon-sec.me`:

```
A      @     185.199.108.153
A      @     185.199.109.153
A      @     185.199.110.153
A      @     185.199.111.153
CNAME  www   Yeon-Dev-PH.github.io
```

## Editing the site (owner mode)
Open the terminal on the site, run your secret login command, then your password. Type `gh-token` once and paste a fine-grained GitHub token limited to this repo with *Contents: read and write*. After that every edit commits `data/content.json` by itself and the site updates in about a minute.

If the repo is not named `portfolio`, change `GHR.repo` near the top of the script in `index.html`.
