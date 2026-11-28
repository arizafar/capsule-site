# Capsule

Website and privacy policy for Capsule, an Android app that extends the Now Bar.

- Site: https://capsule-site.arizafar.workers.dev/ (also https://arizafar.github.io/capsule-site/)
- Privacy policy: https://capsule-site.arizafar.workers.dev/privacy
- Support: gojeta.ai@gmail.com, or open an issue in this repository.

## Deploy to Cloudflare

Copy index.html, privacy.html, style.css and capsule-preview.gif to a clean folder, then:

    npx wrangler deploy --assets . --name capsule-site --compatibility-date 2026-11-01
