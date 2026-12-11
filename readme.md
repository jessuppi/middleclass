# MiddleClass

MiddleClass is a lightweight, classless-first CSS framework for semantic static websites. It gives common HTML elements, navigation, forms, tables, and content structures clean, responsive defaults before any component classes are added.

The framework is distributed as one readable CSS file with no build step, package manager, preprocessor, or JavaScript dependency. A small public class API handles common layout and presentation choices that semantic markup cannot express by itself.

MiddleClass can be used for blogs, documentation, landing pages, small business websites, and other content-focused projects, but its primary audience is smaller sites deployed with services such as GitHub Pages or Cloudflare Pages. It works without customization, while projects that need their own design can load an optional `style.css` after `middleclass.css` to override variables, element styles, or public classes.

## Usage

Copy [`middleclass.css`](middleclass.css) into your project and link the local file from the document head:

```html
<link rel="stylesheet" href="/assets/middleclass.css">
```

Host the stylesheet with your project rather than linking to GitHub, a raw GitHub URL, or the demo site. MiddleClass has no official CDN yet; a supported option may be introduced later through a provider such as Cloudflare, but local hosting is the supported approach for now.

Pages can use semantic HTML alone or add MiddleClass's limited public classes for layout and presentation. This example uses a few of those optional classes:

```html
<!doctype html>
<html lang="en">
<head>
	<meta charset="utf-8">
	<meta name="viewport" content="width=device-width, initial-scale=1">
	<title>Example</title>
	<link rel="stylesheet" href="/assets/middleclass.css">
</head>
<body>
	<header>
		<div class="container header-bar">
			<a class="brand" href="/">Example</a>
			<nav aria-label="Primary navigation">
				<ul>
					<li><a href="/about/">About</a></li>
				</ul>
			</nav>
		</div>
	</header>

	<main>
		<div class="container reading-width">
			<h1>Hello, world.</h1>
			<p>MiddleClass handles the foundation while the document remains ordinary HTML.</p>
			<p class="cluster">
				<a class="button" href="/start/">Get started</a>
				<a class="button outline" href="/about/">Learn more</a>
			</p>
		</div>
	</main>

	<footer>
		<div class="container">
			<small>&copy; 2026 Example</small>
		</div>
	</footer>
</body>
</html>
```

The optional `.header-bar` layout arranges branding, navigation and an optional native search form using intrinsic wrapping rather than a header breakpoint. Combine it with `.container` for a constrained header. Use the optional `.nav-expanded` and `.nav-compact` classes to switch between visible navigation links and a native `.dropdown` at the shared `72rem` breakpoint. See [Navigation](docs/navigation.md#responsive-navigation) for the complete pattern.

Standard `header`-`main`-`footer` documents use a full-height vertical layout automatically. The main element fills unused space on short pages so the footer reaches the bottom of the current viewport, adapting to mobile browser toolbars through `100dvh` with a `100vh` fallback. Longer pages continue growing and scrolling normally. For a stable header-plus-hero layout, use the optional `.viewport-fold` class instead.

## Documentation

The [demo site](https://jessuppi.github.io/middleclass/) is the quickest way to see MiddleClass styles, public classes, forms, themes, and responsive behavior together. The documents below cover the framework's design, scope, supported API, customization options, and implementation details.

| Document | Description |
| --- | --- |
| [Scope](docs/scope.md) | Defines the framework's intended purpose and development goals, together with explicit boundaries around tooling, JavaScript, utility generation, fonts, icons, routing, and other application concerns. |
| [Architecture](docs/architecture.md) | Explains the classless-first model, built-in document layout, why the limited class layer exists, class admission rules, selector strategy, stylesheet organization, public API boundaries, browser expectations, and criteria for evaluating new features. |
| [Classes](docs/classes.md) | Serves as the canonical reference for every supported public class, including its purpose, expected markup, compatible variants, local variables, behavior, limitations, and usage examples. |
| [Navigation](docs/navigation.md) | Explains responsive navigation, the shared breakpoint, native disclosures, and CSS-only dropdown behavior. |
| [Customization](docs/customization.md) | Provides a practical guide to loading site styles, overriding global or scoped variables, changing typography, widths, spacing, colors, themes, component presentation, and testing the result. |
| [CSS variables](docs/variables.md) | Lists the documented customization variables, default values, expected value types, theme-aware color overrides, component-level variables, inheritance behavior, and guidance for extending the variable API. |
| [Spacing](docs/spacing.md) | Defines the vertical rhythm model, which elements own external spacing, how layout classes control internal gaps, how padded components trim their edges, and where intentional exceptions apply. |
| [Sizing and units](docs/sizing.md) | Explains where and why MiddleClass uses `rem`, `em`, `px`, unitless values, percentages, viewport-aware expressions, and responsive layout units throughout the stylesheet. |
| [Accessibility](docs/accessibility.md) | Describes the framework's accessibility baseline, the responsibilities that remain with site authors, component-specific considerations, and basic checks for semantics, focus, contrast, forms, and assistive technology. |
| [Browser Support](docs/browser-support.md) | Defines supported modern browsers, progressive enhancement expectations, accessibility considerations, and compatibility boundaries. |
| [Localization](docs/localization.md) | Explains language and right-to-left layout considerations and separates site-owned translations from the core CSS. |
| [SEO](docs/seo.md) | Distinguishes the core CSS framework from demo-only SEO metadata, documents site-author responsibilities, and explains sitemap and robots.txt choices on GitHub Pages. |
| [Branding](docs/branding.md) | Documents the logo, favicon, colors, SVG geometry, and consistent use of demo branding assets. |
| [Attribution](docs/attribution.md) | Explains licensing and attribution for the bundled Font Awesome chevron versus demo-only icons, including the role of `notices.md`. |
| [Troubleshooting](docs/troubleshooting.md) | Helps diagnose common integration problems with stylesheets, spacing, layouts, forms, and dropdowns. |
| [Testing](docs/testing.md) | Provides a manual regression checklist covering layout, forms, responsive behavior, themes, and accessibility. |
| [Releases](docs/releases.md) | Explains pre-1.0 compatibility, maintainer release checks, version updates, and how adopters should upgrade local CSS copies. |
| [Changelog](changelog.md) | Summarizes each release so sites can review framework changes before updating their local copy of `middleclass.css`. |
| [Agent instructions](agents.md) | Defines repository-specific guidance for coding assistants, including project boundaries, documentation, testing, and commit rules. |
