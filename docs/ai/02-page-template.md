# DSFR Page Template

## Minimal HTML Template

```html
<!DOCTYPE html>
<html lang="fr" data-fr-scheme="system">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1, shrink-to-fit=no">
    <meta name="format-detection" content="telephone=no,date=no,address=no,email=no,url=no">
    <meta name="theme-color" content="#000091">

    <!-- Favicons -->
    <link rel="apple-touch-icon" href="favicon/apple-touch-icon.png">
    <link rel="icon" href="favicon/favicon.svg" type="image/svg+xml">
    <link rel="shortcut icon" href="favicon/favicon.ico" type="image/x-icon">
    <link rel="manifest" href="favicon/manifest.webmanifest" crossorigin="use-credentials">

    <!-- CSS -->
    <link rel="stylesheet" href="dsfr.min.css">
    <link rel="stylesheet" href="utility/utility.min.css">

    <!-- Dark mode anti-flash script -->
    <script type="module">
        const e="system",t="dark",c="dark",o="data-fr-theme",a="data-fr-scheme",r=`:root[${o}], :root[${a}]`,m=()=>{document.documentElement.setAttribute(o,c),document.documentElement.style.colorScheme="dark"},n=()=>{window.matchMedia("(prefers-color-scheme: dark)").matches&&m()};(()=>{if(document.documentElement.matches(r)){const c=(()=>{try{return"localStorage"in window&&null!==window.localStorage}catch(e){return!1}})()?localStorage.getItem("scheme"):"",o=document.documentElement.getAttribute(a);switch(!0){case c===t:m();break;case c===e:n();break;case o===t:m();break;case o===e:n()}}})();
    </script>

    <title>Page Title - Site Name</title>
</head>
<body>
    <!-- Skip links -->
    <ul class="fr-skiplinks">
        <li>
            <a class="fr-link" href="#content">Skip to content</a>
        </li>
        <li>
            <a class="fr-link" href="#footer">Skip to footer</a>
        </li>
    </ul>

    <!-- Header -->
    <header role="banner" class="fr-header">
        <!-- See 05-navigation-components.md -->
    </header>

    <!-- Main content -->
    <main role="main" id="content">
        <div class="fr-container">
            <!-- Page content here -->
        </div>
    </main>

    <!-- Footer -->
    <footer role="contentinfo" id="footer" class="fr-footer">
        <!-- See 05-navigation-components.md -->
    </footer>

    <!-- JavaScript -->
    <script type="module" src="dsfr.module.min.js"></script>
    <script nomodule src="dsfr.nomodule.min.js"></script>
</body>
</html>
```

## Theme Modes

### data-fr-scheme Values
- `system` - Follow OS preference (default)
- `light` - Force light mode
- `dark` - Force dark mode

### National Mourning Mode
```html
<html lang="fr" data-fr-mourning>
```

## Page Layouts

### Content Page (Centered)
```html
<main role="main" id="content">
    <div class="fr-container">
        <div class="fr-grid-row fr-grid-row--center">
            <div class="fr-col-12 fr-col-md-10 fr-col-lg-8">
                <!-- Content max 8 columns on large screens -->
            </div>
        </div>
    </div>
</main>
```

### Page with Sidemenu
```html
<main role="main" id="content">
    <div class="fr-container">
        <div class="fr-grid-row">
            <div class="fr-col-12 fr-col-md-4 fr-col-lg-3">
                <nav class="fr-sidemenu">
                    <!-- Sidemenu -->
                </nav>
            </div>
            <div class="fr-col-12 fr-col-md-8 fr-col-lg-9">
                <!-- Main content -->
            </div>
        </div>
    </div>
</main>
```

### Full-Width Section
```html
<section class="fr-py-8w" style="background-color: var(--background-alt-grey);">
    <div class="fr-container">
        <!-- Content -->
    </div>
</section>
```
