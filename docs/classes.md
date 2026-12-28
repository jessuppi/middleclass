# Classes

MiddleClass is classless-first, but it provides a small public class API for layout and presentation choices that semantic HTML cannot express by itself.

This file is the canonical reference for every supported public class. Class names not listed here should be treated as site-specific rather than part of MiddleClass's public API.

## Public Class Overview

MiddleClass intentionally keeps its public class API small:

- Layout: `.container`, `.reading-width`, `.viewport-fold`, `.center-vertical`, `.stack`, `.cluster`, `.columns`, `.push-end`, and `.header-bar`
- Typography: `.brand` and `.eyebrow`
- Buttons, variants and icon links: `.button`, `.secondary`, `.outline`, `.icon-link`, and `.floating-button`
- Content components: `.card`, `.notice`, `.success`, `.warning`, `.danger`, `.dropdown`, `.dropdown-start`, `.dropup`, and `.floating-panel`
- Supporting behavior: `.table-wrap`, `.muted`, `.screen-reader-text`, `.skip-link`, `.nav-expanded`, and `.nav-compact`

Semantic element defaults remain the foundation of the framework, and site-specific presentation should remain in the site's own stylesheet.

## Layout

Layout classes control internal arrangement and remain externally marginless by default. The parent containing a layout class should provide any vertical spacing before or after it.

### `.container`

Centers content within the site width and responsive page gutters.

```html
<div class="container">
	...
</div>
```

The maximum width is controlled by `--mc-content-width`, and the side gutters are controlled by `--mc-gutter`.

### `.reading-width`

Limits long-form content to a comfortable maximum width controlled by `--mc-reading-width`, without imposing horizontal alignment or additional gutters.

For a reading-width section within an existing container:

```html
<article class="reading-width">
	...
</article>
```

For a centered reading-width page with responsive side gutters:

```html
<article class="container reading-width">
	...
</article>
```

For a centered page using the standard content width:

```html
<article class="container">
	...
</article>
```

Prefer applying both classes to the same element when creating a narrow page layout, rather than nesting containers and introducing additional gutters.

The separation of width constraints and horizontal alignment is intentional. This allows reading-width content to remain aligned with surrounding headings, grids, and other elements without requiring site-specific overrides.

### `.viewport-fold`

Creates a vertical layout with a minimum height equal to the small viewport, so its height stays stable when mobile browser toolbars expand or collapse. The last direct child grows to fill unused space, making this useful for a navigation header followed by a hero.

```html
<header class="viewport-fold">
	<nav aria-label="Primary navigation">...</nav>
	<section>
		<h1>Welcome</h1>
		<p>Homepage introduction.</p>
	</section>
</header>
<main>...</main>
```

The navigation keeps its natural height, and the final direct child fills the remaining space. `min-height: 100svh` is used with a `100vh` fallback; content can make the fold taller than one viewport. The class does not center or style the hero by itself, and it does not change the default page-wide `body` layout. Keep the expanding region last and as a direct child; combine it with `.center-vertical` for optional vertical centering, and provide padding separately.

Use this stable layout when a full initial screen is more important than expanding as the browser's interface hides during scrolling. Unlike `100dvh`, `100svh` does not respond to those browser toolbar changes.

When integrating a viewport fold into a site:

- Keep the hero as the last direct child of the fold. Let the preceding navigation or header retain its natural height rather than subtracting a fixed header height from the viewport or assigning a separate viewport height to the hero.
- Allow the fold to extend beyond one screen when content wraps or grows on short screens, at increased text sizes, or under browser zoom. Avoid fixed or maximum heights that clip content or introduce unnecessary internal scrolling.
- Set hero alignment, padding, and other presentation in the site's own stylesheet.
- A sticky header nested inside the fold is constrained by its containing block and may stop sticking when the fold scrolls out of view. If navigation must remain sticky throughout the document, design the surrounding page layout accordingly.

### `.center-vertical`

Centers a container's children vertically within its available height using a column flex layout. Horizontal alignment is unchanged. The class does not set a height, padding, or external margins, so it is useful on a growing region inside `.viewport-fold` or on any container with available height.

