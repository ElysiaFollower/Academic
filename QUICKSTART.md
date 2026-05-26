# Quickstart

This directory is a trimmed AcademicPages/Jekyll homepage scaffold.

Edit these first:

1. `_config.yml`: name, email, university, GitHub username, site URL, profile links.
2. `_pages/about.md`: homepage biography, news, research interests, selected paper.
3. `_publications/2026-05-26-paper-template.md`: paper title, authors, links, citation.
4. `_pages/cv.md`: education, research experience, skills, awards.
5. `images/profile.png`: replace with your profile photo using the same filename.

For GitHub Pages, publish this folder as a repository named:

```text
your-github-username.github.io
```

Then update `_config.yml`:

```yaml
url: https://your-github-username.github.io
repository: your-github-username/your-github-username.github.io
```

Local preview, after Ruby/Jekyll dependencies are installed:

```sh
bundle install
bundle exec jekyll serve
```
