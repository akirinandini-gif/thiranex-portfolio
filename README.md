# Accessible Semantic HTML5 Portfolio

A multi-page personal portfolio skeleton engineered to meet **WCAG 2.2 AA** accessibility standards and achieve **100/100 scores on Google Lighthouse** for both Accessibility and SEO.

## Key Features
- **Semantic Landmarks:** Strict usage of `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<aside>`, `<figure>`, and `<footer>`.
- **Keyboard & Screen Reader Support:** Includes a "Skip to main content" link, `aria-current="page"` indicators, descriptive `aria-label` attributes, and logical heading hierarchy (`<h1>` to `<h3>`).
- **Accessible Form:** Explicit `<label>` associations, `<fieldset>`/`<legend>` grouping, `aria-required`, `aria-describedby` helper hints, and `autocomplete` attributes.
- **Technical SEO:** Unique `<title>` tags, meta descriptions, `robots` directives, canonical URLs, and descriptive image `alt` text with explicit `width` and `height` attributes.

## How to Verify with Lighthouse
1. Open `index.html` in Google Chrome (or serve locally using VS Code Live Server).
2. Open Chrome DevTools (`F12` or `Ctrl+Shift+I`).
3. Navigate to the **Lighthouse** tab.
4. Select **Accessibility** and **SEO**, then click **Analyze page load**.
