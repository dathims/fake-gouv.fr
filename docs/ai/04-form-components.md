# DSFR Form Components

## Input

**Classes:** `fr-input-group`, `fr-input`
**CSS deps:** core, form, input
**JS required:** No

### Basic Input
```html
<div class="fr-input-group">
    <label class="fr-label" for="input-id">
        Label
        <span class="fr-hint-text">Optional hint text</span>
    </label>
    <input class="fr-input" type="text" id="input-id" name="input-name">
</div>
```

### Input Types
```html
<!-- Text -->
<input class="fr-input" type="text" id="text">

<!-- Email -->
<input class="fr-input" type="email" id="email">

<!-- Password -->
<input class="fr-input" type="password" id="password">

<!-- Number -->
<input class="fr-input" type="number" id="number">

<!-- Date -->
<input class="fr-input" type="date" id="date">

<!-- Tel -->
<input class="fr-input" type="tel" id="tel">
```

### Input with Icon
```html
<div class="fr-input-group">
    <label class="fr-label" for="input-icon">Label</label>
    <div class="fr-input-wrap fr-icon-alert-line">
        <input class="fr-input" type="text" id="input-icon">
    </div>
</div>
```

### Input with Button (addon)
```html
<div class="fr-input-group">
    <label class="fr-label" for="input-addon">Label</label>
    <div class="fr-input-wrap fr-input-wrap--addon">
        <input class="fr-input" type="text" id="input-addon">
        <button class="fr-btn" type="button">Send</button>
    </div>
</div>
```

### Textarea
```html
<div class="fr-input-group">
    <label class="fr-label" for="textarea-id">Label</label>
    <textarea class="fr-input" id="textarea-id" name="textarea"></textarea>
</div>
```

### Error State
```html
<div class="fr-input-group fr-input-group--error">
    <label class="fr-label" for="input-error">Label</label>
    <input class="fr-input" aria-describedby="input-error-msg" type="text" id="input-error">
    <div class="fr-messages-group" id="input-error-msg" aria-live="polite">
        <p class="fr-message fr-message--error">Error message</p>
    </div>
</div>
```

### Success State
```html
<div class="fr-input-group fr-input-group--valid">
    <label class="fr-label" for="input-valid">Label</label>
    <input class="fr-input" aria-describedby="input-valid-msg" type="text" id="input-valid">
    <div class="fr-messages-group" id="input-valid-msg" aria-live="polite">
        <p class="fr-message fr-message--valid">Success message</p>
    </div>
</div>
```

### Disabled State
```html
<div class="fr-input-group fr-input-group--disabled">
    <label class="fr-label" for="input-disabled">Label</label>
    <input class="fr-input" type="text" id="input-disabled" disabled>
</div>
```

---

## Select

**Classes:** `fr-select-group`, `fr-select`
**CSS deps:** core, form, select
**JS required:** No

### Basic Select
```html
<div class="fr-select-group">
    <label class="fr-label" for="select-id">
        Label
        <span class="fr-hint-text">Optional hint</span>
    </label>
    <select class="fr-select" id="select-id" name="select-name">
        <option value="" selected disabled hidden>Select an option</option>
        <option value="1">Option 1</option>
        <option value="2">Option 2</option>
        <option value="3">Option 3</option>
    </select>
</div>
```

### With Option Groups
```html
<div class="fr-select-group">
    <label class="fr-label" for="select-group">Label</label>
    <select class="fr-select" id="select-group">
        <option value="" selected disabled hidden>Select</option>
        <optgroup label="Group 1">
            <option value="1">Option 1</option>
            <option value="2">Option 2</option>
        </optgroup>
        <optgroup label="Group 2">
            <option value="3">Option 3</option>
        </optgroup>
    </select>
</div>
```

### Error State
```html
<div class="fr-select-group fr-select-group--error">
    <label class="fr-label" for="select-error">Label</label>
    <select class="fr-select" aria-describedby="select-error-msg" id="select-error">
        <option value="">Select</option>
    </select>
    <div class="fr-messages-group" id="select-error-msg" aria-live="polite">
        <p class="fr-message fr-message--error">Error message</p>
    </div>
</div>
```

