# sshtomar.github.io

Jekyll site, built and deployed by GitHub Actions on every push to `main`.

## Writing
- **Essay:** add `_posts/YYYY-MM-DD-title.md` with `layout: post`, `title` and `date`.
- **Short note:** create the `_notes` folder if needed and add `_notes/YYYY-MM-DD-anything.md`.
  The only front matter it needs is `date: YYYY-MM-DD`; no title. Notes appear in full, newest
  first, on `/notes/`, and the latest three on the home page. Each has a link of its own
  (`/notes/#file-name`). Notes are not in the RSS feed, and margin notes do not work inside them.
- **Project:** add an entry to `_data/projects.yml`.

## Margin notes
Put this on its own line, directly above the paragraph it belongs to:

    {% include sidenote.html text="What I think now." %}

Underline the phrase the note answers with `<span class="mark">the phrase</span>`.
To add a drawing, save an SVG in `_includes/sketches/` (see the README there) and
pass `sketch="name"`. On screens narrower than 820px the note sits above its paragraph.

The handwriting is the Caveat font, a stand-in for real pen strokes.

## Fonts
IBM Plex Mono and Caveat are self-hosted in `assets/fonts/`, both under the SIL Open
Font License (licence texts alongside).
