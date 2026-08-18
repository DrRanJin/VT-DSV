# Editing Guide

## Recommended workflow

For normal maintenance, use the browser-based **MAINTAIN_SITE.md** links. GitHub can edit repository files directly; committing to `main` triggers the existing Pages workflow and republishes the site.

### Five files cover most updates

- `_data/home.yml` — homepage wording, focus areas, featured research
- `_data/news.yml` — news
- `_data/projects.yml` — projects
- `_data/publications.yml` — publications
- `_data/site.yml` — lab identity, affiliation, contact information

Team profiles remain in `_members/` because each member can have an individual page.

## YAML editing rules

- Use spaces, not tabs.
- Keep indentation consistent.
- Put text containing a colon (`:`) in quotes.
- Put dates in quotes when possible, e.g. `'2026-08-18'`.
- Copy an existing entry before creating a new one.

## Homepage

Edit `_data/home.yml`. You can change the hero, five focus areas, four featured research cards, and the number of homepage news items without editing HTML.

## News

Edit `_data/news.yml`. Newest items should be first.

```yaml
- date: '2026-08-18'
  title: New paper accepted
  summary: Short public description.
  tag: Publication
  link: /publications/
```

## Projects

Edit `_data/projects.yml`. Keep each project record structurally consistent with existing records.

## Publications

Edit `_data/publications.yml`. Copy a nearby publication record and replace the bibliographic fields. Because this is the largest data file, use `github.dev` for easier search and multi-line editing.

## Team

Current and alumni profiles are Markdown files in `_members/`. The Team page automatically separates them using `status: current` and `status: alumni`.

## Site identity and contact information

Edit `_data/site.yml` to update lab name, affiliation, director, email, ORCID, address, or optional social links. The header, footer, and Contact page consume these values automatically.

## Images

- Homepage: `images/layout-v4/`
- Research-page diagrams: `images/research/`
- Projects: `images/generated/`
- Team: `images/people/`

Replacing an existing image with a file of the same name is the simplest way to update visuals without changing any page source.

## Publish

Every push/commit to `main` triggers `.github/workflows/pages.yml`. Check the repository **Actions** tab for a green deployment result.

## Preview before publishing (optional)

```bash
bundle install
bundle exec jekyll serve
```

Then open `http://localhost:4000`.
