# robert-robison.github.io

Personal site, built with [Quarto](https://quarto.org).

    quarto preview --profile preview   # local review, drafts included
    quarto render                      # what gets published, drafts left out

Posts live in `blog/posts/<name>/index.qmd`. A post with `draft: true` is left out of the published site.

## Publishing

1. In the GitHub repo settings, under Pages, set the source to **GitHub Actions** (needed once, before merging this version to `main`).
2. Run the **Publish site** workflow by hand from the Actions tab. Pushing to `main` does not publish.
