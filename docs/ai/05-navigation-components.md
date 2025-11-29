# DSFR Navigation Components

## Header

**Classes:** `fr-header`
**CSS deps:** core, logo, header, button, link, modal, navigation, search
**JS required:** Yes

### Minimal Header
```html
<header role="banner" class="fr-header">
    <div class="fr-header__body">
        <div class="fr-container">
            <div class="fr-header__body-row">
                <div class="fr-header__brand fr-enlarge-link">
                    <div class="fr-header__brand-top">
                        <div class="fr-header__logo">
                            <p class="fr-logo">
                                République
                                <br>Française
                            </p>
                        </div>
                    </div>
                    <div class="fr-header__service">
                        <a href="/" title="Home - Site Name - Republic of France">
                            <p class="fr-header__service-title">Site Name</p>
                        </a>
                        <p class="fr-header__service-tagline">Site tagline</p>
                    </div>
                </div>
            </div>
        </div>
    </div>
</header>
```

### Header with Navigation
```html
<header role="banner" class="fr-header">
    <div class="fr-header__body">
        <div class="fr-container">
            <div class="fr-header__body-row">
                <div class="fr-header__brand fr-enlarge-link">
                    <div class="fr-header__brand-top">
                        <div class="fr-header__logo">
                            <p class="fr-logo">République<br>Française</p>
                        </div>
                        <div class="fr-header__navbar">
                            <button class="fr-btn--menu fr-btn" data-fr-opened="false" aria-controls="modal-menu" aria-haspopup="menu" title="Menu">
                                Menu
                            </button>
                        </div>
                    </div>
                    <div class="fr-header__service">
                        <a href="/" title="Home - Site Name">
                            <p class="fr-header__service-title">Site Name</p>
                        </a>
                    </div>
                </div>
            </div>
        </div>
    </div>
    <!-- Navigation modal (mobile) -->
    <div class="fr-header__menu fr-modal" id="modal-menu" aria-labelledby="modal-menu-title">
        <div class="fr-container">
            <button class="fr-btn--close fr-btn" aria-controls="modal-menu" title="Close">Close</button>
            <div class="fr-header__menu-links"></div>
            <nav class="fr-nav" role="navigation" aria-label="Main menu">
                <ul class="fr-nav__list">
                    <li class="fr-nav__item">
                        <a class="fr-nav__link" href="#" aria-current="page">Current page</a>
                    </li>
                    <li class="fr-nav__item">
                        <a class="fr-nav__link" href="#">Page 2</a>
                    </li>
                    <li class="fr-nav__item">
                        <a class="fr-nav__link" href="#">Page 3</a>
                    </li>
                </ul>
            </nav>
        </div>
    </div>
</header>
```

### Header with Search
```html
<header role="banner" class="fr-header">
    <div class="fr-header__body">
        <div class="fr-container">
            <div class="fr-header__body-row">
                <div class="fr-header__brand fr-enlarge-link">
                    <!-- Brand content -->
                    <div class="fr-header__navbar">
                        <button class="fr-btn--search fr-btn" data-fr-opened="false" aria-controls="modal-search" title="Search">
                            Search
                        </button>
                        <button class="fr-btn--menu fr-btn" data-fr-opened="false" aria-controls="modal-menu" title="Menu">
                            Menu
                        </button>
                    </div>
                </div>
                <div class="fr-header__tools">
                    <div class="fr-header__search fr-modal" id="modal-search">
                        <div class="fr-container fr-container-lg--fluid">
                            <button class="fr-btn--close fr-btn" aria-controls="modal-search" title="Close">Close</button>
                            <div class="fr-search-bar" role="search">
                                <label class="fr-label" for="search-input">Search</label>
                                <input class="fr-input" type="search" id="search-input" placeholder="Search">
                                <button class="fr-btn" title="Search">Search</button>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </div>
</header>
```

### Header with Quick Links
```html
<div class="fr-header__tools">
    <div class="fr-header__tools-links">
        <ul class="fr-btns-group">
            <li>
                <a class="fr-btn fr-icon-account-line" href="/account">My account</a>
            </li>
            <li>
                <a class="fr-btn fr-icon-logout-box-line" href="/logout">Logout</a>
            </li>
        </ul>
    </div>
</div>
```

