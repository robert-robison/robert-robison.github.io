# robert-robison.github.io

Personal site, built with [Quarto](https://quarto.org).

    quarto preview --profile preview   # local review, drafts included
    quarto render                      # what gets published, drafts left out

Posts live in `blog/posts/<name>/index.qmd`. A post with `draft: true` is left out of the published site.

## Publishing

Every push to `main` publishes the site within a few minutes. The **Publish site** workflow can also be run by hand from the Actions tab. The Pages source in the repo settings must stay on **GitHub Actions**.
