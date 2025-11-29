# DSFR Feedback Components

## Alert

**Classes:** `fr-alert`
**CSS deps:** core, alert, button (for closable)
**JS required:** No (manual close handling)

### Basic Alert
```html
<div class="fr-alert fr-alert--info">
    <h3 class="fr-alert__title">Alert title</h3>
    <p>Alert description text.</p>
</div>
```

### Alert Types
```html
<!-- Info (default) -->
<div class="fr-alert fr-alert--info">
    <h3 class="fr-alert__title">Information</h3>
    <p>Info message</p>
</div>

<!-- Success -->
<div class="fr-alert fr-alert--success">
    <h3 class="fr-alert__title">Success</h3>
    <p>Success message</p>
</div>

<!-- Warning -->
<div class="fr-alert fr-alert--warning">
    <h3 class="fr-alert__title">Warning</h3>
    <p>Warning message</p>
</div>

<!-- Error -->
<div class="fr-alert fr-alert--error">
    <h3 class="fr-alert__title">Error</h3>
    <p>Error message</p>
</div>
```

### Closable Alert
```html
<div class="fr-alert fr-alert--info">
    <h3 class="fr-alert__title">Closable alert</h3>
    <p>Alert content</p>
    <button class="fr-btn--close fr-btn" title="Close" onclick="this.parentNode.remove()">
        Close
    </button>
</div>
```

### Small Alert (no title)
```html
<div class="fr-alert fr-alert--info fr-alert--sm">
    <p>Small alert message without title.</p>
</div>
```

---

## Notice (Banner)

**Classes:** `fr-notice`
**CSS deps:** core, notice, button (for closable)
**JS required:** No

### Basic Notice
```html
<div class="fr-notice fr-notice--info">
    <div class="fr-container">
        <div class="fr-notice__body">
            <p>
                <span class="fr-notice__title">Notice title</span>
                <span class="fr-notice__desc">Notice description</span>
            </p>
        </div>
    </div>
</div>
```

### Notice Types
```html
<!-- Info -->
<div class="fr-notice fr-notice--info">

<!-- Warning -->
<div class="fr-notice fr-notice--warning">

<!-- Alert -->
<div class="fr-notice fr-notice--alert">
```

### Weather Alerts
```html
<div class="fr-notice fr-notice--weather-orange">
<div class="fr-notice fr-notice--weather-red">
<div class="fr-notice fr-notice--weather-purple">
```

### Special Alerts
```html
<!-- Attack alert -->
<div class="fr-notice fr-notice--attack">

<!-- Witness call -->
<div class="fr-notice fr-notice--witness">

<!-- Cyber attack -->
<div class="fr-notice fr-notice--cyberattack">
```

### Closable Notice
```html
<div class="fr-notice fr-notice--info">
    <div class="fr-container">
        <div class="fr-notice__body">
            <p><span class="fr-notice__title">Notice</span></p>
            <button class="fr-btn--close fr-btn" title="Close"
                    onclick="this.closest('.fr-notice').remove()">
                Close
            </button>
        </div>
    </div>
</div>
```

### Notice with Link
```html
<div class="fr-notice fr-notice--info">
    <div class="fr-container">
        <div class="fr-notice__body">
            <p>
                <span class="fr-notice__title">Title</span>
                <span class="fr-notice__desc">Description</span>
                <a class="fr-notice__link" href="#" target="_blank" rel="noopener">Learn more</a>
            </p>
        </div>
    </div>
</div>
```

### Custom Icon Notice
```html
<div class="fr-notice fr-notice--info">
    <div class="fr-container">
        <div class="fr-notice__body">
            <p>
                <span class="fr-notice__title fr-icon-virus-fill">Custom icon title</span>
            </p>
        </div>
    </div>
</div>
```

---

## Modal

**Classes:** `fr-modal`
**CSS deps:** core, modal, button
**JS required:** Yes