### Success State
```html
<div class="fr-select-group fr-select-group--valid">
    <label class="fr-label" for="select-valid">Label</label>
    <select class="fr-select" id="select-valid">
        <option value="1" selected>Option 1</option>
    </select>
    <div class="fr-messages-group" aria-live="polite">
        <p class="fr-message fr-message--valid">Valid selection</p>
    </div>
</div>
```

---

## Checkbox

**Classes:** `fr-checkbox-group`
**CSS deps:** core, form, checkbox
**JS required:** No

### Single Checkbox
```html
<div class="fr-checkbox-group">
    <input type="checkbox" id="checkbox-1" name="checkbox-1">
    <label class="fr-label" for="checkbox-1">
        Checkbox label
        <span class="fr-hint-text">Optional description</span>
    </label>
</div>
```

### Checkbox Group (Fieldset)
```html
<fieldset class="fr-fieldset" aria-labelledby="checkboxes-legend">
    <legend class="fr-fieldset__legend fr-fieldset__legend--regular" id="checkboxes-legend">
        Legend
        <span class="fr-hint-text">Optional hint</span>
    </legend>
    <div class="fr-fieldset__element">
        <div class="fr-checkbox-group">
            <input type="checkbox" id="cb-1" name="cb[]" value="1">
            <label class="fr-label" for="cb-1">Option 1</label>
        </div>
    </div>
    <div class="fr-fieldset__element">
        <div class="fr-checkbox-group">
            <input type="checkbox" id="cb-2" name="cb[]" value="2">
            <label class="fr-label" for="cb-2">Option 2</label>
        </div>
    </div>
</fieldset>
```

### Inline Checkboxes
```html
<fieldset class="fr-fieldset">
    <legend class="fr-fieldset__legend fr-fieldset__legend--regular">Legend</legend>
    <div class="fr-fieldset__element fr-fieldset__element--inline">
        <div class="fr-checkbox-group">
            <input type="checkbox" id="cb-inline-1">
            <label class="fr-label" for="cb-inline-1">Option 1</label>
        </div>
    </div>
    <div class="fr-fieldset__element fr-fieldset__element--inline">
        <div class="fr-checkbox-group">
            <input type="checkbox" id="cb-inline-2">
            <label class="fr-label" for="cb-inline-2">Option 2</label>
        </div>
    </div>
</fieldset>
```

### Small Checkbox
```html
<div class="fr-checkbox-group fr-checkbox-group--sm">
    <input type="checkbox" id="cb-sm">
    <label class="fr-label" for="cb-sm">Small checkbox</label>
</div>
```

### Error State (Fieldset)
```html
<fieldset class="fr-fieldset fr-fieldset--error" aria-labelledby="cb-error-legend cb-error-msg">
    <legend class="fr-fieldset__legend" id="cb-error-legend">Legend</legend>
    <div class="fr-fieldset__element">
        <div class="fr-checkbox-group">
            <input type="checkbox" id="cb-err">
            <label class="fr-label" for="cb-err">Option</label>
        </div>
    </div>
    <div class="fr-messages-group" id="cb-error-msg" aria-live="polite">
        <p class="fr-message fr-message--error">Error message</p>
    </div>
</fieldset>
```

---

## Radio

**Classes:** `fr-radio-group`
**CSS deps:** core, form, radio
**JS required:** No

### Radio Group
```html
<fieldset class="fr-fieldset" aria-labelledby="radio-legend">
    <legend class="fr-fieldset__legend fr-fieldset__legend--regular" id="radio-legend">
        Legend
    </legend>
    <div class="fr-fieldset__element">
        <div class="fr-radio-group">
            <input type="radio" id="radio-1" name="radio-group" value="1">
            <label class="fr-label" for="radio-1">Option 1</label>
        </div>
    </div>
    <div class="fr-fieldset__element">
        <div class="fr-radio-group">
            <input type="radio" id="radio-2" name="radio-group" value="2">
            <label class="fr-label" for="radio-2">Option 2</label>
        </div>
    </div>
</fieldset>
```

