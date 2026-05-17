# City Queen — Typography System

---

## Type Philosophy

City Queen's typography is clean, modern, and confident. We use a restrained type system — two font families maximum — to maintain visual clarity and brand recognition.

---

## Primary Typeface — Headings & Logo

### **Inter**
*Clean, geometric sans-serif with excellent readability*

- **Usage:** Logo, headings, navigation, buttons, hero text
- **Weights used:** Light (300), Regular (400), Medium (500), Bold (700)
- **Source:** [Google Fonts](https://fonts.google.com/specimen/Inter) — Free & open source
- **Why:** Geometric precision with warmth. Modern but not cold. Works at any size.

| Application | Weight | Size | Tracking |
|-------------|--------|------|----------|
| Logo / Brand Name | Medium 500 | — | +0.15em |
| H1 — Hero Headlines | Light 300 | 48–72px | +0.02em |
| H2 — Section Headers | Medium 500 | 32–40px | +0.01em |
| H3 — Subsections | Regular 400 | 24–28px | 0 |
| Buttons / CTAs | Medium 500 | 14–16px | +0.08em |
| Navigation | Regular 400 | 14px | +0.05em |

---

## Secondary Typeface — Body Text

### **DM Sans**
*Friendly, low-contrast geometric sans-serif*

- **Usage:** Body copy, product descriptions, captions, metadata
- **Weights used:** Regular (400), Medium (500)
- **Source:** [Google Fonts](https://fonts.google.com/specimen/DM+Sans) — Free & open source
- **Why:** Softer than Inter, excellent for long-form reading. Pairs beautifully without competing.

| Application | Weight | Size | Line Height |
|-------------|--------|------|-------------|
| Body text | Regular 400 | 16px | 1.6 |
| Product descriptions | Regular 400 | 15px | 1.5 |
| Captions / Small text | Medium 500 | 12–13px | 1.4 |
| Footer text | Regular 400 | 13px | 1.5 |

---

## Typography Rules

### Spacing & Hierarchy

```
Logo:          CITY QUEEN — Inter Medium, tracked wide (+0.15em), uppercase
Headlines:     Sentence case or ALL CAPS depending on context
Body:          Sentence case, never all caps
CTAs:          UPPERCASE, tracked (+0.08em)
```

### Do:
- Always use uppercase + wide tracking for the brand name
- Maintain generous whitespace around type
- Use Light weight for large display text (creates elegance)
- Pair bold headlines with light body text for contrast

### Don't:
- Never use more than 2 typefaces in one layout
- Never use decorative, script, or serif fonts
- Avoid tight tracking on small text
- Don't mix too many weights — max 3 per layout

---

## Type Scale (Desktop)

```
72px — Display / Campaign heroes
48px — H1 / Page titles
32px — H2 / Section headers
24px — H3 / Card titles
16px — Body / Paragraphs
14px — UI / Buttons / Nav
12px — Captions / Metadata
```

## Type Scale (Mobile)

```
40px — Display
32px — H1
24px — H2
20px — H3
16px — Body
14px — UI elements
11px — Captions
```

---

## CSS Implementation

```css
:root {
  --font-primary: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
  --font-secondary: 'DM Sans', -apple-system, BlinkMacSystemFont, sans-serif;
  
  --fw-light: 300;
  --fw-regular: 400;
  --fw-medium: 500;
  --fw-bold: 700;
  
  --tracking-wide: 0.15em;
  --tracking-medium: 0.08em;
  --tracking-slight: 0.02em;
}

/* Logo */
.brand-name {
  font-family: var(--font-primary);
  font-weight: var(--fw-medium);
  letter-spacing: var(--tracking-wide);
  text-transform: uppercase;
}

/* Headlines */
h1, h2, h3 {
  font-family: var(--font-primary);
}

/* Body */
body, p {
  font-family: var(--font-secondary);
  font-weight: var(--fw-regular);
  line-height: 1.6;
}
```

---

*Two fonts. Infinite confidence.*
