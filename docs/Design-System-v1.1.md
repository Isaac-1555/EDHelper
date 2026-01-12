# Design System
## MTG Commander Deck Builder

**Document Version**: 1.1  
**Last Updated**: January 2026  
**Framework**: React + Vite + Tailwind CSS + shadcn/ui  
**Color Palette**: MTG-inspired with accessibility focus

---

## 1. Design Philosophy

### Core Principles
1. **Clarity**: All UI elements have clear purpose and hierarchy
2. **Efficiency**: Minimize clicks to complete tasks (deck building in 20-60 minutes)
3. **Accessibility**: WCAG 2.1 AA compliant (4.5:1 contrast, keyboard navigation)
4. **Consistency**: Unified component library via shadcn/ui
5. **Extensibility**: Design system adapts to Phase 2 features (social, analytics)

### Visual Language
- **Cards**: Central UI metaphor (deck cards, statistics cards, filter cards)
- **Color**: MTG mana colors (White, Blue, Black, Red, Green) + semantic colors
- **Spacing**: 8px base unit (8, 16, 24, 32, 48, 64px)
- **Typography**: Clean, readable sans-serif for web
- **Component Library**: shadcn/ui (Radix UI primitives + Tailwind)

---

## 2. Color Palette

### 2.1 Semantic Colors

| Name | Hex | RGB | Use Case |
|------|-----|-----|----------|
| **Primary (Teal)** | #208D9F | rgb(32, 141, 159) | CTAs, active states, accents |
| **Primary Dark** | #1A6E73 | rgb(26, 110, 115) | Hover state |
| **Primary Light** | #32B8C6 | rgb(50, 184, 198) | Focus rings, subtle highlights |
| **Success (Green)** | #22C55E | rgb(34, 197, 94) | Valid decks, legal cards |
| **Warning (Orange)** | #F97316 | rgb(249, 115, 22) | Warnings, duplicates, incomplete |
| **Error (Red)** | #EF4444 | rgb(239, 68, 68) | Errors, banned cards, violations |
| **Info (Gray)** | #64748B | rgb(100, 116, 139) | Neutral info, secondary text |

### 2.2 Neutral Colors

| Name | Hex | Use Case |
|------|-----|----------|
| **Background** | #FAFAF9 | Main app background |
| **Surface** | #FFFFFF | Cards, modals, panels |
| **Border** | #E7E5E4 | Dividers, card borders |
| **Text Primary** | #1F2937 | Headings, body text |
| **Text Secondary** | #6B7280 | Metadata, hints, disabled |
| **Text Muted** | #9CA3AF | Placeholder text, very subtle |

### 2.3 MTG Mana Colors (Secondary Palette)

| Color | Hex | Meaning |
|-------|-----|---------|
| **White (W)** | #FFFACD | Protection, removal, life gain |
| **Blue (U)** | #0EA8DE | Card draw, counterspells |
| **Black (B)** | #2D2D2D | Removal, discard, sacrifice |
| **Red (R)** | #E62828 | Aggression, impulse draw |
| **Green (G)** | #2FAE1F | Ramp, creatures, artifacts |
| **Colorless (C)** | #D3D3D3 | Artifacts, generic |
| **Gold** | #D4A574 | Multicolor cards |

### 2.4 Dark Mode (Inverted Palette)

| Element | Light | Dark |
|---------|-------|------|
| Background | #FAFAF9 | #1F2937 |
| Surface | #FFFFFF | #374151 |
| Text Primary | #1F2937 | #F3F4F6 |
| Text Secondary | #6B7280 | #D1D5DB |
| Border | #E7E5E4 | #4B5563 |

**Implementation**: Use Tailwind CSS `dark:` prefix for dark mode support

---

## 3. Typography

### 3.1 Font Stack
```css
font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, 
             'Helvetica Neue', Arial, sans-serif;
```

Fallback order: System fonts → Faster loading (no web fonts needed)

### 3.2 Type Scales

| Usage | Size | Weight | Line Height | Letter Spacing |
|-------|------|--------|-------------|----------------|
| **H1** (Page titles) | 32px | 700 | 1.2 | -0.02em |
| **H2** (Section headers) | 24px | 700 | 1.2 | -0.01em |
| **H3** (Card titles) | 18px | 600 | 1.4 | 0 |
| **Body** (Default text) | 14px | 400 | 1.5 | 0 |
| **Small** (Metadata) | 12px | 400 | 1.4 | 0.01em |
| **Label** (Form labels) | 12px | 600 | 1.3 | 0 |
| **Code/Mono** | 13px | 400 | 1.5 | 0 |

