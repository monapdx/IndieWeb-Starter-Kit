# IndieWeb Starter Kit — development prototype

Open index.html locally, generate configuration, and replace indieweb.config.json. 

Copy your existing static website into site/ (keep a backup). 

Add identity snippets to your homepage. For generated posts use posts.json entries with slug, title, date (ISO), text. 

Enable microformats when generating posts. 

Run `python3 scripts/build.py` to produce _site/. 

For GitHub Pages, choose GitHub Actions as the Pages source. The included workflow deploys on main pushes; remove it if not wanted. 

Incoming display currently supports Webmention.io only; register and verify your domain separately. Validate the generated site before publishing.

Prototype limitations: outgoing Webmentions are not implemented; wizard exports configuration only, not a customized ZIP. Existing HTML is not automatically converted to microformats. Identity snippets require manual insertion. The build expects a site/ directory and conventional HTML closing tags. No live deployment or external service tests have been performed. Do not publish example.com configuration.
