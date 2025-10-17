# TEST 2: Website Slicing
**Duration: 3 hours total (1.5 hours per framework)**

## Overview
Create a modern, responsive landing page using both Bootstrap 5 and Tailwind CSS. You'll implement the same design twice using different CSS frameworks.

## Design Specifications

### Page Sections Required:
1. **Navigation Bar**
   - Logo on the left
   - Navigation menu (Home, Features, Pricing, About, Contact)
   - Dropdown menu for "Solutions" with 3-4 sub-items
   - CTA button "Get Started" on the right
   - Mobile hamburger menu

2. **Hero Section**
   - Compelling headline and subheadline
   - Brief description (2-3 lines)
   - Two CTA buttons (primary and secondary)
   - Hero image or illustration on the right
   - Background with subtle gradient or pattern

3. **Features Section**
   - Section title and description
   - 3-4 feature cards in a grid layout
   - Each card with icon, title, and description
   - Hover effects on cards

4. **Testimonials/Social Proof Section**
   - 3 testimonial cards
   - Each with user photo, quote, name, and position
   - Star ratings
   - Company logos (optional)

5. **Pricing Section**
   - 3 pricing tiers
   - Feature comparison
   - Popular/recommended badge on middle tier
   - CTA buttons for each tier

6. **Footer**
   - Company info and logo
   - Links organized in columns (Products, Company, Resources, Support)
   - Social media icons
   - Copyright and legal links

