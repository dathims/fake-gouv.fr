# DSFR Additional Components

## Tab (Onglets)

**Classes:** `fr-tabs`
**CSS deps:** core, tabs
**JS required:** Yes

### Basic Tabs
```html
<div class="fr-tabs">
    <ul class="fr-tabs__list" role="tablist" aria-label="Nom du système d'onglets">
        <li role="presentation">
            <button id="tab-1" class="fr-tabs__tab" tabindex="0" role="tab" aria-selected="true" aria-controls="panel-1">
                Onglet 1
            </button>
        </li>
        <li role="presentation">
            <button id="tab-2" class="fr-tabs__tab" tabindex="-1" role="tab" aria-selected="false" aria-controls="panel-2">
                Onglet 2
            </button>
        </li>
        <li role="presentation">
            <button id="tab-3" class="fr-tabs__tab" tabindex="-1" role="tab" aria-selected="false" aria-controls="panel-3">
                Onglet 3
            </button>
        </li>
    </ul>
    <div id="panel-1" class="fr-tabs__panel fr-tabs__panel--selected" role="tabpanel" aria-labelledby="tab-1" tabindex="0">
        <p>Contenu du panneau 1</p>
    </div>
    <div id="panel-2" class="fr-tabs__panel" role="tabpanel" aria-labelledby="tab-2" tabindex="0">
        <p>Contenu du panneau 2</p>
    </div>
    <div id="panel-3" class="fr-tabs__panel" role="tabpanel" aria-labelledby="tab-3" tabindex="0">
        <p>Contenu du panneau 3</p>
    </div>
</div>
```

### Tabs with Icons
```html
<button id="tab-icon" class="fr-tabs__tab fr-icon-checkbox-circle-line fr-tabs__tab--icon-left" role="tab">
    Onglet avec icône
</button>
```

---

## Tile (Tuile)

**Classes:** `fr-tile`
**CSS deps:** core, tile, badge (optional), tag (optional)
**JS required:** No

### Basic Tile with Pictogram
```html
<div class="fr-tile fr-enlarge-link">
    <div class="fr-tile__body">
        <div class="fr-tile__content">
            <h3 class="fr-tile__title">
                <a href="#">Titre de la tuile</a>
            </h3>
            <p class="fr-tile__desc">Description de la tuile</p>
            <p class="fr-tile__detail">Détail optionnel</p>
        </div>
    </div>
    <div class="fr-tile__header">
        <div class="fr-tile__pictogram">
            <svg aria-hidden="true" class="fr-artwork" viewBox="0 0 80 80" width="80px" height="80px">
                <use class="fr-artwork-decorative" href="@gouvfr/dsfr/dist/artwork/pictograms/buildings/city-hall.svg#artwork-decorative"></use>
                <use class="fr-artwork-minor" href="@gouvfr/dsfr/dist/artwork/pictograms/buildings/city-hall.svg#artwork-minor"></use>
                <use class="fr-artwork-major" href="@gouvfr/dsfr/dist/artwork/pictograms/buildings/city-hall.svg#artwork-major"></use>
            </svg>
        </div>
    </div>
</div>
```

### Tile without Image
```html
<div class="fr-tile fr-enlarge-link">
    <div class="fr-tile__body">
        <div class="fr-tile__content">
            <h3 class="fr-tile__title">
                <a href="#">Titre de la tuile</a>
            </h3>
            <p class="fr-tile__desc">Description courte</p>
            <div class="fr-tile__start">
                <p class="fr-badge fr-badge--green-emeraude">Badge</p>
            </div>
        </div>
    </div>
</div>
```

### Tile Sizes
```html
<!-- Small -->
<div class="fr-tile fr-tile--sm fr-enlarge-link">

<!-- Medium (default) -->
<div class="fr-tile fr-enlarge-link">
```

