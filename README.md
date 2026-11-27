# Bitcoin Talks (reveal.js + Markdown)

```
.
├── index.html        # landing page linking both decks
├── supply/
│   ├── index.html    # reveal.js shell (CDN)
│   └── slides.md     # edit this
└── spv/
    ├── index.html
    └── slides.md     # edit this
```

## Slide syntax
- `---` new slide (horizontal)
- `--` sub-slide (vertical)
- `Note:` speaker notes (press `S` while presenting)

## Run locally
Markdown is fetched, so don't open the file directly:
```
python3 -m http.server 8000
```
Then visit http://localhost:8000

## Deploy
1. Push to GitHub
2. Settings → Pages → Deploy from branch → `main` / root
3. Live at `https://<user>.github.io/<repo>/`

## Handy keys
`F` fullscreen · `S` speaker view · `Esc` overview · `?` help
