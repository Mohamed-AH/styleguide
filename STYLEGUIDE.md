# Professional Website Style Guide

> A comprehensive design system for building modern, responsive, and accessible web experiences.

## Table of Contents
1. [Brand Identity](#brand-identity)
2. [Color Palette](#color-palette)
3. [Typography](#typography)
4. [Spacing System](#spacing-system)
5. [Components](#components)
6. [Grid & Layout](#grid--layout)
7. [Accessibility](#accessibility)
8. [Best Practices](#best-practices)

---

## Brand Identity

### Design Principles
- **Professional**: Clean, modern aesthetic that builds trust
- **Accessible**: WCAG 2.1 AA compliant for inclusive design
- **Responsive**: Mobile-first approach for all devices
- **Performant**: Optimized for fast loading and smooth interactions

---

## Color Palette

### Primary Colors
```css
--color-primary-50:  #EEF2FF;  /* Lightest tint */
--color-primary-100: #E0E7FF;
--color-primary-200: #C7D2FE;
--color-primary-300: #A5B4FC;
--color-primary-400: #818CF8;
--color-primary-500: #6366F1;  /* Main brand color */
--color-primary-600: #4F46E5;  /* Hover/Active states */
--color-primary-700: #4338CA;
--color-primary-800: #3730A3;
--color-primary-900: #312E81;  /* Darkest shade */
```

### Neutral Colors
```css
--color-gray-50:  #F9FAFB;  /* Backgrounds */
--color-gray-100: #F3F4F6;
--color-gray-200: #E5E7EB;  /* Borders */
--color-gray-300: #D1D5DB;
--color-gray-400: #9CA3AF;  /* Disabled text */
--color-gray-500: #6B7280;  /* Secondary text */
--color-gray-600: #4B5563;  /* Body text */
--color-gray-700: #374151;
--color-gray-800: #1F2937;  /* Headings */
--color-gray-900: #111827;  /* Primary text */
```

### Semantic Colors
```css
/* Success */
--color-success-50:  #ECFDF5;
--color-success-500: #10B981;  /* Main success */
--color-success-700: #047857;  /* Hover */

/* Warning */
--color-warning-50:  #FFFBEB;
--color-warning-500: #F59E0B;  /* Main warning */
--color-warning-700: #B45309;  /* Hover */

/* Error */
--color-error-50:  #FEF2F2;
--color-error-500: #EF4444;  /* Main error */
--color-error-700: #B91C1C;  /* Hover */

/* Info */
--color-info-50:  #EFF6FF;
--color-info-500: #3B82F6;  /* Main info */
--color-info-700: #1D4ED8;  /* Hover */
```

### Usage Guidelines
- **Primary**: Call-to-action buttons, links, key interactive elements
- **Gray**: Text, borders, backgrounds, shadows
- **Success**: Confirmations, positive actions, completed states
- **Warning**: Cautionary messages, pending actions
- **Error**: Form validation, destructive actions, alerts
- **Info**: Informational messages, tips, neutral notifications

---

## Typography

### Font Families
```css
/* Primary Font Stack - System Fonts for Performance */
--font-primary: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI',
                'Roboto', 'Oxygen', 'Ubuntu', 'Cantarell',
                'Helvetica Neue', sans-serif;

/* Monospace - For code */
--font-mono: 'JetBrains Mono', 'Fira Code', 'Courier New', monospace;
```

### Type Scale
```css
--text-xs:   0.75rem;   /* 12px - Captions, labels */
--text-sm:   0.875rem;  /* 14px - Small body text */
--text-base: 1rem;      /* 16px - Body text */
--text-lg:   1.125rem;  /* 18px - Large body */
--text-xl:   1.25rem;   /* 20px - Small headings */
--text-2xl:  1.5rem;    /* 24px - H4 */
--text-3xl:  1.875rem;  /* 30px - H3 */
--text-4xl:  2.25rem;   /* 36px - H2 */
--text-5xl:  3rem;      /* 48px - H1 */
--text-6xl:  3.75rem;   /* 60px - Display */
```

### Font Weights
```css
--font-light:     300;
--font-regular:   400;
--font-medium:    500;
--font-semibold:  600;
--font-bold:      700;
--font-extrabold: 800;
```

### Line Heights
```css
--leading-none:   1;
--leading-tight:  1.25;
--leading-snug:   1.375;
--leading-normal: 1.5;   /* Body text */
--leading-relaxed: 1.625;
--leading-loose:  2;
```

### Typography Examples
```html
<h1 class="heading-1">Main Page Heading</h1>
<h2 class="heading-2">Section Heading</h2>
<h3 class="heading-3">Subsection Heading</h3>
<p class="body-text">Regular paragraph text for readable content.</p>
<small class="text-small">Small print or captions</small>
```

---

## Spacing System

### Scale (Base Unit: 8px)
```css
--space-0:   0;
--space-1:   0.25rem;  /* 4px */
--space-2:   0.5rem;   /* 8px */
--space-3:   0.75rem;  /* 12px */
--space-4:   1rem;     /* 16px */
--space-5:   1.25rem;  /* 20px */
--space-6:   1.5rem;   /* 24px */
--space-8:   2rem;     /* 32px */
--space-10:  2.5rem;   /* 40px */
--space-12:  3rem;     /* 48px */
--space-16:  4rem;     /* 64px */
--space-20:  5rem;     /* 80px */
--space-24:  6rem;     /* 96px */
--space-32:  8rem;     /* 128px */
```

### Usage
- **4px**: Fine-tuning, icon spacing
- **8px**: Compact spacing between related elements
- **16px**: Default spacing between elements
- **24px**: Section spacing within components
- **32px+**: Major section dividers, page margins

---

## Components

### Buttons

#### Primary Button
```html
<button class="btn btn-primary">
  Primary Action
</button>
```
- **Use for**: Primary calls-to-action
- **Style**: Solid primary color, white text
- **States**: Default, hover, active, disabled, loading

#### Secondary Button
```html
<button class="btn btn-secondary">
  Secondary Action
</button>
```
- **Use for**: Secondary actions
- **Style**: Outlined or subtle background

#### Button Sizes
```html
<button class="btn btn-sm">Small</button>
<button class="btn btn-md">Medium</button>
<button class="btn btn-lg">Large</button>
```

### Forms

#### Input Fields
```html
<div class="form-group">
  <label for="email" class="form-label">Email Address</label>
  <input type="email" id="email" class="form-input" placeholder="you@example.com">
  <span class="form-help">We'll never share your email.</span>
</div>
```

#### Validation States
- **Default**: Neutral border
- **Focus**: Primary color border, subtle shadow
- **Success**: Green border, success icon
- **Error**: Red border, error message below
- **Disabled**: Gray background, reduced opacity

### Cards
```html
<div class="card">
  <div class="card-header">
    <h3>Card Title</h3>
  </div>
  <div class="card-body">
    <p>Card content goes here.</p>
  </div>
  <div class="card-footer">
    <button class="btn btn-primary">Action</button>
  </div>
</div>
```

### Navigation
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

---

## Grid & Layout

### Breakpoints
```css
--breakpoint-sm: 640px;   /* Small devices (phones) */
--breakpoint-md: 768px;   /* Medium devices (tablets) */
--breakpoint-lg: 1024px;  /* Large devices (laptops) */
--breakpoint-xl: 1280px;  /* Extra large devices (desktops) */
--breakpoint-2xl: 1536px; /* 2X large devices (large desktops) */
```

### Container
```css
--container-sm: 640px;
--container-md: 768px;
--container-lg: 1024px;
--container-xl: 1280px;
```

### Grid System
- **12-column grid**: Flexible layout system
- **Gutter**: 24px (1.5rem) between columns
- **Responsive**: Columns stack on mobile

```html
<div class="container">
  <div class="row">
    <div class="col-12 col-md-6 col-lg-4">Column 1</div>
    <div class="col-12 col-md-6 col-lg-4">Column 2</div>
    <div class="col-12 col-md-12 col-lg-4">Column 3</div>
  </div>
</div>
```

---

## Accessibility

### WCAG 2.1 AA Compliance

#### Color Contrast
- **Normal text**: Minimum 4.5:1 contrast ratio
- **Large text** (18px+ or 14px+ bold): Minimum 3:1 contrast ratio
- **UI components**: Minimum 3:1 contrast ratio

#### Focus States
- All interactive elements must have visible focus indicators
- Focus outline: 2px solid primary color with offset

#### Keyboard Navigation
- All interactive elements accessible via keyboard
- Logical tab order
- Skip links for main content

#### Screen Readers
- Semantic HTML (use proper heading hierarchy)
- Alt text for images
- ARIA labels where appropriate
- Form labels associated with inputs

### Best Practices
```html
<!-- Good: Semantic HTML -->
<button>Click Me</button>

<!-- Bad: Non-semantic -->
<div onclick="...">Click Me</div>

<!-- Good: Alt text -->
<img src="profile.jpg" alt="John Doe, Software Engineer">

<!-- Good: Form labels -->
<label for="username">Username</label>
<input id="username" type="text">
```

---

## Best Practices

### Performance
- **Images**: Use modern formats (WebP, AVIF), lazy loading
- **Fonts**: Subset fonts, use `font-display: swap`
- **CSS**: Minimize unused styles, use critical CSS
- **JavaScript**: Code splitting, defer non-critical scripts

### Responsive Design
- **Mobile-first**: Design for smallest screens first
- **Touch targets**: Minimum 44x44px for interactive elements
- **Viewport**: Use `<meta name="viewport" content="width=device-width, initial-scale=1">`
- **Flexible images**: Use `max-width: 100%` and `height: auto`

### Code Quality
- **Validation**: HTML, CSS should be valid
- **Consistency**: Follow naming conventions (BEM, utility-first, etc.)
- **Documentation**: Comment complex code
- **Version control**: Meaningful commit messages

### SEO
- **Semantic HTML**: Use proper heading structure (h1-h6)
- **Meta tags**: Title, description, Open Graph
- **Performance**: Fast load times improve rankings
- **Mobile-friendly**: Responsive design is essential

---

## Implementation Notes

### Getting Started
1. Import the CSS variables file
2. Use the provided component classes
3. Follow the spacing and typography scales
4. Test on multiple devices and screen sizes

### Browser Support
- Chrome (last 2 versions)
- Firefox (last 2 versions)
- Safari (last 2 versions)
- Edge (last 2 versions)
- Mobile browsers (iOS Safari, Chrome Mobile)

### Resources
- [Inter Font](https://fonts.google.com/specimen/Inter) - Professional, readable font
- [Coolors](https://coolors.co/) - Color palette inspiration
- [WAVE](https://wave.webaim.org/) - Accessibility testing
- [Can I Use](https://caniuse.com/) - Browser compatibility

---

**Version**: 1.0.0
**Last Updated**: 2025-11-13
**Maintained by**: Development Team