### Basic Modal
```html
<!-- Trigger button -->
<button class="fr-btn" data-fr-opened="false" aria-controls="modal-1">
    Open modal
</button>

<!-- Modal -->
<dialog id="modal-1" class="fr-modal" aria-labelledby="modal-1-title">
    <div class="fr-container fr-container--fluid fr-container-md">
        <div class="fr-grid-row fr-grid-row--center">
            <div class="fr-col-12 fr-col-md-8 fr-col-lg-6">
                <div class="fr-modal__body">
                    <div class="fr-modal__header">
                        <button class="fr-btn--close fr-btn" aria-controls="modal-1" title="Close">
                            Close
                        </button>
                    </div>
                    <div class="fr-modal__content">
                        <h1 id="modal-1-title" class="fr-modal__title">
                            Modal title
                        </h1>
                        <p>Modal content here.</p>
                    </div>
                </div>
            </div>
        </div>
    </div>
</dialog>
```

### Modal with Actions
```html
<dialog id="modal-actions" class="fr-modal" aria-labelledby="modal-actions-title">
    <div class="fr-container fr-container--fluid fr-container-md">
        <div class="fr-grid-row fr-grid-row--center">
            <div class="fr-col-12 fr-col-md-8 fr-col-lg-6">
                <div class="fr-modal__body">
                    <div class="fr-modal__header">
                        <button class="fr-btn--close fr-btn" aria-controls="modal-actions" title="Close">Close</button>
                    </div>
                    <div class="fr-modal__content">
                        <h1 id="modal-actions-title" class="fr-modal__title">Confirm action</h1>
                        <p>Are you sure you want to proceed?</p>
                    </div>
                    <div class="fr-modal__footer">
                        <ul class="fr-btns-group fr-btns-group--right fr-btns-group--inline-reverse fr-btns-group--inline-lg">
                            <li>
                                <button class="fr-btn">Confirm</button>
                            </li>
                            <li>
                                <button class="fr-btn fr-btn--secondary" aria-controls="modal-actions">Cancel</button>
                            </li>
                        </ul>
                    </div>
                </div>
            </div>
        </div>
    </div>
</dialog>
```

### Modal Sizes
```html
<!-- Small (4/6 cols) -->
<div class="fr-col-12 fr-col-md-6 fr-col-lg-4">

<!-- Medium (8/6 cols) - default -->
<div class="fr-col-12 fr-col-md-8 fr-col-lg-6">

<!-- Large (10/8 cols) -->
<div class="fr-col-12 fr-col-md-10 fr-col-lg-8">
```

### Modal with Title Icon
```html
<h1 id="modal-title" class="fr-modal__title">
    <span class="fr-icon-arrow-right-line fr-icon--lg" aria-hidden="true"></span>
    Modal title
</h1>
```

### Prevent Close on Backdrop Click
```html
<dialog id="modal-no-close" class="fr-modal" data-fr-concealing-backdrop="false">
```

---

## Accordion

**Classes:** `fr-accordion`
**CSS deps:** core, accordion
**JS required:** Yes

### Single Accordion
```html
<section class="fr-accordion">
    <h3 class="fr-accordion__title">
        <button class="fr-accordion__btn" aria-expanded="false" aria-controls="accordion-1">
            Accordion title
        </button>
    </h3>
    <div class="fr-collapse" id="accordion-1">
        <p>Accordion content here.</p>
    </div>
</section>
```

### Accordion Group (only one open at a time)
```html
<div class="fr-accordions-group">
    <section class="fr-accordion">
        <h3 class="fr-accordion__title">
            <button class="fr-accordion__btn" aria-expanded="true" aria-controls="accordion-g1">
                Section 1
            </button>
        </h3>
        <div class="fr-collapse" id="accordion-g1">
            <p>Content 1</p>
        </div>
    </section>
    <section class="fr-accordion">
        <h3 class="fr-accordion__title">
            <button class="fr-accordion__btn" aria-expanded="false" aria-controls="accordion-g2">
                Section 2
            </button>
        </h3>
        <div class="fr-collapse" id="accordion-g2">
            <p>Content 2</p>
        </div>
    </section>
</div>
```

