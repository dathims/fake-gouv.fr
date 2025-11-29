# DSFR Design System Guide for AI Agents

> This guide explains **when** and **why** to use DSFR components. For HTML snippets, see files 01-11.

---

## 1. DSFR Philosophy

### Core Principles
| Principle | Meaning |
|-----------|---------|
| Sobriété | Minimal design, no decoration for decoration's sake |
| Accessibilité | RGAA compliance, WCAG 2.1 AA minimum |
| Cohérence | Consistent across all French government services |

### State Branding Requirements
- **Marianne logo** required in header (government services)
- **Color palette** limited to official DSFR colors
- **Typography** Marianne font family only

---

## 2. Component Decision Trees

### Messages & Feedback → Which Component?

```
Is the information...
├─ Blocking/critical for user action?
│   └─ Alert (fr-alert--error/warning/success/info)
│       Use: Form validation errors, system errors, important confirmations
│
├─ A site-wide notification at page top?
│   └─ Notice (fr-notice)
│       Use: Maintenance warnings, legal notices, emergency alerts
│
├─ Supplementary info within content?
│   ├─ Has title + possible CTA?
│   │   └─ Callout (fr-callout)
│   │       Use: Tips, important info blocks, feature highlights
│   │
│   └─ Simple text emphasis?
│       └─ Highlight (fr-highlight)
│       Use: Key quotes, important paragraphs, definitions
│
└─ Inline form field feedback?
    └─ Message (fr-message--error/valid)
    Use: Per-field validation messages
```

### Buttons → Which Variant?

```
Is the action...
├─ The primary/main action on the page?
│   └─ Primary (fr-btn)
│   Examples: Submit, Confirm, Save, Continue
│
├─ A secondary/alternative action?
│   └─ Secondary (fr-btn--secondary)
│   Examples: Cancel, Back, Reset, View details
│
├─ A tertiary/minor action?
│   └─ Tertiary (fr-btn--tertiary)
│   Examples: Skip, Learn more, Dismiss
│
├─ Navigation disguised as button?
│   └─ Link (fr-link), NOT button
│   Examples: "See all", "Read more"
│
└─ Icon-only action?
    └─ Icon button with title attribute
    Examples: Close, Edit, Delete, Copy
```

### Form Inputs → Which Type?

```
User needs to...
├─ Choose ONE option from 2-5 choices?
│   └─ Radio (fr-radio-group)
│   Visible choices, mutually exclusive
│
├─ Choose ONE option from 5+ choices?
│   └─ Select (fr-select)
│   Dropdown, saves space
│
├─ Choose MULTIPLE options?
│   └─ Checkbox (fr-checkbox-group)
│   Independent selections
│
├─ Toggle ON/OFF with immediate effect?
│   └─ Toggle (fr-toggle)
│   Binary switch, often triggers action
│
├─ Choose from 2-4 visual options?
│   └─ Segmented (fr-segmented)
│   Tab-like selection, mutually exclusive
│
├─ Enter text?
│   ├─ Single line → Input (fr-input)
│   └─ Multiple lines → Textarea (fr-input + <textarea>)
│
└─ Upload file(s)?
    └─ Upload (fr-upload)
```

### Content Display → Card vs Tile?

```
Content is...
├─ An article/news item with image + description?
│   └─ Card (fr-card)
│   Rich content, vertical or horizontal layout
│   Use: News, articles, products, profiles
│
├─ A navigation action (icon + title)?
│   └─ Tile (fr-tile)
│   Compact, action-oriented
│   Use: Service links, category navigation
│
├─ A simple list of links?
│   └─ Links group (fr-links-group)
│   Minimal, text only
│
└─ A downloadable document?
    └─ Download card (fr-card--download)
    Shows file type, size
```

### Navigation → Which Component?

```
Navigation is...
├─ Main site navigation?
│   └─ Nav (fr-nav) inside Header
│   Horizontal menu with dropdowns
│
├─ Section/page hierarchy?
│   └─ Breadcrumb (fr-breadcrumb)
│   Shows path: Home > Section > Page
│
├─ Sub-page navigation?
│   └─ Sidemenu (fr-sidemenu)
│   Vertical sidebar menu
│
├─ In-page anchors?
│   └─ Summary (fr-summary)
│   Table of contents style
│
└─ Tab-based content switching?
    └─ Tabs (fr-tabs)
    Content panels, one visible at a time
```

---

## 3. Page Composition Patterns

### Landing Page / Homepage

```
┌─────────────────────────────────────┐
│ Notice (if urgent message)          │ ← Optional
├─────────────────────────────────────┤
│ Header + Navigation                 │
├─────────────────────────────────────┤
│ Hero: h1 + intro text + CTA         │ ← fr-mt-8w after header
├─────────────────────────────────────┤
│ Cards Grid (3-4 columns)            │ ← fr-mt-6w between sections
├─────────────────────────────────────┤
│ Callout (highlight feature)         │
├─────────────────────────────────────┤
│ Footer                              │
└─────────────────────────────────────┘
```

### Form Page

```
┌─────────────────────────────────────┐
│ Header                              │
├─────────────────────────────────────┤
│ Breadcrumb                          │
├─────────────────────────────────────┤
│ Stepper (if multi-step)             │ ← Optional
├─────────────────────────────────────┤
│ h1 + Callout (instructions)         │
├─────────────────────────────────────┤
│ Form                                │
│ ├─ Fieldset: Group related fields   │
│ ├─ Fieldset: Another group          │
│ └─ Buttons: [Secondary] [Primary]   │ ← Primary on right
├─────────────────────────────────────┤
│ Footer                              │
└─────────────────────────────────────┘
```

### Content Page

