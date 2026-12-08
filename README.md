# VogueVibe — Curated Fashion & Apparel Landing Page

A clean, responsive HTML and CSS landing page for **VogueVibe**, an online fashion and apparel storefront. Built with semantic HTML5 and modern CSS3 without external frameworks.

## Project Structure

    voguevibe/
    ├── index.html   # Main HTML document with all page sections and semantic markup
    ├── style.css    # Complete stylesheet with CSS variables, grid layouts, and responsive media queries
    └── README.md    # Project setup and customization guide

## Features

- **Semantic & Accessible Markup:** Uses semantic HTML5 landmarks (`<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<aside>`, `<footer>`), ARIA labels, screen-reader utility classes, and a keyboard-friendly skip-to-content link.
- **Sticky Navigation Header:** Includes brand logo, quick-jump section links (`Categories`, `Collections`, `Offers`, `Testimonials`, `Contact`), and `Login` / `Sign Up` action buttons.
- **Hero Section with Search Filter:** Features a bold headline, primary CTA button, keyword and category filter form (`Womenswear`, `Menswear`, `Footwear`, `Accessories`), and hero photography.
- **Shop by Category:** 6-column responsive grid showcasing `Womenswear`, `Menswear`, `Footwear`, `Bags`, `Accessories`, and `Streetwear`.
- **Featured Collections:** 4-column showcase (`Urban Minimalist`, `Everyday Linen & Cotton`, `Evening Luxe`, `Metro Street`) displaying collection tags, customer ratings, and starting prices in INR (`₹`).
- **Season Offers:** 3-column promotional banner section highlighting first-order discounts (`VOGUE25`), free express shipping above `₹999`, and weekend bundle deals.
- **Customer Testimonials:** Clean review cards highlighting verified shopper feedback.
- **Contact & Inquiry Section:** Displays customer support details and a functional HTML contact form with validation attributes.
- **Fully Responsive Design:** Adapts smoothly across desktop, tablet (`<= 960px`), and mobile (`<= 640px`) viewports.

## Getting Started

1. **Create a project folder** named `voguevibe`.
2. **Save the files** inside the folder:
   - Save the HTML code as `index.html`
   - Save the CSS code as `style.css`
3. **Run the website:**
   - Double-click `index.html` to open it directly in Chrome, Edge, Firefox, or Safari.
   - *(Optional)* Use the **Live Server** extension in VS Code for automatic browser reload while editing.

## Contact Details Included

- **Email:** `support@voguevibe.in`
- **Phone:** `+91 9971912079`
- **Support Hours:** `10:00 AM – 8:00 PM Daily`

## Customization

- **Colors & Theme:** Edit the CSS custom properties inside `:root` at the top of `style.css` (`--bg`, `--bg-alt`, `--text`, `--accent`, `--border`, etc.).
- **Typography:** Currently uses **Plus Jakarta Sans** via Google Fonts in `index.html`. Swap the Google Fonts `<link>` and update `font-family` in `style.css` to change the font.
- **Images:** Replace the Unsplash image URLs in `index.html` with local assets (e.g., `./images/hero.jpg`) or your own CDN links.
- **Form Handling:** Connect the `.search-bar` and `.contact-form` elements to a backend endpoint or form service (such as Formspree or Netlify Forms) by updating their `action` and `method` attributes.

## License

Free to use and modify for personal and commercial projects.
