# Ascent Fitness Website Project

A responsive multi-page website for Ascent Fitness, a fitness equipment store located in Vizag, India. This project demonstrates clean HTML5 structure with semantic markup, accessibility features, and proper multi-page navigation.

## 📁 Project Structure

```
ascent-fitness-website/
│
├── 🏠 index.html          # Home page (About us, Services)
├── 📞 contact.html        # Contact page with form
├── 🕐 hours.html          # Store hours page with table
├── 🎨 CSS/
│   └── style.css          # Stylesheet (to be created)
└── 🖼️ img/                # Image assets
    ├── AscentLogoo.png
    ├── AscentInterior.png
    ├── AscentTreadmills.png
    ├── Ascentcycles.png
    └── apple-logo.png
```

## 🌟 Features

### 🏠 Home Page (`index.html`)

- **Hero Section**: Logo and interior showcase
- **About Section**: Company introduction with semantic elements (`<abbr>`, `<time>`, `<details>`)
- **Services Section**: List of offered services
- **Responsive Navigation**: Internal and external page links
- **Accessibility**: Proper alt text, semantic HTML, and ARIA-friendly structure

### 📞 Contact Page (`contact.html`)

- **Contact Form**: Name, email, and message fields with GET submission to httpbin
- **Business Location**: Address, phone, and email with clickable links
- **Business Inquiries**: Separate email for corporate contacts
- **Form Validation**: Required fields and proper input types

### 🕐 Hours Page (`hours.html`)

- **Store Hours Table**: Clear schedule display for all days of the week
- **Consistent Design**: Matches overall site aesthetic
- **Visual Separation**: Thead/tbody for table structure

## 🛠️ Technical Implementation

### HTML5 Features Used

- Semantic elements (`<header>`, `<nav>`, `<main>`, `<article>`, `<section>`, `<footer>`)
- Metadata for SEO optimization
- Accessibility attributes (`alt`, `title`, `abbr`)
- Form validation attributes (`required`, `type="email"`)
- Table structure with `<thead>` and `<tbody>`
- Responsive images with `loading="lazy"`

### Design Principles

- **Mobile-First**: Viewport meta tag for responsive design
- **SEO-Friendly**: Proper meta tags, keywords, and descriptions
- **Accessibility**: ARIA landmarks, semantic HTML, keyboard navigation
- **Cross-Browser Compatibility**: Standard HTML5 compliant code

## 🚀 Setup Instructions

1. **Clone/Download** the project files
2. **Organize files** in the structure shown above
3. **Add images** to the `img/` directory (ensure filenames match references)
4. **Create CSS file** at `CSS/style.css` for styling
5. **Open `index.html`** in a web browser to view the site

## 📱 Pages & Navigation

| Page    | Path           | Description                               |
| ------- | -------------- | ----------------------------------------- |
| Home    | `index.html`   | Main landing page with about and services |
| Hours   | `hours.html`   | Store operating hours table               |
| Contact | `contact.html` | Contact form and business information     |

## 🔗 Navigation Flow

- All pages link to each other via the navigation menu
- Internal page anchors for same-page navigation
- External links open in new tabs (where applicable)

## 🎨 Styling Notes

The project currently uses minimal inline styles. For complete styling:

1. Create `CSS/style.css`
2. Link it in all HTML files (already linked in `<head>`)
3. Consider styling for:
   - Navigation menu
   - Form elements
   - Table design
   - Responsive breakpoints
   - Color scheme (currently uses black/orangered)

## 📝 Content Notes

- **Company**: Ascent Fitness, established 2019
- **Location**: Vizag, India (Beside Axis bank, NarasimhaNagar)
- **Contact**: +91 90 30 33 45 45
- **Email**: info@ascentfitness.com (business: snrao@ascentfitness.com)
- **Products**: Treadmills, cycles, strength training equipment
- **Services**: Sales, maintenance, consultations, delivery

## ✅ Best Practices Implemented

- ✓ Semantic HTML5 markup
- ✓ Responsive images with lazy loading
- ✓ Proper form structure and validation
- ✓ Accessible table markup
- ✓ SEO meta tags and descriptions
- ✓ Clickable phone/email links
- ✓ Consistent footer across all pages
- ✓ Proper use of headings hierarchy

## 🔧 Future Enhancements

Potential improvements to consider:

1. Add CSS styling for better visual design
2. Implement form submission to a real backend
3. Add JavaScript for interactive features
4. Create product gallery/catalog page
5. Add testimonials/reviews section
6. Implement mobile hamburger menu
7. Add social media links
8. Create blog/news section

## 👨‍💻 Author

**Jayanth Boddu**

- Designed and developed the website
- Theme powered by Apple-inspired design elements
- Made with ❤️ for Ascent Fitness

## 📄 License

© 2026 Ascent Fitness. All rights reserved.