### 3.3 Font Weights
```css
font-weight: 400; /* Regular - body text */
font-weight: 600; /* Semibold - labels, emphasis */
font-weight: 700; /* Bold - headings */
```

---

## 4. Spacing System

All spacing based on 8px base unit.

```css
--space-2: 2px;    /* Minimal gaps */
--space-4: 4px;    /* Tight spacing */
--space-8: 8px;    /* Default padding/margin */
--space-12: 12px;  /* Comfortable spacing */
--space-16: 16px;  /* Large spacing */
--space-24: 24px;  /* Section spacing */
--space-32: 32px;  /* Major section breaks */
--space-48: 48px;  /* Page-level spacing */
```

### Usage Examples
- **Button padding**: 8px (vert) × 16px (horiz)
- **Card padding**: 16px
- **Section margin**: 24px bottom
- **Grid gap**: 16px

---

## 5. shadcn/ui Component Library

### 5.1 Using shadcn/ui

Install components via CLI:

```bash
npx shadcn-ui@latest add button
npx shadcn-ui@latest add card
npx shadcn-ui@latest add input
npx shadcn-ui@latest add dialog
npx shadcn-ui@latest add tabs
npx shadcn-ui@latest add badge
npx shadcn-ui@latest add tooltip
npx shadcn-ui@latest add skeleton
```

**Benefits**:
- Fully customizable (copy-paste components)
- Tailwind CSS based (matches our stack)
- Radix UI primitives (accessible by default)
- No component library lock-in

### 5.2 Component Customization

Override shadcn components in `components/ui/`:

```typescript
// components/ui/button.tsx
import * as React from "react"
import { cva, type VariantProps } from "class-variance-authority"

const buttonVariants = cva(
  "inline-flex items-center justify-center gap-2 whitespace-nowrap rounded-md text-sm font-medium ring-offset-background transition-colors focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-ring focus-visible:ring-offset-2 disabled:pointer-events-none disabled:opacity-50 [&_svg]:pointer-events-none [&_svg]:size-4 [&_svg]:shrink-0",
  {
    variants: {
      variant: {
        default: "bg-primary text-primary-foreground hover:bg-primary/90",
        secondary: "bg-secondary text-secondary-foreground hover:bg-secondary/80",
        outline: "border border-input bg-background hover:bg-accent hover:text-accent-foreground",
        // Custom variants
        mana: "bg-amber-400 text-black hover:bg-amber-500",
      },
    },
    defaultVariants: {
      variant: "default",
    },
  }
)
```

---

## 6. Custom Components

### 6.1 Card Component

```typescript
// components/Card.tsx
import React from 'react'

export const Card = ({ children, className = '' }) => (
  <div className={`rounded-lg border border-border bg-surface p-4 shadow-sm ${className}`}>
    {children}
  </div>
)

export const CardHeader = ({ title, description }) => (
  <div className="mb-4">
    <h3 className="font-semibold text-lg">{title}</h3>
    {description && <p className="text-sm text-text-secondary">{description}</p>}
  </div>
)

export const CardBody = ({ children }) => (
  <div className="space-y-4">
    {children}
  </div>
)

export const CardFooter = ({ action, children }) => (
  <div className="mt-4 border-t border-border pt-4">
    {children || action}
  </div>
)
```

### 6.2 Mana Cost Display

```typescript
// components/ManaCost.tsx
export const ManaCost = ({ cost }) => {
  const colors = {
    W: 'bg-yellow-100 text-black',
    U: 'bg-blue-400 text-white',
    B: 'bg-gray-800 text-white',
    R: 'bg-red-600 text-white',
    G: 'bg-green-600 text-white',
    C: 'bg-gray-300 text-black',
  }
  
  return (
    <div className="flex gap-1">
      {cost.split('').map((symbol, i) => (
        <span 
          key={i} 
          className={`w-6 h-6 rounded-full flex items-center justify-center text-xs font-bold ${colors[symbol]}`}
        >
          {symbol}
        </span>
      ))}
    </div>
  )
}
```

### 6.3 Deck Statistics Chart

```typescript
// components/DeckStats.tsx
import { BarChart, Bar, XAxis, YAxis, CartesianGrid, Tooltip, Legend, ResponsiveContainer } from 'recharts'

export const ManaCurveChart = ({ data }) => (
  <ResponsiveContainer width="100%" height={300}>
    <BarChart data={data}>
      <CartesianGrid strokeDasharray="3 3" />
      <XAxis dataKey="cmc" />
      <YAxis />
      <Tooltip />
      <Bar dataKey="count" fill="#208D9F" />
    </BarChart>
  </ResponsiveContainer>
)
```

