# Media assets

Place owner-approved, commercially licensed media in this folder.

Suggested conventions:
- `hero-poster.webp`: compressed hero still image.
- `hero-video.mp4`: optional optimized hero footage if a video hero is added to the page.
- `fleet-<vehicle-name>.webp`: individual vehicle photographs.

Keep images appropriately sized for the web. Prefer WebP or AVIF for photographs, provide descriptive alt text in the HTML, and retain an image fallback for any video. Do not commit unlicensed stock media or very large original camera files.

The current page uses remote illustrative image URLs in its HTML. Adding a file here does not automatically change those image sources; update the relevant `src` attributes in `index.html` when replacing them.
