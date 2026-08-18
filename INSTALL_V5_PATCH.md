# Install the Version 5 maintenance patch

1. Download and unzip this patch.
2. In the GitHub repository `DrRanJin/DrRanJin.github.io`, upload the patch contents to the repository root, preserving folders.
3. Commit the replacements to `main`.
4. Delete `DESIGN_REFERENCE_V4.png` if it is still present.
5. Delete the old `preview/` folder if it is still present.
6. Open **Actions** and confirm `Deploy Jekyll site to Pages` completes successfully.
7. Refresh `https://DrRanJin.github.io/`.
8. For future edits, open `MAINTAIN_SITE.md` in the repository and use its direct edit links.

This patch retains the text affiliation "Virginia Tech" but removes the VT logo/wordmark. If you also want the university name removed from the site text, edit `_data/site.yml`.
