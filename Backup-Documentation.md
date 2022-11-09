Qi builds backup documentation on every push to the `main` branch, following the recipe in [Hosting Your Own Documentation](https://countvajhula.com/2021/05/22/migrating-your-racket-project-from-travis-to-github-actions/#ib-toc-anchor-5).

Briefly, the backup docs are built using a GitHub Action which deploys the docs to GitHub Pages at https://drym-org.github.io/qi/. The configuration for this job is in [`.github/workflows/docs.yml`](https://github.com/drym-org/qi/blob/main/.github/workflows/docs.yml).
