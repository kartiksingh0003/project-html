# CampusBite — College & Hostel Food Delivery

**Course:** Web Dev I — Lab Assignment 5 (Capstone Responsive Website Project)  
**Theme:** Food Delivery App (Campus & Hostel Canteen Edition)  
**Student Name:** Kartik Singh  
**Program:** BCA 1st Year  

---

## Project Overview

**CampusBite** is a static, responsive campus food delivery landing page built purely with **HTML5** and **CSS3** (no JavaScript or external frameworks). Instead of a generic restaurant template, it is tailored for college hostelers and day scholars ordering thalis, canteen snacks, momos, and masala chai.

---

## Sections Implemented

1. **Header & Navigation (`<header>`, `<nav>`):**  
   Includes a keyboard-accessible "Skip to main content" link, the CampusBite brand logo, internal section links, and Menu / Order Now buttons.
2. **Hero Banner & Search Bar (`<section class="hero">`):**  
   Two-column hero layout with a fade-slide animation (`@keyframes fadeSlideUp`), CTA buttons, campus meal image, and a hostel-block + category search bar.
3. **Browse by Category (`#categories`):**  
   Responsive 6-card CSS Grid with custom lightweight SVG icons (Thali & Tiffin, Snacks, Momos, Chai & Coffee, Maggi & Bowls, Desserts).
4. **Featured Campus Kitchens & Delivery Aside (`#canteens`, `<article>`, `<aside>`):**  
   Includes visual filter controls (Type, Budget, Delivery Time), 3 `<article>` kitchen cards, and a semantic `<aside>` box highlighting late-night exam delivery.
5. **Student Promo Offers (`#offers`):**  
   Three campus discount cards (`FIRST30`, `FREE99`, `EXAMCHAI`).
6. **Student Testimonials (`#testimonials`):**  
   Three student review cards with avatars, ratings, and feedback.
7. **Quick Order & Tiffin Inquiry Form (`#order`):**  
   Semantic HTML5 form with `<label>` elements, placeholders, `<select>` dropdown, and `required` validation attributes.
8. **Footer (`<footer>`):**  
   Explore links, support email, inline SVG social icons (GitHub, Instagram, YouTube), and copyright details.

---

## Breakpoints & Layout Techniques

- **CSS Variables (`:root`) & Relative Units:** Uses custom properties for colors, spacing, shadows, and `rem` / `%` units based on a `16px` root font size.
- **Flexbox:** Aligns the header bar, navigation links, hero CTA buttons, search bar, filter controls, and card footers.
- **CSS Grid:** Builds the hero split layout, 6-column categories, 3-column kitchen cards + aside sidebar, promo offers, testimonials, order section, and footer columns.
- **Responsive Breakpoints:**
  - **Desktop (`>= 1024px`):** Full multi-column grids.
  - **Tablet (`<= 1023px`):** 3-column categories, 2-column kitchens, stacked `<aside>`.
  - **Small Tablet (`<= 768px`):** Header and navigation stack vertically; all grids collapse to 1 column (`1fr`).
  - **Mobile (`<= 560px`):** Adjusted heading sizes, compact image height, and full-width hero buttons.

---

## How to Open & View

### Local Preview
1. Keep `index.html`, `style.css`, and the `images/` folder in the same directory.
2. Double-click `index.html` to open it in Chrome, Edge, or Firefox (or use **Live Server** in VS Code).

### GitHub & GitHub Pages
- **Repository:** [kartiksingh0003/project-html](https://github.com/kartiksingh0003/project-html)
- **Live Site Link:** `https://kartiksingh0003.github.io/project-html/`
