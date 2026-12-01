# Hotel Awadh Shree Palace

Vite + React website for Hotel Awadh Shree Palace in Ayodhya. The project preserves the premium ivory, maroon and gold design while adding multi-page SEO, structured data, responsive images, accessibility improvements and direct-enquiry conversion paths.

## Run locally

Use Node.js 24 and the checked-in lock file. [Project preview](https://awadhshree.vercel.app/).

```bash
git clone https://github.com/Anant23452/Awasdh-Shree-palace.git
cd Awasdh-Shree-palace
npm ci
npm run dev
```

Open the local address printed by Vite.

## Production build

```bash
npm run build
npm run preview
```

The build creates crawlable route-specific HTML for `/`, `/rooms`, `/amenities`, `/gallery`, `/location`, `/about`, `/contact`, `/faq`, `/ayodhya-travel-guide` and `/hotel-near-ram-mandir-ayodhya`. It also creates a branded `404.html`.

## SEO and production files

- `src/seo.js` — verified hotel details, page titles, descriptions and JSON-LD data
- `src/components/SEO.jsx` — browser metadata and structured-data synchronisation
- `scripts/prerender.mjs` — route-specific static HTML generation
- `public/robots.txt` — crawler rules and sitemap reference
- `public/sitemap.xml` — canonical pages and important hotel images
- `public/site.webmanifest` and favicon files — browser and device branding
- `vercel.json` — clean URLs, apex-to-www redirect and security/cache headers

The canonical production origin is `https://www.awadhshreepalace.com`. Do not enable the old Vercel-domain redirect until the custom domain is connected and serving correctly.

## Image workflow

High-quality original photographs are preserved in `source-assets`. Responsive WebP variants and the social sharing image live in `public/assets/optimized`.

Regenerate them after replacing a source photograph:

```bash
npm run optimize:images
```

The hero is preloaded and uses high fetch priority. Below-the-fold images use responsive sources, explicit dimensions and lazy loading.

## Analytics preparation

`src/analytics.js` sends prepared `availability_check`, `room_enquiry`, `whatsapp_click`, `phone_click` and `directions_click` events to `window.dataLayer`. No tracking script or ID is included until the hotel supplies its official analytics property.

## Owner Studio

Owner Studio lets the hotel owner directly:

- update every room's nightly price;
- upload or remove gallery images;
- add or remove hotel features and facilities.

Published changes are stored in Upstash Redis through a protected Vercel API. Prices, photos and features therefore remain the same on every phone and computer. Public pages load the latest shared content on opening and refresh it when the browser tab becomes active again. A local browser copy is retained only as an offline fallback.

### Enable shared owner changes on Vercel

1. Open the Vercel project, go to **Storage / Marketplace**, install **Upstash Redis**, and connect it to this project.
2. Add the Upstash REST credentials as `STORAGE_URL` and `STORAGE_TOKEN`. The API also automatically supports `UPSTASH_REDIS_REST_URL` / `UPSTASH_REDIS_REST_TOKEN` and the older `KV_REST_API_URL` / `KV_REST_API_TOKEN` names.
3. In **Project Settings → Environment Variables**, add `OWNER_ADMIN_KEY` with a private password of at least 18 characters. This variable must not start with `VITE_`.
4. Set `VITE_ENABLE_OWNER_STUDIO=true` if it was previously disabled.
5. Redeploy the project so the new server variables are available.

The production password is checked only by `api/site-content.js`; it is not bundled into the public frontend. Failed sign-in attempts are temporarily rate-limited. Do not commit a real `.env` file or share `OWNER_ADMIN_KEY`.

For normal `npm run dev`, Vite does not run the Vercel API directory. The dashboard uses development-only local mode. Configure `VITE_OWNER_PASSCODE` in your ignored local `.env` before testing the owner area; a nonfunctional documentation example is `VITE_OWNER_PASSCODE=<set-your-local-demo-passcode>`. This browser-visible development value is not a production secret. Use `vercel dev` when testing the full server-backed flow locally.

## Information still needed from the hotel

Before final launch, confirm the official email address, Google Business Profile URL, social profile URLs, cancellation/payment policies and whether both listed phone/WhatsApp numbers should remain public. Add only owner-verified information.

## Recommended launch checklist

1. Connect `www.awadhshreepalace.com` to Vercel and verify HTTPS.
2. Confirm the apex domain permanently redirects to `www`.
3. Only after the custom domain works, redirect the production Vercel alias to the canonical domain.
4. Verify the site in Google Search Console and submit `/sitemap.xml`.
5. Match the hotel name, address and phone exactly in Google Business Profile.
6. Add official GA4/Tag Manager IDs and mark enquiry actions as conversions.
7. Validate Hotel and FAQ JSON-LD in Google Rich Results Test.

The availability form creates a pre-filled WhatsApp enquiry. It does not confirm a reservation or process payment; the hotel team confirms availability and the final amount personally.

## Validation status

The package provides build, preview, and image-optimization commands; it does not include an automated test script. Treat the launch checks above as checks to perform in the actual deployment, not as completed certifications. Keep business details and owner permissions verified with the hotel.