### Horizontal Tile
```html
<div class="fr-tile fr-tile--horizontal fr-enlarge-link">
    <div class="fr-tile__body">
        <div class="fr-tile__content">
            <h3 class="fr-tile__title">
                <a href="#">Titre tuile horizontale</a>
            </h3>
            <p class="fr-tile__desc">Description</p>
        </div>
    </div>
    <div class="fr-tile__header">
        <div class="fr-tile__pictogram">
            <!-- Pictogram SVG -->
        </div>
    </div>
</div>
```

### Download Tile
```html
<div class="fr-tile fr-tile--download fr-enlarge-link">
    <div class="fr-tile__body">
        <div class="fr-tile__content">
            <h3 class="fr-tile__title">
                <a href="document.pdf" download>Télécharger le document</a>
            </h3>
            <p class="fr-tile__desc">Description du fichier</p>
            <p class="fr-tile__detail">PDF – 1.2 Mo</p>
        </div>
    </div>
</div>
```

---

## FranceConnect Button

**Classes:** `fr-connect`
**CSS deps:** core, connect
**JS required:** No

### FranceConnect
```html
<div class="fr-connect-group">
    <button class="fr-connect" type="button">
        <span class="fr-connect__login">S'identifier avec</span>
        <span class="fr-connect__brand">FranceConnect</span>
    </button>
    <p>
        <a href="https://franceconnect.gouv.fr/" target="_blank" rel="noopener" title="Qu'est-ce que FranceConnect ? - nouvelle fenêtre">
            Qu'est-ce que FranceConnect ?
        </a>
    </p>
</div>
```

### FranceConnect+
```html
<div class="fr-connect-group">
    <button class="fr-connect fr-connect--plus" type="button">
        <span class="fr-connect__login">S'identifier avec</span>
        <span class="fr-connect__brand">FranceConnect</span>
    </button>
    <p>
        <a href="https://franceconnect.gouv.fr/france-connect-plus" target="_blank" rel="noopener">
            Qu'est-ce que FranceConnect+ ?
        </a>
    </p>
</div>
```

---

## Password Input

**Classes:** `fr-password`
**CSS deps:** core, password, input, checkbox
**JS required:** Yes

### Password with Validation Rules
```html
<div class="fr-password" id="password-1">
    <label class="fr-password__label fr-label" for="password-1-input">
        Mot de passe
    </label>
    <div class="fr-input-wrap">
        <input class="fr-password__input fr-input"
               autocomplete="new-password"
               type="password"
               id="password-1-input"
               aria-describedby="password-1-messages"
               aria-required="true">
    </div>
    <div class="fr-messages-group" id="password-1-messages" aria-live="polite">
        <p class="fr-message">Votre mot de passe doit contenir :</p>
        <p class="fr-message fr-message--info">12 caractères minimum</p>
        <p class="fr-message fr-message--info">1 caractère spécial minimum</p>
        <p class="fr-message fr-message--info">1 chiffre minimum</p>
    </div>
    <div class="fr-password__checkbox fr-checkbox-group fr-checkbox-group--sm">
        <input type="checkbox" id="password-1-show" aria-label="Afficher le mot de passe">
        <label class="fr-label" for="password-1-show">Afficher</label>
    </div>
</div>
```

### Password with Validation States
```html
<div class="fr-messages-group" id="password-messages" aria-live="polite">
    <p class="fr-message">Votre mot de passe doit contenir :</p>
    <p class="fr-message fr-message--valid">12 caractères minimum</p>
    <p class="fr-message fr-message--error">1 caractère spécial minimum</p>
    <p class="fr-message fr-message--valid">1 chiffre minimum</p>
</div>
```

