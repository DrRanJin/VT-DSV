# Deployment Guide — DrRanJin.github.io

The repository is configured as a GitHub user Pages site.

## Expected live address

`https://DrRanJin.github.io/`

## Publishing workflow

The file `.github/workflows/pages.yml` builds the Jekyll site and deploys it to GitHub Pages whenever `main` is updated.

In the repository:

1. Open **Settings → Pages**.
2. Under **Build and deployment**, choose **GitHub Actions**.
3. Commit/push changes to `main`.
4. Open **Actions** and verify `Deploy Jekyll site to Pages` succeeds.
5. Refresh the live site.

The `_config.yaml` values are already set for this account-level site:

```yaml
url: 'https://DrRanJin.github.io'
baseurl: ''
```

## Routine updates

Do not re-upload the whole website for each change. Edit only the relevant content file and commit it. Start with `MAINTAIN_SITE.md` for direct edit links.
