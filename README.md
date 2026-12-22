# Granzular Articles

A collection of technical writing on software engineering, computer science, and related areas of technology.

The repository contains the source Markdown files and Jekyll configuration used to publish the articles as a GitHub Pages site.

## Published site

**[Read the articles](https://granzular.github.io/articles/)**

## Articles

| Article | Focus |
| --- | --- |
| [Beyond Correctness: An Investigation into the Epistemic Reliability of Large Language Models](https://granzular.github.io/articles/llm-epistemic-reliability/) | Model disagreement, evidence handling, correction behaviour, and the limits of AI-assisted verification. |
| [OAuth 2.0 vs OAuth 2.0 + PKCE: A Practical Comparison](https://granzular.github.io/articles/basic-oauth-vs-pkce/) | A practical comparison of the OAuth 2.0 Authorization Code Flow and PKCE. |

## Repository structure

- `_config.yml` — Jekyll site configuration.
- `index.md` — Published website homepage and article index.
- `*.md` — Article source files.
- `.github/workflows/pages.yml` — GitHub Actions workflow for building and deploying the site.
- `scripts/` — Supporting scripts.
- `tutorial_notes/` — Working notes and learning material.

## Local development

You need Ruby and RubyGems installed.

1. Install Jekyll, the Minima theme, and the plugins used by the site:

   ```sh
   gem install jekyll minima jekyll-feed jekyll-seo-tag
   ```

2. From the repository root, start the local server:

   ```sh
   jekyll serve --baseurl ""
   ```

3. Open [http://localhost:4000](http://localhost:4000) in your browser. Jekyll rebuilds the site when you save changes; refresh the page to see them.

Use the empty local base URL because the production site is published under GitHub Pages' `/articles` path.

## Publishing

The site is built with Jekyll and deployed to GitHub Pages through GitHub Actions.

- Changes pushed to `main` trigger the deployment workflow.
- Pull requests targeting `main` run the build job so the site can be checked before deployment.
- The deployment job runs only after a successful build on a non-pull-request event.

Article pages use Jekyll front matter for layouts, titles, dates, and permalinks. Internal links in published Markdown should use Jekyll's `relative_url` filter so they continue to work when the site is served from the repository's `/articles` base path.

## Contributing and corrections

Corrections, technical feedback, and suggestions are welcome through GitHub issues or pull requests. Please include enough context or references to make technical claims independently verifiable.

---

**Author:** [Granzular](https://github.com/Granzular)  
**Source:** [github.com/Granzular/articles](https://github.com/Granzular/articles)
