# DSFR Data Components

## Table

**Classes:** `fr-table`
**CSS deps:** core, table, checkbox (for selectable), button (for sorting)
**JS required:** Yes (for selectable rows)

### Basic Table
```html
<div class="fr-table">
    <div class="fr-table__wrapper">
        <div class="fr-table__container">
            <div class="fr-table__content">
                <table>
                    <caption>Table caption (required)</caption>
                    <thead>
                        <tr>
                            <th scope="col">Header 1</th>
                            <th scope="col">Header 2</th>
                            <th scope="col">Header 3</th>
                        </tr>
                    </thead>
                    <tbody>
                        <tr>
                            <td>Cell 1</td>
                            <td>Cell 2</td>
                            <td>Cell 3</td>
                        </tr>
                        <tr>
                            <td>Cell 4</td>
                            <td>Cell 5</td>
                            <td>Cell 6</td>
                        </tr>
                    </tbody>
                </table>
            </div>
        </div>
    </div>
</div>
```

### Table with Row Headers
```html
<table>
    <caption>Table caption</caption>
    <thead>
        <tr>
            <th scope="col">Row Header</th>
            <th scope="col">Col 1</th>
            <th scope="col">Col 2</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <th scope="row">Row 1</th>
            <td>Data 1</td>
            <td>Data 2</td>
        </tr>
        <tr>
            <th scope="row">Row 2</th>
            <td>Data 3</td>
            <td>Data 4</td>
        </tr>
    </tbody>
</table>
```

### Table Densities
```html
<!-- Small -->
<div class="fr-table fr-table--sm">

<!-- Medium (default) -->
<div class="fr-table">

<!-- Large -->
<div class="fr-table fr-table--lg">
```

### Table with Borders
```html
<div class="fr-table fr-table--bordered">
    <!-- Content -->
</div>
```

### Table with Multiline Cells
```html
<div class="fr-table fr-table--multiline">
    <!-- Content -->
</div>

<!-- Or per cell -->
<td class="fr-cell--multiline">Long content that wraps</td>
```

### Column Width Classes
```html
<th scope="col" class="fr-col--xs">4rem min</th>
<th scope="col" class="fr-col--sm">5rem min</th>
<th scope="col" class="fr-col--md">12.5rem min</th>
<th scope="col" class="fr-col--lg">25rem min</th>
```

### Cell Alignment
```html
<!-- Vertical -->
<td class="fr-cell--top">Top</td>
<td class="fr-cell--bottom">Bottom</td>

<!-- Horizontal -->
<td class="fr-cell--center">Center</td>
<td class="fr-cell--right">Right</td>
```

### Caption Position
```html
<!-- Bottom caption -->
<div class="fr-table fr-table--caption-bottom">

<!-- Hidden caption (screen readers only) -->
<div class="fr-table fr-table--no-caption">
```

### No Scroll Table
```html
<div class="fr-table fr-table--no-scroll">
```

### Selectable Rows
```html
<div class="fr-table">
    <div class="fr-table__wrapper">
        <div class="fr-table__container">
            <div class="fr-table__content">
                <table>
                    <caption>Selectable table</caption>
                    <thead>
                        <tr>
                            <th class="fr-cell--fixed">
                                <span class="fr-sr-only">Select</span>
                            </th>
                            <th scope="col">Header 1</th>
                            <th scope="col">Header 2</th>
                        </tr>
                    </thead>
                    <tbody>
                        <tr aria-selected="false">
                            <th class="fr-cell--fixed">
                                <input type="checkbox" id="row-select-1" data-fr-row-select="true">
                                <label class="fr-label" for="row-select-1">Select row 1</label>
                            </th>
                            <td>Data 1</td>
                            <td>Data 2</td>
                        </tr>
                        <tr aria-selected="false">
                            <th class="fr-cell--fixed">
                                <input type="checkbox" id="row-select-2" data-fr-row-select="true">
                                <label class="fr-label" for="row-select-2">Select row 2</label>
                            </th>
                            <td>Data 3</td>
                            <td>Data 4</td>
                        </tr>
                    </tbody>
                </table>
            </div>
        </div>
    </div>
</div>
```

### Fixed Column Header (double-entry table)
```html
<th scope="row" class="fr-cell--fixed">Fixed row header</th>
```

---

## Pagination

**Classes:** `fr-pagination`
**CSS deps:** core, pagination
**JS required:** No

### Basic Pagination
```html
<nav role="navigation" class="fr-pagination" aria-label="Pagination">
    <ul class="fr-pagination__list">
        <li>
            <a class="fr-pagination__link fr-pagination__link--first" href="#" title="First page">
                First page
            </a>
        </li>
        <li>
            <a class="fr-pagination__link fr-pagination__link--prev fr-pagination__link--lg-label" href="#" title="Previous page">
                Previous page
            </a>
        </li>
        <li>
            <a class="fr-pagination__link" href="#" title="Page 1">1</a>
        </li>
        <li>
            <a class="fr-pagination__link" aria-current="page" title="Page 2">2</a>
        </li>
        <li>
            <a class="fr-pagination__link" href="#" title="Page 3">3</a>
        </li>
        <li>
            <span class="fr-pagination__link fr-hidden fr-unhidden-lg">…</span>
        </li>
        <li>
            <a class="fr-pagination__link fr-hidden fr-unhidden-lg" href="#" title="Page 10">10</a>
        </li>
        <li>
            <a class="fr-pagination__link fr-pagination__link--next fr-pagination__link--lg-label" href="#" title="Next page">
                Next page
            </a>
        </li>
        <li>
            <a class="fr-pagination__link fr-pagination__link--last" href="#" title="Last page">
                Last page
            </a>
        </li>
    </ul>
</nav>
```

