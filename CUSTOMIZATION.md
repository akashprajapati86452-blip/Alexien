# Customization Guide

Quick reference for common edits to the Alexien website.

---

## 1. Brand Colors

Open `assets/style.css` and edit the `:root` block at the very top:

```css
:root {
  --brand: #01796F;        /* Main brand color — buttons, accents, highlights */
  --brand-light: #01a99d;  /* Hover state for brand color */
  --brand-dim: rgba(1, 121, 111, 0.12);   /* Subtle background tint */
  --brand-glow: rgba(1, 121, 111, 0.25);  /* Box-shadow glow */
  --black: #000000;        /* Page background */
  --black-soft: #0a0a0a;   /* Section alternate background */
  --black-card: #111111;   /* Card backgrounds */
}
```

---

## 2. Fonts

The site uses two Google Fonts loaded in `<head>`:

```html
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,400;0,600;0,700;1,400&family=Inter:wght@300;400;500;600&display=swap" rel="stylesheet" />
```

To swap fonts, replace the URL and update these variables in `style.css`:

```css
--font-display: 'Playfair Display', Georgia, serif;  /* Headlines */
--font-body: 'Inter', -apple-system, sans-serif;     /* Body text */
```

---

## 3. WhatsApp Number

Find and replace `919695457168` everywhere in `index.html` with your number in the format `[country code][number]` (no `+`, no spaces).

Example for US number +1 555 123 4567:
```
15551234567
```

The pre-filled message text can also be edited — look for `text=Hello%20Akash...` in the WhatsApp URLs and update the encoded message.

---

## 4. Adding a New Book Card

Copy this block inside the `<div class="books-grid">` in `index.html`:

```html
<div class="book-card reveal">
  <div class="book-cover" style="background: linear-gradient(135deg, #COLOR1 0%, #COLOR2 100%);">
    <div class="book-cover-inner">
      <div class="book-cover-label">ALEXIEN</div>
      <div class="book-cover-title">Book<br/>Title<br/>Here</div>
      <div class="book-cover-deco"></div>
    </div>
  </div>
  <div class="book-info">
    <div class="book-meta-row">
      <span class="book-category">Category</span>
      <span class="book-rating">★★★★★ 4.9</span>
    </div>
    <h3 class="book-title">Full Book Title</h3>
    <p class="book-desc">Short description of what the book is about and who it's for.</p>
    <div class="book-specs">
      <span>📖 X Pages</span>
      <span>⏱ Xh Read</span>
    </div>
    <div class="book-inside">
      <div class="inside-label">What's Inside</div>
      <ul>
        <li>Topic one</li>
        <li>Topic two</li>
        <li>Topic three</li>
        <li>Topic four</li>
      </ul>
    </div>
    <div class="book-price-row">
      <div class="book-price">₹XXX <span class="book-price-old">₹XXX</span></div>
      <div class="book-actions">
        <a href="https://wa.me/919695457168?text=..." target="_blank" class="btn-primary btn-sm">Buy Now</a>
        <a href="https://wa.me/919695457168?text=..." target="_blank" class="btn-ghost btn-sm">Enquire</a>
      </div>
    </div>
  </div>
</div>
```

> **Note:** If you have more than 3 books, the grid automatically wraps. For a 2-column layout, change `.books-grid` in `style.css` to `grid-template-columns: repeat(2, 1fr)`.

---

## 5. Testimonials

Each testimonial card is inside `<div class="testi-track">`:

```html
<div class="testi-card">
  <div class="testi-stars">★★★★★</div>
  <p class="testi-quote">"Your testimonial quote here."</p>
  <div class="testi-author">
    <div class="testi-avatar">A</div>  <!-- First letter of name -->
    <div>
      <div class="testi-name">Reader Name</div>
      <div class="testi-role">Their Role / Company</div>
    </div>
  </div>
</div>
```

---

## 6. FAQ Items

Inside `<div class="faq-list">`, copy and add:

```html
<div class="faq-item">
  <button class="faq-q">Your question here? <span class="faq-icon">+</span></button>
  <div class="faq-a"><p>Your answer here.</p></div>
</div>
```

---

## 7. Meta Tags for SEO

At the top of `index.html`, update:

```html
<title>Alexien — Premium Business Ebooks</title>
<meta name="description" content="Your custom description here." />
```

To add Open Graph (social share previews):
```html
<meta property="og:title" content="Alexien — Premium Business Ebooks" />
<meta property="og:description" content="..." />
<meta property="og:image" content="https://yourdomain.com/docs/preview.png" />
<meta property="og:url" content="https://yourdomain.com" />
```

---

## 8. Google Analytics (optional)

Paste your GA4 tag just before `</head>` in `index.html`:

```html
<!-- Google tag (gtag.js) -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-XXXXXXXXXX"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'G-XXXXXXXXXX');
</script>
```
