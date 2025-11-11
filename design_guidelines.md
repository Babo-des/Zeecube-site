# Zee Cube Design Guidelines

## Design Approach

**Reference-Based Strategy**: Drawing inspiration from Shopify's clean e-commerce patterns, Etsy's product grid aesthetics, and modern children's retail brands like Carter's and Primary.co. The design prioritizes mobile-first shopping experience with optimized performance for Nigerian internet speeds.

**Core Principle**: Bright, playful, and trustworthy — creating a joyful shopping experience for parents while maintaining professional e-commerce functionality.

---

## Typography System

**Font Stack**: Nunito (primary) — soft, rounded, child-friendly with excellent readability
- **Headings**: Nunito Bold/ExtraBold
  - H1: text-4xl md:text-5xl lg:text-6xl (Hero headlines)
  - H2: text-3xl md:text-4xl (Section headers)
  - H3: text-2xl md:text-3xl (Product names)
  - H4: text-xl md:text-2xl (Card titles)
- **Body**: Nunito Regular/Medium
  - Large: text-lg (Product descriptions)
  - Base: text-base (General content)
  - Small: text-sm (Metadata, labels)
- **Prices**: Nunito SemiBold/Bold for visual prominence

---

## Layout System

**Spacing Primitives**: Tailwind units of 3, 4, 6, 8, 12, 16
- Component padding: p-4, p-6, p-8
- Section spacing: py-12 (mobile), py-16 to py-24 (desktop)
- Grid gaps: gap-4, gap-6, gap-8

**Container Strategy**:
- Max-width: max-w-7xl for main content
- Full-width hero with inner max-w-7xl container
- Product grids: grid-cols-2 md:grid-cols-3 lg:grid-cols-4

---

## Core Components

### Navigation
**Header**: Sticky top navigation with blurred background (backdrop-blur-lg)
- Logo (left), Search bar (center on desktop), Cart icon with badge + Menu (right)
- Mobile: Hamburger menu, full-screen overlay navigation
- Height: h-16 md:h-20

### Hero Section
**Large Hero Image**: Full-width banner (h-96 md:h-[500px] lg:h-[600px])
- Feature rotating carousel of featured collections
- Overlay: Semi-transparent gradient (bottom to top) for text readability
- CTA buttons with blurred backgrounds (backdrop-blur-md bg-white/20)
- Headline + subheadline centered over image
- Navigation dots for carousel

### Product Grid
**Card Design**: Rounded corners (rounded-2xl), subtle shadow (shadow-sm hover:shadow-lg)
- Image container: aspect-square, object-cover
- Badge overlays: "New", "Sale", positioned top-right
- Product name, category, price (₦), quick "Add to Cart" button
- Hover: Gentle scale transform, shadow elevation

### Filters & Sorting
**Sidebar (Desktop)**: Collapsible filter panels
- Age range checkboxes
- Category selection
- Price range slider
- Gender toggles
**Mobile**: Slide-out drawer from bottom with filters

### Product Detail Page
**Two-Column Layout** (desktop):
- Left: Image gallery with thumbnails, main image zoom on hover
- Right: Product info, size/color selectors, quantity picker, dual CTAs ("Add to Cart" + "Buy Now")
- Below: Tabs for Description, Specifications, Reviews

### Shopping Cart
**Slide-out Panel**: From right side (w-full md:w-96)
- Item cards with thumbnail, name, price, quantity controls, remove button
- Sticky footer: Subtotal, "Checkout" button
- Empty state: Cute illustration with "Start Shopping" CTA

### Checkout Flow
**Multi-Step Process**: Progress indicator at top
- Customer info form (single column, well-spaced fields)
- Delivery options with pricing
- Payment method selection (Paystack/Flutterwave cards, bank transfer)
- Order summary sidebar (desktop) or collapsible section (mobile)

### Footer
**Multi-Column** (desktop 4 columns, mobile stacked):
- About Zee Cube, Quick Links, Customer Service, Contact & Social
- Newsletter signup with email input
- Payment method icons (Paystack, Flutterwave badges)
- WhatsApp quick-chat floating button (bottom-right, all pages)

---

## Animations

**Subtle & Performance-Optimized**:
- Page transitions: Fade-in (0.3s)
- Product card hover: Scale 1.02, shadow elevation (0.2s)
- Add to cart: Brief scale pulse + success checkmark
- Cart badge: Number change with bounce animation
- Avoid heavy scroll-triggered animations for performance

---

## Images

**Hero Images**: 
- Joyful children wearing colorful clothing or playing with toys
- Bright, natural lighting with pastel-toned backgrounds
- Format: 1920x600px, optimized WebP

**Product Images**:
- Clean white or soft pastel backgrounds
- Multiple angles (4-6 per product)
- Square format: 800x800px minimum
- Lifestyle shots showing products in use

**Category Banners**:
- "New Arrivals", "Baby Essentials", "Best Sellers" sections
- Rounded card images with soft overlays
- 600x400px per card

**Empty States & Illustrations**:
- Cute, minimal line illustrations for empty cart, no results
- Pastel color palette consistent with brand

---

## Color Usage (Reference Only)

Design should incorporate soft pastels with generous whitespace:
- Primary pastel tones: mint green, sky blue, peach, soft yellow
- Use across buttons, badges, category cards, illustrations
- Maintain high contrast for text readability
- Neutral backgrounds with pastel accents

---

## Mobile-First Priorities

- Touch-friendly targets: min-h-12 for buttons
- Single-column layouts below md breakpoint
- Simplified navigation with bottom tab bar option
- Optimized images: lazy loading, responsive srcsets
- Reduce animation complexity on mobile
- Sticky "Add to Cart" button on product pages (mobile)

---

## Trust & Safety Elements

- Secure payment badges (Paystack, Flutterwave logos)
- Customer review stars on product cards
- "Free shipping over ₦XX,XXX" banner
- Delivery time estimates clearly displayed
- Easy-to-find contact/WhatsApp support