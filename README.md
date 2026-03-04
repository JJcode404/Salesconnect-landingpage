# SalesConnect Landing Page

SalesConnect is a single-page marketing site for a WhatsApp-first sales outreach platform. It highlights product value, team workflows, pricing, testimonials, FAQ, and links users to the organization app.

## Live Product Link

- Organization app: `https://org.sales-connect.site`

## Features

- Hero section with clear product positioning and CTA
- Product feature grid (automation, team collaboration, billing, permissions)
- Workflow section with animated step highlights
- Team-structure and use-case sections
- Dynamic pricing cards loaded from billing API
- Testimonials, FAQ accordion, sticky nav, and back-to-top button
- Responsive mobile menu and mobile-friendly layout

## Tech Stack

- `HTML5` (single page: `index.html`)
- `CSS3` (inline styles inside `index.html`)
- `Vanilla JavaScript` (inline script for UI interactions + pricing fetch)
- Static assets in `assets/` (images, fonts, CSS/JS vendor files)

## Project Structure

```text
Salesconnect-landingpage/
|- index.html
|- README.md
`- assets/
   |- css/
   |- fonts/
   |- images/
   `- js/
```

## Run Locally

Because this is a static site, you can run it with any local static server.

1. Move into the project:

```bash
cd /home/jj/repo/Salesconnect-landingpage
```

2. Start a local server (example):

```bash
python3 -m http.server 5500
```

3. Open:

```text
http://localhost:5500
```

## Configuration

The page supports two runtime config values via `<body>` data attributes:

```html
<body data-api-base-url="" data-org-app-url="https://org.sales-connect.site">
```

- `data-api-base-url`: Base URL for backend API calls (used for `/billing/plans`)
- `data-org-app-url`: Organization app URL used by CTAs and pricing actions

Optional global JS overrides are also supported:

- `window.SALES_CONNECT_API_BASE_URL`
- `window.SALES_CONNECT_ORG_APP_URL`

## Billing API Contract

Pricing cards attempt to load from:

- `GET /billing/plans`

Expected response shape:

```json
{
  "data": {
    "plans": [
      {
        "code": "GROWTH",
        "name": "Growth",
        "description": "5,000 monthly messages",
        "messageLimit": 5000,
        "amount": 115,
        "currency": "USD",
        "periodDays": 30
      }
    ]
  }
}
```

If the request fails, built-in fallback plans are rendered on the page.

## Deployment

This project can be deployed as static hosting on services like:

- Netlify
- Vercel (static)
- GitHub Pages
- Nginx/Apache static hosting

Deploy the repository root and ensure `index.html` is served as the entry page.

## Notes

- Copyright footer currently shows `2026`.
- Some footer links (for example `#api`) are placeholders and can be connected to real sections/pages when needed.
