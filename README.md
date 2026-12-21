# Horacio Larreguy — academic website

This static website includes the complete set of eleven pages in the existing Google Sites website, updated to reflect the December 2026 CV. It uses ordinary HTML and CSS; it has no external build dependencies, scripts, accounts, or analytics. The English and Spanish CV PDFs are in `files/`.

## Preview

Extract the ZIP, then double-click `index.html` to review the website locally. Before posting the files, review the CVs for any personal information you do not wish to publish (e.g., citizenship and family information). Confirm that the shared PDF links are public. The old site’s supplementary links, student-thesis titles, and data resources were preserved where applicable; old manuscript links were superseded by the current CV.

## Publish on GitHub Pages (free public repository)

1. Sign in to GitHub or create a free account. Create a public repository named **YOUR-USERNAME.github.io**, replacing YOUR-USERNAME with your actual GitHub login. Alternatively, create a public project repository.
2. Upload the **contents** of this extracted folder (not the enclosing folder) to the repository, preserving the `files` folder. Commit to the `main` branch. Make sure `index.html` is at the repository root. The included `.nojekyll` file disables an unnecessary Jekyll build.
3. Open the repository's Settings → Pages. Under Build and deployment, choose "Deploy from a branch", branch `main`, folder `/ (root)`, and Save. Wait for GitHub to show the published URL. The default user-site URL is https://YOUR-USERNAME.github.io/; a project URL also works because navigation and file links are relative.
4. Check the published page and both CV downloads in a private/incognito window. Site editing is simply updating the HTML files or replacing files/CV_EN.pdf and files/CV_ES.pdf.

Official guide: https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site

## Search engine indexing

Each page has a distinct HTML title, a meta description, standard text and internal links, mobile-friendly CSS, and an index/follow directive. robots.txt allows all crawlers. These are technical foundations, not a promise of ranking or indexing.

Once the actual URL is known:
- In Google Search Console (https://search.google.com/search-console/), add the published URL as a property and verify ownership using the HTML verification file or another available verification method.
- Inspect the homepage URL and request indexing. Submit a sitemap containing actual absolute page URLs if useful. No sitemap or canonical hostname is supplied because the actual GitHub username and site address are not yet known.
- Link to the new website from your current Google Sites page, Google Scholar profile, ITAM profile and other professional pages. Avoid deleting the old Google Sites immediately.
- Once you settle on the final URL, replace the Google Sites URL in the CV header and replace the old supervised-theses URL with the new published page URL; then recompile both CVs from the separate LaTeX sources.

A custom domain is optional and may involve a domain registration fee. You do not need one for GitHub Pages.

## Content and maintenance

- The complete publications page separates journal publications, books/other publication types, and revise-and-resubmit papers. The discipline pages are subsets.
- The working papers and work in progress pages are based on the current CV; superseded titles and a duplicate project were removed.
- The main publication metadata and manuscript links follow the December 2026 CV. The Latin American Economic Review citation is amended to reflect the publisher's already-published volume 34 article.
- Older supplementary links (replication, preregistration, policy notes, coverage) were retained when applicable. Do not interpret retained older links as independently verified.
- The student-thesis archive was preserved, and the current CV's doctoral placements and external examiner entries were appended. Review the existing "in progress" entries for changes only you can confirm.
