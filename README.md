# LetsMotivate Housekeeping

A conversion-focused Next.js + Tailwind CSS website for LetsMotivate Housekeeping,
a residential cleaning company serving Rockaway Park, Queens, NY and the
surrounding NYC boroughs.

## Getting started

```bash
npm install
npm run dev
```

Open http://localhost:3000 to view the site.

## Deploying to Vercel

1. Push this project to a GitHub repository.
2. Import the repo at https://vercel.com/new.
3. Vercel auto-detects Next.js — no extra config needed. Click Deploy.

## Notes / placeholders to update before launch

- Contact and quote forms currently simulate submission on the client only.
  Wire them up to an email service (e.g. Resend, SendGrid) or a form backend
  (e.g. Formspree) via an API route before going live.
- Pricing figures in `components/Pricing.tsx` and `components/Services.tsx`
  are placeholders — confirm real rates before publishing.
- The Google Maps embed in `components/ServiceAreas.tsx` uses a keyless
  query-based embed. For a pinned business location, swap in a Google Maps
  Embed API URL with your API key.
- Add real project photos to `components/Gallery.tsx` when available.
- `components/siteConfig.ts` holds the business name, phone, email, and
  address in one place — update it there and it updates across the site.