```html
<header class="viewport-fold">
	<nav aria-label="Primary navigation">...</nav>
	<section class="center-vertical">
		<div class="container">
			<h1>Welcome</h1>
			<p>Homepage introduction.</p>
		</div>
	</section>
</header>
```

Allow adequate vertical padding when needed, especially for short screens and zoomed text. The class does not center horizontally; combine it with a width utility such as `.container` on a child to control horizontal positioning.

### `.stack`

Arranges direct children vertically with consistent spacing.

```html
<div class="stack">
	<section>...</section>
	<section>...</section>
</div>
```

MiddleClass removes the direct children's outer block margins so the stack gap is the single source of spacing between them. Content inside each child keeps its normal document rhythm.

Override the spacing for one stack with `--mc-stack-space`:

```html
<div class="stack" style="--mc-stack-space: 2rem;">
	...
</div>
```

### `.cluster`

Arranges related items in a wrapping horizontal row with centered cross-axis alignment.

```html
<div class="cluster">
	<a class="button" href="/download/">Download</a>
	<a class="button outline" href="/docs/">Documentation</a>
</div>
```

`.cluster` controls only the arrangement of its children and intentionally adds no outer margin. When a cluster should participate in normal document rhythm, apply the class to an appropriate semantic element:

```html
<p class="cluster">
	<a class="button" href="/download/">Download</a>
	<a class="button outline" href="/docs/">Documentation</a>
</p>
```

Here the paragraph keeps its normal bottom margin while `.cluster` controls the links' internal arrangement. Use a structural wrapper such as `<div>` when the group should remain marginless, or place larger groups inside a parent layout such as `.stack`.

Override the spacing for one cluster with `--mc-cluster-space`.

Items retain their natural sizes and wrap as space becomes limited, without automatic button expansion at a viewport breakpoint. Sites that need buttons to grow or fill a row can opt into that behavior in their own stylesheet.

### `.columns`

Creates responsive equal-width columns that collapse naturally when space becomes limited.

```html
<div class="columns">
	<article class="card">...</article>
	<article class="card">...</article>
</div>
```

Override the spacing for one column group with `--mc-columns-space`.

### `.push-end`

Moves one item to the inline end of a horizontal flex layout when free space is available.

```html
<nav aria-label="Primary navigation">
	<ul>
		<li><a href="/">Home</a></li>
		<li class="push-end"><a href="/account/">Account</a></li>
	</ul>
</nav>
```

The inline end is the right side in left-to-right documents and the left side in right-to-left documents. The class has no useful pushing effect unless the parent is a horizontal flex container.

### `.header-bar`

Arranges a site header's brand, optional search form and primary navigation in a wrapping row.

```html
<header>
	<div class="header-bar">
		<a class="brand" href="/">Example</a>
		<nav aria-label="Primary navigation">
			<ul>
				<li><a href="/about/">About</a></li>
				<li><a href="/contact/">Contact</a></li>
			</ul>
		</nav>
	</div>
</header>
```

The bar is full width within `--mc-gutter` by default. Combine it with `.container` for a constrained header. It uses `--mc-space-3` gaps and `--mc-space-4` block padding, keeps controls vertically centered, and aligns navigation toward the logical inline end. Direct children and navigation links may wrap as space becomes limited. Brand links and direct navigation links have a minimum height of `2.75rem`.

A direct `form[role="search"]` with a labeled search input and submit button can share available space and wrap when needed. Sites supply the search destination and logo dimensions.

Use ordinary links, a native `.dropdown`, or a combination. The class itself does not switch navigation presentation or impose a breakpoint. For an opt-in responsive navigation switch, use `.nav-expanded` and `.nav-compact` on navigation list items. Colors, sticky positioning and hero overlays remain site-specific.

## Typography

### `.brand`

Styles a site or product name as prominent navigation text without making it a document heading.

