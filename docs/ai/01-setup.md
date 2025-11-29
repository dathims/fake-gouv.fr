# DSFR Setup

## Installation

```bash
npm install @gouvfr/dsfr
```

## Minimal File Structure

```
project/
├── index.html
├── node_modules/@gouvfr/dsfr/dist/
│   ├── dsfr.min.css
│   ├── dsfr.module.min.js
│   ├── dsfr.nomodule.min.js
│   ├── fonts/
│   ├── icons/
│   ├── favicon/
│   └── utility/
│       └── utility.min.css
└── package.json
```

## CSS Imports

### Full Import (Recommended)
```html
<link rel="stylesheet" href="node_modules/@gouvfr/dsfr/dist/dsfr.min.css">
<link rel="stylesheet" href="node_modules/@gouvfr/dsfr/dist/utility/utility.min.css">
```

### Modular Import
```html
<!-- Core (required) -->
<link rel="stylesheet" href="node_modules/@gouvfr/dsfr/dist/core/core.min.css">
<!-- Scheme for dark mode -->
<link rel="stylesheet" href="node_modules/@gouvfr/dsfr/dist/scheme/scheme.min.css">
<!-- Individual components -->
<link rel="stylesheet" href="node_modules/@gouvfr/dsfr/dist/component/button/button.min.css">
<link rel="stylesheet" href="node_modules/@gouvfr/dsfr/dist/component/input/input.min.css">
```

## JavaScript Imports

### Full Import
```html
<!-- Before </body> -->
<script type="module" src="node_modules/@gouvfr/dsfr/dist/dsfr.module.min.js"></script>
<script nomodule src="node_modules/@gouvfr/dsfr/dist/dsfr.nomodule.min.js"></script>
```

### Modular Import
```html
<script type="module" src="node_modules/@gouvfr/dsfr/dist/core/core.module.min.js"></script>
<script type="module" src="node_modules/@gouvfr/dsfr/dist/component/modal/modal.module.min.js"></script>
```

## Required Assets

### Fonts
Marianne and Spectral fonts must be in `fonts/` relative to CSS location.

### Icons
Icons SVGs must be in `icons/` relative to CSS location.

### Favicons
Favicon files must be in `favicon/` relative to HTML.

## Configuration Modes

```html
<script>
window.dsfr = {
  mode: 'auto',      // 'auto' | 'manual' | 'vue' | 'react' | 'angular'
  verbose: false,    // Enable debug logs
  production: true   // Disable all console logs
};
</script>
<!-- Then load DSFR scripts -->
```

## Build Integration

For bundlers (Vite, Webpack), copy static assets:
- `dist/fonts/` → `public/fonts/`
- `dist/icons/` → `public/icons/`
- `dist/favicon/` → `public/favicon/`
