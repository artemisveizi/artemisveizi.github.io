# artemisveizi.github.io

Personal site, built with [Jekyll](https://jekyllrb.com/) 4 and the
[minima](https://github.com/jekyll/minima) 2.5 theme, hosted on GitHub Pages.

## Local preview

Needs Ruby 3 or newer. On macOS the system Ruby is too old, so put
Homebrew's first:

```sh
export PATH="/opt/homebrew/opt/ruby/bin:$PATH"
bundle install
bundle exec jekyll serve     # http://localhost:4000
```

GitHub Pages currently builds with its own older toolchain (Jekyll 3.10, Ruby
Sass), not this `Gemfile`, so a clean local build doesn't guarantee a clean
deploy. See `.github/pages-deploy-spec.md` for the plan to close that gap.

## Adding a note

Copy `_notes/_template.md` to `_notes/<slug>.md` and fill in the front matter
(`title`, `date`, optional `kind` and `summary`). Files starting with `_` are
ignored by Jekyll, so the template itself is never published.

## Layout

| Path | What |
| --- | --- |
| `index.md`, `notes.md` | Home and Notes index |
| `_notes/` | Notes, research ideas, and prior work entries (plus `_template.md`) |
| `_layouts/`, `_includes/` | Overrides of minima's templates and note layout |
| `assets/main.scss` | All site styling, layered over minima |
| `assets/js/` | Intro-photo sizing |
| `assets/fonts/` | Self-hosted Computer Modern / Latin Modern subsets |
| `files/` | Thesis PDF |