```html
<nav aria-label="Primary navigation">
	<ul>
		<li><a class="brand" href="/">Example</a></li>
		<li><a href="/about/">About</a></li>
	</ul>
</nav>
```

Use a link when selecting the brand should return to the home page. The class may also be applied to an appropriate text element when the brand is not a link. It changes typography only and does not create navigation or heading semantics.

### `.eyebrow`

Styles compact contextual text above a heading with a muted color, small uppercase lettering, bold weight, letter spacing, and generous separation from the heading.

```html
<p class="eyebrow">Lightweight CSS framework</p>
<h1>Pragmatic CSS for clean static websites</h1>
```

Use concise wording that communicates a category, product type, or section context rather than decorative filler. The class changes presentation only, so use an element that remains appropriate for the content, usually a paragraph.

## Buttons and Variants

### `.button`

Gives a link the same button presentation as native buttons and button-type inputs.

```html
<a class="button" href="/download/">Download</a>
```

Use native `<button>` elements for actions and `.button` links for navigation. Direct SVG children receive consistent spacing and are normalized to `1em`; MiddleClass does not provide a general-purpose icon library.

### `.secondary`

Applies the secondary button color treatment.

```html
<button class="secondary" type="button">Cancel</button>
<a class="button secondary" href="/other/">Other option</a>
```

Supported on native buttons, `.button` links, and button-type inputs.

### `.outline`

Uses a transparent button background with an accent border and text.

```html
<a class="button outline" href="/learn/">Learn more</a>
```

It may be combined with `.secondary`:

```html
<a class="button secondary outline" href="/source/">View source</a>
```

The combined treatment uses neutral text and border colors with a subtle neutral hover surface. Both variants are supported on native buttons, `.button` links, and button-type inputs.

### `.icon-link`

Provides a centered, comfortably sized target for an icon-only link without applying button styling. The minimum inline and block sizes are `2.75rem`, and direct `img` and `svg` children are sized to `1.25rem` square.

```html
<div class="cluster">
	<a class="icon-link" href="/source/" aria-label="Source code">
		<img src="source.svg" alt="">
	</a>
	<a class="icon-link" href="/documentation/" aria-label="Documentation">
		<svg aria-hidden="true" focusable="false" viewBox="0 0 24 24">...</svg>
	</a>
</div>
```

Use a meaningful accessible name for each link. The class controls the target and icon dimensions, not the artwork, colors, or group arrangement. Use semantic navigation or `.cluster` for groups of links. Use native buttons for actions, and `.button` for links requiring button presentation. Icon artwork and theme-appropriate contrast remain the site's responsibility.

### `.floating-button`

Positions a native button or button-style link at the logical bottom inline-end corner of the viewport, using responsive gutters that account for mobile safe areas. It adds a pill shape, a shadow and a minimum inline target of `2.75rem`, retaining ordinary button colors, height, focus, icons and the optional `.secondary` and `.outline` variants.

```html
<a class="button floating-button" href="/contact/">Contact us</a>
```

Use a native button for an action and a `.button` link for navigation. Place the control outside transformed or clipped ancestors, preferably near the document end, and ensure that it does not obscure important page content or other fixed controls. Prefer a solid button when it floats over unpredictable page backgrounds; transparent outline variants require sufficient contrast against the underlying content. The class provides placement, not interaction or a chat widget.

## Content Components

### `.card`

Creates a contained surface with padding, a border, and rounded corners.

```html
<article class="card">
	<h2>Card title</h2>
	<p>Card content.</p>
</article>
```

The first and last children have their outer vertical margins normalized so the card spacing remains predictable.

### `.notice`

Creates a highlighted message with a leading accent border.

```html
<aside class="notice">
	<p><strong>Note:</strong> This is useful contextual information.</p>
</aside>
```

Combine it with `.success`, `.warning`, or `.danger` when the status is meaningful.

### `.success`

Changes the accent of a `.notice` to the success color.

```html
<div class="notice success">Saved successfully.</div>
```

This class changes presentation only. The content must still communicate the successful state in words.

### `.warning`

Changes the accent of a `.notice` to the warning color.

