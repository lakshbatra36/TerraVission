# TerraVision — Static Site Snapshot

This repo contains a **saved snapshot** of the TerraVision web app,
captured via a page-saving tool.

## What's here

- `index.html` — entry point, with relative asset paths
- `assets/index-*.js` — the app's bundled/minified JavaScript (built output, not source)
- `assets/index-*.css` — the app's bundled/minified stylesheet

The visible platform badge/widget and its page-view logging script have been
removed from `index.html`, so no third-party branding appears in the UI.

## ⚠️ Important limitations

This is a **built/minified snapshot**, not the original source code:

- There is no readable component source (React/Vue/etc.), no build config,
  and no way to "develop" this further as-is — it's the compiled output only.
- The JS bundle itself still contains the underlying platform SDK internally
  (API base URL, auth token handling, hosted image URLs). None of this is
  visible in the UI, but it's why images, data, and login still work when
  you serve the site — those pieces were left untouched intentionally so
  the app keeps functioning. Fully scrubbing them would break the app.
- If you need actual editable source, you'd need to either export it from
  the original platform (if you have access to the project) or treat
  this JS bundle as a starting point for reverse-engineering, which is a
  much heavier task.

## Serving it

Any static file server works, e.g.:

```bash
npx serve .
# or
python3 -m http.server 8000
```

Then open `http://localhost:8000` (or `:3000` depending on the tool).
