# Tran Quoc Dang — Portfolio

Personal website built with Jekyll and deployed on GitHub Pages.

## Stack

- Jekyll and Liquid for static generation
- Sass for site styling
- Vanilla JavaScript for the mobile menu and theme preference
- GitHub Actions and GitHub Pages for deployment

Project details live in `_data/projects.yml`. English pages are at the site root; Vietnamese pages are under `/vi/`.

## Local development

Ruby and Bundler are required.

```bash
bundle install
bundle exec jekyll serve
```

Open <http://127.0.0.1:4000/>.

Create a production build with:

```bash
JEKYLL_ENV=production bundle exec jekyll build
```

## Content map

- `index.md` and `vi/index.md`: English and Vietnamese homepages
- `research.md` and `vi/research.md`: publications and research projects
- `_layouts/portfolio.html` and `vi/portfolio.md`: education, experience, skills, and projects
- `_data/projects.yml`: structured project and research entries
- `_posts/`: writing
- `_sass/main.scss`: site styling and responsive layouts

## Analytics

Cloudflare Web Analytics records page views through its JavaScript beacon.

## Deployment

GitHub Pages builds and deploys the `master` branch. The `.github/workflows/jekyll.yml` workflow checks Jekyll builds on pushes and pull requests.

## License

See [LICENSE](LICENSE) for the repository's GPL-2.0 terms.
