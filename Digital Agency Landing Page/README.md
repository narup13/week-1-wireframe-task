# Week 1 Technical Report: Transforming Wireframes into a Static Web Page

## 1. Executive Summary
This report documents the architecture, styling decisions, and responsive engineering strategies used to translate a low-fidelity wireframe concept into a semantic, responsive static webpage (`index.html` and `styles.css`) without relying on external CSS frameworks or JavaScript libraries.

---

## 2. Wireframe Analysis & Semantic HTML Strategy
Before writing CSS, the wireframe was decomposed into distinct structural zones to ensure an accessible Document Object Model (DOM):

* **Header & Navigation (`<header>`, `<nav>`):** Houses the brand anchor and primary navigation list (`<ul>`). A semantic `<nav>` with `aria-label="Primary Navigation"` ensures screen readers distinguish primary site links from footer links.
* **Primary Content (`<main>`):** Wraps all core page sections so assistive technologies can bypass repetitive navigation links.
* **Sectioning (`<section>`, `<article>`):** Thematic page blocks (Hero, Features, Workflow, Metrics, CTA) are separated using `<section>` tags, while self-contained feature blocks inside the 3-column grid use `<article>` elements.
* **Footer (`<footer>`):** Contains secondary navigation links and copyright metadata.

---

## 3. CSS Architecture & Layout Decisions
To maintain clarity and avoid specificity conflicts, `styles.css` follows a top-down modular structure:

1. **Design Tokens (`:root`):** All brand colors, typography scales, spacing units, border radii, and shadows are defined as CSS Custom Properties. Updating a single token propagates consistently across the layout.
2. **Flexbox vs. CSS Grid:**
   * **Flexbox** was selected for 1-dimensional alignment tasks: navbar alignment (`justify-content: space-between`), button groups, and form input/button pairing.
   * **CSS Grid** was selected for 2-dimensional structural layouts: the 55%/45% desktop hero split, the 3-column feature card grid, and the nested wireframe preview illustration.
3. **Box-Model Consistency:** A universal `box-sizing: border-box` reset ensures padding and borders never unexpectedly expand container widths beyond `100%` or `max-width: 1140px`.

---

## 4. Responsiveness & Breakpoint Strategy
A **mobile-first** workflow was implemented. Base styles target narrow viewports (`320px`–`767px`) with single-column stacked layouts, followed by progressive enhancement via `min-width` media queries:

| Breakpoint | Target Viewport | Layout Adaptation |
| :--- | :--- | :--- |
| **Base (`< 768px`)** | Mobile phones | Single-column grids (`1fr`), full-width stacked CTA form, collapsible hamburger navigation. |
| **Tablet (`>= 768px`)** | Tablets & small laptops | Horizontal inline navigation bar, 3-column feature and metrics grids, inline horizontal CTA form. |
| **Desktop (`>= 1024px`)** | Standard desktop monitors | Two-column split layouts for the Hero (`1.1fr 0.9fr`) and Workflow sections; scaled `2.5rem` display headings. |

---

## 5. Challenges Encountered & Resolutions

### Challenge 1: Implementing a Responsive Mobile Menu Without JavaScript
* **Problem:** The task specifies a pure HTML and CSS static implementation, meaning standard `onclick` event listeners could not be used to toggle the mobile navigation drawer.
* **Resolution:** Implemented the CSS `:checked` pseudo-class pattern using a visually hidden `<input type="checkbox" id="nav-toggle">` paired with a `<label>` hamburger icon. When toggled on viewports below `768px`, the sibling selector (`.nav-toggle:checked ~ .main-nav`) switches the navigation list from `display: none` to `display: block`.

### Challenge 2: Preventing Horizontal Overflow on Narrow Viewports
* **Problem:** Side-by-side button groups and email input forms caused horizontal scrolling on `360px` mobile viewports when fixed widths or `nowrap` rules were applied.
* **Resolution:** Replaced fixed pixel widths with fluid percentage/fraction units (`1fr`), enabled `flex-wrap: wrap` on hero CTA containers, and switched the `.cta-form` flex direction from `column` on mobile to `row` at `768px`.

### Challenge 3: Maintaining Equal Card Heights Across Varying Text Lengths
* **Problem:** Feature cards with two lines of description text appeared shorter than adjacent cards with three lines of text.
* **Resolution:** Used CSS Grid (`grid-template-columns: repeat(3, 1fr)`), whose default `align-items: stretch` behavior automatically forces all grid items in a row to match the height of the tallest card.