### Login Password (Simple)
```html
<div class="fr-password" id="password-login">
    <label class="fr-password__label fr-label" for="password-login-input">
        Mot de passe
    </label>
    <div class="fr-input-wrap">
        <input class="fr-password__input fr-input"
               autocomplete="current-password"
               type="password"
               id="password-login-input">
    </div>
    <div class="fr-password__checkbox fr-checkbox-group fr-checkbox-group--sm">
        <input type="checkbox" id="password-login-show" aria-label="Afficher le mot de passe">
        <label class="fr-label" for="password-login-show">Afficher</label>
    </div>
    <p>
        <a href="/forgot-password" class="fr-link">Mot de passe oublié ?</a>
    </p>
</div>
```

---

## Share (Partage)

**Classes:** `fr-share`
**CSS deps:** core, share, button
**JS required:** No

### Share Buttons
```html
<div class="fr-share">
    <p class="fr-share__title">Partager la page</p>
    <ul class="fr-btns-group">
        <li>
            <a class="fr-btn fr-btn--facebook"
               href="https://www.facebook.com/sharer.php?u=URL_ENCODED"
               target="_blank" rel="noopener external"
               onclick="window.open(this.href,'Partager sur Facebook','width=600,height=450'); event.preventDefault();">
                Partager sur Facebook
            </a>
        </li>
        <li>
            <a class="fr-btn fr-btn--twitter-x"
               href="https://twitter.com/intent/tweet?url=URL&text=TEXT"
               target="_blank" rel="noopener external"
               onclick="window.open(this.href,'Partager sur X','width=600,height=420'); event.preventDefault();">
                Partager sur X
            </a>
        </li>
        <li>
            <a class="fr-btn fr-btn--linkedin"
               href="https://www.linkedin.com/shareArticle?url=URL&title=TITLE"
               target="_blank" rel="noopener external">
                Partager sur LinkedIn
            </a>
        </li>
        <li>
            <a class="fr-btn fr-btn--mail"
               href="mailto:?subject=SUBJECT&body=BODY"
               target="_blank" rel="noopener external">
                Partager par email
            </a>
        </li>
        <li>
            <button class="fr-btn fr-btn--copy" type="button"
                    onclick="navigator.clipboard.writeText(window.location)">
                Copier dans le presse-papier
            </button>
        </li>
    </ul>
</div>
```

### Available Share Button Classes
```html
<a class="fr-btn fr-btn--facebook">Facebook</a>
<a class="fr-btn fr-btn--twitter-x">X (Twitter)</a>
<a class="fr-btn fr-btn--bluesky">Bluesky</a>
<a class="fr-btn fr-btn--linkedin">LinkedIn</a>
<a class="fr-btn fr-btn--mastodon">Mastodon</a>
<a class="fr-btn fr-btn--threads">Threads</a>
<a class="fr-btn fr-btn--mail">Email</a>
<button class="fr-btn fr-btn--copy">Copier</button>
```

### Open Graph Meta Tags (for sharing)
```html
<head>
    <meta property="og:title" content="Titre de la page">
    <meta property="og:description" content="Description de la page">
    <meta property="og:image" content="https://example.com/image.jpg">
    <meta property="og:url" content="https://example.com/page">
    <meta property="og:type" content="website">
    <meta property="og:site_name" content="Nom du site">
    <meta name="twitter:card" content="summary_large_image">
    <meta name="twitter:site" content="@username">
</head>
```

---

## Follow (Newsletter & Social)

**Classes:** `fr-follow`
**CSS deps:** core, follow, button, input (for newsletter)
**JS required:** No

