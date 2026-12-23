# moiretomarceline.com

Source files for Marceline Steffano Bonilla's website, built with
[Jekyll](https://jekyllrb.com/) and the [al-folio](https://github.com/alshedivat/al-folio) theme.

**You never need to touch the `master` branch or run a deploy script.** Edit files on the
`main` branch, and GitHub rebuilds and publishes the site for you in about 2 minutes.

## Where things live

| What you want to change | File to edit |
| --- | --- |
| Your bio on the home page | `_pages/about.md` |
| The line under your name, the caption under your photo | `_pages/about.md` (top section) |
| Your profile photo | replace `assets/img/prof_pic.jpg` |
| Your CV page | `_data/cv.yml` |
| The repositories page | `_data/repositories.yml` |
| Name, email, blog title, site-wide settings | `_config.yml` |
| Blog posts | the `_posts` folder |
| Unfinished posts (not shown on the site) | the `_drafts` folder |
| The demos page | `_pages/demos.md` |
| Lecture PDFs | the `assets/pdf` folder |

## Editing on github.com (easiest)

1. Open the file on GitHub and click the pencil icon (✏️) to edit.
2. Make your change, then click **Commit changes…** and commit to `main`.
3. Wait about 2 minutes. You can watch progress in the repo's **Actions** tab.
   A green check means it's live; a red ✗ means something broke (click it to see why).

To upload a file (a photo or a PDF), open the folder on GitHub, then
**Add file → Upload files**.

## Adding a blog post

Create a new file in `_posts` named `YEAR-MONTH-DAY-short-name.md`, for example
`_posts/2027-01-15-hodge-star.md`. Start it with this header, then write the post below it in
[Markdown](https://www.markdownguide.org/basic-syntax/). Math works with `$$ ... $$`.

```markdown
---
layout: post
title: A Title for the Post
date: 2027-01-15
description: One line that shows up in the blog list.
---

Your text here. Inline math like $$ \omega = dx \wedge dy $$ works too.
```

### Adding a lecture-notes PDF as a post

**Easiest:** in Terminal, inside the site folder, run

```
bin/new-pdf-post
```

It asks for the PDF (you can drag one or several in from Finder at once), and for each one a title, a date (press Enter for today)
and a one-line description. Then it copies the PDF into `assets/pdf`, creates the post, and
offers to publish it for you.

**By hand:**

1. Upload the PDF to `assets/pdf`, for example `assets/pdf/my_notes.pdf`.
2. Create a post whose header has a `redirect` line, so clicking the post opens the PDF:

```markdown
---
layout: post
title: My Notes
date: 2027-01-15
description: Introduction to something.
redirect: /assets/pdf/my_notes.pdf
---
```

### Drafts

Files in `_drafts` are not published. When a draft is ready, move it into `_posts` and add
the date to the front of its file name.

## Updating the Coulomb's law demo

The demo's files live in their own repo,
[coulomb-law-demo](https://github.com/mar-celine/coulomb-law-demo). Each time this site is
published, it picks up the latest version and puts it at `/coulomb-law-demo/`. Pushing to the
demo repo doesn't publish this site by itself, so after changing the demo, run this here:

```
git commit --allow-empty -m "Update demo"
git push
```

The demo doesn't appear in a preview on your own computer, only on the published site.

## Previewing on your own computer (optional)

You only need this if you want to see changes before publishing.

1. Install Ruby 3.3 and ImageMagick (on a Mac: `brew install rbenv imagemagick`, then
   `rbenv install 3.3.6`).
2. In this folder, run `bundle install` once.
3. Run `bundle exec jekyll serve` and open <http://localhost:4000>. The page refreshes when
   you save a file. Press Ctrl+C to stop.

## How publishing works (for reference)

`.github/workflows/deploy.yml` builds the site with Jekyll and publishes it to GitHub Pages
on every change to `main`. The custom domain is set in the repo's **Settings → Pages** and in
the `CNAME` file. The old `master` branch holds the site as it was last built by hand in
2023 and is no longer used.
