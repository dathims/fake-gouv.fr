# DSFR Utilities

## Spacing

**Format:** `fr-{property}{direction}-{size}`

### Properties
| Prefix | Property |
|--------|----------|
| `m` | margin |
| `p` | padding |

### Directions
| Suffix | Direction |
|--------|-----------|
| `t` | top |
| `b` | bottom |
| `l` | left |
| `r` | right |
| `x` | left + right |
| `y` | top + bottom |
| (none) | all sides |

### Sizes
| Size | Value |
|------|-------|
| `0` | 0 |
| `1v` | 0.25rem |
| `2v` | 0.5rem |
| `3v` | 0.75rem |
| `4v` / `1w` | 1rem |
| `5v` | 1.25rem |
| `6v` | 1.5rem |
| `8v` / `2w` | 2rem |
| `12v` / `3w` | 3rem |
| `16v` / `4w` | 4rem |
| `n1v` to `n12v` | negative values |

### Examples
```html
<div class="fr-mt-4w">Margin top 4rem</div>
<div class="fr-p-2w">Padding 2rem all sides</div>
<div class="fr-mx-auto">Horizontal auto margin (centering)</div>
<div class="fr-py-8v">Padding y-axis 2rem</div>
<div class="fr-mb-0">No bottom margin</div>
```

---

## Typography

### Headings
```html
<h1 class="fr-h1">Heading 1</h1>
<h2 class="fr-h2">Heading 2</h2>
<h3 class="fr-h3">Heading 3</h3>
<h4 class="fr-h4">Heading 4</h4>
<h5 class="fr-h5">Heading 5</h5>
<h6 class="fr-h6">Heading 6</h6>

<!-- Display headings (larger) -->
<h1 class="fr-display--xs">Display XS</h1>
<h1 class="fr-display--sm">Display SM</h1>
<h1 class="fr-display--md">Display MD</h1>
<h1 class="fr-display--lg">Display LG</h1>
<h1 class="fr-display--xl">Display XL</h1>
```

### Text Sizes
```html
<p class="fr-text--xs">Extra small text</p>
<p class="fr-text--sm">Small text</p>
<p class="fr-text--md">Medium text (default)</p>
<p class="fr-text--lg">Large text</p>
<p class="fr-text--xl">Extra large text</p>
<p class="fr-text--lead">Lead paragraph (intro)</p>
```

### Text Styles
```html
<p class="fr-text--bold">Bold text</p>
<p class="fr-text--heavy">Heavy text</p>
<p class="fr-text--regular">Regular weight</p>
<p class="fr-text--light">Light weight</p>
<p class="fr-text--italic">Italic text</p>
```

### Text Alignment
```html
<p class="fr-text--left">Left aligned</p>
<p class="fr-text--center">Center aligned</p>
<p class="fr-text--right">Right aligned</p>
```

### Text Colors
```html
<p class="fr-text-mention--grey">Mention grey</p>
<p class="fr-text-label--red-marianne">Label red</p>
<p class="fr-text-title--blue-france">Title blue</p>
```

---

## Icons

**Format:** `fr-icon-{name}` or `fr-fi-{name}` (legacy)

### Usage
```html
<!-- Standalone icon -->
<span class="fr-icon-arrow-right-line" aria-hidden="true"></span>

<!-- Icon with text (button, link) -->
<button class="fr-btn fr-icon-download-line fr-btn--icon-left">
    Download
</button>

<!-- Icon only (requires sr-only text) -->
<button class="fr-btn fr-icon-close-line" title="Close">
    <span class="fr-sr-only">Close</span>
</button>
```

### Icon Sizes
```html
<span class="fr-icon-home-4-line fr-icon--sm"></span>  <!-- Small -->
<span class="fr-icon-home-4-line"></span>              <!-- Default -->
<span class="fr-icon-home-4-line fr-icon--lg"></span>  <!-- Large -->
```

### Common Icons
| Icon Class | Usage |
|------------|-------|
| `fr-icon-arrow-right-line` | Next, continue |
| `fr-icon-arrow-left-line` | Previous, back |
| `fr-icon-arrow-down-s-line` | Dropdown |
| `fr-icon-close-line` | Close |
| `fr-icon-menu-fill` | Menu hamburger |
| `fr-icon-search-line` | Search |
| `fr-icon-download-line` | Download |
| `fr-icon-external-link-line` | External link |
| `fr-icon-check-line` | Success, valid |
| `fr-icon-error-line` | Error |
| `fr-icon-warning-line` | Warning |
| `fr-icon-info-line` | Information |
| `fr-icon-user-line` | User, account |
| `fr-icon-lock-line` | Secure, private |
| `fr-icon-mail-line` | Email |
| `fr-icon-phone-line` | Phone |
| `fr-icon-calendar-line` | Date |
| `fr-icon-time-line` | Time |
| `fr-icon-edit-line` | Edit |
| `fr-icon-delete-line` | Delete |
| `fr-icon-add-line` | Add |
| `fr-icon-subtract-line` | Remove |
| `fr-icon-file-line` | File |
| `fr-icon-folder-line` | Folder |
| `fr-icon-home-4-line` | Home |
| `fr-icon-settings-5-line` | Settings |
| `fr-icon-logout-box-r-line` | Logout |
| `fr-icon-account-circle-line` | Profile |
| `fr-icon-notification-3-line` | Notifications |
| `fr-icon-question-line` | Help |
| `fr-icon-eye-line` | View, show |
| `fr-icon-eye-off-line` | Hide |
| `fr-icon-refresh-line` | Refresh |
| `fr-icon-filter-line` | Filter |
| `fr-icon-sort-desc` | Sort descending |
| `fr-icon-sort-asc` | Sort ascending |

