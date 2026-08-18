# LDSV Lab Website — Version 4

This version implements the user-approved visual layout shown in the generated `imagegen.png` concept: compact navy navigation, split hero, five research-focus items, four featured-research cards, three-column news, and a compact four-column footer. Generated artwork crops are stored in `images/layout-v4/`.

# Laboratory of Data Science and Visualization Website

Version 3 is a GitHub Pages / Jekyll lab website with a visual upgrade inspired by the information hierarchy of the GitHub Security Lab site: bold hero, mission statement, activity metrics, research graphics, featured projects, news feed, and a richer footer.

## Included

- Home, Research, Projects, Publications, Team, News, About, Contact, and Copyright pages
- Current lab-member and selected-alumni profiles
- CV-derived publication and project datasets
- A new `_data/news.yml` news system
- Original/generated hero and research figures
- Responsive layout and mobile navigation
- Copyright and third-party notices
- GitHub Pages deployment workflow
- `DEPLOYMENT_GUIDE.md` and `EDITING_GUIDE.md`
- Self-contained `standalone-preview.html` for easy review

## Preview

Open `standalone-preview.html`, or build the Jekyll source:

```bash
gem install bundler
bundle install
bundle exec jekyll serve
```

Then open `http://localhost:4000`.

## Publish

See `DEPLOYMENT_GUIDE.md`. The included GitHub Actions workflow is the recommended route.

## Edit

See `EDITING_GUIDE.md`. Routine news, project, publication, and team updates are handled in YAML/Markdown.

## Privacy and accuracy

Review `PRIVACY_REVIEW.md` and `SOURCE_NOTES.md` before public deployment. The CV was used locally as the primary source for academic content.
