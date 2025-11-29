# DSFR Quick Reference for AI Coding Agents

> French Government Design System (Système de Design de l'État) v1.14.2

## How to Use This Documentation

1. **Start with the Guide** → Read `00-design-system-guide.md` to understand WHEN and WHY to use components
2. **Reference the Specs** → Use files `01-11` for HTML snippets and implementation details

## Documentation Index

| File | Content |
|------|---------|
| [00-design-system-guide.md](./00-design-system-guide.md) | **START HERE** - Decision trees, page patterns, accessibility |
| [01-setup.md](./01-setup.md) | Installation & minimal setup |
| [02-page-template.md](./02-page-template.md) | Base HTML template |
| [03-core-components.md](./03-core-components.md) | Buttons, links, badges, cards |
| [04-form-components.md](./04-form-components.md) | Inputs, select, radio, checkbox |
| [05-navigation-components.md](./05-navigation-components.md) | Header, footer, nav, breadcrumb |
| [06-feedback-components.md](./06-feedback-components.md) | Alerts, modals, accordion |
| [07-data-components.md](./07-data-components.md) | Tables, pagination, stepper |
| [08-grid-layout.md](./08-grid-layout.md) | Grid system & containers |
| [09-utilities.md](./09-utilities.md) | Spacing, text, icons, colors |
| [10-javascript-api.md](./10-javascript-api.md) | JS API & events |
| [11-additional-components.md](./11-additional-components.md) | Tabs, tiles, FranceConnect, password, share, follow, summary, display, logo, pictograms |

## Quick Rules

### Naming Convention
- All classes prefixed with `fr-`
- BEM methodology: `fr-block__element--modifier`
- Example: `fr-btn--secondary`, `fr-card__title`

### Minimal CSS Import
```html
<link rel="stylesheet" href="node_modules/@gouvfr/dsfr/dist/dsfr.min.css">
<link rel="stylesheet" href="node_modules/@gouvfr/dsfr/dist/utility/utility.min.css">
```

### Minimal JS Import
```html
<script type="module" src="node_modules/@gouvfr/dsfr/dist/dsfr.module.min.js"></script>
<script nomodule src="node_modules/@gouvfr/dsfr/dist/dsfr.nomodule.min.js"></script>
```

### Required HTML Attributes
```html
<html lang="fr" data-fr-scheme="system">
```

### Breakpoints
| Name | Min-width |
|------|-----------|
| xs | 0 |
| sm | 576px (36em) |
| md | 768px (48em) |
| lg | 992px (62em) |
| xl | 1248px (78em) |

### Color Accents
Available for badges, callouts, tags: `green-tilleul-verveine`, `green-bourgeon`, `green-emeraude`, `green-menthe`, `green-archipel`, `blue-ecume`, `blue-cumulus`, `purple-glycine`, `pink-macaron`, `pink-tuile`, `yellow-tournesol`, `yellow-moutarde`, `orange-terre-battue`, `brown-cafe-creme`, `brown-caramel`, `brown-opera`, `beige-gris-galet`

### Common States
- Error: `--error` class + `fr-message--error`
- Success: `--valid` class + `fr-message--valid`
- Disabled: `disabled` attribute + `--disabled` class
