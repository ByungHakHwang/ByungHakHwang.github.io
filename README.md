# ByungHakHwang.github.io

Personal homepage of Byung-Hak Hwang, served at <https://byunghakhwang.github.io>.

## Structure

| Path | Content |
|---|---|
| `index.md` | Home page (introduction, link to CV) |
| `papers.md` | List of papers and preprints |
| `gallery.md` | Photo gallery |
| `CV/CV_Hwang.tex`, `CV/CV_Hwang.pdf` | CV source and compiled PDF (linked from the home page) |
| `_config.yml` | Site settings (title, header menu, footer contact) |
| `_layouts/`, `_includes/`, `_sass/`, `assets/` | Theme templates, styles, and images |

## Updating

- **New paper**: add an entry at the top of `items:` in `papers.md`
  (`title`, `arxiv`, `coauthor`, `journal`, `description`). Quote titles containing `:` or `$`.
- **CV**: edit `CV/CV_Hwang.tex`, compile with `latexmk -pdf CV_Hwang.tex` inside `CV/`,
  and commit the updated `CV_Hwang.pdf`.
- **Local preview**: `bundle install && bundle exec jekyll serve`.

The site is deployed by GitHub Pages from the `branch1` branch.

## Credits

Built on the [Bay](https://github.com/eliottvincent/bay) Jekyll theme by Eliott Vincent (MIT License, see `LICENSE.md`).
