# isaactony.github.io

Portfolio site, built by GitHub Pages with Jekyll.

- Each project is a Markdown file in `_projects/`. Front matter: `title`, `summary`, `topic` (one of `topics` in `_config.yml`, used by the home page filter), `short` (the one-line description on the home page card), `date`, `tools`, `image` (the card picture and the social preview), optional `repo`.
- Images go in `assets/img/<project>/` and are used with `<figure><img src="/assets/img/..."><figcaption>...</figcaption></figure>`.
- Data files go in `assets/data/<project>/` and are linked from a Data section at the end of the article.
- Add `class="wide bordered"` to a figure for dashboard screenshots.
- The home page shows featured projects first, then the rest newest first with a topic filter. To feature a project, add `featured` (its position, 1 to 6), `skill` (the label on the card) and `built` (what was engineered) to its front matter.
- `_drafts/research.md` holds the research section for later. Jekyll does not publish drafts.
- Articles end with links to the older and newer project.
- `_config.yml` holds the role line, the LinkedIn URL (the links stay hidden while it is empty) and the default social preview image.
