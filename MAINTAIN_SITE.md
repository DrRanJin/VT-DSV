# LDSV Website — Quick Maintenance Center

This is the recommended starting point for routine website maintenance.

**Live site:** https://DrRanJin.github.io  
**Repository:** https://github.com/DrRanJin/DrRanJin.github.io

## One-click edits

| Task | Edit on GitHub |
|---|---|
| Change homepage text / research cards | [Edit `_data/home.yml`](https://github.com/DrRanJin/DrRanJin.github.io/edit/main/_data/home.yml) |
| Add or revise news | [Edit `_data/news.yml`](https://github.com/DrRanJin/DrRanJin.github.io/edit/main/_data/news.yml) |
| Add or revise projects | [Edit `_data/projects.yml`](https://github.com/DrRanJin/DrRanJin.github.io/edit/main/_data/projects.yml) |
| Add or revise publications | [Edit `_data/publications.yml`](https://github.com/DrRanJin/DrRanJin.github.io/edit/main/_data/publications.yml) |
| Change lab/contact information | [Edit `_data/site.yml`](https://github.com/DrRanJin/DrRanJin.github.io/edit/main/_data/site.yml) |
| Change navigation menu | [Edit `_data/navigation.yml`](https://github.com/DrRanJin/DrRanJin.github.io/edit/main/_data/navigation.yml) |
| Edit About page | [Edit `about/index.md`](https://github.com/DrRanJin/DrRanJin.github.io/edit/main/about/index.md) |
| Edit Contact page | [Edit `contact/index.md`](https://github.com/DrRanJin/DrRanJin.github.io/edit/main/contact/index.md) |
| Manage team profiles | [Open `_members/`](https://github.com/DrRanJin/DrRanJin.github.io/tree/main/_members) |
| Upload/replace member photos | [Open `images/people/`](https://github.com/DrRanJin/DrRanJin.github.io/tree/main/images/people) |

## The normal update process

1. Click one of the edit links above.
2. Make the change.
3. Click **Commit changes**.
4. Commit directly to `main` for a simple update, or create a branch for a larger change.
5. Open **Actions** and wait for `Deploy Jekyll site to Pages` to turn green.
6. Refresh the live site.

## Add a news item

Open `_data/news.yml` and add the newest item at the very top:

```yaml
- date: '2026-08-18'
  title: Short headline
  summary: One or two public-facing sentences.
  tag: Publication
  link: /publications/
```

Use `tag: Project`, `Publication`, `Award`, `Team`, or another short label.

## Add a project

Add an item to `_data/projects.yml`:

```yaml
- title: Project title
  sponsor: Sponsor name
  dates: 2026–2028
  role: PI
  status: Active
  summary: One-sentence public description.
  visual: data-quality-project.svg
```

Project graphics are stored in `images/generated/`.

## Add a publication

Open `_data/publications.yml`, copy a recent entry of the same type, paste it in the correct location, and replace the bibliographic fields. Preserve the indentation exactly.

## Add a team member

1. Open `_members/`.
2. Copy the structure of an existing current member file.
3. Create `first-last.md`.
4. Set `status: current`.
5. Add an approved image in `images/people/` and update the `image:` path.
6. Commit both changes.

## Change an image without changing the layout

The easiest method is to upload a replacement image using the **same filename**. The page will keep its layout automatically.

Homepage research images are in `images/layout-v4/`. Team images are in `images/people/`.

## Edit several files at once

From the repository home page, press the **`.` (period)** key. GitHub opens the `github.dev` browser editor, which looks similar to Visual Studio Code. Edit several files, review the Source Control panel, and commit the group of changes together.

## Safe maintenance rule

The live repository is public. Do not commit confidential, proprietary, export-controlled, unpublished, or personally sensitive information. Use only content approved for public release.
