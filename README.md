BMB TECHNOLOGIES — Ready static website
======================================

Files included:
  - index.html
  - assets/style.css
  - assets/script.js
  - assets/favicon.svg
  - assets/product-phone.svg
  - assets/product-laptop.svg
  - assets/product-headset.svg
  - CNAME
  - README.md

What this is:
  A fully static, responsive single-page website for BMB TECHNOLOGIES
  (contact: 0113438877, bmbkenya22@gmail.com). You can host it on:
    - GitHub Pages
    - Netlify
    - Vercel
    - Any static hosting (AWS S3, DigitalOcean Spaces, etc.)

Quick deploy options:

1) GitHub Pages (recommended, free)
  - Create a new repository on GitHub.
  - Upload all files (including the 'assets' folder).
  - Commit and push.
  - If you want to use your custom domain (www.bmbtechnologies.com), add the file named 'CNAME' (already included) with the domain inside, enable Pages in repo settings, and point your DNS A records to GitHub Pages IPs (or use an ALIAS/ANAME as supported by your DNS provider). See: https://docs.github.com/en/pages

2) Netlify (easy drag-and-drop)
  - Go to netlify.com and create an account.
  - Drag & drop the site folder or the zip into the dashboard.
  - Set your custom domain in Netlify site settings and follow their DNS instructions.

3) Form handling for contact form
  - The included form sends to a Formspree placeholder. To receive real messages:
     a) Create a free Formspree account (https://formspree.io) and get your form endpoint.
     b) Replace the form ACTION in index.html: <form action="https://formspree.io/f/your-id" method="POST">
  - Alternatively, replace the form with a 'mailto:' form or use your own backend.

4) Pointing domain (www.bmbtechnologies.com)
  - Update your domain's DNS:
     - For GitHub Pages: add A records (185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153) and add a CNAME for 'www' to yourusername.github.io OR use the CNAME file included.
     - For Netlify: follow Netlify's DNS instructions (they provide CNAME or A depending on setup).
  - After DNS propagation (can take minutes to hours), your site will be live.

Need help?
  If you want, I can:
    - Customize product text/images/prices you provide
    - Set up GitHub repository contents for you (I will provide exact git commands and files)
    - Create social meta tags and improve SEO

----
Generated automatically for BMB TECHNOLOGIES.
