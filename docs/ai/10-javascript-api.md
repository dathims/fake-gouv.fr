# DSFR JavaScript API

## Global Configuration

### Configuration Modes
```html
<!-- Before loading DSFR JS -->
<script>
window.dsfr = {
    mode: 'auto',   // auto | manual | vue | react | angular
    verbose: false, // Enable console logs
    analytics: true // Enable analytics
};
</script>
<script type="module" src="@gouvfr/dsfr/dist/dsfr.module.min.js"></script>
<script nomodule src="@gouvfr/dsfr/dist/dsfr.nomodule.min.js"></script>
```

### Mode Descriptions
| Mode | Description |
|------|-------------|
| `auto` | Auto-initialize on DOMContentLoaded (default) |
| `manual` | Manual initialization required |
| `vue` | Vue.js integration mode |
| `react` | React integration mode |
| `angular` | Angular integration mode |

---

## Manual Initialization

### Start DSFR
```javascript
// Initialize all components
window.dsfr.start();

// Initialize specific element
window.dsfr.start(document.getElementById('my-element'));

// Initialize from parent container
window.dsfr.start(document.querySelector('.my-container'));
```

### Stop DSFR
```javascript
// Stop all components
window.dsfr.stop();

// Stop specific element
window.dsfr.stop(document.getElementById('my-element'));
```

---

## Component API

### Disclosure Pattern (Accordion, Collapse)

```javascript
// Get component instance
const accordionElement = document.getElementById('accordion-1');
const accordion = window.dsfr.core.Instance.get(accordionElement);

// Open/Close
accordion.disclose();  // Open
accordion.conceal();   // Close

// Toggle
accordion.toggle();

// Check state
console.log(accordion.disclosed);  // true/false
```

### Modal

```javascript
// Get modal instance
const modalElement = document.getElementById('modal-1');
const modal = window.dsfr.core.Instance.get(modalElement);

// Open modal
modal.disclose();

// Close modal
modal.conceal();

// Check if open
console.log(modal.disclosed);
```

### Programmatic Modal Opening
```javascript
// Using aria-controls button
document.querySelector('[aria-controls="modal-1"]').click();

// Direct API call
const modal = window.dsfr.core.Instance.get(document.getElementById('modal-1'));
modal.disclose();
```

---

## Color Scheme (Dark Mode)

### Get Current Scheme
```javascript
const scheme = window.dsfr.scheme.get();
// Returns: 'light' | 'dark' | 'system'
```

### Set Scheme
```javascript
// Set to light mode
window.dsfr.scheme.set('light');

// Set to dark mode
window.dsfr.scheme.set('dark');

// Set to system preference
window.dsfr.scheme.set('system');
```

### Toggle Scheme
```javascript
window.dsfr.scheme.toggle();
```

### Listen to Scheme Changes
```javascript
document.addEventListener('dsfr.scheme', (event) => {
    console.log('Scheme changed:', event.detail.scheme);
    // event.detail.scheme: 'light' | 'dark'
});
```

### Initial Scheme Setup (Prevent Flash)
```html
<head>
    <!-- MUST be before any CSS -->
    <script>
    const scheme = localStorage.getItem('scheme') || 'system';
    const prefersDark = window.matchMedia('(prefers-color-scheme: dark)').matches;
    const isDark = scheme === 'dark' || (scheme === 'system' && prefersDark);
    document.documentElement.setAttribute('data-fr-scheme', isDark ? 'dark' : 'light');
    </script>
    <link rel="stylesheet" href="@gouvfr/dsfr/dist/dsfr.min.css">
</head>
```

---

## Events

### Component Events
```javascript
// Disclosure events (accordion, collapse, modal)
element.addEventListener('dsfr.disclose', (event) => {
    console.log('Component opened');
});

element.addEventListener('dsfr.conceal', (event) => {
    console.log('Component closed');
});
```

### Tab Events
```javascript
tabElement.addEventListener('dsfr.tab.select', (event) => {
    console.log('Tab selected:', event.detail.tab);
});
```

### Navigation Events
```javascript
navElement.addEventListener('dsfr.nav.disclose', (event) => {
    console.log('Navigation menu opened');
});
```

---

## Analytics

### Enable Analytics
```html
<script>
window.dsfr = {
    analytics: true
};
</script>
```

### Custom Analytics Events
```javascript
// Push custom event
window.dsfr.analytics.push({
    event: 'custom_event',
    category: 'user_action',
    action: 'click',
    label: 'My Button'
});
```

### Analytics Layer
```javascript
// Access the data layer
console.log(window.dsfr.analytics.layer);
```

---

## Dynamic Content

