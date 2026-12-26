# Portfolio

A website for art, photography and music. It has no build step: GitHub Pages serves these files as they are.

## Add work

1. Put the file in `art`, `photography` or `music`. Use JPEG, PNG or WebP pictures about 2,000 pixels wide, and MP3 tracks.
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
    "cover": "art/cover.jpg"
  },
  "art": [
    { "file": "harbor.jpg", "title": "Harbor", "year": "2026", "medium": "Oil on canvas", "size": "60 x 80 cm", "series": "Coast", "note": "", "alt": "Fishing boats at dusk" }
  ],
  "photography": [
    { "file": "street.jpg", "title": "", "series": "City", "alt": "Rain on an empty street" }
  ],
  "music": [
    { "file": "first-song.mp3", "title": "First song", "album": "", "year": "2026", "link": "https://soundcloud.com/yourname/first-song" }
  ]
}
```

Leave `cover` empty to keep the drawing at the top. Pictures with different `series` names get filter buttons.

This repository is public, so anyone can download the files in it.