### Disabled Navigation Links
```html
<!-- First page disabled (on page 1) -->
<a class="fr-pagination__link fr-pagination__link--first" aria-disabled="true" role="link">
    First page
</a>

<!-- Last page disabled (on last page) -->
<a class="fr-pagination__link fr-pagination__link--last" aria-disabled="true" role="link">
    Last page
</a>
```

### Show Labels on Mobile
```html
<!-- Always show label -->
<a class="fr-pagination__link fr-pagination__link--prev fr-pagination__link--label">

<!-- Show label from LG breakpoint only -->
<a class="fr-pagination__link fr-pagination__link--prev fr-pagination__link--lg-label">
```

---

## Stepper

**Classes:** `fr-stepper`
**CSS deps:** core, stepper
**JS required:** No

### Basic Stepper
```html
<div class="fr-stepper">
    <h2 class="fr-stepper__title">
        Current step title
        <span class="fr-stepper__state">Step 2 of 4</span>
    </h2>
    <div class="fr-stepper__steps" data-fr-current-step="2" data-fr-steps="4"></div>
    <p class="fr-stepper__details">
        <span class="fr-text--bold">Next step:</span> Next step title
    </p>
</div>
```

### Stepper Steps
- `data-fr-steps` - Total number of steps
- `data-fr-current-step` - Current step number (1-indexed)

---

## Content Media

**Classes:** `fr-content-media`
**CSS deps:** core, content
**JS required:** No

### Image Content
```html
<figure role="group" class="fr-content-media" aria-label="Image description">
    <div class="fr-content-media__img">
        <img class="fr-responsive-img" src="image.jpg" alt="Alt text or empty">
    </div>
    <figcaption class="fr-content-media__caption">
        Caption text
        <a href="#" class="fr-link">Source link</a>
    </figcaption>
</figure>
```

### Video Content (iframe)
```html
<figure role="group" class="fr-content-media">
    <iframe class="fr-responsive-vid"
            src="https://www.youtube.com/embed/VIDEO_ID"
            title="Video title"
            allow="accelerometer; autoplay; encrypted-media; gyroscope; picture-in-picture"
            allowfullscreen>
    </iframe>
    <figcaption class="fr-content-media__caption">
        Video caption
    </figcaption>
</figure>
```

### Video Content (native)
```html
<figure role="group" class="fr-content-media">
    <video class="fr-responsive-vid" controls>
        <source src="video.mp4" type="video/mp4">
        <p>Your browser doesn't support HTML video.</p>
    </video>
    <figcaption class="fr-content-media__caption">
        Video caption
    </figcaption>
</figure>
```

### Content Media Sizes
```html
<!-- 75% width (centered) -->
<figure class="fr-content-media fr-content-media--sm">

<!-- 100% width (default) -->
<figure class="fr-content-media">

<!-- 125% width (overflow) -->
<figure class="fr-content-media fr-content-media--lg">
```

### Aspect Ratios
```html
<!-- Apply to image container or video -->
<div class="fr-content-media__img fr-ratio-16x9">
<div class="fr-content-media__img fr-ratio-4x3">
<div class="fr-content-media__img fr-ratio-1x1">
<div class="fr-content-media__img fr-ratio-3x2">
```

---

## Download

**Classes:** `fr-download`
**CSS deps:** core, download
**JS required:** No (Yes for auto file info)

### Download Group
```html
<div class="fr-download">
    <p>
        <a href="document.pdf" download class="fr-download__link">
            Download the document
            <span class="fr-download__detail">
                PDF – 1.2 MB
            </span>
        </a>
    </p>
</div>
```

### Multiple Downloads
```html
<div class="fr-downloads-group">
    <ul>
        <li>
            <div class="fr-download">
                <p>
                    <a href="doc1.pdf" download class="fr-download__link">
                        Document 1
                        <span class="fr-download__detail">PDF – 500 KB</span>
                    </a>
                </p>
            </div>
        </li>
        <li>
            <div class="fr-download">
                <p>
                    <a href="doc2.docx" download class="fr-download__link">
                        Document 2
                        <span class="fr-download__detail">DOCX – 250 KB</span>
                    </a>
                </p>
            </div>
        </li>
    </ul>
</div>
```

### Auto File Info (JS)
```html
<a href="document.pdf" download data-fr-assess-file class="fr-download__link">
    Download document
    <span class="fr-download__detail">Details auto-filled by JS</span>
</a>
```

### Foreign Language Document
```html
<a href="document-en.pdf" download hreflang="en" class="fr-download__link">
    Download English document
    <span class="fr-download__detail">PDF – 1.2 MB – English</span>
</a>
```
