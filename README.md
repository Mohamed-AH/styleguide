# Professional Website Style Guide

A comprehensive, modern design system built for attracting freelance opportunities and impressing recruiters. This style guide provides a complete set of professional UI components, color palettes, typography, and responsive utilities.

## Features

- **Professional Design**: Clean, modern aesthetic using industry-standard design principles
- **Well-tested Typography**: Inter font family for excellent readability
- **Proven Color Palette**: Indigo/blue primary colors with semantic success, warning, error, and info states
- **Fully Responsive**: Mobile-first approach with flexible grid system
- **Accessible**: WCAG 2.1 AA compliant with proper focus states and keyboard navigation
- **Production Ready**: Error-free, tested components ready for deployment
- **Comprehensive Components**: Buttons, forms, cards, navigation, alerts, and more

## Quick Start

### 1. Include the Stylesheet

Add the stylesheet to your HTML file:

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <!-- Google Fonts - Inter -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800&display=swap" rel="stylesheet">

  <!-- Style Guide CSS -->
  <link rel="stylesheet" href="styles.css">

  <title>Your Page Title</title>
</head>
<body>
  <!-- Your content here -->
</body>
</html>
```

### 2. Use the Components

Start using the pre-built components in your HTML:

```html
<!-- Button -->
<button class="btn btn-primary">Click Me</button>

<!-- Card -->
<div class="card">
  <div class="card-header">
    <h3 class="card-title">Card Title</h3>
  </div>
  <div class="card-body">
    <p>Your content here</p>
  </div>
</div>

<!-- Form -->
<div class="form-group">
  <label for="email" class="form-label">Email</label>
  <input type="email" id="email" class="form-input" placeholder="you@example.com">
</div>
```

## Project Structure

```
styleguide/
├── index.html          # Demo page showcasing all components
├── styles.css          # Complete CSS with variables and components
├── STYLEGUIDE.md       # Detailed design system documentation
├── README.md           # This file
└── prompt.md           # Original project requirements
```

## Core Features

### Color System

The style guide uses a professional indigo/blue color palette with comprehensive shades:

- **Primary Colors**: `--color-primary-50` through `--color-primary-900`
- **Neutral Colors**: `--color-gray-50` through `--color-gray-900`
- **Semantic Colors**: Success (green), Warning (amber), Error (red), Info (blue)

All colors meet WCAG 2.1 AA contrast requirements.

### Typography

Uses the Inter font family with a clear type scale:

- **Headings**: 6 levels (h1-h6) with appropriate sizing and weight
- **Body Text**: 16px base with 1.5 line height for optimal readability
- **Type Scale**: xs (12px) to 6xl (60px) for flexible typography
- **Font Weights**: Light (300) to Extrabold (800)

### Spacing System

8px base unit system providing consistent spacing:

- `--space-1` (4px) to `--space-32` (128px)
- Utility classes: `mt-4`, `mb-6`, `py-8`, etc.
- Consistent vertical rhythm throughout

### Grid System

Flexible 12-column grid with responsive breakpoints:

- **Breakpoints**: sm (640px), md (768px), lg (1024px), xl (1280px), 2xl (1536px)
- **Mobile-first**: Columns stack on small screens
- **Flexible**: `col-12`, `col-md-6`, `col-lg-4` for responsive layouts

## Components

### Buttons

Multiple variants and sizes:

```html
<!-- Variants -->
<button class="btn btn-primary">Primary</button>
<button class="btn btn-secondary">Secondary</button>
<button class="btn btn-outline">Outline</button>
<button class="btn btn-success">Success</button>
<button class="btn btn-danger">Danger</button>

<!-- Sizes -->
<button class="btn btn-primary btn-sm">Small</button>
<button class="btn btn-primary btn-md">Medium</button>
<button class="btn btn-primary btn-lg">Large</button>

<!-- States -->
<button class="btn btn-primary" disabled>Disabled</button>
```

### Forms

Complete form elements with validation states:

```html
<div class="form-group">
  <label for="name" class="form-label">Full Name</label>
  <input type="text" id="name" class="form-input" placeholder="John Doe">
  <span class="form-help">Helper text here</span>
</div>

<!-- Validation States -->
<input type="text" class="form-input is-valid">
<span class="form-success">Success message</span>

<input type="text" class="form-input is-invalid">
<span class="form-error">Error message</span>
```

### Cards

Flexible card component:

```html
<div class="card">
  <div class="card-header">
    <h3 class="card-title">Title</h3>
  </div>
  <div class="card-body">
    Content goes here
  </div>
  <div class="card-footer">
    <button class="btn btn-primary">Action</button>
  </div>
</div>
```

### Navigation

Responsive navbar:

```html
<nav class="navbar">
  <div class="navbar-brand">
    <a href="/">Logo</a>
  </div>
  <ul class="navbar-menu">
    <li><a href="#" class="navbar-link active">Home</a></li>
    <li><a href="#" class="navbar-link">About</a></li>
    <li><a href="#" class="navbar-link">Contact</a></li>
  </ul>
