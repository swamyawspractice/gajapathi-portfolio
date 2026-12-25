# Gajapathi Rao Katreddi — AWS Cloud & DevSecOps Portfolio

A responsive, professional portfolio website built with plain HTML, CSS and JavaScript.

## Files

- `index.html` — portfolio content and structure
- `style.css` — responsive design and theme
- `script.js` — mobile navigation, scroll progress and dynamic year
- `assets/profile.jpg` — uploaded profile photo

## Run locally

Open `index.html` directly in a browser, or use a local server:

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000`.

## Deploy to AWS S3

1. Create an S3 bucket.
2. Upload `index.html`, `style.css`, `script.js`, and the `assets` folder.
3. Enable static website hosting if you want the S3 website endpoint.
4. For a production setup, CloudFront + S3 is recommended.
5. If using a custom domain, connect Route 53 and an ACM certificate through CloudFront.

## Customize

Search `index.html` for:
- Project descriptions
- Certifications
- Skills
- GitHub and LinkedIn links
- Contact information

Replace placeholder learning/certification content with your actual certifications as you earn them.
