# Apex header

Self-injecting header for the Apex One sites. One script tag loads the CSS,
the markup and the behaviour.

```html
<script src="https://apex-header.rishi-916.workers.dev/apex-header.min.js" defer></script>
```

## Used by

- `www.apex-one.us` (Squarespace): the loader in the site-wide code injection.
- `tires.apex-one.us` (Shopify): a script tag in the theme layout.

## Change and release

1. Edit `src/`. Never edit `dist/` by hand.
2. Run `npm run dev` to build and serve the file locally.
3. Run `npm run deploy` to build and deploy the Cloudflare Worker.

Every site gets a release within about five minutes. The URL has no version
pin, so test before you deploy. To undo a release, run `npx wrangler rollback`.

The Worker serves only `dist/apex-header.min.js`. `dist/.assetsignore` holds
back every other file, and `dist/_headers` sets the cache time.
