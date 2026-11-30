# Logo Stamp

A browser tool that adds a logo to a batch of photos. For each photo it finds the calmest spot (plain sky or background), places the logo there without covering the subject, and exports full-resolution copies. The original files are never changed.

## Features
- Smart placement: picks the corner or edge with the least detail in each photo
- Auto logo colour: white on dark areas, black on light areas, or the logo's original colours
- Per-photo override of the logo position
- Adjustable logo size, distance from the edge and opacity
- Accepts photos, folders, or a Google Drive download `.zip`
- Exports full-size JPG (95% quality) or PNG copies, one at a time or as a zip

## Use
Open `index.html` in a browser, or host it with GitHub Pages. Everything runs in the browser, and no photos are uploaded anywhere.

## Tech
Plain HTML, CSS and JavaScript using the Canvas API. [fflate](https://github.com/101arrowz/fflate) handles zip files.
