# budacastleguide.com — build notes

- Rebuild: `pip install markdown && python3 build.py` → writes `public/` (Cloudflare Pages output dir = `public`, no build command).
- Content: `content/<lang>/NN-slug.md` (front matter: slug, seo_title, meta). EN master first; a language is published once `content/<lang>/` exists. No PT: the guide has no Portuguese version.
- Bókun: channel `05d8f4e6-8b47-41bb-bba4-abf363f2eed2` (id 464163), experience `855066` (budapestt1). Every `[text](#audio)` becomes a Bókun opener; `&lang=` on non-EN pages. Lazy loader with mobile first-tap replay (from the SG template).
- Facts verified Dec 2026: see `content/facts.md`. Annual re-check: Dec 2027.
- Images: budapestt1 promo photos (our own product images).
- QA: `python3 ../tools/qa.py public` (copy in tools/qa.py) before every push.
- Analytics: GA4 via Cloudflare Zaraz on the zone — no code in the site.