---

## 7. Layout Patterns

### 7.1 Main Deck Builder Layout

```
┌─────────────────────────────────────────────────────────────┐
│  Header: [Logo] [Nav] [User Menu (Clerk UserButton)]         │
├──────────┬────────────────────────┬────────────────────────┤
│ Sidebar  │                        │ Right Panel             │
│ Filters  │    Deck Builder        │ Stats / AI Chat         │
│ Search   │    (Center, Tabs)      │ (Toggle)               │
├──────────┼────────────────────────┼────────────────────────┤
│  Color   │   [Card Grid]          │ Mana Curve             │
│  CMC     │   Search Results       │ [Recharts Chart]       │
│  Price   │   [Add to Deck]        │ Color Dist             │
│  Type    │                        │ Recommendations        │
│  Legal   │ [Deck List]            │ AI Sideboard           │
└──────────┴────────────────────────┴────────────────────────┘
```

**Responsive**:
- **Desktop (1200px+)**: 3-column layout above
- **Tablet (768px)**: 2-column (filters collapse to drawer)
- **Mobile (< 768px)**: Stack vertically, modals for filters

### 7.2 Authentication & Account UI (Clerk)

**Goals**:
- Consistent sign-in/up experience across routes
- Minimal custom auth UI to reduce maintenance
- Match the app theme (colors, spacing, dark mode)

**Recommended Clerk components**:
- Signed-in/out gates: `<SignedIn />`, `<SignedOut />`
- Entry points: `<SignInButton />`, `<SignUpButton />`
- Full-page routes: `<SignIn />`, `<SignUp />`
- Account menu: `<UserButton />` (placed in the Header)

**Styling guidance**:
- Prefer Clerk's `appearance` prop to align with Tailwind tokens
- Ensure dark mode parity (background/surface/text) and visible focus rings
- Keep primary/CTA color aligned with Design System Primary (Teal)

---

## 8. Tailwind CSS Configuration

```typescript
// tailwind.config.ts
import type { Config } from "tailwindcss"

const config = {
  darkMode: ["class"],
  content: [
    "./index.html",
    "./src/**/*.{js,ts,jsx,tsx}",
  ],
  theme: {
    extend: {
      colors: {
        primary: {
          DEFAULT: '#208D9F',
          dark: '#1A6E73',
          light: '#32B8C6',
        },
        success: '#22C55E',
        warning: '#F97316',
        error: '#EF4444',
        info: '#64748B',
        border: '#E7E5E4',
        background: '#FAFAF9',
        surface: '#FFFFFF',
        text: {
          primary: '#1F2937',
          secondary: '#6B7280',
          muted: '#9CA3AF',
        },
        mana: {
          white: '#FFFACD',
          blue: '#0EA8DE',
          black: '#2D2D2D',
          red: '#E62828',
          green: '#2FAE1F',
          colorless: '#D3D3D3',
        },
      },
      spacing: {
        2: '2px',
        4: '4px',
        8: '8px',
        12: '12px',
        16: '16px',
        24: '24px',
        32: '32px',
        48: '48px',
      },
      borderRadius: {
        sm: '6px',
        base: '8px',
        lg: '12px',
      },
      boxShadow: {
        sm: '0 1px 3px rgba(0, 0, 0, 0.08)',
        md: '0 4px 6px rgba(0, 0, 0, 0.12)',
      },
    },
  },
  plugins: [],
} satisfies Config

export default config
```

---

## 9. Component Storybook Setup

```bash
npx storybook@latest init
```

Example story:

```typescript
// components/Button.stories.ts
import type { Meta, StoryObj } from '@storybook/react'
import { Button } from './button'

const meta = {
  title: 'Components/Button',
  component: Button,
  tags: ['autodocs'],
} satisfies Meta<typeof Button>

export default meta
type Story = StoryObj<typeof meta>

export const Primary: Story = {
  args: {
    children: 'Add Card',
    variant: 'default',
  },
}

export const Secondary: Story = {
  args: {
    children: 'Cancel',
    variant: 'secondary',
  },
}

export const Outline: Story = {
  args: {
    children: 'Learn More',
    variant: 'outline',
  },
}
```

Run: `npm run storybook`

---

## 10. Accessibility Checklist

