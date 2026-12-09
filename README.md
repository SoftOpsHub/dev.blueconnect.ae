# dev.blueconnect.ae

Dev copy of the BlueConnect website, published on GitHub Pages at **https://dev.blueconnect.ae**.

There is no site code here. The workflow builds
[SoftOpsHub/blueconnect.ae](https://github.com/SoftOpsHub/blueconnect.ae) with `SITE_ENV=dev`
and publishes the result. Change the website in that repo, not here.

## Why this repo exists

The Dev app opens share links (`https://dev.blueconnect.ae/share/{post|event|card}/<id>`) only when the
host serves these two files for that app:

| URL | Lists |
| --- | --- |
| https://dev.blueconnect.ae/.well-known/assetlinks.json | Android `com.dev.blueconnect` |
| https://dev.blueconnect.ae/.well-known/apple-app-site-association | iOS `NFFKL7W76Y.com.dev.blueconnect`, paths `/share/*` |

GitHub Pages allows one custom domain per repository, so each environment has its own repo:
`blueconnect.ae` (prod), `stag.blueconnect.ae` and `dev.blueconnect.ae`. The host and app for
each environment are set in `src/lib/environments.json` in the website repo.

## How it updates

- Every push to `main` of the website repo updates the `deploy` branch here: this repo's
  `main` plus `SOURCE` set to the new commit. That push runs [the workflow](.github/workflows/deploy.yml).
- `main` here needs a reviewed PR (org rule), so the website workflow pushes `deploy` only, with a
  write deploy key. The private half is the `MIRROR_DEPLOY_KEY_DEV` secret in the website repo.
- To publish by hand: *Actions → Build and deploy dev.blueconnect.ae → Run workflow*. Leave *ref* empty to
  build the commit in `SOURCE`, or give a branch, tag or commit of the website repo.

## Setup (done once)

- *Settings → Pages*: Source **GitHub Actions**, custom domain `dev.blueconnect.ae`, *Enforce HTTPS* on
  once the certificate is issued.
- Cloudflare DNS: `CNAME dev → softopshub.github.io`, **DNS only** (grey cloud). A proxied
  record stops GitHub from issuing the certificate.
- Environment `github-pages` allows deploys from `main` and `deploy`.