### Inline Radio
```html
<fieldset class="fr-fieldset">
    <legend class="fr-fieldset__legend fr-fieldset__legend--regular">Legend</legend>
    <div class="fr-fieldset__element fr-fieldset__element--inline">
        <div class="fr-radio-group">
            <input type="radio" id="r-inline-1" name="r-inline">
            <label class="fr-label" for="r-inline-1">Yes</label>
        </div>
    </div>
    <div class="fr-fieldset__element fr-fieldset__element--inline">
        <div class="fr-radio-group">
            <input type="radio" id="r-inline-2" name="r-inline">
            <label class="fr-label" for="r-inline-2">No</label>
        </div>
    </div>
</fieldset>
```

### Rich Radio (with border and pictogram)
```html
<div class="fr-radio-group fr-radio-rich">
    <input type="radio" id="radio-rich" name="radio-rich" value="1">
    <label class="fr-label" for="radio-rich">
        Rich option label
        <span class="fr-hint-text">Description</span>
    </label>
    <div class="fr-radio-rich__pictogram">
        <svg aria-hidden="true" class="fr-artwork" viewBox="0 0 80 80" width="80" height="80">
            <use class="fr-artwork-decorative" href="artwork/pictograms/buildings/city-hall.svg#artwork-decorative"></use>
            <use class="fr-artwork-minor" href="artwork/pictograms/buildings/city-hall.svg#artwork-minor"></use>
            <use class="fr-artwork-major" href="artwork/pictograms/buildings/city-hall.svg#artwork-major"></use>
        </svg>
    </div>
</div>
```

### Small Radio
```html
<div class="fr-radio-group fr-radio-group--sm">
    <input type="radio" id="radio-sm" name="radio-sm">
    <label class="fr-label" for="radio-sm">Small radio</label>
</div>
```

---

## Toggle (Switch)

**Classes:** `fr-toggle`
**CSS deps:** core, form, toggle
**JS required:** Yes (for status label)

### Basic Toggle
```html
<div class="fr-toggle">
    <input type="checkbox" class="fr-toggle__input" id="toggle-1">
    <label class="fr-toggle__label" for="toggle-1">Toggle label</label>
</div>
```

### With Status Labels
```html
<div class="fr-toggle">
    <input type="checkbox" class="fr-toggle__input" id="toggle-status">
    <label class="fr-toggle__label" for="toggle-status"
           data-fr-checked-label="Enabled"
           data-fr-unchecked-label="Disabled">
        Toggle label
    </label>
</div>
```

### With Hint Text
```html
<div class="fr-toggle">
    <input type="checkbox" class="fr-toggle__input" id="toggle-hint" aria-describedby="toggle-hint-text">
    <label class="fr-toggle__label" for="toggle-hint">Toggle label</label>
    <p class="fr-hint-text" id="toggle-hint-text">Description text</p>
</div>
```

### With Border
```html
<div class="fr-toggle fr-toggle--border-bottom">
    <input type="checkbox" class="fr-toggle__input" id="toggle-border">
    <label class="fr-toggle__label" for="toggle-border">Toggle label</label>
</div>
```

---

## Upload

**Classes:** `fr-upload-group`, `fr-upload`
**CSS deps:** core, form, upload
**JS required:** No

### Single File Upload
```html
<div class="fr-upload-group">
    <label class="fr-label" for="file-upload">
        Add a file
        <span class="fr-hint-text">Max size: 500 MB. Formats: jpg, png, pdf</span>
    </label>
    <input class="fr-upload" type="file" id="file-upload" name="file-upload">
</div>
```

### Multiple Files
```html
<div class="fr-upload-group">
    <label class="fr-label" for="files-upload">Add files</label>
    <input class="fr-upload" type="file" id="files-upload" name="files-upload" multiple>
</div>
```

### With Accept Attribute
```html
<input class="fr-upload" type="file" id="file-pdf" accept=".pdf,.doc,.docx">
```

### Error State
```html
<div class="fr-upload-group fr-upload-group--error">
    <label class="fr-label" for="file-error">Add a file</label>
    <input class="fr-upload" aria-describedby="file-error-msg" type="file" id="file-error">
    <div class="fr-messages-group" id="file-error-msg" aria-live="polite">
        <p class="fr-message fr-message--error">Unsupported file format</p>
    </div>
</div>
```

---

## Range (Slider)