</nav>
```

### Alerts

Four semantic alert types:

```html
<div class="alert alert-info">Info message</div>
<div class="alert alert-success">Success message</div>
<div class="alert alert-warning">Warning message</div>
<div class="alert alert-error">Error message</div>
```

## Utility Classes

### Spacing

```html
<div class="mt-4">Margin top</div>
<div class="mb-6">Margin bottom</div>
<div class="py-8">Padding vertical</div>
```

### Flexbox

```html
<div class="d-flex justify-center align-center gap-4">
  Flexbox container
</div>
```

### Text Alignment

```html
<div class="text-center">Centered text</div>
<div class="text-right">Right-aligned text</div>
```

### Colors

```html
<p class="text-primary">Primary color text</p>
<p class="text-success">Success color text</p>
<div class="bg-gray-50">Gray background</div>
```

### Responsive Visibility

```html
<div class="hidden-mobile">Hidden on mobile</div>
<div class="hidden-desktop">Hidden on desktop</div>
```

## Accessibility

This style guide prioritizes accessibility:

- **Semantic HTML**: Proper heading hierarchy and element usage
- **Keyboard Navigation**: All interactive elements are keyboard accessible
- **Focus States**: Visible focus indicators on all interactive elements
- **Color Contrast**: WCAG 2.1 AA compliant contrast ratios
- **Touch Targets**: Minimum 44x44px for all interactive elements
- **Screen Reader Support**: Proper ARIA labels and semantic markup
- **Skip Links**: Skip to main content for keyboard users

### Implementing Accessibility

```html
<!-- Skip link -->
<a href="#main-content" class="skip-link">Skip to main content</a>

<!-- Screen reader only text -->
<span class="sr-only">Screen reader only text</span>

<!-- Proper form labels -->
<label for="email">Email</label>
<input id="email" type="email">

<!-- Alt text on images -->
<img src="photo.jpg" alt="Descriptive alt text">
```

## Browser Support

- Chrome (last 2 versions)
- Firefox (last 2 versions)
- Safari (last 2 versions)
- Edge (last 2 versions)
- iOS Safari (last 2 versions)
- Chrome Mobile (last 2 versions)

## Customization

All design tokens are defined as CSS custom properties in `:root`, making customization easy:

```css
:root {
  /* Change primary color */
  --color-primary-500: #your-color;

  /* Adjust spacing */
  --space-4: 1.25rem;

  /* Update font family */
  --font-primary: 'YourFont', sans-serif;
}
```

## Best Practices

### Performance

- **Optimize Images**: Use modern formats (WebP, AVIF) and lazy loading
- **Minimize CSS**: Remove unused styles in production
- **Font Loading**: Fonts use `font-display: swap` for better performance
- **Critical CSS**: Consider inlining critical styles

### Responsive Design

- **Mobile-First**: Design for smallest screens first
- **Touch Targets**: Ensure 44x44px minimum for tap targets
- **Flexible Images**: Use `max-width: 100%` for responsive images
- **Test on Real Devices**: Always test on actual mobile devices

### Code Quality

- **Valid HTML**: Ensure markup passes W3C validation
- **Consistent Naming**: Follow BEM or chosen methodology consistently
- **Comments**: Document complex or non-obvious code
- **Version Control**: Use meaningful commit messages

## Demo Page

Open `index.html` in your browser to see all components in action. The demo page includes:

- Complete color palette showcase
- Typography examples
- All button variants and sizes
- Interactive forms with validation states
- Card layouts
- Alert messages
- Responsive grid demonstrations
- Working navigation

## Documentation

For detailed design guidelines, color usage, accessibility requirements, and implementation patterns, see [STYLEGUIDE.md](STYLEGUIDE.md).

## Use Cases

This style guide is perfect for:

- **Portfolio Websites**: Showcase your work professionally
- **Freelance Projects**: Quick-start professional websites
- **Job Applications**: Demonstrate your front-end skills
- **Client Work**: Professional foundation for client projects
- **Prototypes**: Rapid prototyping with production-ready components
- **Learning**: Study modern web design and CSS practices

## Why This Style Guide?

### For Freelancers

- **Professional Appearance**: Makes an excellent first impression
- **Time-Saving**: Pre-built components speed up development
- **Proven Design**: Uses industry-standard patterns and colors
- **Portfolio-Ready**: Perfect foundation for showcasing work

### For Recruiters

- **Demonstrates Skills**: Shows proficiency in modern CSS, HTML, and design
- **Attention to Detail**: Error-free, well-documented code
- **Best Practices**: Follows accessibility and performance standards
- **Production Quality**: Ready for real-world projects

## Resources

- [Inter Font](https://fonts.google.com/specimen/Inter) - The primary typeface
- [MDN Web Docs](https://developer.mozilla.org/) - Web development reference
- [WCAG Guidelines](https://www.w3.org/WAI/WCAG21/quickref/) - Accessibility standards
- [Can I Use](https://caniuse.com/) - Browser compatibility tables

## License

This style guide is free to use for personal and commercial projects. Attribution is appreciated but not required.

## Support

For questions, suggestions, or issues:

1. Check the [STYLEGUIDE.md](STYLEGUIDE.md) documentation
2. Review the demo page (`index.html`) for examples
3. Inspect the CSS file for implementation details

---

**Version**: 1.0.0
**Last Updated**: November 13, 2025
**Built for**: Developers, Designers, Freelancers, and Job Seekers

Made with care for the web development community.
