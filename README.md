# MJ Villaruel Portfolio

My personal portfolio, live at https://yeon-sec.me

I'm an IT student aiming for Blue Team / SOC work. This site is where I keep my projects, certificates and blog posts.

## What's in the repo

- `index.html` is the whole site. HTML, CSS and JS all live in this one file.
- `data/content.json` holds the posts, photos, certificates, skills, experience and recommendations. The site writes to it when I edit, so I don't touch it by hand.
- `CNAME` is the custom domain for GitHub Pages.
- `.nojekyll` makes GitHub Pages serve the files as they are.

## Hosting setup

GitHub Pages, branch `main`, root folder. The domain is set under Settings > Pages, with Enforce HTTPS turned on once the certificate is ready.

DNS records at Namecheap:

```
A      @     185.199.108.153
A      @     185.199.109.153
A      @     185.199.110.153
A      @     185.199.111.153
CNAME  www   Yeon-Dev-PH.github.io
```

## Editing the site

I log in from the terminal on the site, then run `gh-token` once and paste a fine-grained GitHub token. The token only has access to this repo (Contents: read and write) and stays in my browser. After that, every edit commits `data/content.json` and the site updates in about a minute.

If the repo is ever renamed, update `GHR.repo` near the top of the script in `index.html`.