### Social Media Links
```html
<div class="fr-follow">
    <div class="fr-container">
        <div class="fr-grid-row">
            <div class="fr-col-12">
                <div class="fr-follow__social">
                    <h2 class="fr-h5">Suivez-nous<br>sur les réseaux sociaux</h2>
                    <ul class="fr-btns-group">
                        <li>
                            <a class="fr-btn fr-btn--facebook" href="#" target="_blank" rel="noopener external">
                                Facebook
                            </a>
                        </li>
                        <li>
                            <a class="fr-btn fr-btn--twitter-x" href="#" target="_blank" rel="noopener external">
                                X (anciennement Twitter)
                            </a>
                        </li>
                        <li>
                            <a class="fr-btn fr-btn--instagram" href="#" target="_blank" rel="noopener external">
                                Instagram
                            </a>
                        </li>
                        <li>
                            <a class="fr-btn fr-btn--linkedin" href="#" target="_blank" rel="noopener external">
                                LinkedIn
                            </a>
                        </li>
                        <li>
                            <a class="fr-btn fr-btn--youtube" href="#" target="_blank" rel="noopener external">
                                YouTube
                            </a>
                        </li>
                    </ul>
                </div>
            </div>
        </div>
    </div>
</div>
```

### Newsletter Subscription
```html
<div class="fr-follow">
    <div class="fr-container">
        <div class="fr-grid-row">
            <div class="fr-col-12">
                <div class="fr-follow__newsletter">
                    <div>
                        <h2 class="fr-h5">Abonnez-vous à notre lettre d'information</h2>
                        <p class="fr-text--sm">Description de la newsletter.</p>
                    </div>
                    <div>
                        <button class="fr-btn" type="button">S'abonner</button>
                    </div>
                </div>
            </div>
        </div>
    </div>
</div>
```

### Newsletter with Input
```html
<div class="fr-follow__newsletter">
    <div>
        <h2 class="fr-h5">Abonnez-vous à notre lettre d'information</h2>
    </div>
    <div>
        <form action="/newsletter" method="post">
            <div class="fr-input-group">
                <label class="fr-label" for="newsletter-email">Email</label>
                <input class="fr-input" type="email" id="newsletter-email" name="email" required>
            </div>
            <button class="fr-btn" type="submit">S'abonner</button>
        </form>
    </div>
</div>
```

### Available Social Button Classes
```html
<a class="fr-btn fr-btn--facebook">Facebook</a>
<a class="fr-btn fr-btn--twitter-x">X</a>
<a class="fr-btn fr-btn--bluesky">Bluesky</a>
<a class="fr-btn fr-btn--instagram">Instagram</a>
<a class="fr-btn fr-btn--linkedin">LinkedIn</a>
<a class="fr-btn fr-btn--youtube">YouTube</a>
<a class="fr-btn fr-btn--tiktok">TikTok</a>
<a class="fr-btn fr-btn--snapchat">Snapchat</a>
<a class="fr-btn fr-btn--telegram">Telegram</a>
<a class="fr-btn fr-btn--mastodon">Mastodon</a>
<a class="fr-btn fr-btn--twitch">Twitch</a>
<a class="fr-btn fr-btn--vimeo">Vimeo</a>
<a class="fr-btn fr-btn--dailymotion">Dailymotion</a>
<a class="fr-btn fr-btn--github">GitHub</a>
```

---

## Summary (Sommaire)

**Classes:** `fr-summary`
**CSS deps:** core, summary
**JS required:** No

### Page Summary
```html
<nav class="fr-summary" role="navigation" aria-labelledby="summary-title">
    <h2 class="fr-summary__title" id="summary-title">Sommaire</h2>
    <ol>
        <li>
            <a class="fr-summary__link" href="#section-1">Section 1</a>
        </li>
        <li>
            <a class="fr-summary__link" href="#section-2">Section 2</a>
            <ol>
                <li>
                    <a class="fr-summary__link" href="#section-2-1">Section 2.1</a>
                </li>
                <li>
                    <a class="fr-summary__link" href="#section-2-2">Section 2.2</a>
                </li>
            </ol>
        </li>
        <li>
            <a class="fr-summary__link" href="#section-3">Section 3</a>
        </li>
    </ol>
</nav>
```

---

## Display (Theme Switcher)

**Classes:** `fr-display`
**CSS deps:** core, display, radio, modal
**JS required:** Yes

