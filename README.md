# Invoice Dashboard

Invoice generator for LiveLine Technologies, SBINC Solutions and Vanking Global Services, using the original invoice templates as backgrounds.

## Features
- Choose a company; enter Bill to, items, discount, notes (LiveLine also has an optional title row)
- Automatic line totals, levies, VAT and total; date is the day the invoice is first saved
- Saved invoices: Open (view-only PDF), Download, Edit, Delete; Download PDF from the editor
- Password login: one access password for everyone, one admin password that alone can change them (Settings)
- Invoices are encrypted in the browser (AES-256-GCM) and stored in localStorage on that device

## Host it
Upload the contents of this folder (`index.html`, `assets/`, `.nojekyll`) to any static host: GitHub Pages, Cloudflare Pages, Netlify, or your own web server. It must be served over HTTPS (encryption needs a secure context). No build step.

GitHub Pages: Settings > Pages > Deploy from a branch > `main` / root.

## Before you publish
- `index.html` embeds the invoice templates, which contain bank account numbers. Anyone who can open the site can read them in the page source. Use a host that restricts access (for example Cloudflare Access) if that matters.
- Passwords cannot be recovered. Saved invoices live only in each browser; there is no shared database.

## Tax rules
LiveLine 5% levy then 15% VAT; SBINC 20% VAT; Vanking 6% levy then 15% VAT, minus discount.
