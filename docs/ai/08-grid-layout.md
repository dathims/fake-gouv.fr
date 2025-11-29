# DSFR Grid & Layout

## Container

**Classes:** `fr-container`
**CSS deps:** core
**JS required:** No

### Standard Container
```html
<div class="fr-container">
    <!-- Max-width content, centered -->
</div>
```

### Fluid Container
```html
<div class="fr-container--fluid">
    <!-- Full-width content -->
</div>
```

### Responsive Fluid
```html
<!-- Fluid until LG breakpoint -->
<div class="fr-container fr-container-lg--fluid">
```

---

## Grid System

**Classes:** `fr-grid-row`, `fr-col-*`
**CSS deps:** core
**JS required:** No

### Basic Grid (12 columns)
```html
<div class="fr-grid-row">
    <div class="fr-col-6">Half width</div>
    <div class="fr-col-6">Half width</div>
</div>

<div class="fr-grid-row">
    <div class="fr-col-4">One third</div>
    <div class="fr-col-4">One third</div>
    <div class="fr-col-4">One third</div>
</div>

<div class="fr-grid-row">
    <div class="fr-col-3">Quarter</div>
    <div class="fr-col-9">Three quarters</div>
</div>
```

### Grid with Gutters
```html
<div class="fr-grid-row fr-grid-row--gutters">
    <div class="fr-col-4">Column 1</div>
    <div class="fr-col-4">Column 2</div>
    <div class="fr-col-4">Column 3</div>
</div>
```

### Auto-width Columns
```html
<div class="fr-grid-row">
    <div class="fr-col">Auto width</div>
    <div class="fr-col">Auto width</div>
    <div class="fr-col">Auto width</div>
</div>
```

---

## Responsive Columns

### Breakpoint Prefixes
| Prefix | Min-width | Usage |
|--------|-----------|-------|
| (none) | 0 | `fr-col-6` |
| `sm` | 576px | `fr-col-sm-6` |
| `md` | 768px | `fr-col-md-6` |
| `lg` | 992px | `fr-col-lg-6` |
| `xl` | 1248px | `fr-col-xl-6` |

### Responsive Example
```html
<div class="fr-grid-row fr-grid-row--gutters">
    <!-- Full on mobile, half on tablet, third on desktop -->
    <div class="fr-col-12 fr-col-md-6 fr-col-lg-4">
        Card 1
    </div>
    <div class="fr-col-12 fr-col-md-6 fr-col-lg-4">
        Card 2
    </div>
    <div class="fr-col-12 fr-col-md-6 fr-col-lg-4">
        Card 3
    </div>
</div>
```

### Common Patterns
```html
<!-- Sidebar + Content -->
<div class="fr-grid-row">
    <div class="fr-col-12 fr-col-md-4 fr-col-lg-3">Sidebar</div>
    <div class="fr-col-12 fr-col-md-8 fr-col-lg-9">Content</div>
</div>

<!-- Centered Content -->
<div class="fr-grid-row fr-grid-row--center">
    <div class="fr-col-12 fr-col-md-10 fr-col-lg-8">
        Centered content (8 cols max)
    </div>
</div>

<!-- 3-Column Cards -->
<div class="fr-grid-row fr-grid-row--gutters">
    <div class="fr-col-12 fr-col-sm-6 fr-col-lg-4">Card 1</div>
    <div class="fr-col-12 fr-col-sm-6 fr-col-lg-4">Card 2</div>
    <div class="fr-col-12 fr-col-sm-6 fr-col-lg-4">Card 3</div>
</div>

<!-- 4-Column Cards -->
<div class="fr-grid-row fr-grid-row--gutters">
    <div class="fr-col-12 fr-col-sm-6 fr-col-md-3">Card 1</div>
    <div class="fr-col-12 fr-col-sm-6 fr-col-md-3">Card 2</div>
    <div class="fr-col-12 fr-col-sm-6 fr-col-md-3">Card 3</div>
    <div class="fr-col-12 fr-col-sm-6 fr-col-md-3">Card 4</div>
</div>
```

---

## Row Alignment

### Horizontal Alignment
```html
<!-- Left (default) -->
<div class="fr-grid-row fr-grid-row--left">

<!-- Center -->
<div class="fr-grid-row fr-grid-row--center">

<!-- Right -->
<div class="fr-grid-row fr-grid-row--right">
```

### Vertical Alignment
```html
<!-- Top -->
<div class="fr-grid-row fr-grid-row--top">

<!-- Middle -->
<div class="fr-grid-row fr-grid-row--middle">

<!-- Bottom -->
<div class="fr-grid-row fr-grid-row--bottom">
```

---

## Column Offset

### Offset Classes
```html
<!-- Offset by 3 columns -->
<div class="fr-col-6 fr-col-offset-3">
    Centered 6-col with offset
</div>

<!-- Responsive offset -->
<div class="fr-col-12 fr-col-md-6 fr-col-md-offset-3">
    Centered from MD breakpoint
</div>
```

### Right Offset
```html
<div class="fr-col-6 fr-col-offset-6--right">
    Right-aligned column
</div>
```

---

## Nested Grids

```html
<div class="fr-grid-row fr-grid-row--gutters">
    <div class="fr-col-8">
        <div class="fr-grid-row fr-grid-row--gutters">
            <div class="fr-col-6">Nested col 1</div>
            <div class="fr-col-6">Nested col 2</div>
        </div>
    </div>
    <div class="fr-col-4">
        Sidebar
    </div>
</div>
```

---

## Section Spacing

### Vertical Padding
```html
<!-- Standard spacing -->
<section class="fr-py-8w">
    <div class="fr-container">Content</div>
</section>

<!-- Large spacing -->
<section class="fr-py-12w">
    <div class="fr-container">Content</div>
</section>
```

### Background Colors
```html
<section style="background-color: var(--background-alt-grey);">
    <div class="fr-container fr-py-8w">
        Grey background section
    </div>
</section>

<section style="background-color: var(--background-alt-blue-france);">
    <div class="fr-container fr-py-8w">
        Blue background section
    </div>
</section>
```

---

## Aspect Ratios

### Image Ratios
```html
<div class="fr-ratio-32x9"><!-- Ultra-wide --></div>
<div class="fr-ratio-16x9"><!-- Widescreen (default) --></div>
<div class="fr-ratio-3x2"><!-- Photo --></div>
<div class="fr-ratio-4x3"><!-- Classic --></div>
<div class="fr-ratio-1x1"><!-- Square --></div>
<div class="fr-ratio-3x4"><!-- Portrait --></div>
<div class="fr-ratio-2x3"><!-- Tall portrait --></div>
```

### Usage with Images
```html
<div class="fr-ratio-16x9">
    <img class="fr-responsive-img" src="image.jpg" alt="">
</div>
```

---

## Full-Width Layouts

### Full Bleed Section
```html
<section style="background-color: var(--background-alt-grey);">
    <div class="fr-container">
        <div class="fr-grid-row fr-grid-row--gutters">
            <div class="fr-col-12">
                Full-width content in grey section
            </div>
        </div>
    </div>
</section>
```

### Two-Tone Layout
```html
<div class="fr-grid-row">
    <div class="fr-col-12 fr-col-lg-6" style="background-color: var(--background-default-grey);">
        <div class="fr-p-4w">Left content</div>
    </div>
    <div class="fr-col-12 fr-col-lg-6" style="background-color: var(--background-alt-blue-france);">
        <div class="fr-p-4w">Right content</div>
    </div>
</div>
```
