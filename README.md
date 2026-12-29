
# EVL-Website

This repository contains the source code for the official website of the Electronic Visualization Laboratory (EVL) at the University of Illinois Chicago (UIC). Built on the [al-folio](https://github.com/alshedivat/al-folio) Jekyll theme, the site highlights EVL's interdisciplinary work in virtual reality, visualization, advanced computing, and interactive design.

## Features

- 📱 Responsive design for desktop, tablet, and mobile
- 🧠 Academic-focused layout with support for publications, news, and projects
- ✏️ Easy content editing with Markdown and YAML
- 📚 BibTeX integration for publication management
- 🚀 Deployment-ready for UIC web infrastructure

## Getting Started

### Prerequisites

To build and serve the site locally, ensure you have:

- [Ruby](https://www.ruby-lang.org/en/) (3.2 or newer; Bundler 4 requires it)
- [Bundler](https://bundler.io/)
- [Jekyll](https://jekyllrb.com/)

### Installation

Clone the repository:

```bash
git clone https://github.com/uic-evl/EVL-Website.git
cd EVL-Website
```

Install dependencies:

```bash
bundle install
```

## Development Workflow

To make updates to the website, follow this Git branching strategy:

```bash
git checkout deployment
git pull origin deployment
git switch -c a-new-update  # name the branch as you like

# edit the files or add new files
git add [new files]
git commit -m "a new update"
git push origin a-new-update

git checkout deployment
```

Then go to GitHub to create a pull request:

- Merge `a-new-update` into the `deployment` branch.
- GitHub may prompt you to create a pull request; if not, navigate to the branch and click “New pull request.”
- Select `deployment` as the base branch.
- Check for conflicts.
- Add Mike or Luc as a reviewer.
- Wait for approval and merge.

## Testing Locally

To preview your changes:

```bash
bundle exec jekyll serve --host 0.0.0.0
```

Then open [http://localhost:4000](http://localhost:4000) in your browser.

## Deployment

Merging into `deployment` deploys the site. The "Deploy via Tailscale" workflow (`.github/workflows/deploy_tailscale.yml`) runs on every push to `deployment`: it joins the EVL tailnet, connects to the web server `www` over SSH and runs the `DEPLOY` script there.

To redeploy without a new commit, open the workflow under the repository's Actions tab and choose "Run workflow".

The workflow reads the secrets `TS_OAUTH_CLIENT_ID`, `TS_OAUTH_SECRET` and `WWW_SSH_KEY`.

## Content Structure

- `_pages/` – Static site pages
- `_news/` – News posts, one folder per year
- `_projects/` – Research and design projects
- `_data/` – Site-wide data including people (`_data/people.csv`, rules in `_data/people-README.md`), grants and courses
- `_bibliography/` – Publications (`papers.bib`; see `_bibliography/README-bib.md`)

Refer to [al-folio documentation](https://github.com/alshedivat/al-folio) for advanced customization.

## Impact page

The [Impact](https://www.evl.uic.edu/impact/) page (`_pages/impact.md`) counts, per calendar year:

| Row | Comes from |
|---|---|
| Publications | the bibliography the Publications page renders, entries with an EVL faculty or emeritus author (`_data/people.csv`) |
| Citations | OpenAlex, for the same entries |
| PhD graduates | the `alumni` column of `_data/people.csv` ("PhD 25") |
| Funded projects, new funding | `_data/grants.csv`, including grants that have ended |
| Open repositories | the organizations in `_data/repositories.yml` |
| Package downloads | the packages in `_data/impact.yml`, from PyPI and npm |

`_plugins/impact.rb` counts every row at each build, so a new paper, grant, graduate or repository shows up on the next deploy. Citations, repositories and downloads come from `_data/impact_metrics.json`, which the "Impact numbers" workflow (`.github/workflows/impact.yml`) collects with `_impact/collect.mjs` and commits. It runs every Monday and whenever the bibliography, the repository list or `_data/impact.yml` changes.

To count a new package, add it under its repository in `_data/impact.yml`.

Secrets the workflow reads:

- `IMPACT_STARS_TOKEN`: a classic personal access token with `public_repo` scope from someone who can push to the listed repositories. GitHub lists when each star was given only to such a token; for other repositories, stars count from the first collection on.
- `OPENALEX_KEY` (optional): an OpenAlex API key, which raises how many titles each run can look up.

To collect the numbers locally (they are not committed from a local run):

```bash
npm ci
GITHUB_TOKEN=<token> node _impact/collect.mjs
```

## Contributing

We welcome contributions! Please open an issue or submit a pull request with suggested changes or improvements.

## License

This project is licensed under the [MIT License](LICENSE).

## Acknowledgments

Based on the [al-folio](https://github.com/alshedivat/al-folio) Jekyll theme by [alshedivat](https://github.com/alshedivat).

---

For more information, visit [evl.uic.edu](https://www.evl.uic.edu/).
