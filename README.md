# Apple Homepage Clone (Google Stitch Export)

A responsive recreation of the Apple.com homepage layout, originally built from scratch and then fully replaced with a Google Stitch export, styled completely using Tailwind CSS.

## Live Structure

- **Navigation bar** — sticky, blurred-glass header with logo, links, and icons
- **Hero sections** — iPhone and MacBook Air large hero banners
- **Bento Grid** — A multi-card grid featuring iPad Air, MacBook Pro, Apple Watch, Apple Trade In, and Apple Card.
- **Footer** — multi-column sitemap + legal bar

## Tech Stack & Approach

- **HTML5** for semantics and structure.
- **Tailwind CSS (via CDN)** for all styling, typography, responsive breakpoints, and layout. 
- **Google User Content Images**: High-quality product images are fetched directly from Google User Content servers (using `=s0` to ensure original, uncompressed resolution).
- **Single-File Setup**: The entire frontend, including the Tailwind configuration and custom color tokens, is embedded into a single `index.html` file. The original `style.css` is no longer used.

## What I Learned

- **Rapid Prototyping**: Tools like Google Stitch allow for extremely fast visual prototyping, generating production-ready HTML and Tailwind classes instantly.
- **Tailwind Configuration**: Extending Tailwind's theme directly in the browser using the `<script id="tailwind-config">` block is a great way to use custom colors (`apple-blue`, `surface-gray`) without needing a heavy Node.js build step.
- **Image Scaling**: Scaling up high-quality images using CSS transforms (`scale-[1.8]`) and adjusting their transform origin (`origin-bottom`) is an incredibly powerful way to eliminate unwanted gaps and create dramatic, full-bleed hero sections without altering the image files themselves.

## Running it

Just open `index.html` in a browser or use a tool like `live-server`. 
*(Note: Since Tailwind and the images are loaded via URLs, an active internet connection is required to view the page properly).*

## Notes

This is a learning/practice project, not an official Apple product. All copy, images, and pricing references are placeholders.