### Header with Operator Logo
```html
<div class="fr-header__brand-top">
    <div class="fr-header__logo">
        <p class="fr-logo">République<br>Française</p>
    </div>
    <div class="fr-header__operator">
        <img src="operator-logo.svg" alt="Operator name" style="max-width: 10rem;">
    </div>
</div>
```

---

## Footer

**Classes:** `fr-footer`
**CSS deps:** core, logo, footer, link
**JS required:** No

### Minimal Footer
```html
<footer role="contentinfo" class="fr-footer" id="footer">
    <div class="fr-container">
        <div class="fr-footer__body">
            <div class="fr-footer__brand fr-enlarge-link">
                <a href="/" title="Home - Site Name">
                    <p class="fr-logo">République<br>Française</p>
                </a>
            </div>
            <div class="fr-footer__content">
                <ul class="fr-footer__content-list">
                    <li class="fr-footer__content-item">
                        <a class="fr-footer__content-link" target="_blank" rel="noopener external" href="https://info.gouv.fr">info.gouv.fr</a>
                    </li>
                    <li class="fr-footer__content-item">
                        <a class="fr-footer__content-link" target="_blank" rel="noopener external" href="https://service-public.fr">service-public.fr</a>
                    </li>
                    <li class="fr-footer__content-item">
                        <a class="fr-footer__content-link" target="_blank" rel="noopener external" href="https://legifrance.gouv.fr">legifrance.gouv.fr</a>
                    </li>
                    <li class="fr-footer__content-item">
                        <a class="fr-footer__content-link" target="_blank" rel="noopener external" href="https://data.gouv.fr">data.gouv.fr</a>
                    </li>
                </ul>
            </div>
        </div>
        <div class="fr-footer__bottom">
            <ul class="fr-footer__bottom-list">
                <li class="fr-footer__bottom-item">
                    <a class="fr-footer__bottom-link" href="#">Sitemap</a>
                </li>
                <li class="fr-footer__bottom-item">
                    <a class="fr-footer__bottom-link" href="#">Accessibility: partially compliant</a>
                </li>
                <li class="fr-footer__bottom-item">
                    <a class="fr-footer__bottom-link" href="#">Legal notices</a>
                </li>
                <li class="fr-footer__bottom-item">
                    <a class="fr-footer__bottom-link" href="#">Personal data</a>
                </li>
                <li class="fr-footer__bottom-item">
                    <a class="fr-footer__bottom-link" href="#">Cookie management</a>
                </li>
            </ul>
            <div class="fr-footer__bottom-copy">
                <p>Unless otherwise stated, all content on this site is under
                    <a href="https://github.com/etalab/licence-ouverte/blob/master/LO.md" target="_blank" rel="noopener external">etalab-2.0 license</a>
                </p>
            </div>
        </div>
    </div>
</footer>
```

### Footer with Top Navigation
```html
<footer class="fr-footer" id="footer">
    <div class="fr-footer__top">
        <div class="fr-container">
            <div class="fr-grid-row fr-grid-row--start fr-grid-row--gutters">
                <div class="fr-col-12 fr-col-sm-3 fr-col-md-2">
                    <h3 class="fr-footer__top-cat">Category 1</h3>
                    <ul class="fr-footer__top-list">
                        <li><a class="fr-footer__top-link" href="#">Link 1</a></li>
                        <li><a class="fr-footer__top-link" href="#">Link 2</a></li>
                    </ul>
                </div>
                <div class="fr-col-12 fr-col-sm-3 fr-col-md-2">
                    <h3 class="fr-footer__top-cat">Category 2</h3>
                    <ul class="fr-footer__top-list">
                        <li><a class="fr-footer__top-link" href="#">Link 3</a></li>
                        <li><a class="fr-footer__top-link" href="#">Link 4</a></li>
                    </ul>
                </div>
            </div>
        </div>
    </div>
    <div class="fr-container">
        <!-- Body and bottom -->
    </div>
</footer>
```

### Footer with Partners
```html
<div class="fr-footer__partners">
    <h2 class="fr-footer__partners-title">Our partners</h2>
    <div class="fr-footer__partners-logos">
        <div class="fr-footer__partners-main">
            <a href="#">
                <img class="fr-footer__logo" src="partner-main.svg" alt="Main Partner" style="height: 5.625rem;">
            </a>
        </div>
        <div class="fr-footer__partners-sub">
            <ul>
                <li>
                    <a href="#">
                        <img class="fr-footer__logo" src="partner1.svg" alt="Partner 1" style="height: 5.625rem;">
                    </a>
                </li>
                <li>
                    <a href="#">
                        <img class="fr-footer__logo" src="partner2.svg" alt="Partner 2" style="height: 5.625rem;">
                    </a>
                </li>
            </ul>
        </div>
    </div>
</div>
```

