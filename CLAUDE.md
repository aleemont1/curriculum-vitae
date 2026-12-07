# CLAUDE.md · curriculum-vitae

Alessandro Monticelli's full CV in LaTeX, in English and Italian, published at https://aleemont1.github.io/curriculum-vitae/. This file is the stable context for whoever works here, people or Claude: keep it short and true. The README has the full guide.

Talk to Alessandro in Italian; keep docs, code and comments in this repo in English.

## Related repos

- `aleemont1/one-page-cv` is the one-page version, with the same structure. A fact that changes here usually changes there too.
- `aleemont1/aleemont1.github.io` is the portfolio aleemont.dev, and its `site/content.toml` uses the CV as a source. When a fact changes, point out whether the portfolio or LinkedIn need the same change.

## How it works

- `resume.tex` (English) and `resume-it.tex` (Italian) hold the content; `preamble.tex` holds the shared packages and macros.
- `resume-signed.tex` and `resume-it-signed.tex` add the GDPR clause, date and signature from `signature.tex`, which is identical in both CV repos.
- `.github/workflows/deployLaTeX.yml` compiles the four variants with XeLaTeX on every push and PR, and fails if a PDF is too long (plain 2 pages, signed 3). On `main` it publishes the plain PDFs and `site/` to GitHub Pages. The landing page's "Last updated" is the day the last change to a `.tex` file reached `main`.
- `.github/workflows/signed.yml` builds the signed PDFs on demand into an encrypted zip. They are never published.

## Commands

```sh
xelatex resume.tex
xelatex resume-it.tex
pdfinfo resume.pdf | grep Pages
```

A local build needs TeX Live with `fontawesome5`. Without it, rely on CI: every PR check reports the page count.

## Rules

- Every claim must be true and come from Alessandro. Never invent, round up or embellish; if a detail is missing, ask.
- English and Italian change together, with the same meaning.
- Respect the page limits. When adding something, propose what to cut.
- Work on a branch and open a PR. Merge only when CI is green and Alessandro has approved the final text.
- Never commit `signature.png`, built PDFs or secrets.

## Backlog

The issues and open PRs of this repo, for both CVs.
