# Our Story

A scrolling scrapbook of Akhil & Lali's story — chapters, milestones, photo frames
and a bit of trivia, as a single self-contained HTML page.

**Live site:** https://akhilchamarthy.github.io/our-story/

## Running it locally

Opening `index.html` directly in a browser works for a quick look. To match how the
live site behaves (relative paths, images), serve the folder instead:

```bash
python3 -m http.server 8000
```

Then visit http://localhost:8000.

## Adding photos

Put the file in `pictures/`, then find the frame with the matching caption in
`index.html` and put the image *inside* its `.slot` div — keep the div, since the
frame shape and the scroll parallax both rely on it:

```html
<div class="slot"><img src="pictures/your-file.jpg" alt="..."></div>
```

One gotcha worth knowing: iPhone photos are usually **HEIC**, and renaming one to
`.jpg` does not convert it — Chrome can't decode HEIC and shows a broken image, even
though it looks fine in Finder and Preview. Convert properly first:

```bash
sips -s format jpeg -s formatOptions 85 input.HEIC --out pictures/output.jpg
```

## Deploying

GitHub Pages serves the `master` branch. Pushing updates the live site
automatically, usually within a minute.
