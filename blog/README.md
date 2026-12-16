# Blog · AI governance

Home page: `/blog/` (this folder's `index.html`). It lists the posts in `posts.json`.

## Adding a post
1. Put the post page at `blog/<slug>/index.html`.
2. Add an entry to `blog/posts.json` (order does not matter, posts are sorted by date, newest first):

```json
{
  "slug": "who-audits-clinical-ai",
  "title": "Who audits a clinical AI model?",
  "date": "2027-01-10",
  "excerpt": "One or two sentences shown on the card.",
  "tags": ["Regulation", "Healthcare"],
  "readtime": "6 min read",
  "cover": "who-audits-clinical-ai/cover.jpg"
}
```

Only `slug`, `title` and `date` are required. `cover` is optional (a generated cover is drawn without it).
Use `"url"` instead of the slug folder to link somewhere else. `"video": true` + `"duration"` add a play badge.
Preview the card layout with example posts at `/blog/?demo`.
Post pages should link back to `../` (blog home) and `../../` (main site), and reuse the palette:
bg #04060a, ink #e9eef2, accent #3ff0d0, hot #ff5a7a; fonts Sora (titles), Manrope (body), IBM Plex Mono (labels).
