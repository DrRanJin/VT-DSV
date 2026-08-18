# Laboratory of Data Science and Visualization Website

Official website source for the **Laboratory of Data Science and Visualization (LDSV)**, affiliated with the Grado Department of Industrial and Systems Engineering at Virginia Tech.

This repository is a Jekyll website deployed automatically with GitHub Pages. The public design uses an LDSV lab mark and **does not include a Virginia Tech logo or wordmark**.

## Fastest Way to Maintain the Site

For routine updates, open **[MAINTAIN_SITE.md](MAINTAIN_SITE.md)**. It contains direct one-click GitHub edit links for the live repository.

Most updates require changing only these files:

| What you want to change | File |
|---|---|
| Homepage title, description, focus areas, featured research | `_data/home.yml` |
| News | `_data/news.yml` |
| Projects | `_data/projects.yml` |
| Publications | `_data/publications.yml` |
| Lab name, affiliation, director, email, ORCID | `_data/site.yml` |
| Menu | `_data/navigation.yml` |
| Team member | `_members/first-last.md` |
| About page | `about/index.md` |
| Contact instructions | `contact/index.md` |
| Images | `images/` |

After you commit a change to `main`, the GitHub Pages workflow rebuilds the site automatically.

## Browser-Based Editing

You do not need to install software for normal maintenance.

1. Open the repository on GitHub.
2. Open the file you want to change.
3. Click the pencil **Edit** button.
4. Make the change.
5. Click **Commit changes**.
6. Wait for the **Actions** workflow to finish; the live site updates automatically.

For multiple-file changes, press the **`.` (period)** key while viewing the GitHub repository to open the `github.dev` browser editor.

## Local Preview (Optional)

```bash
gem install bundler
bundle install
bundle exec jekyll serve
```

Then open `http://localhost:4000`.

## Repository Structure

```text
.
├── .github/workflows/        # Automatic GitHub Pages deployment
├── _data/
│   ├── site.yml              # Lab identity/contact (central settings)
│   ├── home.yml              # Homepage content
│   ├── news.yml              # News items
│   ├── projects.yml          # Projects
│   ├── publications.yml      # Publications
│   └── navigation.yml        # Menu
├── _members/                 # Team-member profiles
├── _includes/                # Header/footer
├── _layouts/                 # Jekyll layouts
├── images/                   # Graphics and member images
├── research/                 # Research page
├── projects/                 # Projects page
├── publications/             # Publications page
├── team/                     # Team page
├── news/                     # News page
├── about/                    # About page
├── contact/                  # Contact page
├── index.md                  # Homepage template
├── MAINTAIN_SITE.md          # One-click maintenance center
├── EDITING_GUIDE.md          # Detailed editing instructions
└── DEPLOYMENT_GUIDE.md       # Deployment instructions
```

## Privacy and Publication Review

Only place information on the site that is suitable for public release. Review student names, photographs, sponsor/project details, unpublished work, and contact information before committing them to the public repository.

## Copyright and Licensing

See `COPYRIGHT.md`, `LICENSE.md`, and `THIRD_PARTY_NOTICES.md` for site-specific rights and open-source attribution.