```html
<div class="notice warning">Review these settings before continuing.</div>
```

This class changes presentation only. Do not rely on color alone.

### `.danger`

Changes the accent of a `.notice` to the danger color.

```html
<div class="notice danger">The operation could not be completed.</div>
```

This class changes presentation only. Do not rely on color alone.

### `.dropdown`

Turns a native `<details>` element into an overlaid link menu. Unclassed `<details>` elements remain block-style disclosures for expandable content.

```html
<details class="dropdown">
	<summary>Products</summary>
	<ul>
		<li><a href="/products/one/">Product One</a></li>
		<li><a href="/products/two/">Product Two</a></li>
	</ul>
</details>
```

The supported structure is a direct `<summary>` followed by a direct `<ul>`. By default, the panel opens below the trigger and its inline-end edge aligns with the trigger's inline-end edge. The open list overlays nearby content instead of shifting the layout, while opening and closing remain native `<details>` behavior.

The trigger uses a bundled Font Awesome chevron by default. A site can replace it globally or within a particular subtree by overriding `--mc-dropdown-chevron` with another mask-compatible image:

```css
:root {
	--mc-dropdown-chevron: url("data:image/svg+xml,...");
}
```

MiddleClass owns the chevron's size, color, alignment, direction, and rotation. See [CSS variables](variables.md) for the complete override guidance.

The panel scrolls when its content exceeds half the viewport height (with a 3rem floor and a dynamic viewport-height enhancement). Links have a minimum height of `2.75rem`. Ordinary links use inset focus outlines; links with `.button` retain normal button styling and the standard external focus outline. The height limit does not measure the panel's available placement space.

The links remain ordinary links. Do not add application-style `menu` or `menuitem` roles. When open, a pointer click outside the panel closes the disclosure through an invisible viewport layer owned by the native `<summary>`; no JavaScript is required.

The outside-click dismissal pattern is adapted from Pico CSS; see [Third-party notices](../notices.md) for the source credit and MIT license.

### `.dropdown-start`

Changes a `.dropdown` panel from inline-end alignment to inline-start alignment. On a left-to-right page, this aligns the panel's left edge with the trigger's left edge. On a right-to-left page, it aligns their right edges.

```html
<details class="dropdown dropdown-start">
	<summary>Products</summary>
	<ul>
		<li><a href="/products/one/">Product One</a></li>
		<li><a href="/products/two/">Product Two</a></li>
	</ul>
</details>
```

Use this modifier when the trigger is near the inline-start side of its container. It has no supported standalone behavior without `.dropdown`.

### `.dropup`

Makes a `.dropdown` panel open above its trigger instead of below it. The chevron also points upward while closed and downward while open.

```html
<details class="dropdown dropup">
	<summary>Products</summary>
	<ul>
		<li><a href="/products/one/">Product One</a></li>
		<li><a href="/products/two/">Product Two</a></li>
	</ul>
</details>
```

Use this modifier where space below the trigger is limited. It does not detect viewport space automatically and has no supported standalone behavior without `.dropdown`.

The alignment and direction modifiers may be combined:

```html
<details class="dropdown dropdown-start dropup">
	<summary>Products</summary>
	<ul>
		<li><a href="/products/one/">Product One</a></li>
		<li><a href="/products/two/">Product Two</a></li>
	</ul>
</details>
```

### Native popovers

The native `popover` attribute provides a browser-controlled overlay without a required class. Open popovers retain the browser's default positioning (normally centered) and receive theme colors, padding, a border, rounded corners and a shadow. They size to content up to `32rem`, remain within the viewport with safe-area-aware gutters, and scroll internally when content is taller than the available height.

Use `popover="auto"` for light dismissal and `popovertarget` on a native button. Provide an explicit close button and a meaningful accessible name for a dialog-like panel. The HTML attribute does not imply a dialog role by itself. For a dialog-like panel that can cover its trigger, use native `autofocus` on a meaningful element inside the panel so focus moves to visible content on opening.