### Design Requirements:
- **Color Scheme**: Modern and professional (suggest: Primary blue #3B82F6, Secondary gray #64748B)
- **Typography**: Clean, readable fonts (Inter, Poppins, or similar)
- **Spacing**: Consistent spacing using framework utilities
- **Responsive**: Must work on mobile (320px+), tablet (768px+), and desktop (1024px+)
- **Visual Hierarchy**: Clear content hierarchy with appropriate font sizes and weights

---

## Test 2A: Bootstrap 5 Implementation

### Requirements:
- Use Bootstrap 5.3.x (CDN is acceptable)
- Utilize Bootstrap components effectively:
  - Navbar with collapse functionality
  - Card components for features and testimonials
  - Grid system for responsive layout
  - Buttons and forms
  - Utilities for spacing and colors
- Custom CSS should be minimal (maximum 100 lines)
- All sections must be responsive using Bootstrap's grid system

### File Structure:
```
test2a-bootstrap/
├── index.html
├── assets/
│   ├── css/
│   │   └── custom.css (optional)
│   ├── js/
│   │   └── custom.js (if needed)
│   └── images/
│       └── (placeholder images)
└── README.md
```

### Bootstrap-Specific Requirements:
- Use Bootstrap's breakpoint system (xs, sm, md, lg, xl)
- Implement at least 5 different Bootstrap components
- Use Bootstrap utilities for 80% of styling
- Navbar must use Bootstrap's collapse component
- Cards must use Bootstrap's card component
- Use Bootstrap's button variants and sizes

### Sample Code Structure:
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>SaaS Landing Page - Bootstrap</title>
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.2/dist/css/bootstrap.min.css" rel="stylesheet">
    <link rel="stylesheet" href="assets/css/custom.css">
</head>
<body>
    <!-- Navigation -->
    <nav class="navbar navbar-expand-lg navbar-light bg-light fixed-top">
        <!-- Your navbar implementation -->
    </nav>

    <!-- Hero Section -->
    <section class="hero bg-primary text-white py-5">
        <!-- Your hero implementation -->
    </section>

    <!-- Features Section -->
    <section class="features py-5">
        <!-- Your features implementation -->
    </section>

    <!-- Continue with other sections -->

    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.2/dist/js/bootstrap.bundle.min.js"></script>
</body>
</html>
```

---

## Test 2B: Tailwind CSS Implementation

### Requirements:
- Use Tailwind CSS 3.x (CDN via Play CDN is acceptable)
- Demonstrate effective use of Tailwind utilities:
  - Responsive design with Tailwind breakpoints
  - Spacing utilities (p-, m-, space-)
  - Color utilities and custom color palette
  - Typography utilities
  - Flexbox and Grid utilities
- Implement dark mode support (bonus points)
- Custom CSS should be minimal (maximum 50 lines)

### File Structure:
```
test2b-tailwind/
├── index.html
├── assets/
│   ├── css/
│   │   └── custom.css (if needed)
│   ├── js/
│   │   └── custom.js (dark mode toggle)
│   └── images/
│       └── (placeholder images)
└── README.md
```

### Tailwind-Specific Requirements:
- Use Tailwind's responsive prefixes (sm:, md:, lg:, xl:)
- Implement at least 3 custom components using @apply directive
- Use Tailwind's color palette effectively
- Demonstrate hover and focus states
- Mobile-first responsive design approach
- Dark mode implementation (optional but bonus points)

### Sample Code Structure:
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>SaaS Landing Page - Tailwind</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        primary: '#3B82F6',
                        secondary: '#64748B'
                    }
                }
            }
        }
    </script>
</head>
<body class="bg-white">
    <!-- Navigation -->
    <nav class="bg-white shadow-lg fixed w-full z-10 top-0">
        <!-- Your navbar implementation -->
    </nav>

    <!-- Hero Section -->
    <section class="bg-gradient-to-r from-blue-600 to-blue-800 text-white py-20">
        <!-- Your hero implementation -->
    </section>

    <!-- Continue with other sections -->
</body>
</html>
```

---

## Evaluation Criteria

### Pixel-Perfect Accuracy (40%)
- Visual consistency with design requirements
- Proper spacing and alignment
- Correct use of colors and typography
- Attention to detail in component styling

### Responsive Design (25%)
- Smooth transitions between breakpoints
- Proper mobile navigation
- Readable content on all screen sizes
- No horizontal scrolling on mobile

### Code Quality & Organization (20%)
- Clean, semantic HTML structure
- Proper use of framework classes
- Organized CSS (if any custom styles)
- Meaningful class names and comments

### Best Practices (15%)
- Accessibility considerations (alt texts, semantic HTML)
- Performance optimization (minimal custom CSS)
- Cross-browser compatibility
- SEO-friendly markup

### Bonus Points:
- Smooth animations and transitions
- Interactive elements (dropdown hover effects)
- Dark mode implementation (Tailwind version)
- Creative use of framework features
- Performance optimizations

---

## Submission Guidelines

### For Each Implementation:
1. Create a separate folder for each version
2. Include a README.md with:
   - Setup instructions
   - Framework version used
   - Any custom configurations
   - Challenges faced and solutions
   - Time spent on implementation

### README.md Template:
```markdown
# Landing Page - [Bootstrap/Tailwind] Implementation

## Overview
Brief description of the implementation approach.

## Framework Used
- Bootstrap 5.3.x / Tailwind CSS 3.x
- CDN links or local setup

## Features Implemented
- [x] Responsive navigation
- [x] Hero section
- [x] Features grid
- [x] Testimonials
- [x] Pricing table
- [x] Footer

## Setup Instructions
1. Clone the repository
2. Open index.html in browser
3. (Any additional setup steps)

## Challenges & Solutions
Describe any difficulties encountered and how you solved them.

## Time Spent
Approximately X hours

## Live Demo
[Link to demo if hosted]
```

### Assets and Images:
- Use placeholder images from Unsplash, Pexels, or Lorem Picsum
- Include proper alt text for all images
- Optimize image sizes for web

### Testing:
- Test on multiple browsers (Chrome, Firefox, Safari)
- Test on different devices or use browser dev tools
- Validate HTML and CSS when possible

---

## Tips for Success

### Bootstrap Tips:
- Leverage Bootstrap's utility classes for quick styling
- Use Bootstrap's grid system effectively for responsive design
- Don't override Bootstrap styles unless absolutely necessary
- Use Bootstrap's component variants (btn-primary, card-header, etc.)

### Tailwind Tips:
- Embrace the utility-first approach
- Use responsive prefixes consistently
- Create reusable components with @apply if using custom CSS
- Leverage Tailwind's color and spacing scales

### General Tips:
- Start with mobile design and work up (mobile-first)
- Use semantic HTML elements
- Keep accessibility in mind
- Focus on clean, readable code
- Test responsive behavior frequently

### Time Management:
- Spend first 15 minutes planning the layout
- Build section by section
- Test responsiveness after each section
- Save time for final polishing and testing

---

## Questions?
If any requirements are unclear, document your assumptions in the README and proceed with your best interpretation.