```
┌─────────────────────────────────────┐
│ Header                              │
├─────────────────────────────────────┤
│ Breadcrumb                          │
├──────────────┬──────────────────────┤
│ Sidemenu     │ h1 + Badges/Date     │ ← Optional sidemenu
│ (optional)   │ Content (h2, h3...)  │
│              │ Accordion (FAQ)      │
│              │                      │
├──────────────┴──────────────────────┤
│ Footer                              │
└─────────────────────────────────────┘
```

### Dashboard / Admin Page

```
┌─────────────────────────────────────┐
│ Header (simplified)                 │
├──────────────┬──────────────────────┤
│ Sidemenu     │ h1                   │
│ - Section 1  │ Alert (if needed)    │
│ - Section 2  │ Summary metrics      │
│ - Section 3  │ Table + Pagination   │
│              │ or Cards grid        │
├──────────────┴──────────────────────┤
│ Footer (minimal)                    │
└─────────────────────────────────────┘
```

---

## 4. Visual Hierarchy

### Spacing Scale

| Class | Value | Use |
|-------|-------|-----|
| `fr-mt-1w` | 8px | Tight spacing (same group) |
| `fr-mt-2w` | 16px | Related elements |
| `fr-mt-4w` | 32px | Between components |
| `fr-mt-6w` | 48px | Between sections |
| `fr-mt-8w` | 64px | After header, major separation |

### Heading Hierarchy

```
h1 → One per page, main title
h2 → Major sections
h3 → Subsections within h2
h4 → Details within h3 (rare)

RULE: Never skip levels (h1 → h3 is wrong)
```

### Grid Guidelines

| Viewport | Columns | Container |
|----------|---------|-----------|
| Mobile (xs) | Stack vertically | `fr-container` |
| Tablet (sm/md) | 2 columns | `fr-col-sm-6` |
| Desktop (lg/xl) | 3-4 columns | `fr-col-lg-4` or `fr-col-lg-3` |

---

## 5. States & User Feedback

### Loading State

```html
<button class="fr-btn" disabled>
    Chargement...
</button>
```
- Disable interactive elements
- Show loading text or spinner
- Prevent duplicate submissions

### Empty State

```html
<div class="fr-callout">
    <p class="fr-callout__text">
        Aucun résultat trouvé.
        <a href="#" class="fr-link">Créer un nouvel élément</a>
    </p>
</div>
```
- Centered message
- CTA to create/add
- Optional illustration

### Form Error State

```html
<div class="fr-input-group fr-input-group--error">
    <label class="fr-label" for="input">Label</label>
    <input class="fr-input" type="text" id="input" aria-describedby="input-error">
    <p id="input-error" class="fr-error-text">Error message</p>
</div>
```
- `fr-input-group--error` on wrapper
- `fr-error-text` for message
- `aria-describedby` links input to error
- Focus first error field on submit

### Success Feedback

```html
<!-- Page-level success -->
<div class="fr-alert fr-alert--success">
    <p>Votre demande a été enregistrée.</p>
</div>

<!-- Inline success -->
<p class="fr-valid-text">Champ valide</p>
```

---

## 6. Accessibility Checklist

### Required Attributes

| Element | Required |
|---------|----------|
| `<html>` | `lang="fr"` |
| Page | Single `<h1>` |
| Headings | Sequential (h1→h2→h3) |
| `<nav>` | `aria-label="..."` |
| Accordion button | `aria-expanded`, `aria-controls` |
| Modal trigger | `aria-controls`, `data-fr-opened` |
| Form input | `id` + `<label for="id">` |
| Decorative image | `alt=""` |
| Informative image | Descriptive `alt` |
| Icon button | `title="..."` |

### Color Contrast

- Text: 4.5:1 minimum (DSFR colors are compliant)
- Large text (18px+ or 14px bold): 3:1 minimum
- Interactive elements: visible focus state

### Keyboard Navigation

- All interactive elements focusable via Tab
- Escape closes modals
- Arrow keys navigate within components (tabs, radios)
- Enter/Space activate buttons

---

## 7. Quick Reference Tables

### Button Contexts

| Context | Variant | Example |
|---------|---------|---------|
| Form submit | Primary | "Envoyer" |
| Form cancel | Secondary | "Annuler" |
| Modal confirm | Primary | "Confirmer" |
| Modal dismiss | Secondary | "Fermer" |
| Destructive action | Secondary + confirm modal | "Supprimer" |
| Navigation | Link or Tertiary | "Voir tout" |

### Message Severity

| Severity | Component | When |
|----------|-----------|------|
| Critical | Alert error | Blocking errors |
| Warning | Alert warning | Non-blocking warnings |
| Success | Alert success | Action completed |
| Info | Alert info or Callout | Helpful information |
| Highlight | Highlight | Important paragraph |

### Input Types by Data

| Data | Input | Notes |
|------|-------|-------|
| Email | `type="email"` | Validates format |
| Phone | `type="tel"` | Mobile keyboard |
| Date | `type="date"` or datepicker | Native or DSFR |
| Number | `type="number"` | With min/max |
| Password | `type="password"` | With toggle visibility |
| Search | `type="search"` + fr-search-bar | With clear button |

---

## 8. Anti-patterns to Avoid

| Don't | Do Instead |
|-------|------------|
| Multiple h1 per page | Single h1, use h2 for sections |
| Button for navigation | Use `<a>` with `fr-link` or `fr-btn` on `<a>` |
| Alert for static info | Use Callout or Highlight |
| Modal for simple messages | Use Alert |
| Select for 2-3 options | Use Radio |
| Checkbox for single yes/no | Use Toggle or single Checkbox |
| Custom colors | Use DSFR color tokens only |
| Inline styles | Use utility classes |
