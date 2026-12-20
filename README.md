# North Star Bakery Website

Multi-page website for **North Star Bakery**, a neighborhood artisan bakery in Minneapolis, MN. Built for Sophia Learning *Introduction to Web Development* (Touchstone 3 and Touchstone 4).

## Live Website

**[View the live site here](https://YOUR-USERNAME.github.io/YOUR-REPO-NAME/)**

Replace `YOUR-USERNAME` and `YOUR-REPO-NAME` with your GitHub username and repository name after you enable GitHub Pages.

## About the Client

North Star Bakery is a community-centered artisan bakery known for naturally fermented sourdough, hand-laminated pastries, and a warm neighborhood gathering space. This site introduces the bakery, shows the daily menu, tells the brand story, and lets customers submit pre-order or catering inquiries.

## Pages

| File | Purpose |
|------|---------|
| `index.html` | Home — welcome, specialties, video, hours and location |
| `products.html` | Menu with breads and pastries, plus the Favorites wishlist |
| `about.html` | Story, sourcing philosophy, and team |
| `contact.html` | Pre-order / inquiry form and shop information |

## Features (Touchstone 4)

**Interactive feature — Product Favorites (products.html)**  
Visitors can add featured items to a wishlist. Buttons update immediately, a summary list appears on the same page, and the list is stored in the browser with `localStorage` so it survives a refresh.

**Form validation (contact.html)**  
JavaScript checks that Name is present and at least 3 characters, and that Email is present and uses a valid format. Error messages appear next to the fields (not in a popup). Valid submissions save the visitor’s name and email in `localStorage`.

**Browser storage (all pages)**  
- `bakery_favorites` — JSON array of favorite product IDs  
- `user_name` and `user_email` — used to pre-fill the contact form on later visits  

## Technologies

- HTML5 (semantic elements: `header`, `nav`, `main`, `section`, `article`, `figure`, `footer`)
- CSS3 (custom properties, Flexbox, mobile-first media queries at 768px)
- JavaScript (functions, array of objects, DOM events, form validation, `localStorage`)

## How to View

**Live:** open the GitHub Pages link above.

**Locally:**
1. Download or clone this repository.
2. Keep all files in the **same folder**.
3. Open `index.html` in a web browser.

## Repository Layout

Place these files together in the **root** of the repository (do not nest them in a subfolder):

```
index.html
about.html
products.html
contact.html
style.css
script.js
README.md
bakery-logo.png
bakery-bread.jpg
bakery-signature-loaf.jpg
bakery-feature-small.jpg
bakery-feature-large.jpg
bakery-storefront.jpg
bakery-behind-scenes.mp4
```

## GitHub Pages Setup

1. Repository must be **Public**.
2. Go to **Settings → Pages**.
3. Source: **Deploy from a branch**.
4. Branch: `main` (or `master`), folder: **/ (root)**.
5. Save and wait 1–2 minutes.
6. Live URL: `https://YOUR-USERNAME.github.io/YOUR-REPO-NAME/`

Paste that live URL at the top of this README and in your Touchstone submission.

## Notes for Graders

- Navigation, header, and footer are consistent on every page.
- Visual design uses a warm bakery palette (cocoa brown, amber gold, buttercream) with Georgia headings and high text contrast.
- Layout is mobile-first; navigation stacks on small screens and becomes a horizontal Flexbox row at 768px.
- Images use relative paths and descriptive `alt` text. The products page uses `<picture>` / `srcset` for a responsive image. The home page includes a `<video>` with controls, poster, and a fallback download link.
- JavaScript is in an external `script.js` file and uses functions plus an array of product objects.
