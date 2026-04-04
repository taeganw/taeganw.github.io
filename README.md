# TaeganWilliams.com

Personal website and blog for Taegan Williams, built with Jekyll for GitHub Pages.

## Local development

1. Install Ruby and Bundler.
2. Install dependencies:

   ```bash
   bundle install
   ```

3. Run the site locally:

   ```bash
   bundle exec jekyll serve
   ```

4. Open `http://127.0.0.1:4000/`.

## Publish changes

Push to the default branch used by GitHub Pages. Jekyll will build the site automatically.

## GitHub Actions

- `.github/workflows/validate.yml` builds the site on pull requests and pushes to `master`.
- `.github/workflows/deploy-pages.yml` builds and deploys the site to GitHub Pages on pushes to `master`.
- In the repository settings, set Pages to build from `GitHub Actions` so the deploy workflow is the publishing source.

## Add a new blog post

1. Create a Markdown file in `_posts/` using this filename format:

   ```text
   YYYY-MM-DD-title-slug.md
   ```

2. Add front matter like this:

   ```yaml
   ---
   title: Your post title
   description: One-sentence summary for SEO and cards.
   date: 2026-04-04 10:00:00 -0600
   categories:
     - Cybersecurity research
   tags:
     - research
     - example
   featured: false
   ---
   ```

3. Write the post in Markdown below the front matter.
4. If you want the post featured on the homepage, set `featured: true`.
5. Commit and push.

## Add or edit projects

- Project entries live in `_projects/`.
- Each project uses front matter for metadata such as title, summary, category, year, image, tags, and links.
- Featured homepage projects use `featured: true`.

## Update resume content

- Resume timeline and capability data live in `_data/resume.yml`.
- Navigation links live in `_data/navigation.yml`.
- Social/contact links live in `_data/social.yml`.