### Icon Variants
- Line icons: `fr-icon-{name}-line` (outline)
- Fill icons: `fr-icon-{name}-fill` (solid)

---

## Display

### Visibility
```html
<!-- Hide element -->
<div class="fr-hidden">Always hidden</div>

<!-- Hide for screen readers only (visual display kept) -->
<div aria-hidden="true">Hidden from screen readers</div>

<!-- Visible only for screen readers -->
<span class="fr-sr-only">Screen reader only text</span>
```

### Responsive Display
```html
<!-- Hidden by default, visible from breakpoint -->
<div class="fr-hidden fr-unhidden-sm">Visible from SM</div>
<div class="fr-hidden fr-unhidden-md">Visible from MD</div>
<div class="fr-hidden fr-unhidden-lg">Visible from LG</div>
<div class="fr-hidden fr-unhidden-xl">Visible from XL</div>

<!-- Visible by default, hidden from breakpoint -->
<div class="fr-hidden-sm">Hidden from SM</div>
<div class="fr-hidden-md">Hidden from MD</div>
<div class="fr-hidden-lg">Hidden from LG</div>
<div class="fr-hidden-xl">Hidden from XL</div>
```

---

## Colors

### Background Colors
```html
<div style="background-color: var(--background-default-grey);">Default grey bg</div>
<div style="background-color: var(--background-alt-grey);">Alt grey bg</div>
<div style="background-color: var(--background-contrast-grey);">Contrast grey bg</div>
<div style="background-color: var(--background-alt-blue-france);">Blue France bg</div>
<div style="background-color: var(--background-alt-red-marianne);">Red Marianne bg</div>
```

### Text Colors
```html
<span style="color: var(--text-default-grey);">Default text</span>
<span style="color: var(--text-title-grey);">Title text</span>
<span style="color: var(--text-mention-grey);">Mention text</span>
<span style="color: var(--text-label-blue-france);">Blue France label</span>
<span style="color: var(--text-label-red-marianne);">Red Marianne label</span>
```

### Accent Colors (CSS Variables)
| Variable | Usage |
|----------|-------|
| `--blue-france-sun-113` | Primary blue |
| `--red-marianne-main-472` | Primary red |
| `--green-emeraude-main-632` | Success green |
| `--orange-terre-battue-main-645` | Warning orange |
| `--pink-tuile-main-556` | Accent pink |
| `--purple-glycine-main-494` | Accent purple |

### Functional Colors
```html
<!-- Status backgrounds -->
<div style="background-color: var(--background-contrast-success);">Success</div>
<div style="background-color: var(--background-contrast-error);">Error</div>
<div style="background-color: var(--background-contrast-warning);">Warning</div>
<div style="background-color: var(--background-contrast-info);">Info</div>
```

---

## Borders

### Border Radius
```html
<div class="fr-radius">Default border radius</div>
```

### Separator
```html
<hr class="fr-hr">
```

---

## Responsive Images

```html
<!-- Responsive image -->
<img class="fr-responsive-img" src="image.jpg" alt="Description">

<!-- Responsive video -->
<video class="fr-responsive-vid" controls>
    <source src="video.mp4" type="video/mp4">
</video>

<!-- Responsive iframe -->
<iframe class="fr-responsive-vid" src="https://youtube.com/embed/..."></iframe>
```

---

## Lists

### Unstyled List
```html
<ul class="fr-raw-list">
    <li>Item without bullets</li>
    <li>Item without bullets</li>
</ul>
```

### Inline List
```html
<ul class="fr-raw-list fr-btns-group fr-btns-group--inline">
    <li>Item 1</li>
    <li>Item 2</li>
</ul>
```

---

## Fieldset Reset

```html
<fieldset class="fr-fieldset">
    <legend class="fr-fieldset__legend">Legend text</legend>
    <div class="fr-fieldset__content">
        <!-- Form fields -->
    </div>
</fieldset>
```

---

## Print Utilities

```html
<!-- Hide when printing -->
<div class="fr-no-print">Not printed</div>

<!-- Show only when printing -->
<div class="fr-print-only">Only visible in print</div>
```

---

## Focus Management

```html
<!-- Skip to content link (keyboard navigation) -->
<a class="fr-link fr-sr-only fr-sr-only--focusable" href="#main">
    Skip to main content
</a>

<!-- Focus visible utility -->
<button class="fr-btn" tabindex="0">Focusable button</button>
```

