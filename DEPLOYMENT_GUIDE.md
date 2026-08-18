# Put the Laboratory Website Online with GitHub Pages

The package includes `.github/workflows/pages.yml`, so the recommended publishing route is **GitHub Actions → GitHub Pages**.

## Before publishing

1. Review `PRIVACY_REVIEW.md`, `SOURCE_NOTES.md`, and every current member profile.
2. Replace placeholder people images with photographs only after the people shown have approved public use.
3. Remember that publishing a website makes the selected site content public even if the source repository has restricted visibility under your GitHub plan.

## Recommended deployment

1. Sign in to GitHub and create a repository, for example `ldsv-lab` or `ran-jin-lab-website`.
2. Unzip this package. Upload **the contents of the website folder** to the repository root. The root should contain `_config.yaml`, `index.md`, `Gemfile`, `.github/`, `_data/`, etc.
3. Commit the files to the `main` branch.
4. Open **Repository → Settings → Pages**.
5. Under **Build and deployment**, choose **GitHub Actions** as the source.
6. Open the **Actions** tab. The included `Deploy Jekyll site to Pages` workflow should run after the push.
7. When the workflow succeeds, return to **Settings → Pages** to see the published URL. A project repository usually appears under `https://YOUR-USERNAME.github.io/REPOSITORY-NAME/`.
8. For a custom domain, enter it under **Settings → Pages → Custom domain**, then configure the DNS records with your domain provider. Enable HTTPS after GitHub verifies the domain.

## Local preview before publishing

Install Ruby and Bundler, then from the website folder run:

```bash
gem install bundler
bundle install
bundle exec jekyll serve
```

Open `http://localhost:4000` in your browser.

For a no-install visual review, open `standalone-preview.html`.

## Updating the live site

After the initial deployment, every commit/push to `main` triggers the included GitHub Actions workflow and republishes the site automatically.
