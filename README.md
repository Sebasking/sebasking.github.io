# sebastian king — personal site

Plain HTML and CSS. No build step, no framework, no dependencies.

## Before you publish

Search `index.html` for these placeholders and replace them:

- `YOUR-GITHUB`: your GitHub username
- `you@example.com` (twice): the email you want public
- `resume.pdf`: drop your résumé PDF in this folder with that name
- The SendItHome screenshot: save one as `images/sendithome.png`, then replace the `<div class="placeholder">` with
  `<img src="images/sendithome.png" alt="The SendItHome shipper directory">`

Your phone number and street address are deliberately left off. Keep them on the PDF only, if anywhere.

## Publish on GitHub Pages

1. Create a repo named `<your-username>.github.io`. Using that exact name serves the site at `https://<your-username>.github.io`.
2. Put these files at the root of the repo and push to `main`.
3. In the repo, go to Settings, then Pages. Under "Build and deployment", choose "Deploy from a branch", then pick `main` and `/ (root)`.
4. Give it a minute and visit the URL.

The empty `.nojekyll` file tells GitHub to serve the files as they are, without running Jekyll.

## Custom domain (optional)

Add a file named `CNAME` containing just the domain (for example `sebastianking.dev`). At your registrar, point the domain at GitHub Pages: four `A` records for the apex domain, or one `CNAME` record for `www`. GitHub's Pages docs list the current IP addresses. Then turn on "Enforce HTTPS" in the Pages settings.

## Preview locally

```
python3 -m http.server
```

Then open http://localhost:8000.
