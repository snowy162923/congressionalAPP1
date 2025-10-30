# Design Guidelines: Oral Health Assessment Application

## Design Approach

**Selected Approach:** Design System - Material Design inspired
**Justification:** Healthcare applications require trust, clarity, and accessibility. A clean, professional system ensures the application feels credible while remaining easy to customize. The utility-focused nature of a medical questionnaire prioritizes usability over decorative elements.

**Key Principles:**
- Clinical professionalism with approachable warmth
- Clear information hierarchy for medical content
- Streamlined user flows for questionnaire completion
- Accessible design for diverse user needs

---

## Core Design Elements

### A. Typography

**Font Families:**
- Primary: Inter or System Font Stack (body, UI elements)
- Headings: Same as primary for consistency

**Hierarchy:**
- Page Titles: text-4xl font-bold (H1)
- Section Headings: text-2xl font-semibold (H2)
- Subsections: text-xl font-medium (H3)
- Body Text: text-base font-normal
- Small Text/Labels: text-sm font-medium
- Button Text: text-base font-semibold

### B. Layout System

**Spacing Primitives:** Tailwind units of 4, 6, 8, 12, 16
- Component padding: p-4, p-6, p-8
- Section spacing: space-y-8, space-y-12
- Container margins: mx-auto max-w-6xl px-6
- Card gaps: gap-6, gap-8

**Grid Structure:**
- Single column on mobile (grid-cols-1)
- Two columns on tablet/desktop where appropriate (md:grid-cols-2)
- Questionnaire always single column for focus

---

## Component Library

### Navigation
- Fixed top navigation bar with logo, menu items, user profile/login button
- Mobile: Hamburger menu collapsing to slide-out drawer
- Desktop: Horizontal navigation with hover states
- Consistent across all pages

### Homepage
**Structure:**
- Hero section (not full-height): Welcome message, brief description, primary CTA button ("Start Assessment" or "Get Started")
- Three-column feature grid: Benefits of oral health monitoring (icons + title + description)
- How It Works section: 3-step process with numbered cards
- CTA section: "Ready to assess your oral health?" with button
- Trust indicators: Simple stats or reassurance text

### Information Page
**Structure:**
- Page header with title
- Table of contents/navigation (if multiple sections)
- Content sections with clear headings
- Sidebar on desktop for quick navigation (optional)
- Rich text content area with proper spacing between paragraphs
- Expandable accordion sections for FAQs or detailed topics

### Login/Signup Page
**Layout:**
- Centered card design on clean background
- Split view on desktop: Left side with form, right side with illustration or benefits text
- Mobile: Stacked single column
- Tab switching between Login and Signup
- Form fields: Email, password with show/hide toggle
- Remember me checkbox, forgot password link
- Social login options if applicable
- Terms acceptance checkbox for signup

**Form Elements:**
- Input fields: border, rounded corners, focus states with ring
- Labels above inputs
- Error messages in red below fields
- Primary button at bottom (full-width on mobile)

### Questionnaire Page
**Layout:**
- Progress indicator at top (steps or percentage bar)
- Question number and total (e.g., "Question 5 of 20")
- Large, readable question text
- Yes/No buttons: Large touch targets, side-by-side on desktop, stacked on mobile
- Previous/Next navigation buttons
- Save progress indicator
- Clear visual feedback on selection

**Question Card:**
- Contained card with shadow
- Generous padding (p-8)
- Yes/No buttons with distinct states (default, hover, selected)
- Optional: Skip button for non-mandatory questions

### Results/Dashboard Page
**Layout:**
- Summary card at top with key findings
- Breakdown of responses by category
- Visual representation: Simple charts or progress bars
- Recommendations section
- Option to retake questionnaire
- History of past assessments (if applicable)

### Cards
- Rounded corners (rounded-lg)
- Subtle shadow (shadow-sm or shadow-md)
- White background with border
- Padding: p-6 or p-8
- Hover state: slight shadow increase

### Buttons
**Primary CTA:**
- Solid background
- Rounded (rounded-lg)
- Padding: px-8 py-3
- Font: font-semibold
- Full-width on mobile, auto-width on desktop

**Secondary Buttons:**
- Border style (border-2)
- Same sizing as primary

**Yes/No Questionnaire Buttons:**
- Extra large touch targets (min-h-16)
- Clear visual distinction when selected
- Equal width on desktop

### Forms
- Consistent input styling across application
- Label text-sm font-medium above each field
- Input height: h-12
- Border with focus ring
- Error states with red border and message
- Success states with checkmark icon

### Icons
**Library:** Heroicons via CDN
- Use outline style for navigation and general UI
- Use solid style for selected states and emphasis
- Consistent size: Most icons w-6 h-6, smaller icons w-5 h-5

---

## Page-Specific Guidelines

### Homepage
- Balance informational content with clear CTAs
- Use icons to break up text in feature sections
- Keep hero concise and action-oriented
- Include trust-building elements (e.g., "Confidential", "Quick 5-minute assessment")

### Questionnaire Flow
- Minimize distractions: No heavy navigation, just progress indicator
- One question per view for focus
- Clear "Save & Continue Later" option
- Confirmation before submission

### Information Page
- Scannable content with clear headings
- Use expandable sections for dense content
- Include visual breaks with icons or simple illustrations
- Link to questionnaire at logical points

---

## Accessibility
- All interactive elements keyboard navigable
- Focus states clearly visible (ring-2 ring-offset-2)
- Sufficient color contrast (WCAG AA minimum)
- Form labels properly associated with inputs
- Error messages announced to screen readers
- Skip-to-content link for navigation

---

## Animations
**Minimal and purposeful:**
- Page transitions: Simple fade-in
- Button hover: Slight scale or shadow change
- Accordion expand/collapse: Smooth height transition
- Progress bar: Smooth width transition
- No heavy animations that distract from medical purpose

---

## Images
No hero images required for this application. The medical/health context benefits from clean, uncluttered layouts focused on functionality. If images are added later, suggest:
- Medical illustrations or icons rather than stock photos
- Icons representing oral health (tooth, smile, checkmark)
- Simple diagrams in Information page if explaining concepts

---

## Responsive Behavior
- Mobile-first approach
- Breakpoints: sm (640px), md (768px), lg (1024px)
- Stack columns on mobile, side-by-side on desktop
- Navigation collapses to hamburger menu on mobile
- Buttons full-width on mobile, auto-width on desktop
- Questionnaire buttons stack vertically on mobile for easy thumb access