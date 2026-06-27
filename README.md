# Alexien — Premium Business Ebooks Website

A modern, minimal, and fully responsive landing page for selling premium business ebooks. Built with pure HTML, CSS, and JavaScript — no frameworks, no build tools, no dependencies.

---

## ✨ Features

- **Zero dependencies** — Pure HTML/CSS/JS, works by opening `index.html`
- **Fully responsive** — Mobile-first, tested across all screen sizes
- **WhatsApp integration** — One-click contact with pre-filled message
- **Scroll animations** — IntersectionObserver-powered reveal effects
- **Animated hero** — Ink-stroke SVG signature animation on page load
- **Testimonial slider** — Auto-advancing with touch-friendly controls
- **FAQ accordion** — Smooth animated expand/collapse
- **Newsletter form** — Client-side email validation
- **Floating WhatsApp button** — Always-visible with pulse animation
- **SEO-friendly** — Semantic HTML, meta tags, proper heading hierarchy
- **Accessible** — Keyboard navigation, ARIA labels, reduced-motion support
- **Fast** — No JavaScript frameworks, single Google Fonts request

---

## 🗂 Project Structure

```
alexien/
├── index.html          # Main HTML file (entry point)
├── assets/
│   ├── style.css       # All styles (variables, layout, components, responsive)
│   └── app.js          # Interactions (nav, slider, FAQ, animations, ripple)
├── docs/
│   └── preview.png     # Screenshot for README (add your own)
├── .gitignore
├── LICENSE
└── README.md
```

---

## 🚀 Getting Started

### Option 1 — Open directly
```bash
git clone https://github.com/YOUR_USERNAME/alexien.git
open alexien/index.html
```

### Option 2 — Local dev server (recommended)
```bash
# Python
python3 -m http.server 3000

# Node.js
npx serve .

# VS Code — install "Live Server" extension, right-click index.html → Open with Live Server
```

---

## 🌐 Deploy in 60 Seconds

### GitHub Pages
1. Push to GitHub
2. Settings → Pages → Source: `main` branch, `/` root
3. Live at `https://YOUR_USERNAME.github.io/alexien`

### Netlify (drag & drop)
1. Go to [netlify.com](https://netlify.com)
2. Drag the project folder onto the deploy area
3. Done — live URL generated instantly

### Vercel
```bash
npx vercel --prod
```

---

## 🎨 Customization

### Change brand colors
Edit CSS variables at the top of `assets/style.css`:
```css
:root {
  --brand: #01796F;       /* Primary brand green */
  --brand-light: #01a99d; /* Hover state */
  --black: #000000;       /* Page background */
}
```

### Add or edit books
In `index.html`, find the `<!-- BOOKS -->` section. Copy any `.book-card` block and update the content inside.

### Update WhatsApp number
Find and replace all instances of `919695457168` with your number (country code + digits, no `+`).

### Update contact details
Replace `Akashbhai5025@gmail.com` and `Akash Prajapati` with your own.

---

## 📱 Responsive Breakpoints

| Breakpoint | Layout |
|------------|--------|
| `> 1024px` | Full desktop — 3-col books, 4-col why grid |
| `≤ 1024px` | 2-col books, 3-col why grid |
| `≤ 860px`  | Single-col about/contact, stacked timeline |
| `≤ 768px`  | Mobile nav, 2-col why grid, 1-col books |
| `≤ 480px`  | Full mobile — single column everything |

---

## 🔧 Browser Support

Chrome 80+, Firefox 75+, Safari 14+, Edge 80+, iOS Safari 14+

---

## 📄 License

MIT — free to use, modify, and distribute. See [LICENSE](LICENSE).

---

## 👤 Contact

**Akash Prajapati** — Alexien  
📧 Akashbhai5025@gmail.com  
📱 +91 96954 57168

*Made with passion for entrepreneurs.*
