# Note di governance · blog

A standalone blog (design B: white, IBM Plex Sans/Serif/Mono, accent #0B4FD6), reached from the main site's Blog button.
Home page: `/blog/` (this folder's `index.html`). It lists the posts in `posts.json`, with an IT/EN switch.

## Adding a post
1. Put the post page at `blog/<slug>/index.html` (images in `blog/<slug>/img/`). Link back to `../` (blog home) and `../../` (main site).
2. Add an entry to `blog/posts.json` (sorted by date automatically, newest first):

```json
{
  "slug": "chi-comanda-quando-i-soldati-sono-macchine",
  "title": "Titolo in italiano",
  "title_en": "English title",
  "date": "2026-12-16",
  "area": "istituzioni",
  "excerpt": "Una o due frasi.",
  "excerpt_en": "One or two sentences.",
  "readtime": "14 min",
  "langs": "IT · EN",
  "cover": "<slug>/img/cover.jpg"
}
```

Only `slug`, `title` and `date` are required. `area` is one of `concetti`, `norme`, `istituzioni`, `casi`.
Use `"url"` instead of the slug folder to link somewhere else.
The chosen language is remembered in localStorage (`ng-lang`) and shared with the post pages.
