---
name: update-verifychat-site
description: Apply when changing or publishing the Verify Chat website so changes reach the site served on this server.
---

# Update the Verify Chat website

The project source is `/root/verify-landing/index.html`. The public site at `https://verifychat.cloud/` is served by Caddy from `/var/www/verifychat.cloud`; pushing to GitHub does not by itself update this directory. Confirm the current Caddy configuration and target before publishing, since the setup may change.

Make and check requested changes in the project first. Keep Russian and English versions consistent, and check grammar in both languages. Preserve unrelated changes.

When publication is authorized, update the relevant site files in the Caddy document root from the checked project files. Commit or push only when authorized. Check the public URL afterwards and confirm that it serves the requested changes in both language versions. If publication or verification fails, report the actual status and cause; do not claim the site is updated.
