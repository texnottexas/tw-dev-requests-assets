# tw-dev-requests-assets

Media assets for the Top War feature request pages published at
[2864tw.com](https://2864tw.com) by Server 2864.

This repository exists purely as a CDN origin. Nothing here is code. Files are
served through jsDelivr so that the main site's GitHub Pages artifact stays
small:

```
https://cdn.jsdelivr.net/gh/texnottexas/tw-dev-requests-assets@<tag>/<path>
```

## Layout

| Path      | Contents                                                        |
|-----------|-----------------------------------------------------------------|
| `video/`  | Screen recordings, H.264 MP4, max 1280px wide, 30 fps, no audio |
| `poster/` | Poster frame for each video, JPEG                                |
| `img/`    | Screenshots, WebP                                                |

Files are named `<request-number>-<slug>`, matching the request numbering on
`dev-requests.html`.

## Re-encoding

Source recordings are 120 fps captures and are not committed here. They are
re-encoded before publishing:

```bash
ffmpeg -i in.mov \
  -vf "scale='min(1280,iw)':-2:flags=lanczos,fps=30" \
  -c:v libx264 -profile:v high -preset slow -crf 28 \
  -pix_fmt yuv420p -movflags +faststart -an out.mp4

cwebp -q 84 -m 6 -resize <width> 0 in.png -o out.webp
```

jsDelivr will not serve a file larger than 20 MB. Keep every video under that.

## Publishing a new version

jsDelivr caches tagged paths permanently, so pages pin a tag rather than a
branch. To publish updated media, commit, then tag and push:

```bash
git tag -s v2 -m "Cycle 2 media"
git push origin main --tags
```

Then bump the tag in the consuming page. The URLs are written out literally, so
in `landing-page/pages/dev-requests.html` replace every `tw-dev-requests-assets@v1`
with the new tag:

```bash
sed -i '' 's|tw-dev-requests-assets@v1|tw-dev-requests-assets@v2|g' \
  landing-page/pages/dev-requests.html
```
