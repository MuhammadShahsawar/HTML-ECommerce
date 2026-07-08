<div align="center">

<img src="assets/icon.svg" alt="PureCart Logo" width="128" height="128">

# PureCart

### A Complete E-Commerce Website Built with Pure HTML5

[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](LICENSE)
[![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-222222?style=for-the-badge&logo=github&logoColor=white)](https://html-ecommerce.roboticela.com)
[![No CSS](https://img.shields.io/badge/CSS-None-red?style=for-the-badge)](https://github.com/MuhammadShahsawar/html-ecommerce)
[![No JavaScript](https://img.shields.io/badge/JavaScript-None-red?style=for-the-badge)](https://github.com/MuhammadShahsawar/html-ecommerce)
[![Version](https://img.shields.io/badge/Version-1.0.0-blue?style=for-the-badge)](https://github.com/MuhammadShahsawar/html-ecommerce/releases)

**No CSS · No JavaScript · No Frameworks · 100% Semantic HTML5**

[Live Demo](https://html-ecommerce.roboticela.com) · [Report Bug](https://github.com/MuhammadShahsawar/html-ecommerce/issues) · [Request Feature](https://github.com/MuhammadShahsawar/html-ecommerce/issues)

</div>

---

## 📖 Description

**PureCart** is a fully functional, portfolio-worthy e-commerce website built exclusively with **HTML5**. Every page — from product browsing to checkout — is crafted using semantic markup, native HTML forms, tables, multimedia elements, and interactive components like `<details>`/`<summary>`, `<progress>`, and `<meter>`.

This project demonstrates that a complete online shopping experience can be structured with nothing but well-written HTML, making it an ideal learning resource, portfolio piece, and reference implementation for semantic web development.

> Built to prove that great structure starts with great markup.

---

## ✨ Features

| Feature | Description |
|---------|-------------|
| 🏠 **Home Page** | Hero section, featured products, newsletter signup, FAQs |
| 📦 **Product Catalog** | Full product table with filters, sorting, and ratings |
| 🗂️ **Categories** | Organized shopping by Electronics, Clothing, Sports, and more |
| 🔍 **Product Details** | Specifications, reviews, media, and purchase forms |
| 🛒 **Shopping Cart** | Item management, quantities, promo codes, order totals |
| 💳 **Checkout** | Multi-step checkout with shipping and payment forms |
| ❤️ **Wishlist** | Save products, share wishlist, move to cart |
| 📋 **Order History** | Track orders, view details, reorder items |
| 🔐 **Authentication** | Login and registration forms with validation |
| 📬 **Contact** | Support form, business hours, FAQ section |
| ♿ **Accessibility** | Skip links, ARIA labels, semantic landmarks |
| 🚀 **GitHub Pages** | Automatic deployment via GitHub Actions |

---

## 📸 Screenshots

<div align="center">

<img src="assets/preview.svg" alt="PureCart Social Preview" width="800">

*PureCart — A complete HTML5-only e-commerce experience*

</div>

| Page | Preview |
|------|---------|
| Home | Featured products, video showcase, store statistics |
| Products | Full catalog table with 12 products and advanced filters |
| Checkout | Multi-field forms with shipping and payment options |
| Orders | Order history with progress tracking |

> Open the [Live Demo](https://html-ecommerce.roboticela.com) to explore all 11 pages.

---

## 🌐 Live Demo

**🔗 [https://html-ecommerce.roboticela.com](https://html-ecommerce.roboticela.com)**

The site is automatically deployed to GitHub Pages on every push to the `main` branch.

---

## 🛠️ Installation

No build tools, package managers, or dependencies required.

### Option 1: Clone the Repository

```bash
git clone https://github.com/MuhammadShahsawar/html-ecommerce.git
cd html-ecommerce
```

### Option 2: Download ZIP

Download the repository as a ZIP file from GitHub and extract it to your desired location.

---

## 🚀 Usage

### Local Development

Open any HTML file directly in your browser:

```bash
# Windows
start index.html

# macOS
open index.html

# Linux
xdg-open index.html
```

Or use a simple local server (optional):

```bash
# Python 3
python -m http.server 8000

# Then visit http://localhost:8000
```

### Navigation

| Page | Path |
|------|------|
| Home | `/index.html` |
| Products | `/pages/products.html` |
| Categories | `/pages/categories.html` |
| Product Details | `/pages/product-details.html` |
| Cart | `/pages/cart.html` |
| Checkout | `/pages/checkout.html` |
| Wishlist | `/pages/wishlist.html` |
| Orders | `/pages/orders.html` |
| Login | `/pages/login.html` |
| Register | `/pages/register.html` |
| Contact | `/pages/contact.html` |

---

## 📁 Project Structure

```
html-ecommerce/
├── .github/
│   └── workflows/
│       └── deploy.yml          # GitHub Pages CI/CD pipeline
├── assets/
│   ├── icon.svg                # Project logo (128×128)
│   ├── favicon.svg             # Browser favicon (32×32)
│   ├── preview.svg             # Social preview image (1200×630)
│   └── captions.vtt            # Video captions track
├── pages/
│   ├── products.html           # Product catalog
│   ├── categories.html         # Category browsing
│   ├── product-details.html    # Single product view
│   ├── cart.html               # Shopping cart
│   ├── checkout.html           # Checkout flow
│   ├── wishlist.html           # Saved items
│   ├── orders.html             # Order history
│   ├── login.html              # User login
│   ├── register.html           # User registration
│   └── contact.html            # Contact & support
├── index.html                  # Home page
├── README.md                   # Project documentation
├── LICENSE                     # MIT License
└── .gitignore                  # Git ignore rules
```

---

## 🏷️ HTML Features Demonstrated

This project showcases a comprehensive set of HTML5 elements and APIs:

### Semantic Structure
`<header>`, `<nav>`, `<main>`, `<footer>`, `<section>`, `<article>`, `<aside>`, `<hgroup>`, `<figure>`, `<figcaption>`, `<address>`, `<blockquote>`, `<cite>`

### Text & Content
`<abbr>`, `<mark>`, `<data>`, `<time>`, `<s>`, `<small>`, `<strong>`, `<code>`, `<wbr>`

### Forms & Input
`<form>`, `<fieldset>`, `<legend>`, `<label>`, `<input>` (text, email, password, tel, search, number, date, month, range, file, checkbox, radio), `<select>`, `<option>`, `<textarea>`, `<button>`, `<datalist>`, `<output>`

### Tables
`<table>`, `<caption>`, `<thead>`, `<tbody>`, `<tfoot>`, `<th>`, `<td>` with `scope` attributes

### Multimedia
`<img>`, `<video>`, `<audio>`, `<source>`, `<track>`

### Interactive
`<details>`, `<summary>`, `<progress>`, `<meter>`, `<dialog>`, `<template>`

### Metadata
`<meta>`, `<link>`, canonical URLs, theme-color, viewport

---

## ♿ Accessibility Features

- **Skip navigation link** on every page
- **ARIA landmarks** (`aria-label`, `aria-labelledby`, `aria-current`)
- **Semantic headings** with proper hierarchy (h1 → h6)
- **Table headers** with `scope` attributes
- **Form labels** associated with every input
- **Alt text** on all images
- **Video captions** via WebVTT track
- **Breadcrumb navigation** on product details
- **Descriptive link text** throughout

---

## 🌍 Browser Support

| Browser | Support |
|---------|---------|
| Chrome | ✅ 90+ |
| Firefox | ✅ 88+ |
| Safari | ✅ 14+ |
| Edge | ✅ 90+ |
| Opera | ✅ 76+ |

All modern browsers fully support the HTML5 elements used in this project.

---

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. **Fork** the repository
2. **Create** a feature branch (`git checkout -b feature/amazing-feature`)
3. **Commit** your changes (`git commit -m 'Add amazing feature'`)
4. **Push** to the branch (`git push origin feature/amazing-feature`)
5. **Open** a Pull Request

### Contribution Guidelines

- Maintain **HTML5-only** — no CSS, JavaScript, or frameworks
- Use **semantic markup** with proper accessibility attributes
- Follow existing **naming conventions** and file structure
- Test pages in multiple browsers before submitting

---

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

---

## 👤 Author

**Muhammad Shahsawar**

- 🌐 Website: [html-ecommerce.roboticela.com](https://html-ecommerce.roboticela.com)
- 📧 Email: [muhammad@roboticela.com](mailto:muhammad@roboticela.com)
- 🐙 GitHub: [@MuhammadShahsawar](https://github.com/MuhammadShahsawar)

---

## 🙏 Acknowledgements

- [MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/HTML) — HTML5 reference documentation
- [W3C](https://www.w3.org/TR/html52/) — HTML5 specification
- [GitHub Pages](https://pages.github.com/) — Free static site hosting
- [GitHub Actions](https://github.com/features/actions) — CI/CD automation

---

<div align="center">

**⭐ If you found this project useful, please consider giving it a star!**

Built with ❤️ and pure HTML5 by [Muhammad Shahsawar](https://github.com/MuhammadShahsawar)

</div>