### Initialize New Elements
```javascript
// After adding new HTML with DSFR components
const newContent = document.getElementById('dynamic-content');
newContent.innerHTML = `
    <section class="fr-accordion">
        <h3 class="fr-accordion__title">
            <button class="fr-accordion__btn" aria-expanded="false" aria-controls="new-accordion">
                New Accordion
            </button>
        </h3>
        <div class="fr-collapse" id="new-accordion">
            <p>Dynamic content</p>
        </div>
    </section>
`;

// Initialize DSFR on new content
window.dsfr.start(newContent);
```

### Cleanup Before Removing
```javascript
// Before removing elements from DOM
const elementToRemove = document.getElementById('to-remove');
window.dsfr.stop(elementToRemove);
elementToRemove.remove();
```

---

## Framework Integration

### Vue.js
```javascript
// main.js
window.dsfr = { mode: 'vue' };

import '@gouvfr/dsfr/dist/dsfr.min.css';
import '@gouvfr/dsfr/dist/dsfr.module.min.js';
```

```vue
<!-- Component.vue -->
<script setup>
import { onMounted, ref } from 'vue';

const accordionRef = ref(null);

onMounted(() => {
    window.dsfr.start(accordionRef.value);
});
</script>

<template>
    <section ref="accordionRef" class="fr-accordion">
        <!-- ... -->
    </section>
</template>
```

### React
```javascript
// App.js
window.dsfr = { mode: 'react' };

import '@gouvfr/dsfr/dist/dsfr.min.css';
import '@gouvfr/dsfr/dist/dsfr.module.min.js';
```

```jsx
// Component.jsx
import { useEffect, useRef } from 'react';

function Accordion() {
    const accordionRef = useRef(null);

    useEffect(() => {
        if (accordionRef.current) {
            window.dsfr.start(accordionRef.current);
        }
        return () => {
            if (accordionRef.current) {
                window.dsfr.stop(accordionRef.current);
            }
        };
    }, []);

    return (
        <section ref={accordionRef} className="fr-accordion">
            {/* ... */}
        </section>
    );
}
```

### Angular
```typescript
// main.ts
(window as any).dsfr = { mode: 'angular' };

import '@gouvfr/dsfr/dist/dsfr.min.css';
import '@gouvfr/dsfr/dist/dsfr.module.min.js';
```

```typescript
// component.ts
import { Component, ElementRef, AfterViewInit, OnDestroy, ViewChild } from '@angular/core';

@Component({
    selector: 'app-accordion',
    template: `<section #accordion class="fr-accordion">...</section>`
})
export class AccordionComponent implements AfterViewInit, OnDestroy {
    @ViewChild('accordion') accordionRef: ElementRef;

    ngAfterViewInit() {
        (window as any).dsfr.start(this.accordionRef.nativeElement);
    }

    ngOnDestroy() {
        (window as any).dsfr.stop(this.accordionRef.nativeElement);
    }
}
```

---

## Data Attributes

### Common Data Attributes
| Attribute | Description |
|-----------|-------------|
| `data-fr-opened="false"` | Initial state for disclosure trigger |
| `data-fr-group="false"` | Disable accordion group behavior |
| `data-fr-concealing-backdrop="false"` | Prevent modal close on backdrop click |
| `data-fr-assess-file` | Auto-detect file info for download |
| `data-fr-js-modal` | Mark element as modal |
| `data-fr-js-collapse` | Mark element as collapse |
| `data-fr-js-accordion` | Mark element as accordion |

### Aria Attributes for JS
| Attribute | Description |
|-----------|-------------|
| `aria-controls="id"` | Links trigger to target element |
| `aria-expanded="true/false"` | Disclosure state |
| `aria-current="page"` | Current page in navigation |
| `aria-selected="true/false"` | Selection state (tabs, rows) |

---

## Verbose Mode

### Enable Debug Logs
```html
<script>
window.dsfr = {
    verbose: true
};
</script>
```

### Console Output
When verbose is enabled, DSFR logs:
- Component initialization
- State changes
- Event dispatches
- Errors and warnings

---

## Instance Registry

### Get All Instances
```javascript
// Get all accordion instances
const accordions = document.querySelectorAll('.fr-accordion');
accordions.forEach(el => {
    const instance = window.dsfr.core.Instance.get(el);
    if (instance) {
        console.log('Accordion state:', instance.disclosed);
    }
});
```

### Check if Initialized
```javascript
const element = document.getElementById('my-component');
const instance = window.dsfr.core.Instance.get(element);

if (instance) {
    console.log('Component is initialized');
} else {
    console.log('Component not yet initialized');
}
```

