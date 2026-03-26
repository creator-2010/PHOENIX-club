# Sport Club Landing Page - SPEC.md

## 1. Concept & Vision

A bold, high-energy landing page for "Phoenix Athletic Club" — designed to convey power, unity, and competitive spirit. The page feels like stepping into an arena: dramatic lighting, dynamic angles, and the electric anticipation before a game. Every element communicates that this club is where champions are forged.

## 2. Design Language

### Aesthetic Direction
Dark athletic aesthetic with dramatic red-orange accents — inspired by sports arena lighting and championship imagery. Bold geometric shapes, angled sections, and high-contrast photography create visual intensity.

### Color Palette
- **Primary Dark**: `#0d0d0d`
- **Secondary Dark**: `#1a1a1a`
- **Accent Primary (Phoenix Red)**: `#ff3d3d`
- **Accent Secondary (Ember)**: `#ff6b35`
- **Accent Gradient**: `linear-gradient(135deg, #ff3d3d 0%, #ff6b35 100%)`
- **Text Primary**: `#ffffff`
- **Text Secondary**: `#a0a0a0`
- **Card Background**: `#141414`
- **Card Border**: `#2a2a2a`

### Typography
- **Headings**: "Bebas Neue" — tall, bold, athletic
- **Body**: "Barlow" — clean, modern, readable
- **Accent Text**: "Barlow Condensed" — for stats and labels

### Spatial System
- Section padding: 120px vertical
- Container max-width: 1200px
- Card gaps: 32px
- Component spacing: 8px base unit

### Motion Philosophy
- Scroll-triggered reveals with staggered delays (100ms between items)
- Hover lifts with shadow expansion (cards rise 8px)
- CTA buttons pulse subtly on hover
- Parallax on hero background
- Numbers count up on scroll into view

### Visual Assets
- **Icons**: Lucide icons (consistent 2px stroke)
- **Images**: Unsplash sports photography (basketball theme)
- **Decorative**: Diagonal stripe patterns, gradient overlays, geometric accent shapes

## 3. Layout & Structure

### Hero Section
- Full viewport height
- Background: dark with subtle gradient overlay + grain texture
- Large diagonal accent stripe crossing from bottom-left
- Centered headline with gradient text effect
- Subheadline and two CTA buttons (primary filled, secondary outline)
- Scroll indicator at bottom

### Team Showcase Section
- Section title with accent underline
- 4 player cards in responsive grid (2x2 on desktop, 1 column mobile)
- Each card: player photo, name, position, jersey number, key stat
- Cards have subtle tilt on hover

### Stats Section
- Dark band spanning full width
- 4 stat blocks: Wins, Championships, Active Members, Years Active
- Large numbers with counting animation
- Accent border/bars

### CTA Section
- Angled top edge (clip-path)
- Gradient background
- Headline + supporting text
- Large CTA button
- Decorative geometric shapes

### Footer
- Minimal: logo, social links, copyright
- Dark with subtle top border

## 4. Features & Interactions

### Hero
- Parallax background shifts on scroll
- CTA buttons scale 1.05 on hover with shadow
- Scroll indicator bounces subtly

### Team Cards
- Hover: card lifts 8px, shadow expands, image slight zoom
- Player name uses gradient on hover
- Position badge has subtle glow on hover

### Stats Counter
- Numbers animate from 0 to final value when scrolled into view
- Duration: 2 seconds, easing out
- Triggers once on first view

### CTA Button
- Primary: gradient background, on hover pulses and lifts
- Ripple effect on click

## 5. Component Inventory

### Button - Primary
- Default: Gradient background (#ff3d3d → #ff6b35), white text, 16px padding, 8px radius
- Hover: scale(1.05), shadow expands, subtle pulse animation
- Active: scale(0.98)

### Button - Secondary
- Default: transparent background, white border, white text
- Hover: white background, dark text, scale(1.05)

### Player Card
- Default: #141414 background, #2a2a2a border, rounded 16px
- Photo area: 16:9 aspect, grayscale filter
- Content: name (Bebas Neue, 24px), position (Barlow Condensed, 14px uppercase), jersey number (large, semi-transparent), stat
- Hover: lift + shadow + name gradient

### Stat Block
- Number: Bebas Neue, 64px, white
- Label: Barlow, 16px, #a0a0a0
- Accent bar: 4px height, gradient

### Section Title
- Bebas Neue, 48px
- Gradient underline accent (120px width, 4px height)

## 6. Technical Approach

- Single HTML file with embedded CSS and JavaScript
- CSS custom properties for theming
- Intersection Observer for scroll animations
- CSS animations for micro-interactions
- No framework dependencies
- Responsive breakpoints: 768px (tablet), 480px (mobile)
