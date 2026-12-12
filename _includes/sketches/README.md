Drawings for margin notes live here as SVG files.

Each file is a bare `<svg viewBox="0 0 240 H">` holding only geometry
(`path`, `line`, `circle` and so on) with no stroke or fill attributes:
the page's stylesheet applies the ink. Name it `something.svg` and use it
with `{% include sidenote.html sketch="something" text="..." %}`.