---

## Navigation (Main Nav)

**Classes:** `fr-nav`
**CSS deps:** core, navigation
**JS required:** Yes

### Basic Navigation
```html
<nav class="fr-nav" role="navigation" aria-label="Main menu">
    <ul class="fr-nav__list">
        <li class="fr-nav__item">
            <a class="fr-nav__link" href="#" aria-current="page">Current page</a>
        </li>
        <li class="fr-nav__item">
            <a class="fr-nav__link" href="#">Page 2</a>
        </li>
        <li class="fr-nav__item">
            <a class="fr-nav__link" href="#">Page 3</a>
        </li>
    </ul>
</nav>
```

### Navigation with Dropdown
```html
<nav class="fr-nav" role="navigation" aria-label="Main menu">
    <ul class="fr-nav__list">
        <li class="fr-nav__item">
            <button class="fr-nav__btn" aria-expanded="false" aria-controls="nav-dropdown-1">
                Section 1
            </button>
            <div class="fr-collapse fr-menu" id="nav-dropdown-1">
                <ul class="fr-menu__list">
                    <li>
                        <a class="fr-nav__link" href="#">Sub-item 1</a>
                    </li>
                    <li>
                        <a class="fr-nav__link" href="#">Sub-item 2</a>
                    </li>
                </ul>
            </div>
        </li>
        <li class="fr-nav__item">
            <a class="fr-nav__link" href="#">Direct link</a>
        </li>
    </ul>
</nav>
```

### Mega Menu
```html
<li class="fr-nav__item">
    <button class="fr-nav__btn" aria-expanded="false" aria-controls="mega-menu-1">
        Mega menu
    </button>
    <div class="fr-collapse fr-mega-menu" id="mega-menu-1">
        <div class="fr-container fr-container--fluid fr-container-lg">
            <button class="fr-btn--close fr-btn" aria-controls="mega-menu-1">Close</button>
            <div class="fr-grid-row fr-grid-row--gutters">
                <div class="fr-col-12 fr-col-lg-8 fr-col-offset-lg-4--right">
                    <div class="fr-mega-menu__leader">
                        <h4 class="fr-h4 fr-mb-2v">Title</h4>
                        <p class="fr-hidden fr-displayed-lg">Description</p>
                        <a class="fr-link fr-icon-arrow-right-line fr-link--icon-right" href="#">View all</a>
                    </div>
                </div>
                <div class="fr-col-12 fr-col-lg-3">
                    <h5 class="fr-mega-menu__category">Category</h5>
                    <ul class="fr-mega-menu__list">
                        <li><a class="fr-nav__link" href="#">Link 1</a></li>
                        <li><a class="fr-nav__link" href="#">Link 2</a></li>
                    </ul>
                </div>
            </div>
        </div>
    </div>
</li>
```

---

## Breadcrumb

**Classes:** `fr-breadcrumb`
**CSS deps:** core, breadcrumb
**JS required:** Yes (for mobile collapse)

### Basic Breadcrumb
```html
<nav role="navigation" class="fr-breadcrumb" aria-label="you are here:">
    <button class="fr-breadcrumb__button" aria-expanded="false" aria-controls="breadcrumb-1">
        Show breadcrumb
    </button>
    <div class="fr-collapse" id="breadcrumb-1">
        <ol class="fr-breadcrumb__list">
            <li>
                <a class="fr-breadcrumb__link" href="/">Home</a>
            </li>
            <li>
                <a class="fr-breadcrumb__link" href="/section/">Section</a>
            </li>
            <li>
                <a class="fr-breadcrumb__link" href="/section/subsection/">Subsection</a>
            </li>
            <li>
                <a class="fr-breadcrumb__link" aria-current="page">Current page</a>
            </li>
        </ol>
    </div>
</nav>
```

---

## Sidemenu

**Classes:** `fr-sidemenu`
**CSS deps:** core, sidemenu
**JS required:** Yes

