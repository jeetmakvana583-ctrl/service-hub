ServiceHub — Complete Design System & UX Guidelines
Version 2.0 — Production Ready
---
Table of Contents
Product Vision
Core UX Philosophy
Design Language
Color System
Typography System
Spacing & Layout
Border Radius & Elevation
Shadow & Depth System
Animation & Motion
Iconography
Component Library
Navigation System
Page-by-Page UX Specs
States & Feedback
Accessibility Standards
Tech Stack & Implementation
Brand Voice & Copy
Design Tokens Reference
---
1. Product Vision
ServiceHub is a premium local service marketplace connecting customers with verified, trusted home service professionals — plumbers, electricians, cleaners, carpenters, painters, and AC repair technicians.
Experience Benchmarks
Inspiration	What We Borrow
Uber	Real-time tracking UX, driver-style provider cards
Airbnb	Trust signals, profile depth, review authenticity
Urban Company	Service booking clarity, category UX
Swiggy / Zomato	Speed, status progression, live updates
Linear	Micro-interaction quality, SaaS polish
Product Personality
> ServiceHub should feel like a **trusted, premium local concierge** — not a marketplace bazaar.
The experience must communicate:
Reliability — I can trust this platform with my home
Speed — I can book in under 60 seconds
Quality — These are verified professionals, not random gig workers
Transparency — I know exactly what I'm getting and what I'll pay
---
2. Core UX Philosophy
Five Pillars
2.1 Trust First
Every screen must reduce user anxiety. Achieve this through:
Verified badges, certification labels
Real photos (no stock images for providers)
Review counts + star breakdowns
Completion statistics ("2,400+ jobs done")
Secure payment indicators
2.2 Speed Over Completeness
Booking should complete in under 60 seconds.
Minimize required form fields
Smart defaults (use last address, last payment method)
One-tap rebooking for repeat services
Progress always visible
2.3 Radical Simplicity
Each screen should do one thing well.
Maximum 2 primary actions per screen
No decorative UI that doesn't serve function
White space is intentional — not an oversight
2.4 Consistency at Scale
Uniformity builds subconscious trust.
Every component follows the same rules
No "this page feels different" moments
Design tokens enforced across all surfaces
2.5 Mobile-First, Desktop-Elevated
Design at 375px first. Expand thoughtfully to 1440px.
Touch targets minimum 44×44px
Thumb-friendly navigation placement
Progressive disclosure for complex information
---
3. Design Language
Style Direction
Premium Soft Minimalism — clean, calm, and confident. The visual language of a funded startup that respects its users' time and intelligence.
Quality	Description
Minimal	No decoration without purpose
Warm	Approachable, not clinical
Trustworthy	Structured, predictable, reliable
Premium	Quality in spacing, type, and detail
Modern	Contemporarily refined, not trendy
Explicitly Avoid
❌ Neon or oversaturated accent colors
❌ Heavy glassmorphism (use subtly, sparingly)
❌ Dark gradients on dark backgrounds
❌ Multiple competing visual hierarchies per screen
❌ Overcrowded cards with too many data points
❌ Generic "startup template" aesthetic
❌ Animated loading spinners (use skeletons instead)
❌ Drop shadows that look painted on
❌ Gradient text (except in controlled, rare hero contexts)
---
4. Color System
4.1 Primary Palette (Light Mode)
Role	Name	HEX	Usage
Background	Soft Ivory	`#F8F9FB`	Page background
Surface	White	`#FFFFFF`	Cards, modals, inputs
Surface Raised	Pale Gray	`#F1F3F7`	Nested sections, sidebars
Border Default	Light Gray	`#E4E7ED`	Input borders, dividers
Border Subtle	Faint Gray	`#EDEEF2`	Card outlines, section dividers
Text Primary	Graphite	`#0E1117`	Headlines, critical body
Text Secondary	Slate	`#4B5563`	Body text, descriptions
Text Tertiary	Cool Gray	`#9CA3AF`	Captions, metadata, placeholders
Text Disabled	Pale Gray	`#D1D5DB`	Disabled labels
4.2 Brand Accent Palette
Role	Name	HEX	Notes
Accent Primary	Royal Blue	`#2563EB`	Primary CTAs, links, active states
Accent Hover	Deep Blue	`#1D4ED8`	Hover on primary buttons
Accent Pressed	Navy	`#1E3A8A`	Active/pressed state
Accent Light	Sky Tint	`#EFF6FF`	Badge backgrounds, info panels
Accent Border	Blue Gray	`#BFDBFE`	Focused input ring, chip borders
4.3 Semantic Colors
Role	HEX	Background Tint	Usage
Success	`#059669`	`#ECFDF5`	Booking confirmed, payment done
Warning	`#D97706`	`#FFFBEB`	Pending, approaching deadline
Error	`#DC2626`	`#FEF2F2`	Failed, cancelled, danger
Info	`#0284C7`	`#F0F9FF`	Neutral status, notes
4.4 Status Colors (Booking Lifecycle)
Status	Chip Color	Background	Border	Icon
Pending	`#D97706`	`#FFFBEB`	`#FDE68A`	⏳
Accepted	`#2563EB`	`#EFF6FF`	`#BFDBFE`	✓
On The Way	`#4F46E5`	`#EEF2FF`	`#C7D2FE`	🚗
In Progress	`#7C3AED`	`#F5F3FF`	`#DDD6FE`	🔧
Completed	`#059669`	`#ECFDF5`	`#A7F3D0`	✅
Cancelled	`#DC2626`	`#FEF2F2`	`#FECACA`	✕
4.5 Dark Mode Palette
Role	Name	HEX
Background	Deep Navy	`#080E1A`
Surface	Dark Card	`#0F172A`
Surface Raised	Elevated	`#1A2333`
Border Default	Slate Dark	`#1F2C3F`
Border Subtle	Dark Divider	`#172033`
Text Primary	White	`#F1F5F9`
Text Secondary	Muted	`#94A3B8`
Text Tertiary	Dim	`#64748B`
Accent Primary	Electric Blue	`#3B82F6`
Accent Hover	Bright Blue	`#60A5FA`
4.6 Gradient Usage (Controlled)
Only use gradients in:
Hero section backgrounds (extremely subtle)
Illustration backgrounds
Premium badge highlights
```css
/* Hero subtle gradient — Light Mode */
background: linear-gradient(160deg, #F0F6FF 0%, #F8F9FB 60%, #FFFFFF 100%);

/* Hero subtle gradient — Dark Mode */
background: linear-gradient(160deg, #0A1628 0%, #080E1A 60%);

/* Premium badge shimmer */
background: linear-gradient(135deg, #2563EB 0%, #4F46E5 100%);
```
---
5. Typography System
5.1 Font Families
Role	Font	Fallback	Why
Display / Headings	`Neue Montreal`	`Satoshi`, `DM Sans`, sans-serif	Sharp, modern, premium — used by Linear, Vercel
Body / UI	`Geist`	`Inter`, `DM Sans`, sans-serif	Highly legible, neutral, developer-grade cleanliness
Monospace	`Geist Mono`	`JetBrains Mono`, monospace	For prices, IDs, timestamps, code
CDN Import:
```css
/* Google Fonts / Fontsource */
@import url('https://fonts.googleapis.com/css2?family=DM+Sans:ital,opsz,wght@0,9..40,300;0,9..40,400;0,9..40,500;0,9..40,600;0,9..40,700&display=swap');
```
> **Note:** Neue Montreal and Geist are available via Fontsource (npm) or self-hosted. Use DM Sans as a free fallback with near-identical feel.
5.2 Type Scale
Token	Element	Size	Line Height	Weight	Letter Spacing
`display-2xl`	Hero headline	64px	1.1	700	-0.03em
`display-xl`	Page hero	52px	1.1	700	-0.025em
`display-lg`	Section hero	44px	1.15	700	-0.02em
`heading-h1`	Page title	38px	1.2	700	-0.02em
`heading-h2`	Section heading	30px	1.25	700	-0.015em
`heading-h3`	Card heading	24px	1.3	600	-0.01em
`heading-h4`	Sub-section	20px	1.35	600	-0.008em
`heading-h5`	Label heading	17px	1.4	600	0
`body-lg`	Feature body	18px	1.65	400	0
`body-md`	Default body	16px	1.6	400	0
`body-sm`	Secondary body	14px	1.55	400	0
`caption`	Meta, timestamps	12px	1.5	500	0.01em
`overline`	Category labels	11px	1.4	600	0.08em (uppercase)
5.3 Typography Rules
Headlines always use negative letter-spacing for premium feel
Body text uses `#4B5563` not pure black — reduces visual harshness
Line lengths capped at 72 characters for readability
All-caps only used for `overline` tokens — never for buttons or headings
Numeric data (prices, ratings, counts) use monospace font
Font smoothing always enabled:
```css
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  ```
---
6. Spacing & Layout
6.1 Spacing Scale (8px Base)
Token	Value	Usage
`space-1`	4px	Icon gaps, tight internal spacing
`space-2`	8px	Between label and input
`space-3`	12px	Compact list item padding
`space-4`	16px	Default padding (inputs, chips)
`space-5`	20px	Card internal top/bottom padding
`space-6`	24px	Section content gap
`space-8`	32px	Card padding
`space-10`	40px	Component separation
`space-12`	48px	Section padding top/bottom
`space-16`	64px	Large section gaps
`space-20`	80px	Hero section padding
`space-24`	96px	Page-level vertical rhythm
6.2 Layout Grid
Breakpoint	Columns	Gutter	Margin	Max Width
Mobile (0–639px)	4	16px	16px	100%
Tablet (640–1023px)	8	24px	32px	100%
Desktop (1024–1279px)	12	24px	48px	1280px
Wide (1280px+)	12	32px	auto	1440px
6.3 Container Widths
```css
.container-xs  { max-width: 480px; }   /* Modals, auth forms */
.container-sm  { max-width: 640px; }   /* Narrow content, booking steps */
.container-md  { max-width: 800px; }   /* Blog, profile */
.container-lg  { max-width: 1100px; }  /* Listings, dashboards */
.container-xl  { max-width: 1280px; }  /* Full layouts */
.container-2xl { max-width: 1440px; }  /* Landing page sections */
```
6.4 Touch Targets
All interactive elements must meet or exceed:
Minimum: 44×44px (iOS/Android standard)
Preferred: 48×48px for primary actions
Minimum spacing between targets: 8px
---
7. Border Radius & Elevation
7.1 Border Radius Scale
Token	Value	Component
`radius-xs`	6px	Tags, small badges, tooltips
`radius-sm`	10px	Chips, compact buttons
`radius-md`	14px	Input fields, secondary buttons
`radius-lg`	18px	Primary buttons, compact cards
`radius-xl`	24px	Cards, panels, dropdowns
`radius-2xl`	32px	Modals, bottom sheets
`radius-3xl`	40px	Featured hero cards
`radius-full`	9999px	Badges, avatar rings, pill buttons
7.2 Elevation Levels
Level	Usage	Shadow
0 — Flat	Page background, dividers	none
1 — Subtle	Default cards, inputs	`0 1px 3px rgba(0,0,0,0.06), 0 1px 2px rgba(0,0,0,0.04)`
2 — Card	Provider cards, booking cards	`0 4px 12px rgba(0,0,0,0.07), 0 1px 3px rgba(0,0,0,0.05)`
3 — Raised	Hover cards, active filters	`0 8px 24px rgba(0,0,0,0.09), 0 2px 6px rgba(0,0,0,0.05)`
4 — Floating	Dropdowns, tooltips	`0 12px 32px rgba(0,0,0,0.11), 0 4px 8px rgba(0,0,0,0.06)`
5 — Overlay	Modals, bottom sheets	`0 24px 64px rgba(0,0,0,0.14), 0 8px 16px rgba(0,0,0,0.08)`
---
8. Shadow & Depth System
8.1 Light Mode Shadows
```css
/* Level 1 — Subtle card */
--shadow-sm: 0 1px 3px rgba(14, 17, 23, 0.06), 0 1px 2px rgba(14, 17, 23, 0.04);

/* Level 2 — Default card */
--shadow-md: 0 4px 12px rgba(14, 17, 23, 0.07), 0 1px 3px rgba(14, 17, 23, 0.05);

/* Level 3 — Hover state */
--shadow-lg: 0 8px 24px rgba(14, 17, 23, 0.09), 0 2px 6px rgba(14, 17, 23, 0.05);

/* Level 4 — Dropdown / floating */
--shadow-xl: 0 12px 32px rgba(14, 17, 23, 0.11), 0 4px 8px rgba(14, 17, 23, 0.06);

/* Level 5 — Modal */
--shadow-2xl: 0 24px 64px rgba(14, 17, 23, 0.14), 0 8px 16px rgba(14, 17, 23, 0.08);

/* Blue accent glow (primary button hover) */
--shadow-accent: 0 6px 20px rgba(37, 99, 235, 0.28);
```
8.2 Dark Mode Shadows
```css
--shadow-sm-dark: 0 1px 3px rgba(0, 0, 0, 0.3);
--shadow-md-dark: 0 4px 12px rgba(0, 0, 0, 0.4);
--shadow-lg-dark: 0 8px 24px rgba(0, 0, 0, 0.5);
--shadow-xl-dark: 0 12px 32px rgba(0, 0, 0, 0.55);
--shadow-accent-dark: 0 6px 24px rgba(59, 130, 246, 0.35);
```
---
9. Animation & Motion
9.1 Timing Functions
```css
--ease-out-expo:   cubic-bezier(0.16, 1, 0.3, 1);     /* Primary — for entrances */
--ease-in-out:     cubic-bezier(0.4, 0, 0.2, 1);       /* Transitions between states */
--ease-spring:     cubic-bezier(0.34, 1.56, 0.64, 1);  /* Micro bounce — use sparingly */
--ease-linear:     linear;                              /* Progress bars, shimmer */
```
9.2 Duration Scale
Token	Duration	Usage
`duration-fast`	100ms	Hover color changes, focus rings
`duration-normal`	200ms	Button states, input focus
`duration-moderate`	300ms	Card hover, dropdown open
`duration-slow`	400ms	Page transitions, modal enter
`duration-xslow`	600ms	Hero entrances, onboarding
9.3 Animation Patterns
Entrance (slide-up fade):
```css
@keyframes slideUpFade {
  from { opacity: 0; transform: translateY(12px); }
  to   { opacity: 1; transform: translateY(0); }
}
.animate-in { animation: slideUpFade 400ms var(--ease-out-expo) forwards; }
```
Staggered list items:
```css
.list-item:nth-child(1) { animation-delay: 0ms; }
.list-item:nth-child(2) { animation-delay: 60ms; }
.list-item:nth-child(3) { animation-delay: 120ms; }
.list-item:nth-child(4) { animation-delay: 180ms; }
```
Card hover lift:
```css
.card {
  transition: transform 200ms var(--ease-out-expo),
              box-shadow 200ms var(--ease-out-expo);
}
.card:hover {
  transform: translateY(-3px);
  box-shadow: var(--shadow-lg);
}
```
Skeleton shimmer:
```css
@keyframes shimmer {
  0%   { background-position: -400px 0; }
  100% { background-position: 400px 0; }
}
.skeleton {
  background: linear-gradient(90deg, #F1F3F7 25%, #E8EBF0 50%, #F1F3F7 75%);
  background-size: 800px 100%;
  animation: shimmer 1.4s ease-in-out infinite;
}
```
9.4 Motion Rules
✅ Use	❌ Avoid
Fade + slide entrances	Spin animations
Smooth hover lifts	Bounce on every interaction
Skeleton shimmer loading	GSAP-heavy scroll effects
Status transition fades	Particle effects
Subtle scale on press	Infinite looping animations
Progress bar animation	Parallax (unless hero only)
---
10. Iconography
Library: Lucide Icons
Style: 1.5px stroke, rounded caps/joins
Sizes: 16px (inline), 20px (default UI), 24px (nav), 32px (feature), 48px (empty states)
Color: Always inherit from parent text color — never hardcode icon colors
Never: Stretch, recolor inconsistently, or mix with other icon libraries
Icon Pairing Rules
```
Navigation icons    → 24px, strokeWidth 1.5
Button icons        → 16px left-aligned, strokeWidth 2
Status icons        → 16px inline with text
Category icons      → 32px in cards
Empty state icons   → 48–64px, color: text-tertiary
```
---
11. Component Library
11.1 Buttons
Primary Button
```
Background:   #0E1117 (light) / #F1F5F9 (dark)
Text:         #FFFFFF (light) / #0E1117 (dark)
Border:       none
Radius:       radius-lg (18px)
Padding:      12px 24px
Font:         body-md, weight 600
Hover:        box-shadow: var(--shadow-accent), transform: translateY(-1px)
Active:       transform: scale(0.98)
Transition:   200ms ease-in-out
Min Width:    120px
```
Accent Button (CTA)
```
Background:   #2563EB
Text:         #FFFFFF
Hover BG:     #1D4ED8
Shadow:       var(--shadow-accent)
Radius:       radius-lg
Padding:      12px 28px
```
Secondary Button
```
Background:   transparent
Border:       1px solid #E4E7ED
Text:         #0E1117
Hover BG:     #F8F9FB
```
Ghost Button
```
Background:   transparent
Border:       none
Text:         #4B5563
Hover BG:     #F1F3F7
```
Danger Button
```
Background:   #DC2626
Text:         #FFFFFF
Hover BG:     #B91C1C
```
Icon Button
```
Size:         40×40px (default), 32×32px (compact), 48×48px (large)
Radius:       radius-xl (24px) for round, radius-md for square
Background:   #F1F3F7 default
Hover:        #E4E7ED
```
Button Sizes
Size	Padding	Font Size	Height
sm	8px 16px	14px	34px
md	12px 24px	16px	44px
lg	14px 32px	18px	52px
xl	16px 40px	18px	60px
---
11.2 Input Fields
Default Input
```
Height:         48px
Border:         1px solid #E4E7ED
Border Radius:  radius-md (14px)
Background:     #FFFFFF
Padding:        12px 16px
Font:           body-md, #0E1117
Placeholder:    #9CA3AF
Focus border:   #2563EB, 2px
Focus ring:     0 0 0 4px rgba(37, 99, 235, 0.12)
Error border:   #DC2626
Error ring:     0 0 0 4px rgba(220, 38, 38, 0.10)
Transition:     150ms ease
```
Floating Label Input
Label starts at vertical center (16px font, `#9CA3AF`)
On focus/fill: translate to top (`-22px`, scale 0.82, `#2563EB`)
Transition: `200ms var(--ease-out-expo)`
Input with Icon
Left icon: `padding-left: 44px`, icon at `left: 14px`
Right icon (clear/toggle): `padding-right: 44px`, icon at `right: 14px`
Textarea
Min height: 120px
Resize: vertical only
Same border/focus styles as input
---
11.3 Cards
Base Card
```css
background: #FFFFFF;
border: 1px solid #E4E7ED;
border-radius: 24px;
padding: 24px;
box-shadow: var(--shadow-md);
transition: transform 200ms var(--ease-out-expo),
            box-shadow 200ms var(--ease-out-expo);
```
```css
.card:hover {
  transform: translateY(-3px);
  box-shadow: var(--shadow-lg);
  border-color: transparent;
}
```
Provider Card
```
Width:          Responsive, min 280px
Structure:
  ┌─────────────────────────────┐
  │ [Avatar 56px]  Name         │
  │                ★ 4.8 (312)  │
  │                Verified ✓   │
  ├─────────────────────────────┤
  │ 🔧 Plumbing                 │
  │ 📍 2.4km away               │
  │ ✅ 1,200+ jobs completed    │
  ├─────────────────────────────┤
  │ From ₹299   [Book Now →]   │
  └─────────────────────────────┘

Avatar:       56×56px, radius-full, border: 2px solid #E4E7ED
Rating:       Gold star #F59E0B + count in monospace
Verified:     Blue shield icon + "Verified" in caption blue
Price:        Monospace font, #0E1117 bold
Book button:  Accent button, full-width on mobile
```
Service Category Card
```
Width:       120px (mobile), 140px (desktop)
Height:      auto
Layout:      Centered column
Icon area:   56×56px circle, background: #EFF6FF
Icon:        32px, color: #2563EB
Label:       caption/body-sm, centered, 2-line max
Hover:       icon bg → #DBEAFE, lift 2px
```
Booking Summary Card
```
Structure:
  ┌─────────────────────────────┐
  │ [Service] [Status Chip]     │
  │ Provider Name               │
  │ Date • Time                 │
  │ ──────────────────────      │
  │ ₹ Amount    [Details →]    │
  └─────────────────────────────┘
```
---
11.4 Status Chips / Badges
```css
/* Base chip */
.chip {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  padding: 4px 12px;
  border-radius: 9999px;
  font-size: 12px;
  font-weight: 600;
  letter-spacing: 0.01em;
  white-space: nowrap;
  border: 1px solid transparent;
}
```
Status	Text Color	Background	Border
Pending	`#92400E`	`#FFFBEB`	`#FDE68A`
Accepted	`#1E40AF`	`#EFF6FF`	`#BFDBFE`
On The Way	`#3730A3`	`#EEF2FF`	`#C7D2FE`
In Progress	`#5B21B6`	`#F5F3FF`	`#DDD6FE`
Completed	`#065F46`	`#ECFDF5`	`#A7F3D0`
Cancelled	`#991B1B`	`#FEF2F2`	`#FECACA`
Badge (Notification count)
```
Size:       18×18px min, 20×auto for 2+ digits
Background: #DC2626
Text:       12px, bold, white
Radius:     radius-full
Position:   top-right of parent icon, -4px offset
```
---
11.5 Avatars
Size	Dimensions	Use
xs	24×24px	Comment threads
sm	32×32px	List items, mentions
md	40×40px	Compact cards
lg	56×56px	Provider cards
xl	72×72px	Profile headers
2xl	96×96px	Profile page hero
```css
.avatar {
  border-radius: 9999px;
  object-fit: cover;
  border: 2px solid #E4E7ED;
}
.avatar-verified::after {
  content: '';
  position: absolute;
  bottom: 1px; right: 1px;
  width: 18px; height: 18px;
  background: #2563EB;
  border-radius: 50%;
  border: 2px solid white;
  /* checkmark via background-image */
}
```
---
11.6 Rating Component
```
Stars:     5 star display, filled = #F59E0B, empty = #E4E7ED
Star size: 14px (compact), 18px (default), 24px (featured)
Display:   ★ 4.8 (312 reviews)
           [Monospace for number, caption gray for count]
```
---
11.7 Modals & Bottom Sheets
Modal (Desktop)
```
Max width:    520px (small), 720px (medium), 960px (large)
Radius:       radius-2xl (32px)
Padding:      32px
Backdrop:     rgba(0,0,0,0.45) blur(4px)
Entry:        slideUpFade 350ms + backdrop fade 200ms
Exit:         fade out 200ms
Header:       title h4 + close icon button top-right
Footer:       divider + action buttons right-aligned
```
Bottom Sheet (Mobile)
```
Radius:         32px top-only (top-left: 32px, top-right: 32px)
Padding:        24px
Drag handle:    4px × 40px, #D1D5DB, centered, margin-bottom: 16px
Max height:     90vh
Overflow:       scroll within sheet
Backdrop:       rgba(0,0,0,0.4)
Entry:          slide up from bottom, 400ms ease-out-expo
```
---
11.8 Skeleton Loading
```css
.skeleton-base {
  background: #F1F3F7;
  border-radius: var(--radius-md);
  position: relative;
  overflow: hidden;
}
.skeleton-base::after {
  content: '';
  position: absolute;
  inset: 0;
  background: linear-gradient(
    90deg,
    transparent 0%, rgba(255,255,255,0.6) 50%, transparent 100%
  );
  animation: shimmer 1.5s ease-in-out infinite;
}

/* Provider card skeleton */
.skeleton-provider-card {
  /* Avatar: 56×56px circle */
  /* Name: 120×16px rect */
  /* Rating: 80×12px rect */
  /* Bottom row: 60×14px + 100×38px */
}
```
---
11.9 Tooltips
```
Background:   #0E1117
Text:         #F9FAFB, 12px, weight 500
Padding:      6px 10px
Radius:       radius-sm (6px)
Arrow:        4px triangle
Max width:    220px
Delay:        300ms appear, 0ms disappear
Shadow:       var(--shadow-md)
```
---
11.10 Toast Notifications
```
Position:     top-right desktop, top-center mobile
Width:        360px desktop, 100%-32px mobile
Radius:       radius-xl (24px)
Padding:      14px 16px
Shadow:       var(--shadow-xl)
Entry:        slide in from right (desktop) / top (mobile)
Auto dismiss: 4000ms
Stack:        max 3 toasts, push downward

Variants:
  Success → left border: 4px solid #059669, icon: CheckCircle green
  Error   → left border: 4px solid #DC2626, icon: XCircle red
  Warning → left border: 4px solid #D97706, icon: AlertTriangle orange
  Info    → left border: 4px solid #2563EB, icon: Info blue
```
---
12. Navigation System
12.1 Desktop Navigation (Top Bar)
```
Height:       72px
Background:   #FFFFFF / rgba(255,255,255,0.85) backdrop-blur
Border:       bottom: 1px solid #E4E7ED
Sticky:       yes, top: 0, z-index: 100

Layout (left to right):
  [Logo]  [Search Bar — max 480px]  [spacer]  [Categories]  [Bookings]  [Messages]  [🔔]  [Avatar Dropdown]

Logo:
  Wordmark — "ServiceHub" in heading-h4, weight 700
  Optional icon mark left of text

Search Bar:
  Height: 44px
  Width: 320–480px (responsive)
  Placeholder: "Search services, providers..."
  Left: Search icon (18px)
  Right: ⌘K shortcut badge (desktop only)
  Radius: radius-full

Top nav links:
  Font: body-sm, weight 500
  Color: #4B5563 default, #0E1117 hover/active
  Active: bottom border 2px #2563EB

Notifications bell:
  Icon button 40×40px
  Badge if unread count > 0

Profile dropdown:
  Avatar + caret
  Opens: name, email, dashboard, settings, sign out
```
12.2 Mobile Navigation (Bottom Bar)
```
Height:       64px + safe-area-inset-bottom
Background:   #FFFFFF / rgba(255,255,255,0.92) backdrop-blur
Border:       top: 1px solid #E4E7ED
Position:     fixed, bottom: 0, width: 100%
z-index:      200

Tabs (4):
  Home      → House icon
  Bookings  → CalendarCheck icon
  Messages  → MessageSquare icon
  Profile   → User icon

Each tab:
  Width: 25% flex
  Icon: 24px, color: #9CA3AF default, #2563EB active
  Label: overline 10px, hidden on very small screens
  Active BG: none (icon+label color change only)
  Active label: visible
  Touch target: full tab area (44px+ height)

Active indicator:
  Optional: 2px × 20px blue pill above icon
```
12.3 Mobile Top Bar
```
Height:       56px
Contains:     Back button (if nested) OR Logo
              Page title (h5)
              Action icons right side (1–2 max)
Border:       bottom: 1px solid #EDEEF2
```
---
13. Page-by-Page UX Specs
13.1 Landing Page
Hero Section
```
Layout:         Two-column (60/40) on desktop, single column mobile
Background:     Soft gradient (#F0F6FF → #F8F9FB)
Left Column:
  Overline:     "Trusted by 50,000+ Customers"
  H1:           "Book Expert Home Services, Instantly."
  Body:         "Verified professionals at your doorstep."
  Search Bar:   Full width, location + service type, 56px tall
  CTA:          [Book Now] [Browse Categories →]
  Social Proof: Logo strip: "Featured in..." OR rating summary

Right Column:
  Hero illustration / app mockup
  Floating cards: provider card + live status card
  Soft animated entry (slideUpFade, 600ms)

Mobile:
  Stack vertically, illustration below fold
  Search bar + single CTA button
```
Categories Section
```
Heading:     "What can we help you with?"
Layout:      Horizontal scroll (mobile) / 3×2 grid (desktop)
Cards:       120px wide, centered icon + label
Categories:
  🔧 Plumbing    ⚡ Electrician   🧹 Cleaning
  🎨 Painting    ❄️ AC Repair     🪵 Carpentry
  + "See All →" card at end
```
Why ServiceHub (Trust Section)
```
Heading:    "Why thousands choose ServiceHub"
Layout:     3-column grid
Cards:
  ✅ Verified Pros    — background checks + certifications
  💳 Transparent Pricing — no surprise charges
  ⭐ 4.9★ Rated      — 50,000+ verified reviews
  🔄 Easy Reschedule — change plans anytime
  🛡️ Service Guarantee — money-back if unsatisfied
  📞 24/7 Support     — always here to help
```
Featured Providers Section
```
Heading:    "Top-rated in your area"
Layout:     Horizontal scroll row of provider cards
Each card:  Compact provider card (see component spec)
CTA:        "View All Providers →"
```
Footer
```
3 columns: Links | For Providers | Contact
Bottom bar: © 2025 ServiceHub | Privacy | Terms | App stores
Background: #0E1117 (dark footer)
Text: #9CA3AF links, #F1F5F9 headings
```
---
13.2 Service Listing Page
```
URL:        /services/[category]
Layout:     Sidebar (280px) + Main content area

Breadcrumb: Home → Services → Plumbing

Sidebar (Desktop):
  Sticky, top: 88px
  Sections:
    Sort by:        Relevance / Rating / Price / Distance
    Price Range:    Slider (₹0 – ₹5000+)
    Minimum Rating: 4+ / 4.5+ / 5 stars
    Availability:   Today / Tomorrow / This Week
    Distance:       Radius slider (1–25km)
    Certifications: Verified Only toggle
  Clear Filters button at bottom

Main Area:
  Results count: "148 plumbers available near you"
  View toggle:   Grid / List (top right)
  Provider cards: 2-col grid (desktop), 1-col (mobile)
  Pagination:    Load More button (not paginated)

Mobile Filter:
  Bottom sheet triggered by "Filters (3)" chip button
  Applied filters as chips below search bar
```
---
13.3 Provider Profile Page
```
URL:       /provider/[id]

Sections (top to bottom):
1. Profile Header
   - Cover photo (full width, 240px height, blurred)
   - Avatar (96px, overlapping cover bottom edge)
   - Name (H2), Verified badge
   - Rating stars + review count
   - Experience badge ("8 yrs experience")
   - Location + distance
   - Completed jobs count
   - Quick stats row: avg response, repeat customers%

2. Sticky Booking Panel (floats right on desktop)
   - "Book [Name]"
   - Service selection dropdown
   - Date picker
   - Time slot grid
   - [Check Availability] → [Book Now]
   - Price from range

3. Services Offered
   - Chips list of offered service types
   - Each with sub-price

4. Certifications & Skills
   - Card grid: cert logo + name + issuing org

5. Service Gallery
   - 3-col masonry grid of work photos
   - Tap to expand

6. Customer Reviews
   - Aggregate score card (big star + breakdown bars)
   - Individual review cards
     - Avatar + Name + Date + Rating + Text
   - Load more (20 shown initially)

7. Similar Providers
   - Horizontal scroll provider cards
```
---
13.4 Booking Flow (4 Steps)
```
Progress bar: top, 4 segments filling as steps complete
Back arrow: always visible

STEP 1 — Select Service
  - Service type cards (icon + name + base price)
  - Description textarea: "Describe your issue (optional)"
  - Photo upload: up to 3 images

STEP 2 — Select Provider  
  - Confirms selected provider (pre-filled from profile)
  - Or shows 3 recommended alternatives
  - Provider mini-card (name, rating, availability chip)

STEP 3 — Date & Time
  - Calendar (week strip on mobile, month grid on desktop)
  - Available time slots: 2-column grid of time chips
  - Address input (autofill from saved addresses)
  - Notes field

STEP 4 — Review & Confirm
  - Order summary card
  - Provider card (compact)
  - Pricing breakdown:
      Service fee
      Platform fee
      Taxes
      ──────────
      Total
  - Payment method selector
  - T&C checkbox
  - [Confirm Booking] accent button

Post-confirmation:
  - Success animation (checkmark lottie or CSS)
  - Booking ID + summary card
  - [Track Provider] and [View Booking] CTAs
  - Redirect to tracking page after 3s
```
---
13.5 Tracking Page
```
URL:      /booking/[id]/track
Layout:   Map (60vh) on top, info panel below (or right on desktop)

Map:
  - Full-bleed map (Mapbox or Google Maps)
  - Provider marker with pulse animation
  - Customer location pin
  - Route line (when On The Way)
  - ETA badge floating on map

Info Panel:
  - Status chip (large, current status)
  - Progress timeline:
      ○ Booking Confirmed
      ● Provider Accepted        [timestamp]
      ● On The Way               [ETA: 12 min]
      ○ In Progress
      ○ Completed
  - Provider card (compact, avatar + name + rating)
  - Action row: [📞 Call] [💬 Chat] [Cancel]
  - Safety: "Your booking is protected"
```
---
13.6 Customer Dashboard
```
URL:       /dashboard

Layout:   Sidebar nav (desktop) + main area, bottom tabs (mobile)

Sidebar sections:
  Overview | Bookings | Favorites | Reviews | Payments | Settings

Overview:
  - Greeting: "Good morning, Ravi 👋"
  - Quick stats: Active bookings, Total spent, Reviews given
  - Upcoming booking card (prominent)
  - Recently booked providers

Bookings Tab:
  - Filter tabs: Upcoming | Ongoing | Completed | Cancelled
  - Booking cards with status chips
  - Completed: Rate & Review CTA

Favorites:
  - Saved provider cards
  - Quick rebook button

Payments:
  - History table: Date | Service | Provider | Amount | Status
  - Download invoice link per row
```
---
13.7 Provider Dashboard
```
URL:      /provider/dashboard

Sections:
1. Earnings Overview
   - This week / month / year toggle
   - Line chart: earnings over time
   - Quick stats: Total earnings, Jobs done, Rating, Completion rate

2. Booking Requests
   - Incoming requests with Accept/Decline (30-min window)
   - Each shows: Service, Customer, Date, Price

3. Active Jobs
   - Ongoing bookings with status controls
   - Update status: Start Job → Complete → done

4. Availability Toggle
   - Weekly calendar grid
   - Toggle individual time slots
   - Set vacation mode (date range)

5. Reviews
   - All reviews with reply functionality
   - Aggregate breakdown chart
```
---
13.8 Admin Dashboard
```
Sidebar navigation:
  Analytics | Providers | Customers | Bookings | Payments | Complaints | Settings

Analytics Page:
  - KPI cards row: GMV, Active Users, Bookings Today, Avg Rating
  - Revenue chart (bar/line, time-range selector)
  - Bookings by category (donut chart)
  - Map: heatmap of service density

Provider Verification:
  - Queue of pending verifications
  - Document review panel (ID, certifications)
  - Approve / Reject / Request More Info actions

Complaints:
  - Priority queue
  - Thread view per complaint
  - Resolution status tracking
```
---
14. States & Feedback
14.1 Interactive States
Every interactive element must define all 6 states:
State	Visual Change
Default	Base styles
Hover	Slight lift, color shift, cursor: pointer
Focus	Blue ring `0 0 0 3px rgba(37,99,235,0.25)`
Active / Pressed	`scale(0.97)`, slightly darker bg
Disabled	`opacity: 0.45`, `cursor: not-allowed`
Loading	Button text replaced with spinner (16px)
14.2 Form Validation States
```
Idle:     Gray border, no message
Valid:    Green border #059669, ✓ icon right side, no message needed
Invalid:  Red border #DC2626, ✗ icon, error message below (caption red)
Warning:  Orange border, caution icon, helper message
```
Error message:
```css
.input-error-msg {
  font-size: 12px;
  color: #DC2626;
  margin-top: 6px;
  display: flex;
  align-items: center;
  gap: 4px;
}
```
14.3 Empty States
Every empty state must include:
```
Illustration:   SVG / Lottie, 140–200px
Heading:        Clear, friendly explanation (h4)
Subtext:        Next action suggestion (body-sm, secondary color)
CTA Button:     Primary or accent, relevant action

Examples:
  No bookings:    "No bookings yet" → [Browse Services]
  No messages:    "No conversations" → [Book a Service]
  No results:     "No providers found" → [Clear Filters]
  Empty favorites:"Save providers you love" → [Explore Providers]
```
14.4 Error Pages
```
404: "This page doesn't exist" — illustration + [Go Home]
500: "Something went wrong" — illustration + [Try Again] + [Contact Support]
Offline: "You're offline" — WiFi-off icon + [Retry]
```
---
15. Accessibility Standards
WCAG 2.1 AA Compliance (Minimum)
Color Contrast
Text Size	Minimum Ratio	Target
Normal text (< 18px)	4.5:1	7:1
Large text (≥ 18px bold)	3:1	4.5:1
UI components, graphics	3:1	4.5:1
Pre-validated pairs:
`#0E1117` on `#F8F9FB` → 16.2:1 ✅
`#FFFFFF` on `#2563EB` → 5.9:1 ✅
`#4B5563` on `#FFFFFF` → 5.7:1 ✅
`#9CA3AF` on `#FFFFFF` → 2.6:1 ⚠️ Use only for decorative text
Keyboard Navigation
All interactive elements reachable via Tab
Focus order follows logical reading order
Custom focus ring: `outline: none; box-shadow: 0 0 0 3px rgba(37,99,235,0.35);`
Skip-to-content link at top of every page
Modals trap focus (focus-trap library)
ESC closes all overlays
Screen Reader Support
All images have `alt` text (empty `alt=""` for decorative images)
Form inputs have associated `<label>` or `aria-label`
Status updates use `aria-live="polite"`
Loading states use `aria-busy="true"`
Icons that carry meaning: `role="img" aria-label="..."`
Decorative icons: `aria-hidden="true"`
Motion & Reduced Motion
```css
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: 0.01ms !important;
    transition-duration: 0.01ms !important;
  }
}
```
Mobile Accessibility
Touch targets: minimum 44×44px
No hover-only interactions
Text resizable to 200% without horizontal scroll
Landscape mode fully supported
---
16. Tech Stack & Implementation
16.1 Core Stack
Layer	Technology	Reason
Framework	Next.js 14 (App Router)	SSR, SEO, performance
Language	TypeScript	Type safety, scalability
Styling	Tailwind CSS v3	Utility-first, consistent tokens
Components	shadcn/ui	Accessible, unstyled, customizable
Animation	Framer Motion	Production-grade motion
Icons	Lucide React	Consistent, tree-shakeable
Maps	Mapbox GL JS	Tracking page
Forms	React Hook Form + Zod	Validation
State	Zustand	Lightweight global state
Data Fetching	TanStack Query	Cache, loading, error states
Fonts	Fontsource (self-hosted)	Performance, no FOUT
16.2 Tailwind Configuration
```javascript
// tailwind.config.js
module.exports = {
  theme: {
    extend: {
      colors: {
        brand: {
          50:  '#EFF6FF',
          100: '#DBEAFE',
          500: '#2563EB',
          600: '#1D4ED8',
          900: '#1E3A8A',
        },
        surface: {
          DEFAULT: '#FFFFFF',
          raised: '#F1F3F7',
          page: '#F8F9FB',
        },
        ink: {
          DEFAULT: '#0E1117',
          secondary: '#4B5563',
          tertiary: '#9CA3AF',
          disabled: '#D1D5DB',
        },
      },
      fontFamily: {
        display: ['Neue Montreal', 'Satoshi', 'DM Sans', 'sans-serif'],
        body:    ['Geist', 'Inter', 'DM Sans', 'sans-serif'],
        mono:    ['Geist Mono', 'JetBrains Mono', 'monospace'],
      },
      borderRadius: {
        'xs':  '6px',
        'sm':  '10px',
        'md':  '14px',
        'lg':  '18px',
        'xl':  '24px',
        '2xl': '32px',
        '3xl': '40px',
      },
      boxShadow: {
        'sm':     '0 1px 3px rgba(14,17,23,0.06), 0 1px 2px rgba(14,17,23,0.04)',
        'md':     '0 4px 12px rgba(14,17,23,0.07), 0 1px 3px rgba(14,17,23,0.05)',
        'lg':     '0 8px 24px rgba(14,17,23,0.09), 0 2px 6px rgba(14,17,23,0.05)',
        'xl':     '0 12px 32px rgba(14,17,23,0.11), 0 4px 8px rgba(14,17,23,0.06)',
        '2xl':    '0 24px 64px rgba(14,17,23,0.14), 0 8px 16px rgba(14,17,23,0.08)',
        'accent': '0 6px 20px rgba(37,99,235,0.28)',
      },
    },
  },
};
```
---
17. Brand Voice & Copy
Tone of Voice
Quality	Means	Example
Confident	We know our platform delivers	"Booked in under 60 seconds" not "Try to book fast"
Warm	We care about your home	"Your space, in trusted hands"
Clear	No jargon, no fluff	"₹399 flat, no hidden charges"
Empowering	You're in control	"Choose your time. Choose your pro."
Copy Patterns
```
CTA Buttons:
  ✅ "Book Now"         ❌ "Click Here"
  ✅ "Find Providers"   ❌ "Search"
  ✅ "View Details"     ❌ "More Info"

Status messages:
  ✅ "John is on his way — 12 min away"
  ❌ "Status: ON_THE_WAY"

Errors:
  ✅ "Couldn't load providers. Check your connection and try again."
  ❌ "Error 500: Internal Server Error"

Empty states:
  ✅ "No bookings yet — let's change that."
  ❌ "No data found."
```
---
18. Design Tokens Reference
```css
:root {
  /* Colors */
  --color-bg:              #F8F9FB;
  --color-surface:         #FFFFFF;
  --color-surface-raised:  #F1F3F7;
  --color-border:          #E4E7ED;
  --color-border-subtle:   #EDEEF2;
  --color-text:            #0E1117;
  --color-text-secondary:  #4B5563;
  --color-text-tertiary:   #9CA3AF;
  --color-text-disabled:   #D1D5DB;
  --color-accent:          #2563EB;
  --color-accent-hover:    #1D4ED8;
  --color-accent-light:    #EFF6FF;
  --color-success:         #059669;
  --color-warning:         #D97706;
  --color-error:           #DC2626;

  /* Typography */
  --font-display: 'Neue Montreal', 'Satoshi', 'DM Sans', sans-serif;
  --font-body:    'Geist', 'Inter', 'DM Sans', sans-serif;
  --font-mono:    'Geist Mono', 'JetBrains Mono', monospace;

  /* Spacing */
  --space-1: 4px;   --space-2: 8px;   --space-3: 12px;  --space-4: 16px;
  --space-5: 20px;  --space-6: 24px;  --space-8: 32px;  --space-10: 40px;
  --space-12: 48px; --space-16: 64px; --space-20: 80px; --space-24: 96px;

  /* Radii */
  --radius-xs:   6px;  --radius-sm:  10px; --radius-md: 14px;
  --radius-lg:   18px; --radius-xl:  24px; --radius-2xl: 32px;
  --radius-3xl:  40px; --radius-full: 9999px;

  /* Shadows */
  --shadow-sm:  0 1px 3px rgba(14,17,23,0.06), 0 1px 2px rgba(14,17,23,0.04);
  --shadow-md:  0 4px 12px rgba(14,17,23,0.07), 0 1px 3px rgba(14,17,23,0.05);
  --shadow-lg:  0 8px 24px rgba(14,17,23,0.09), 0 2px 6px rgba(14,17,23,0.05);
  --shadow-xl:  0 12px 32px rgba(14,17,23,0.11), 0 4px 8px rgba(14,17,23,0.06);
  --shadow-2xl: 0 24px 64px rgba(14,17,23,0.14), 0 8px 16px rgba(14,17,23,0.08);
  --shadow-accent: 0 6px 20px rgba(37,99,235,0.28);

  /* Motion */
  --ease-out-expo: cubic-bezier(0.16, 1, 0.3, 1);
  --ease-in-out:   cubic-bezier(0.4, 0, 0.2, 1);
  --ease-spring:   cubic-bezier(0.34, 1.56, 0.64, 1);
  --duration-fast:     100ms;
  --duration-normal:   200ms;
  --duration-moderate: 300ms;
  --duration-slow:     400ms;
}

/* Dark Mode */
@media (prefers-color-scheme: dark) {
  :root {
    --color-bg:              #080E1A;
    --color-surface:         #0F172A;
    --color-surface-raised:  #1A2333;
    --color-border:          #1F2C3F;
    --color-border-subtle:   #172033;
    --color-text:            #F1F5F9;
    --color-text-secondary:  #94A3B8;
    --color-text-tertiary:   #64748B;
    --color-accent:          #3B82F6;
    --color-accent-hover:    #60A5FA;
    --color-accent-light:    #0F172A;
    --shadow-sm:  0 1px 3px rgba(0,0,0,0.3);
    --shadow-md:  0 4px 12px rgba(0,0,0,0.4);
    --shadow-lg:  0 8px 24px rgba(0,0,0,0.5);
    --shadow-xl:  0 12px 32px rgba(0,0,0,0.55);
    --shadow-accent: 0 6px 24px rgba(59,130,246,0.35);
  }
}
```
---
ServiceHub Design System v2.0 — Internal Use Only
Last updated: 2025 | Maintained by Design & Engineering