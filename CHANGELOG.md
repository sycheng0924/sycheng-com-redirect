# Changelog

## v1.0.1 – 2026-12-09
- HTTPS fixed (settings only, no file change): GitHub had not issued a certificate for sycheng.com, so
  https://www.sycheng.com showed Chrome's "Your connection is not private". Removing and re-adding the custom domain
  got a certificate for sycheng.com and www.sycheng.com (approved, expires 2027-03-09, GitHub renews it); "Enforce
  HTTPS" is on. If the warning ever comes back: Settings → Pages → remove the custom domain, Save, add it back.

## v1.0.0 – 2026-12-09
- Redirect page from sycheng.com and www.sycheng.com to https://jsvk.co.uk (home page and a 404 page for any
  other path).
