# HealthBotPink Design Guidelines

## Design Approach
**Selected Approach:** Modern healthcare application with warm, accessible aesthetics inspired by Headspace's approachable wellness design + Linear's clean interface patterns

**Core Principles:**
- Trust through clarity and professional presentation
- Warmth through thoughtful color and rounded elements
- Efficiency with conversational ease

---

## Color Palette

**Primary (Pink Spectrum):**
- Primary Pink: 330 75% 60% - main brand color, CTAs, active states
- Pink Light: 330 85% 95% - backgrounds, subtle highlights
- Pink Dark: 330 60% 45% - hover states, emphasis

**Neutrals:**
- Background: 240 10% 98% (light) / 240 8% 12% (dark)
- Surface: 0 0% 100% (light) / 240 6% 16% (dark)
- Text Primary: 240 8% 12% (light) / 240 5% 96% (dark)
- Text Secondary: 240 5% 45% (light) / 240 4% 70% (dark)
- Border: 240 6% 90% (light) / 240 5% 25% (dark)

**Accent (Minimal Use):**
- Success: 142 70% 50%
- Warning: 38 92% 50%
- Info: 217 91% 60%

---

## Typography

**Font Stack:**
- Primary: 'Inter', system-ui, sans-serif (headers, UI)
- Secondary: 'Inter', system-ui (body, conversational text)

**Scale:**
- Hero/Display: text-5xl to text-6xl, font-bold
- H1: text-4xl, font-semibold
- H2: text-3xl, font-semibold
- H3: text-2xl, font-medium
- Body Large: text-lg, font-normal
- Body: text-base, font-normal
- Small: text-sm, font-normal
- Chat Messages: text-base, leading-relaxed

---

## Layout System

**Spacing Units:** Consistently use 4, 8, 12, 16, 24, 32 (p-4, m-8, gap-6, py-16, etc.)

**Container Widths:**
- Chat Interface: max-w-4xl
- Landing/Marketing: max-w-7xl
- Forms: max-w-md

**Grid System:**
- Feature grids: grid-cols-1 md:grid-cols-2 lg:grid-cols-3
- Chat layout: Single column, centered
- Sidebar navigation: Fixed 280px width

---

## Component Library

**Navigation:**
- Clean horizontal navbar with subtle shadow
- Logo left, navigation center, CTA right
- Mobile: Hamburger with slide-out drawer
- Sticky on scroll with backdrop blur

**Hero Section:**
- Large hero image showing diverse people engaging with health technology
- Overlaid gradient: from pink-900/60 to transparent
- Centered white text with blurred-background outline buttons
- Height: min-h-[600px] lg:min-h-[700px]

**Chat Interface:**
- Message bubbles: User (pink gradient), Bot (white with subtle shadow)
- Rounded-3xl bubbles with generous padding (px-6 py-4)
- Avatar circles: 40px diameter, pink gradient for bot
- Typing indicators: Animated dots in pink
- Input field: Rounded-full with shadow, fixed to bottom

**Cards:**
- Rounded-2xl with subtle shadow
- Hover: Lift with shadow-lg transition
- Border: 1px solid border color
- Padding: p-6 to p-8

**Buttons:**
- Primary: Pink gradient, white text, rounded-full, shadow-md
- Secondary: White background, pink text, pink border
- Outline on images: Blurred background (backdrop-blur-md), white text, white border
- Size: px-8 py-3 for standard, px-6 py-2.5 for small
- No custom hover states - native component handles this

**Forms:**
- Inputs: Rounded-lg, border, focus:ring-2 ring-pink-500
- Labels: Above inputs, font-medium, text-sm
- Help text: Below inputs, text-xs, text-secondary
- Validation: Inline messages with icons

**Feature Cards:**
- Icon (pink gradient background, rounded-xl, 48px)
- Title (text-xl, font-semibold)
- Description (text-base, text-secondary)
- Optional "Learn more" link in pink

**Testimonials:**
- Card-based layout with avatar, quote, name, role
- Star ratings in pink
- 3-column grid on desktop, single column mobile

**Footer:**
- Multi-column layout (4 columns on desktop)
- Newsletter signup with inline form
- Social icons in pink on hover
- Privacy/Terms links
- Trust badges (HIPAA compliant, etc.)

---

## Page Sections (Landing)

1. **Hero:** Full-width image with gradient overlay, headline, subheadline, dual CTAs
2. **Features:** 3-column grid showcasing bot capabilities with icons
3. **How It Works:** 3-step process with numbered cards and connecting line
4. **Benefits:** Alternating image-text sections (2-3 items)
5. **Testimonials:** 3-column testimonial cards with avatars
6. **Trust/Security:** Badges and certifications in centered layout
7. **CTA Section:** Strong call-to-action with demo preview
8. **Footer:** Comprehensive with newsletter, links, social

---

## Images

**Hero Image:** 
- Professional photo of person using smartphone for health consultation
- Warm, natural lighting with medical professional in background
- Diverse representation
- High-quality, 1920x1080 minimum

**Feature Illustrations:**
- Modern, friendly illustrations showing bot interactions
- Pink accent colors matching brand
- Simple, clean style (consider using illustration libraries like unDraw)

**Benefit Section Images:**
- Authentic photos of people benefiting from health technology
- Mobile mockups showing the chat interface
- Dashboard/analytics previews

**Testimonial Avatars:**
- Circular cropped photos, 80px diameter
- Diverse range of users

---

## Animations

**Use Sparingly:**
- Smooth scroll behavior
- Chat message fade-in (100ms stagger)
- Button hover lift (slight transform)
- Card hover shadows
- Typing indicator pulse
- Page transitions: Fade only

---

## Accessibility

- WCAG AA contrast ratios minimum
- Focus indicators: 2px pink ring
- Keyboard navigation throughout
- Alt text for all images
- ARIA labels for interactive elements
- Dark mode maintains same hierarchy and spacing