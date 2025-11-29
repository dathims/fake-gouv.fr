# DSFR Core Components

## Button

**Classes:** `fr-btn`
**CSS deps:** core, button
**JS required:** No (Yes for equisized groups)

### Basic Button
```html
<button class="fr-btn" type="button">Label</button>
```

### Variants
```html
<!-- Primary (default) -->
<button class="fr-btn" type="button">Primary</button>

<!-- Secondary -->
<button class="fr-btn fr-btn--secondary" type="button">Secondary</button>

<!-- Tertiary -->
<button class="fr-btn fr-btn--tertiary" type="button">Tertiary</button>

<!-- Tertiary no outline -->
<button class="fr-btn fr-btn--tertiary-no-outline" type="button">Tertiary</button>
```

### Sizes
- `fr-btn--sm` - Small
- (default) - Medium
- `fr-btn--lg` - Large

### With Icon
```html
<!-- Icon left -->
<button class="fr-btn fr-icon-checkbox-circle-line fr-btn--icon-left" type="button">Label</button>

<!-- Icon right -->
<button class="fr-btn fr-icon-arrow-right-line fr-btn--icon-right" type="button">Label</button>

<!-- Icon only -->
<button class="fr-btn fr-icon-add-line" type="button" title="Add">Add</button>
```

### Disabled
```html
<button class="fr-btn" type="button" disabled>Disabled</button>
```

### Button Group
```html
<ul class="fr-btns-group">
    <li><button class="fr-btn" type="button">Primary</button></li>
    <li><button class="fr-btn fr-btn--secondary" type="button">Secondary</button></li>
</ul>

<!-- Inline group -->
<ul class="fr-btns-group fr-btns-group--inline">
    <li><button class="fr-btn" type="button">Button 1</button></li>
    <li><button class="fr-btn" type="button">Button 2</button></li>
</ul>

<!-- Right aligned, reversed order -->
<ul class="fr-btns-group fr-btns-group--right fr-btns-group--inline-reverse fr-btns-group--inline-lg">
    <li><button class="fr-btn" type="button">Confirm</button></li>
    <li><button class="fr-btn fr-btn--secondary" type="button">Cancel</button></li>
</ul>
```

---

## Link

**Classes:** `fr-link`
**CSS deps:** core, link
**JS required:** No

### Basic Link
```html
<a class="fr-link" href="#">Link label</a>
```

### Sizes
```html
<a class="fr-link fr-link--sm" href="#">Small link</a>
<a class="fr-link" href="#">Medium link</a>
<a class="fr-link fr-link--lg" href="#">Large link</a>
```

### With Icon
```html
<a class="fr-link fr-icon-arrow-right-line fr-link--icon-right" href="#">Link with icon</a>
<a class="fr-link fr-icon-arrow-left-line fr-link--icon-left" href="#">Link with icon</a>
```

### External Link (opens new window)
```html
<a class="fr-link" href="https://example.com" target="_blank" rel="noopener external" title="Label - new window">
    External link
</a>
```

### Download Link
```html
<a class="fr-link fr-link--download" download href="document.pdf">
    Download document
    <span class="fr-link__detail">PDF – 1.2 MB</span>
</a>
```

### Link Group
```html
<ul class="fr-links-group">
    <li><a class="fr-link" href="#">Link 1</a></li>
    <li><a class="fr-link" href="#">Link 2</a></li>
</ul>
```

---

## Badge

**Classes:** `fr-badge`
**CSS deps:** core, badge
**JS required:** No

### Basic Badge
```html
<p class="fr-badge">Label</p>
```

### System Badges
```html
<p class="fr-badge fr-badge--info">Info</p>
<p class="fr-badge fr-badge--success">Success</p>
<p class="fr-badge fr-badge--warning">Warning</p>
<p class="fr-badge fr-badge--error">Error</p>
<p class="fr-badge fr-badge--new">New</p>
```

### Accent Colors
```html
<p class="fr-badge fr-badge--green-emeraude">Label</p>
<p class="fr-badge fr-badge--purple-glycine">Label</p>
<p class="fr-badge fr-badge--yellow-moutarde">Label</p>
```

### Small Badge
```html
<p class="fr-badge fr-badge--sm">Small badge</p>
```

### Without Icon (system badges)
```html
<p class="fr-badge fr-badge--success fr-badge--no-icon">Success</p>
```

### Badge Group
```html
<ul class="fr-badges-group">
    <li><p class="fr-badge">Badge 1</p></li>
    <li><p class="fr-badge fr-badge--success">Badge 2</p></li>
</ul>
```

---

## Card

**Classes:** `fr-card`
**CSS deps:** core, card, link
**JS required:** No

### Basic Card
```html
<div class="fr-card fr-enlarge-link">
    <div class="fr-card__body">
        <div class="fr-card__content">
            <h3 class="fr-card__title">
                <a href="#">Card title</a>
            </h3>
            <p class="fr-card__desc">Card description text.</p>
        </div>
    </div>
</div>
```

