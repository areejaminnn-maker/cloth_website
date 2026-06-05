# Shopamp! — Clothing Store Website Template

A clean, fully responsive clothing store landing page built with plain HTML and CSS. No frameworks, no build tools — just open the file in a browser and it works.

---

## What's in the box

| File | What it does |
|---|---|
| `ai_web.html` | All the page structure and content |
| `ai_web.css` | All the styling, layout, and responsive rules |

Both files are meant to sit in the same folder. The HTML file links to the CSS file directly, so don't move them apart.

---

## Sections on the page

The page flows top to bottom like this:

**Header / Navbar** — Fixed at the top so it stays visible while scrolling. Has the "shopamp!" logo, two dropdown menus ("Live Demo" and "Live Demo Blocks"), and a "Buy Now" call-to-action button. On mobile it collapses into a hamburger menu that slides in from the right.

**Hero** — Full-screen banner with a background photo of a clothing store, a semi-transparent white overlay, and a large headline. The text animates in with a smooth fade-up effect when the page loads.

**About Us** — Three cards side by side covering the store's main selling points: best prices, newest trends, and previous collections. Each card has a photo that zooms in gently when you hover over it.

**Sale Banner** — A bold section with another background photo promoting up to 70% off. Centered text and a "Shop Now" button that scales up slightly on hover.

**Features** — A two-column layout listing four store highlights: sales, fast delivery, happy clients, and a returns warranty. Each item has a Font Awesome icon and lifts slightly when hovered.

**Products** — A 2×2 grid of product cards (Shirt, Light Shirt, Jacket, Denim Shirt) pulled from Unsplash. Hovering a card reveals a label overlay and slightly scales the image.

**Newsletter** — A subscription section where visitors can enter their email to sign up.

**Gallery / Collection** — A mosaic grid of six collection photos. Each photo has a hover overlay with social share buttons (Facebook, Twitter, Instagram).

**Blog** — Three blog post previews with images, dates, titles, and short descriptions.

**Testimonials** — A slider showing three customer reviews one at a time. You navigate through them with the left/right arrow buttons. The JavaScript for this is embedded at the bottom of the HTML file — no external library needed.

**Our Location** — Contact details (email and phone) above a side-by-side layout of a store photo and an embedded Google Maps iframe.

**Footer** — Three columns: a brand description with social icons, a "News" link list, and a "Shop" link list.

**Copyright bar** — A thin strip at the very bottom.

---

## External dependencies

The template pulls three things from CDNs — you need an internet connection for them to load:

- **Google Fonts (Poppins)** — the font used throughout the entire page
- **Font Awesome 6.5.1** — all the icons (chevrons, cart, truck, heart, etc.)
- **Unsplash** — product and background photos are linked directly from Unsplash URLs

If you want the site to work offline, you'd need to download those assets and update the links in the `<head>` of the HTML file.

---

## How the JavaScript works

There are two small pieces of JS at the bottom of `ai_web.html`:

**Testimonial slider** — Keeps track of which review is currently visible using a `currentSlide` counter. Clicking the next/prev buttons adds or removes the `active` CSS class to show/hide the right review card.

**Mobile menu** — The hamburger button toggles an `open` class on itself and on the nav list, which CSS then uses to slide the menu in from the right side of the screen. Clicking anywhere outside the header automatically closes the menu. The dropdown items inside the mobile menu also toggle individually on tap.

---

## Responsive breakpoints

The layout adapts at three screen sizes:

- **Below 992px (tablet)** — The about cards and blog posts drop to two columns. The features section stacks vertically. The footer compresses to two columns.
- **Below 768px (mobile)** — Almost everything goes single-column. The navbar becomes the hamburger drawer. The hero headline shrinks. The location map stacks below the photo.
- **Below 500px (small mobile)** — Further font size reductions on the hero and sale headline. The collection grid goes to a single column.

---

## Customizing it

**Colors** — The main brand colors are defined inline in the CSS. The primary blue used for headings and buttons is `#3f8cff` / `#1a56db`. The green accent in the logo is `#10b981`. Search the CSS file for those hex values to swap them out globally.

**Content** — All text, prices, and placeholder links are inside `ai_web.html`. They're straightforward HTML so you can edit them directly — no templating language involved.

**Images** — Product and background images are Unsplash URLs. Replace the `src` attributes in the HTML with your own image paths when you're ready to use real product photos.

**Contact info** — The email and phone in the Location section are placeholders (`company@mobirise.com`, `+573 1235 5324`). Update those in the HTML, and swap the Google Maps `src` iframe URL for your actual address.

---

## Browser support

Works in all modern browsers (Chrome, Firefox, Safari, Edge). Uses CSS Grid and Flexbox for layout, CSS custom transitions for animations, and vanilla JS for interactivity — nothing that requires a polyfill in any reasonably recent browser.
## link for video
https://youtu.be/A3RNad0Ahlk?si=EPjD4yNYLIsfX7FG