# Bright Future Academy - Website

A simple, responsive business website for Bright Future Academy, built with plain HTML and CSS.
This is a static website - no server-side code or database is required.

## Requirements Checklist

- [x] Homepage (index.html)
- [x] About section (about.html)
- [x] Services section (services.html)
- [x] Contact section (contact.html + working contact form)
- [x] Appropriate images (images/ folder)
- [x] Responsive layout (CSS media queries for mobile/tablet/desktop)
- [x] Functional navigation (all nav links work across all pages)
- [x] HTTPS security (provided free by the hosting platforms below)

## File Structure

    bright-future-academy/
    ├── index.html      (Homepage)
    ├── about.html      (About section)
    ├── services.html   (Services section with programmes & prices)
    ├── contact.html    (Contact section with form & details)
    ├── css/
    │   └── style.css   (All styling, including responsive rules)
    └── images/         (Website images)

## How to Deploy Online (with free HTTPS)

### Option 1: GitHub Pages (recommended, free HTTPS)

1. Create a free account at https://github.com
2. Create a new public repository named `bright-future-academy`
3. Upload ALL files and folders (keep the folder structure exactly as above)
4. Go to Settings -> Pages -> Source: select the `main` branch -> Save
5. Your site goes live within a minute at:
   https://YOUR-USERNAME.github.io/bright-future-academy/
   (served automatically over HTTPS)

### Option 2: Netlify (drag & drop, free HTTPS)

1. Go to https://app.netlify.com/drop
2. Drag the whole `bright-future-academy` folder into the page
3. Netlify instantly publishes it with a free HTTPS URL
   (you can connect a custom domain later, e.g. www.brightfutureacademy.com,
   and Netlify will issue a free SSL/TLS certificate automatically)

### Option 3: Cloudflare Pages (free HTTPS + fast global CDN)

1. Create a free Cloudflare account
2. Workers & Pages -> Create application -> Pages -> Upload assets
3. Upload the project folder and publish

### HTTPS Note
GitHub Pages, Netlify and Cloudflare Pages all provision free HTTPS/SSL
certificates automatically - no extra setup is needed. The website code itself
requires no changes to work over HTTPS.
