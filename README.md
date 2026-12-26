# Portfolio

A website for photography and music. It has no build step: GitHub Pages serves these files as they are.

Photography, Music and About are separate pages at `#photography`, `#music` and `#about`. They share `index.html` so that a track keeps playing between pages.

## Add work

1. Put the file in `photography` or `music`. Use JPEG, PNG or WebP pictures about 2,000 pixels wide, and MP3 tracks.
2. Add an entry for it in `works.json`. Work appears in the order it is listed.

Only `file` is needed for a picture. A track needs a `file`, a `link` or both.

```json
{
  "site": {
    "name": "Your name",
    "tagline": "One line about your work",
    "bio": "A few lines about you.",
    "email": "you@example.com",
    "links": ["https://www.instagram.com/yourname"],
    "cover": "photography/cover.jpg"
  },
  "photography": [
    { "file": "street.jpg", "title": "", "series": "City", "alt": "Rain on an empty street" }
  ],
  "music": [
    { "file": "first-song.mp3", "title": "First song", "album": "", "year": "2026", "link": "https://soundcloud.com/yourname/first-song" }
  ]
}
```

`cover` is an optional photo that replaces the mountains at the top. Leave it empty to keep them. Pictures with different `series` names get filter buttons.

This repository is public, so anyone can download the files in it.