### Basic Sidemenu
```html
<nav class="fr-sidemenu" aria-labelledby="sidemenu-title">
    <div class="fr-sidemenu__inner">
        <button class="fr-sidemenu__btn" aria-controls="sidemenu-wrapper" aria-expanded="false">
            In this section
        </button>
        <div class="fr-collapse" id="sidemenu-wrapper">
            <div class="fr-sidemenu__title" id="sidemenu-title">Section title</div>
            <ul class="fr-sidemenu__list">
                <li class="fr-sidemenu__item fr-sidemenu__item--active">
                    <a class="fr-sidemenu__link" href="#" aria-current="page">Current page</a>
                </li>
                <li class="fr-sidemenu__item">
                    <a class="fr-sidemenu__link" href="#">Page 2</a>
                </li>
                <li class="fr-sidemenu__item">
                    <a class="fr-sidemenu__link" href="#">Page 3</a>
                </li>
            </ul>
        </div>
    </div>
</nav>
```

### Sidemenu with Subsections
```html
<ul class="fr-sidemenu__list">
    <li class="fr-sidemenu__item">
        <button class="fr-sidemenu__btn" aria-expanded="false" aria-controls="sidemenu-sub-1">
            Section with children
        </button>
        <div class="fr-collapse" id="sidemenu-sub-1">
            <ul class="fr-sidemenu__list">
                <li class="fr-sidemenu__item">
                    <a class="fr-sidemenu__link" href="#">Sub-page 1</a>
                </li>
                <li class="fr-sidemenu__item">
                    <a class="fr-sidemenu__link" href="#">Sub-page 2</a>
                </li>
            </ul>
        </div>
    </li>
</ul>
```

### Sticky Sidemenu
```html
<nav class="fr-sidemenu fr-sidemenu--sticky" aria-labelledby="sidemenu-title">
    <!-- Content -->
</nav>

<!-- Full height sticky -->
<nav class="fr-sidemenu fr-sidemenu--sticky-full-height" aria-labelledby="sidemenu-title">
    <!-- Content -->
</nav>
```

### Right-aligned Sidemenu
```html
<nav class="fr-sidemenu fr-sidemenu--right" aria-labelledby="sidemenu-title">
    <!-- Content -->
</nav>
```

---

## Skip Links

**Classes:** `fr-skiplinks`
**CSS deps:** core
**JS required:** No

```html
<ul class="fr-skiplinks">
    <li>
        <a class="fr-link" href="#content">Skip to content</a>
    </li>
    <li>
        <a class="fr-link" href="#header-navigation">Skip to menu</a>
    </li>
    <li>
        <a class="fr-link" href="#footer">Skip to footer</a>
    </li>
</ul>
```

---

## Translate (Language Selector)

**Classes:** `fr-translate`
**CSS deps:** core, translate
**JS required:** Yes

```html
<nav role="navigation" class="fr-translate fr-nav">
    <div class="fr-nav__item">
        <button class="fr-translate__btn fr-btn fr-btn--tertiary" aria-controls="translate-menu" aria-expanded="false" title="Select language">
            FR
            <span class="fr-hidden-lg">- Français</span>
        </button>
        <div class="fr-collapse fr-translate__menu fr-menu" id="translate-menu">
            <ul class="fr-menu__list">
                <li>
                    <a class="fr-translate__language fr-nav__link" href="#" hreflang="fr" lang="fr" aria-current="true">
                        <span class="fr-translate__language">FR - Français</span>
                    </a>
                </li>
                <li>
                    <a class="fr-translate__language fr-nav__link" href="#" hreflang="en" lang="en">
                        <span class="fr-translate__language">EN - English</span>
                    </a>
                </li>
                <li>
                    <a class="fr-translate__language fr-nav__link" href="#" hreflang="de" lang="de">
                        <span class="fr-translate__language">DE - Deutsch</span>
                    </a>
                </li>
            </ul>
        </div>
    </div>
</nav>
```

---

## Search Bar

**Classes:** `fr-search-bar`
**CSS deps:** core, search, input, button
**JS required:** No

### Basic Search
```html
<div class="fr-search-bar" role="search">
    <label class="fr-label" for="search-input">Search</label>
    <input class="fr-input" type="search" id="search-input" placeholder="Search">
    <button class="fr-btn" title="Search">Search</button>
</div>
```

### Large Search
```html
<div class="fr-search-bar fr-search-bar--lg" role="search">
    <label class="fr-label" for="search-lg">Search</label>
    <input class="fr-input" type="search" id="search-lg" placeholder="Search">
    <button class="fr-btn" title="Search">Search</button>
</div>
```