**Classes:** `fr-range-group`, `fr-range`
**CSS deps:** core, range
**JS required:** Yes

### Basic Range
```html
<div class="fr-range-group">
    <label class="fr-label" id="range-label">
        Label
        <span class="fr-hint-text">Value from 0 to 100</span>
    </label>
    <div class="fr-range">
        <span class="fr-range__output">50</span>
        <input type="range" aria-labelledby="range-label" min="0" max="100" value="50">
        <span class="fr-range__min" aria-hidden="true">0</span>
        <span class="fr-range__max" aria-hidden="true">100</span>
    </div>
</div>
```

### With Step Marks
```html
<div class="fr-range fr-range--step">
    <input type="range" min="0" max="100" step="25" value="50">
</div>
```

### Double Range
```html
<div class="fr-range fr-range--double">
    <span class="fr-range__output">25</span>
    <input type="range" min="0" max="100" value="25">
    <input type="range" min="0" max="100" value="75">
    <span class="fr-range__min" aria-hidden="true">0</span>
    <span class="fr-range__max" aria-hidden="true">100</span>
</div>
```

### With Prefix/Suffix
```html
<div class="fr-range" data-fr-prefix="~" data-fr-suffix="%">
    <input type="range" min="0" max="100" value="50">
</div>
```

---

## Segmented Control

**Classes:** `fr-segmented`
**CSS deps:** core, form, segmented
**JS required:** Yes

### Basic Segmented
```html
<fieldset class="fr-segmented">
    <legend class="fr-segmented__legend">
        Legend
        <span class="fr-hint-text">Optional hint</span>
    </legend>
    <div class="fr-segmented__elements">
        <div class="fr-segmented__element">
            <input type="radio" id="seg-1" name="segmented" value="1">
            <label class="fr-label" for="seg-1">Option 1</label>
        </div>
        <div class="fr-segmented__element">
            <input type="radio" id="seg-2" name="segmented" value="2" checked>
            <label class="fr-label" for="seg-2">Option 2</label>
        </div>
        <div class="fr-segmented__element">
            <input type="radio" id="seg-3" name="segmented" value="3">
            <label class="fr-label" for="seg-3">Option 3</label>
        </div>
    </div>
</fieldset>
```

### Inline Legend
```html
<fieldset class="fr-segmented">
    <legend class="fr-segmented__legend fr-segmented__legend--inline">Legend</legend>
    <div class="fr-segmented__elements">
        <!-- Options -->
    </div>
</fieldset>
```

### Hidden Legend
```html
<fieldset class="fr-segmented fr-segmented--no-legend">
    <legend class="fr-segmented__legend">Legend</legend>
    <!-- Options -->
</fieldset>
```

### Small Size
```html
<fieldset class="fr-segmented fr-segmented--sm">
    <!-- Content -->
</fieldset>
```

---

## Form Structure (Fieldset)

### Basic Form Structure
```html
<form>
    <fieldset class="fr-fieldset">
        <legend class="fr-fieldset__legend">
            Section title
            <span class="fr-hint-text">Optional description</span>
        </legend>
        <div class="fr-fieldset__element">
            <!-- Form element 1 -->
        </div>
        <div class="fr-fieldset__element">
            <!-- Form element 2 -->
        </div>
    </fieldset>

    <ul class="fr-btns-group fr-btns-group--inline-lg">
        <li>
            <button class="fr-btn" type="submit">Submit</button>
        </li>
        <li>
            <button class="fr-btn fr-btn--secondary" type="reset">Reset</button>
        </li>
    </ul>
</form>
```

### Inline Elements
```html
<div class="fr-fieldset__element fr-fieldset__element--inline">
    <!-- Element takes minimum width -->
</div>
<div class="fr-fieldset__element fr-fieldset__element--inline fr-fieldset__element--inline-grow">
    <!-- Element grows to fill remaining space -->
</div>
```

### Special Width Classes
```html
<!-- Number field (5 digits, 80px) -->
<div class="fr-fieldset__element fr-fieldset__element--number">

<!-- Postal code (240px) -->
<div class="fr-fieldset__element fr-fieldset__element--postal">

<!-- Year (112px) -->
<div class="fr-fieldset__element fr-fieldset__element--year">
```