### Card with Image
```html
<div class="fr-card fr-enlarge-link">
    <div class="fr-card__body">
        <div class="fr-card__content">
            <h3 class="fr-card__title">
                <a href="#">Card title</a>
            </h3>
            <p class="fr-card__desc">Description</p>
        </div>
    </div>
    <div class="fr-card__header">
        <div class="fr-card__img">
            <img class="fr-responsive-img" src="image.jpg" alt="">
        </div>
    </div>
</div>
```

### Card with Badges and Details
```html
<div class="fr-card fr-enlarge-link">
    <div class="fr-card__body">
        <div class="fr-card__content">
            <h3 class="fr-card__title">
                <a href="#">Card title</a>
            </h3>
            <p class="fr-card__desc">Description</p>
            <div class="fr-card__start">
                <ul class="fr-badges-group">
                    <li><p class="fr-badge fr-badge--sm">Tag</p></li>
                </ul>
            </div>
            <div class="fr-card__end">
                <p class="fr-card__detail fr-icon-calendar-line">01/01/2024</p>
            </div>
        </div>
    </div>
</div>
```

### Sizes
- `fr-card--sm` - Small
- (default) - Medium
- `fr-card--lg` - Large

### Horizontal Card
```html
<div class="fr-card fr-card--horizontal fr-enlarge-link">
    <!-- Same content structure -->
</div>
```

### Style Variants
```html
<div class="fr-card fr-card--grey"><!-- Grey background --></div>
<div class="fr-card fr-card--no-background"><!-- Transparent --></div>
<div class="fr-card fr-card--shadow"><!-- With shadow --></div>
<div class="fr-card fr-card--no-border"><!-- No border --></div>
```

### Download Card
```html
<div class="fr-card fr-enlarge-link fr-card--download">
    <div class="fr-card__body">
        <div class="fr-card__content">
            <h3 class="fr-card__title">
                <a download href="document.pdf">Download document title</a>
            </h3>
            <p class="fr-card__desc">Description</p>
            <div class="fr-card__end">
                <p class="fr-card__detail">PDF - 1.2 MB</p>
            </div>
        </div>
    </div>
</div>
```

---

## Callout (Highlight)

**Classes:** `fr-callout`
**CSS deps:** core, callout
**JS required:** No

### Basic Callout
```html
<div class="fr-callout">
    <h3 class="fr-callout__title">Title</h3>
    <p class="fr-callout__text">Callout content text.</p>
</div>
```

### With Icon
```html
<div class="fr-callout fr-icon-information-line">
    <h3 class="fr-callout__title">Title</h3>
    <p class="fr-callout__text">Content</p>
</div>
```

### With Button
```html
<div class="fr-callout">
    <h3 class="fr-callout__title">Title</h3>
    <p class="fr-callout__text">Content</p>
    <button class="fr-btn" type="button">Action</button>
</div>
```

### Accent Colors
```html
<div class="fr-callout fr-callout--green-emeraude">
    <h3 class="fr-callout__title">Title</h3>
    <p class="fr-callout__text">Content</p>
</div>
```

---

## Quote

**Classes:** `fr-quote`
**CSS deps:** core, quote
**JS required:** No

### Basic Quote
```html
<figure class="fr-quote">
    <blockquote cite="https://source-url.com">
        <p>« Quote text here. »</p>
    </blockquote>
    <figcaption>
        <p class="fr-quote__author">Author Name</p>
        <ul class="fr-quote__source">
            <li><cite>Source title</cite></li>
            <li>Additional detail</li>
            <li><a href="#">Source link</a></li>
        </ul>
    </figcaption>
</figure>
```

### With Image
```html
<figure class="fr-quote fr-quote--column">
    <blockquote cite="https://source-url.com">
        <p>« Quote text here. »</p>
    </blockquote>
    <figcaption>
        <p class="fr-quote__author">Author Name</p>
        <ul class="fr-quote__source">
            <li><cite>Source</cite></li>
        </ul>
        <div class="fr-quote__image">
            <img class="fr-responsive-img" src="author.jpg" alt="">
        </div>
    </figcaption>
</figure>
```

### Accent Colors
```html
<figure class="fr-quote fr-quote--green-emeraude">
    <!-- Content -->
</figure>
```

---

## Tag

**Classes:** `fr-tag`
**CSS deps:** core, tag
**JS required:** No (Yes for selectable/dismissible)

### Basic Tag
```html
<p class="fr-tag">Tag label</p>
```

### Clickable Tag
```html
<a href="#" class="fr-tag">Clickable tag</a>
```

### Small Tag
```html
<p class="fr-tag fr-tag--sm">Small tag</p>
```

### With Icon
```html
<p class="fr-tag fr-icon-arrow-right-line fr-tag--icon-left">Tag with icon</p>
```

### Selectable Tag
```html
<button class="fr-tag" aria-pressed="false">Selectable</button>
<button class="fr-tag" aria-pressed="true">Selected</button>
```

### Dismissible Tag
```html
<button class="fr-tag fr-tag--dismiss" aria-label="Remove tag">
    Dismissible tag
</button>
```

### Tag Group
```html
<ul class="fr-tags-group">
    <li><p class="fr-tag">Tag 1</p></li>
    <li><p class="fr-tag">Tag 2</p></li>
</ul>
```
