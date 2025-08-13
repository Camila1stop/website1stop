# 1 Stop Mortgage Group — Free Static Website

This is a free, customizable mortgage broker website ready for **Netlify** (recommended) or **GitHub Pages**. It includes:
- Lead form (Netlify Forms by default; optional Formspree)
- Products grid, closed loans, reviews carousel
- Careers section for recruiting loan originators
- Thank-you and Privacy pages
- Mobile-first, fast, and SEO-friendly

## Quick start (Netlify — free hosting)
1. Create a free account at Netlify.
2. Drag and drop this folder into the Netlify dashboard (or connect a GitHub repo).
3. Netlify will deploy the site. Copy your new site URL.
4. In Netlify **Site settings → Domain management**, add your custom domain `1stopmortgagegroup.com`.
5. In GoDaddy DNS, set the domain to point to Netlify (Netlify shows exact DNS records to add).

### Form submissions to email
- Netlify Forms is already enabled via the `data-netlify` attributes.
- In Netlify, go to **Forms → lead** to see submissions. You can add an **email notification** there for free.

## Alternative: GitHub Pages + Formspree
1. Create a GitHub repo, upload these files, and enable **GitHub Pages**.
2. In `index.html`, replace the `<form>` tag with the commented Formspree version and insert your Formspree endpoint.
3. In GoDaddy, point your domain to your GitHub Pages (use A/CNAME records per GitHub’s docs).

## Customize content
- **Texts**: Edit `index.html` headings, paragraphs, and cards.
- **Colors**: Update CSS variables at the top of `<style>` in `index.html`.
- **Closed loans**: Find the **Closed Loans** section in `index.html` and replace the sample cards.
- **Reviews**: Swap the quotes in the **Reviews** carousel (three `<div class="review">` items).
- **Contact info**: Update email/phone/NMLS in the Contact section.
- **SEO**: Update `<title>`, `<meta name="description">`, and JSON‑LD in the `<head>`.

## Optional extras
- Add Google Analytics (GA4) by pasting your tag near the end of `index.html`.
- Connect a CRM (e.g., Zapier can forward Netlify form submissions to HubSpot/Pipedrive).

## Local development
Open `index.html` in your browser. No build step required.
