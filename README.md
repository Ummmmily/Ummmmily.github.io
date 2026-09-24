# Yewen Wang

A small, responsive academic homepage, built with plain HTML and CSS. No JavaScript, build step, analytics, external fonts, or package dependencies.

## Privacy status

**Keep both the repository and the website private until Yewen explicitly approves making them public.**

Do not enable GitHub Pages: on a normal personal account, a private source repository does not make the Pages website private. `robots.txt` and `noindex` only discourage indexing; they do not restrict access.

## Local preview

From this directory:

```sh
python3 -m http.server 8000 --bind 127.0.0.1 --directory site
```

Open `http://127.0.0.1:8000`. If working on a remote machine, use a private SSH tunnel or a private editor port forward. Only the `site/` directory is served.

## Files

- `site/index.html`: biography, profile icons, experience, publications, education and service.
- `site/styles.css`: responsive layout, keyboard focus, reduced-motion and print styles.
- `site/assets/yewen.jpg`: supplied original portrait.
- `vercel.json`: static output directory and response headers. **This file does not enable authentication.**

The original draft CV is deliberately outside this project: it contains editing notes and unfilled metrics. Do not add it as a download without reviewing and finalizing it first.

## Private online deployment

Use a hosting account owned by Yewen. Configure access protection **before uploading site content**.

1. Create an empty Vercel project without importing a Git repository or triggering a first deployment.
2. Enable **Vercel Authentication → All Deployments** in the project's Deployment Protection settings. The API equivalent is `ssoProtection: { "deploymentType": "all" }`.
3. Confirm the saved setting, no Deployment Protection Exceptions, and no shareable/bypass links. Vercel's [September 9, 2026 announcement](https://vercel.com/changelog/protect-production-deployments-for-free-on-every-plan) makes All Deployments authentication available on all plans; verify the actual account setting before proceeding.
4. Link this directory to that protected project and deploy a preview. Do not promote to a public site.
5. Test anonymously that the deployment URL and every alias require login, including `/`, `/index.html`, `/styles.css` and `/assets/yewen.jpg`. Verify that the authorized owner can view the site.
6. Record the protected URL only after those checks. Keep the GitHub repository private.

If no authenticated hosting account is connected, the online deployment is incomplete; a local preview is not an online deployment.

## Future publication

Publication requires Yewen's explicit permission. Review the site's content at that time, then separately consider repository visibility, website authentication, and indexing. None should change automatically during routine edits or pushes.
