# a-pouplin.github.io

Personal website, built with Jekyll and deployed to GitHub Pages by the workflow in `.github/workflows/jekyll.yml` on every push to `main`.

## Editing

- Bio: `_includes/bio.md`
- "What's New" timeline: `_data/timeline.yml` (newest entry first)
- Name and social links: `index.html`
- Navigation bar: `_data/navigation.yml`
- Styles: `style.scss` (variables in `_sass/_variables.scss`); timeline styles are in `_includes/timeline.html`

## Local preview

```sh
bundle install
bundle exec jekyll serve
```

## Attributions

Based on the [academic-jekyll](https://github.com/vsimkus/academic-jekyll) template, itself built on [Jekyll-Now](https://github.com/barryclark/jekyll-now) (see `LICENSE`).