### Theme Switcher in Modal
```html
<dialog id="fr-theme-modal" class="fr-modal" aria-labelledby="fr-theme-modal-title">
    <div class="fr-container fr-container--fluid fr-container-md">
        <div class="fr-grid-row fr-grid-row--center">
            <div class="fr-col-12 fr-col-md-6 fr-col-lg-4">
                <div class="fr-modal__body">
                    <div class="fr-modal__header">
                        <button class="fr-btn--close fr-btn" aria-controls="fr-theme-modal">Fermer</button>
                    </div>
                    <div class="fr-modal__content">
                        <h1 id="fr-theme-modal-title" class="fr-modal__title">Paramètres d'affichage</h1>
                        <div id="fr-display" class="fr-display">
                            <fieldset class="fr-fieldset">
                                <legend class="fr-fieldset__legend fr-text--regular">
                                    Choisissez un thème pour personnaliser l'apparence du site.
                                </legend>
                                <div class="fr-fieldset__element">
                                    <div class="fr-radio-group fr-radio-rich">
                                        <input type="radio" id="fr-radios-theme-light" name="fr-radios-theme" value="light">
                                        <label class="fr-label" for="fr-radios-theme-light">Thème clair</label>
                                    </div>
                                </div>
                                <div class="fr-fieldset__element">
                                    <div class="fr-radio-group fr-radio-rich">
                                        <input type="radio" id="fr-radios-theme-dark" name="fr-radios-theme" value="dark">
                                        <label class="fr-label" for="fr-radios-theme-dark">Thème sombre</label>
                                    </div>
                                </div>
                                <div class="fr-fieldset__element">
                                    <div class="fr-radio-group fr-radio-rich">
                                        <input type="radio" id="fr-radios-theme-system" name="fr-radios-theme" value="system" checked>
                                        <label class="fr-label" for="fr-radios-theme-system">
                                            Système
                                            <span class="fr-hint-text">Utilise les paramètres système</span>
                                        </label>
                                    </div>
                                </div>
                            </fieldset>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </div>
</dialog>
```

### Theme Toggle Button (in Header)
```html
<button class="fr-btn fr-icon-theme-fill" aria-controls="fr-theme-modal" data-fr-opened="false">
    Paramètres d'affichage
</button>
```

---

## Logo

**Classes:** `fr-logo`
**CSS deps:** core
**JS required:** No

### République Française Logo
```html
<p class="fr-logo">
    République<br>Française
</p>
```

### Logo Sizes
```html
<!-- Small -->
<p class="fr-logo fr-logo--sm">République<br>Française</p>

<!-- Medium (default) -->
<p class="fr-logo">République<br>Française</p>

<!-- Large -->
<p class="fr-logo fr-logo--lg">République<br>Française</p>
```

---

## Pictograms

**Location:** `@gouvfr/dsfr/dist/artwork/pictograms/`

### Using Pictograms (SVG)
```html
<svg aria-hidden="true" class="fr-artwork" viewBox="0 0 80 80" width="80px" height="80px">
    <use class="fr-artwork-decorative" href="@gouvfr/dsfr/dist/artwork/pictograms/CATEGORY/NAME.svg#artwork-decorative"></use>
    <use class="fr-artwork-minor" href="@gouvfr/dsfr/dist/artwork/pictograms/CATEGORY/NAME.svg#artwork-minor"></use>
    <use class="fr-artwork-major" href="@gouvfr/dsfr/dist/artwork/pictograms/CATEGORY/NAME.svg#artwork-major"></use>
</svg>
```

### Pictogram Categories
| Category | Examples |
|----------|----------|
| `buildings` | city-hall, factory, hospital, school |
| `digital` | avatar, data-visualization, internet |
| `document` | document, contract, passport |
| `environment` | sun, moon, tree, leaf |
| `health` | health, vaccine, virus |
| `leisure` | book, community, culture |
| `map` | location, map |
| `system` | success, error, warning, information |
| `user` | human-cooperation, accessibility |