### 10.1 Color & Contrast
- [ ] All text > 4.5:1 contrast ratio (WCAG AA)
- [ ] Avoid red-green only for status (colorblind friendly)
- [ ] Interactive elements: 3:1 minimum contrast

### 10.2 Keyboard Navigation
- [ ] Tab through all interactive elements
- [ ] Tab order logical (left-to-right, top-to-bottom)
- [ ] Focus indicators clearly visible (teal outline)
- [ ] Modals trap focus properly
- [ ] Escape closes modals

### 10.3 Screen Reader (Use shadcn/ui defaults)
- [ ] All images have alt text
- [ ] Form inputs have associated labels
- [ ] Error messages linked with `aria-describedby`
- [ ] Dynamic content updates announced with `aria-live`
- [ ] Headings in logical order (h1, h2, h3, ...)

### 10.4 ARIA Labels
```jsx
<button aria-label="Search cards by name">
  <SearchIcon />
</button>

<div aria-describedby="error-msg">
  <input type="text" />
  <div id="error-msg">This field is required</div>
</div>

<div role="alert">
  Deck legality check found 3 issues
</div>
```

---

## 11. Responsive Design

### 11.1 Breakpoints (Tailwind defaults)

```css
sm: 640px;   /* Landscape phones */
md: 768px;   /* Tablets */
lg: 1024px;  /* Small laptops */
xl: 1280px;  /* Desktops */
2xl: 1536px; /* Large screens */
```

### 11.2 Mobile-First Approach

Build for mobile (single column), then expand layout at breakpoints:

```jsx
<div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4">
  {/* Cards automatically adjust */}
</div>
```

### 11.3 Touch-Friendly

- Buttons minimum 44px × 44px (thumb-sized)
- Spacing between clickables: ≥8px
- Avoid hover-only interactions (use focus states)

---

## 12. Dark Mode Implementation

### 12.1 Tailwind Dark Mode

```jsx
// App.tsx
const [isDark, setIsDark] = useState(
  () => window.matchMedia('(prefers-color-scheme: dark)').matches
)

useEffect(() => {
  if (isDark) {
    document.documentElement.classList.add('dark')
  } else {
    document.documentElement.classList.remove('dark')
  }
}, [isDark])

return (
  <button onClick={() => setIsDark(!isDark)}>
    Toggle Dark Mode
  </button>
)
```

### 12.2 Component Example with Dark Mode

```jsx
<div className="bg-surface dark:bg-slate-950 text-text-primary dark:text-white">
  {/* Content automatically switches with dark: prefix */}
</div>
```

---

## 13. Animation & Transitions

### 13.1 Tailwind Transitions

```jsx
<button className="transition-colors duration-200 hover:bg-primary/90">
  Click me
</button>
```

### 13.2 Custom Animations

```typescript
// tailwind.config.ts
theme: {
  extend: {
    animation: {
      fadeIn: 'fadeIn 0.3s ease-in-out',
      slideUp: 'slideUp 0.3s ease-out',
    },
    keyframes: {
      fadeIn: {
        '0%': { opacity: '0' },
        '100%': { opacity: '1' },
      },
      slideUp: {
        '0%': { transform: 'translateY(10px)', opacity: '0' },
        '100%': { transform: 'translateY(0)', opacity: '1' },
      },
    },
  },
}
```

---

## 14. Quality Assurance

### 14.1 Storybook Testing

```bash
npm run storybook  # Run component library
# Visual regression: Add Chromatic
```

### 14.2 Responsive Testing

- Breakpoints: 375px, 768px, 1024px, 1920px
- Test on real devices (iPhone, iPad, Android)

### 14.3 Accessibility Testing

```bash
npm install --save-dev @axe-core/react
# Test with axe DevTools browser extension
```

### 14.4 Performance Audit

```bash
npm install --save-dev lighthouse
# Run: npx lighthouse https://localhost:3000
# Target: Lighthouse score > 90
```

---

## 15. Glossary

- **shadcn/ui**: Component library built on Radix UI + Tailwind
- **Tailwind CSS**: Utility-first CSS framework
- **Radix UI**: Unstyled, accessible component primitives
- **Recharts**: React charting library (for deck stats)
- **Dark Mode**: System preference support + manual toggle
- **ARIA**: Accessibility Rich Internet Applications
- **Contrast Ratio**: Brightness difference (WCAG AA = 4.5:1)

---

**Document Status**: Updated for React + Vite + shadcn/ui stack  
**Next Steps**: Set up Storybook, build component library, test accessibility