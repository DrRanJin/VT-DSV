# Revise and Add Content

Most routine updates require editing Markdown or YAML—not HTML.

## Quick file map

| What you want to change | File / folder |
|---|---|
| Homepage | `index.md` |
| Research descriptions | `research/index.md` |
| Projects | `_data/projects.yml` |
| Publications | `_data/publications.yml` |
| Current members / alumni | `_members/*.md` |
| News | `_data/news.yml` |
| About | `about/index.md` |
| Contact | `contact/index.md` |
| Navigation | `_data/navigation.yml` |
| Colors and visual styling | `assets/css/site.css` |
| Research figures | `images/research/` |
| Generated/project figures | `images/generated/` |
| Site title/email/ORCID | `_config.yaml` |

## Add a news item

Open `_data/news.yml` and add a new entry at the top:

```yaml
- date: '2026-08-18'
  title: 'Short news headline'
  summary: 'One or two sentences describing the update.'
  tag: 'Publication'   # or Project, People, Award, Presentation
  link: '/publications/'
```

The homepage automatically displays the four newest entries in the file. The News page displays all entries.

## Add or revise a project

Edit `_data/projects.yml`. Keep this structure:

```yaml
- title: 'Project title'
  sponsor: 'Sponsor'
  dates: '2026–2028'
  role: 'PI'
  status: 'Active'
  summary: 'Short public-facing description.'
  visual: 'data-quality-project.svg'
```

Put new artwork in `images/generated/` and set `visual` to its filename.

## Add a team member

1. Copy an existing file in `_members/`, for example `_members/aditta-chowdhury.md`.
2. Rename it with the person's name, such as `_members/first-last.md`.
3. Edit the YAML front matter fields: `name`, `role_label`, `status`, `topic`, `image`, and `affiliation`.
4. Put an approved portrait in `images/people/` and update `image`.
5. Use `status: current` for a current member or `status: alumni` for an alumnus.

The Team page and homepage read member files automatically.

## Add a publication

Add a structured item to `_data/publications.yml` following the same fields used by existing records. Use `type: journal`, `submitted`, or `conference`. The Publications page filter reads that field automatically.

## Edit text directly on GitHub

For small updates, you do not need Git locally:

1. Open the file in the GitHub repository.
2. Click the pencil **Edit** control.
3. Make the change.
4. Select **Commit changes**.
5. The Pages workflow republishes the site after the commit reaches `main`.

## Safer workflow for larger revisions

1. Create a new Git branch.
2. Make the edits.
3. Preview locally with `bundle exec jekyll serve`.
4. Open a pull request.
5. Review the rendered changes and merge into `main`.

## Do not edit generated build output

Do not edit `_site/` if it appears locally. Jekyll regenerates it. Edit the Markdown, YAML, CSS, and image source files instead.


## Version 4 homepage layout

The homepage is `index.md`. Its sections, in order, are:
1. Hero banner
2. Five research-focus items
3. Four Featured Research cards
4. Three latest News items (automatically pulled from `_data/news.yml`)
5. Footer

The approved generated image crops are under `images/layout-v4/`. Replace those image files with images of the same filenames to update visuals without changing the homepage markup.