In browsers supporting native popovers, the closed state remains hidden even when display-setting classes such as `.stack` and `.columns` are applied to the popover. Open popovers can use these layouts or contain them normally. Custom display overrides must preserve the closed state.

### `.floating-panel`

Places an open native popover at the logical bottom inline-end viewport corner instead of the center. The default inline size is `24rem`, constrained by the same responsive maximum dimensions as other popovers. It can be opened by any compatible native popover trigger, including `.floating-button`, and occupies the launcher's corner while open.

```html
<button type="button" class="floating-button" popovertarget="contact">
	Contact us
</button>
<div id="contact" class="floating-panel" popover="auto"
     role="dialog" aria-labelledby="contact-title">
	<h2 id="contact-title" tabindex="-1" autofocus>Contact us</h2>
	<p>How can we help?</p>
	<button type="button" class="secondary"
	        popovertarget="contact" popovertargetaction="hide">Close</button>
</div>
```

This class provides positioning only and requires the native popover attribute. It does not trap keyboard focus, implement modal behavior, submit forms, or manage overlapping floating widgets. Keep essential content accessible through ordinary site navigation as a fallback. See [Accessibility](accessibility.md#floating-buttons-and-popovers) and [Browser Support](browser-support.md).

## Supporting Behavior

### `.nav-expanded`

Displays a direct list item of `nav > ul` at viewport widths of `72rem` and above and hides it below that threshold. Apply it to each item that should appear in the expanded navigation.

### `.nav-compact`

Hides a direct list item of `nav > ul` at viewport widths of `72rem` and above. Below that threshold it retains ordinary list-item behavior. Use it for the corresponding native dropdown.

Use both classes together so all destinations remain accessible at every width. Unmarked items remain visible at all widths. See [Navigation](navigation.md#responsive-navigation) for complete markup and accessibility guidance.


### `.table-wrap`

Allows a wide table to scroll horizontally without forcing the entire page to overflow.

```html
<div class="table-wrap">
	<table>
		...
	</table>
</div>
```

Use the class on a wrapper around the table, not on the table itself.

### `.muted`

Applies the secondary text color.

```html
<p class="muted">Supporting information</p>
```

Muted text should remain readable and should not be used for information that needs strong emphasis.

### `.screen-reader-text`

Visually hides text while keeping it available to assistive technology.

```html
<a href="/search/">
	<svg aria-hidden="true" focusable="false" viewBox="0 0 24 24">...</svg>
	<span class="screen-reader-text">Open search</span>
</a>
```

Use this class for concise accessible labels or supporting text that genuinely should not be visible. Prefer clear visible wording when it can solve the problem directly.

### `.skip-link`

Provides a native skip link that is visually hidden until focused. It remains keyboard-accessible, appears near the logical start of the viewport, and does not occupy space in the document layout. The standard framework focus indicator applies.

```html
<body>
	<a class="skip-link" href="#main-content">Skip to main content</a>
	<header>...</header>
	<main id="main-content" tabindex="-1">...</main>
	<footer>...</footer>
</body>
```

Place the link before the repetitive content it bypasses, normally as the first focusable element in the document. The fragment must match a unique target ID. The `tabindex="-1"` makes the main content programmatically focusable without adding it to the ordinary Tab sequence. Use descriptive link text and verify native navigation and subsequent keyboard focus in the supported browsers. See [Accessibility](accessibility.md#skip-links).

## Combining Classes

Classes may be combined when their roles are compatible:

```html
<a class="button secondary outline" href="/source/">View source</a>
<div class="notice warning">Check this setting.</div>
<details class="dropdown dropdown-start dropup">...</details>
```

Avoid adding framework classes merely to reproduce individual CSS declarations. Site-specific layouts and visual treatments should remain in the site's own stylesheet.

## Related Documentation

- [Architecture](architecture.md) explains why these classes are part of the public API.
- [Accessibility](accessibility.md) covers author responsibilities and component-specific accessibility guidance.
- [CSS variables](variables.md) documents the values used to customize shared styling.
- [Sizing and units](sizing.md) explains MiddleClass's unit choices.