### Independent Accordions (multiple can be open)
```html
<div class="fr-accordions-group" data-fr-group="false">
    <!-- Accordions -->
</div>
```

---

## Tooltip

**Classes:** `fr-tooltip`
**CSS deps:** core, tooltip, button (for click trigger)
**JS required:** Yes

### Hover Tooltip
```html
<a class="fr-link" href="#" aria-describedby="tooltip-hover">
    Hover me
</a>
<span class="fr-tooltip fr-placement" id="tooltip-hover" role="tooltip">
    Tooltip text content.
</span>
```

### Click Tooltip
```html
<button class="fr-btn--tooltip fr-btn" type="button" aria-describedby="tooltip-click">
    Information
</button>
<span class="fr-tooltip fr-placement" id="tooltip-click" role="tooltip">
    Tooltip content on click.
</span>
```

---

## Consent Banner

**Classes:** `fr-consent-banner`
**CSS deps:** core, consent, button, radio, form, modal
**JS required:** Yes (modal)

### Cookie Banner
```html
<div class="fr-consent-banner">
    <h2 class="fr-h6">About cookies on this site</h2>
    <div class="fr-consent-banner__content">
        <p class="fr-text--sm">
            We use cookies to improve your experience.
            <a href="/privacy">Learn more about cookies</a>.
        </p>
    </div>
    <ul class="fr-consent-banner__buttons fr-btns-group fr-btns-group--right fr-btns-group--inline-reverse fr-btns-group--inline-sm">
        <li>
            <button class="fr-btn" title="Accept all cookies">Accept all</button>
        </li>
        <li>
            <button class="fr-btn" title="Refuse all cookies">Refuse all</button>
        </li>
        <li>
            <button class="fr-btn fr-btn--secondary" data-fr-opened="false" aria-controls="consent-modal">
                Customize
            </button>
        </li>
    </ul>
</div>
```

### Content Placeholder (when cookies blocked)
```html
<div class="fr-consent-placeholder">
    <h4 class="fr-h6 fr-mb-2v">Service name is disabled</h4>
    <p class="fr-mb-6v">Allow cookies to access this feature.</p>
    <button class="fr-btn">Allow</button>
</div>
```

---

## Transcription

**Classes:** `fr-transcription`
**CSS deps:** core, transcription
**JS required:** Yes

### Basic Transcription
```html
<div class="fr-transcription" id="transcription-1">
    <button class="fr-transcription__btn" aria-expanded="false" aria-controls="transcription-collapse-1">
        Transcription
    </button>
    <div class="fr-collapse" id="transcription-collapse-1">
        <div class="fr-transcription__footer">
            <div class="fr-transcription__actions-group">
                <button class="fr-btn fr-btn--fullscreen" aria-controls="transcription-modal-1"
                        aria-label="Full screen" data-fr-opened="false">
                    Full screen
                </button>
            </div>
        </div>
        <div id="transcription-modal-1" class="fr-modal">
            <div class="fr-container fr-container--fluid fr-container-md">
                <div class="fr-grid-row fr-grid-row--center">
                    <div class="fr-col-12 fr-col-md-10 fr-col-lg-8">
                        <div class="fr-modal__body">
                            <div class="fr-modal__header">
                                <button class="fr-btn--close fr-btn" aria-controls="transcription-modal-1">Close</button>
                            </div>
                            <div class="fr-modal__content">
                                <h1 class="fr-modal__title">Transcription</h1>
                                <p>Transcription content here...</p>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </div>
</div>
```

---

## Highlight (alt to Callout)

**Classes:** `fr-highlight`
**CSS deps:** core, highlight
**JS required:** No

### Basic Highlight
```html
<div class="fr-highlight">
    <p>Highlighted text content.</p>
</div>
```

### With Accent Color
```html
<div class="fr-highlight fr-highlight--green-emeraude">
    <p>Highlighted text with accent.</p>
</div>
```

### Sizes
```html
<div class="fr-highlight fr-highlight--sm">
<div class="fr-highlight fr-highlight--lg">
```
