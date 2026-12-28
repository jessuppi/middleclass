# Accessibility

MiddleClass aims to provide accessible CSS defaults for semantic static websites. It does not guarantee that every site using the framework is accessible, because markup, content, scripting, and local overrides remain the site's responsibility.

MiddleClass is still pre-1.0, so this guidance describes the current direction rather than a permanent compatibility contract.

## Framework Baseline

MiddleClass currently provides:

- visible keyboard focus through `:focus-visible`
- light and dark defaults that aim to meet common WCAG AA contrast thresholds where MiddleClass controls both colors
- native form controls and button behavior rather than custom replacements
- minimum heights for text fields and button-like controls intended to support practical touch targets, and minimum inline and block sizes for `.icon-link` targets
- layouts that can wrap and adapt on narrow screens
- a `.screen-reader-text` class for visually hidden accessible text and a `.skip-link` class for links that become visible on focus
- no bundled JavaScript or animation; supported interactive behavior remains native HTML

Framework changes should preserve native semantics, keyboard access, text resizing, browser font preferences, and assistive-technology access.

## Author Responsibilities

Sites using MiddleClass should still provide:

- meaningful landmarks and heading order
- labels for form controls
- useful alternative text for informative images
- clear link and button text
- keyboard support for any site-specific interactive behavior
- status or error text that does not rely on color alone
- accessible contrast after overriding framework colors

Classes such as `.success`, `.warning`, and `.danger` change presentation only. The surrounding content must communicate the actual meaning.

## Responsive Headers

The optional `.header-bar` layout uses intrinsic wrapping without changing document order or hiding destinations. Use meaningful landmark labels and labeled native search controls. Keep the header's height flexible so increased text size, longer labels and zoom can extend it without clipping. Check that keyboard focus follows the visual reading order.

The opt-in `.nav-expanded` and `.nav-compact` classes hide the inactive navigation items with `display: none`. Use equivalent destinations, labels, ordering and current-page attributes in both presentations. Check keyboard traversal and screen-reader access at widths on either side of `72rem`, and when zoom or resizing changes the active presentation. CSS does not transfer focus or reset an open disclosure when the presentation switches. Keep navigation landmarks and ordinary link semantics intact.

## Details and Dropdowns

Unclassed `details` elements remain block-style disclosures for expandable content. MiddleClass also supports `details.dropdown` when the same native disclosure behavior should present a direct `ul` as an overlaid link menu without shifting nearby layout.

The `summary` remains the native keyboard-operable trigger, and links inside the list remain ordinary links. Authors should use clear summary text, keep each destination understandable out of context, and preserve the required direct structure:

```html
<details class="dropdown">
	<summary>Products</summary>
	<ul>
		<li><a href="/products/one/">Product One</a></li>
		<li><a href="/products/two/">Product Two</a></li>
	</ul>
</details>
```

`.dropdown-start` changes only the panel's logical horizontal alignment, and `.dropup` changes only its opening direction. These presentation modifiers preserve the same native trigger and ordinary links and may be combined with `.dropdown`.

Scrollable dropdown panels use a viewport-relative height cap, not automatic collision detection. Ordinary links use inset focus outlines, while button-style links retain the standard external focus outline. Verify that every link remains reachable and its focus outline visible, including in short viewports, at zoom and with longer labels.

Choose the alignment and direction deliberately for the component's position. The CSS does not detect available viewport space or switch direction automatically, so test keyboard focus, zoom, narrow viewports, and panel visibility in each placement.

The CSS-only component does not add application-style menu roles or JavaScript behavior. While open, an invisible layer associated with the native `summary` covers the remaining viewport so a pointer click outside the panel closes the disclosure. Ordinary navigation links should not be given `menu` or `menuitem` roles.

## Floating Buttons and Popovers

Use a native button for popover actions and a button-style link for ordinary navigation. Floating controls retain standard focus outlines and minimum touch target dimensions. Give them clear visible labels or accessible names and ensure their fixed placement does not cover other focused controls, links, or important text. Test this at narrow widths and with enlarged text.

Connect native popover controls using matching `popovertarget` and `id` attributes. For a dialog-like panel use `role="dialog"` with `aria-labelledby` or an accessible label, and provide an explicit close button using `popovertargetaction="hide"`. A native auto popover supports dismissal with Escape and outside clicks, but remains nonmodal; do not use `aria-modal="true"` or assume that it traps focus. Use a native modal dialog instead when the rest of the page must be inert.

For dialog-like popovers, particularly when a floating panel covers its launcher, use native `autofocus` on an appropriate element inside the panel. A panel heading with `tabindex="-1" autofocus` provides an initial focus target without automatically opening a mobile text keyboard or adding a tab stop to ordinary navigation. A visible close button can also be an appropriate initial target for a short panel. Use only one autofocus target per popover.

Check that focus is visible on opening, traverses the panel in both directions, and returns appropriately on dismissal. Because native popovers are nonmodal, keyboard focus can move outside the panel; verify that obscured controls can be revealed without advancing focus, for example by closing the auto popover with Escape. Check reachability and focus visibility inside scrollable panels, and long or translated labels. The site is responsible for retaining unfinished form input, submission feedback, and providing another way to access essential content if the popover interaction is unavailable. Do not use fixed placement to force interaction or automatically cover content.

## Forced Colors

In forced colors, single-select controls use the browser's native arrow. Dropdown triggers keep their masked chevron and use the system `ButtonText` color. Only the chevron pseudo-element opts out of automatic color adjustment so the label and focus outline continue to follow the user's color settings.

## Icon-Only Links

Use `.icon-link` on an anchor to center an icon inside a target at least `2.75rem` wide and high (44 CSS pixels at the default 16px root size). The icon itself is `1.25rem` square. A larger target does not replace a meaningful accessible name or sufficient icon contrast.

```html
<a class="icon-link" href="/documentation/" aria-label="Documentation">
	<img src="documentation.svg" alt="">
</a>
```

Name the destination using `aria-label` or a `.screen-reader-text` child. Use empty alternative text for decorative images when the link already has an accessible name; hide decorative inline SVGs with `aria-hidden="true"` and `focusable="false"`. Use visible text when an icon alone would not clearly communicate the destination. Preserve the native link semantics, keyboard focus indicator, and adequate contrast in both color schemes. Use native buttons for actions rather than links.

## Visually Hidden Text

Use `.screen-reader-text` when text should remain available to assistive technology without being visually displayed. Decorative icon markup should be hidden from assistive technology:

```html
<a href="/search/">
	<svg aria-hidden="true" focusable="false" viewBox="0 0 24 24">
		<path d="M11 4a7 7 0 1 0 4.9 12l4 4 1.4-1.4-4-4A7 7 0 0 0 11 4Zm0 2a5 5 0 1 1 0 10 5 5 0 0 1 0-10Z"></path>
	</svg>
	<span class="screen-reader-text">Open search</span>
</a>
```

Do not use visually hidden text to repair unclear structure when visible wording or better semantic markup would solve the problem more directly.

## Motion

MiddleClass currently includes no animations or transitions. If motion is added later, it should remain limited and respect `prefers-reduced-motion` where appropriate.

## Basic Testing

Before releasing a framework change or a site built with MiddleClass, check at least:

1. Keyboard navigation and visible focus.
2. Light and dark color schemes.
3. Browser zoom at 200%.
4. A narrow viewport around 320px wide.
5. Form labels, disabled states, and validation messaging.
6. A brief screen-reader check for important page structure and controls.
7. In light and dark forced-color palettes, tab to dropdown and dropup triggers and toggle them with Enter or Space. Confirm that keyboard focus and chevrons remain visible. Standard dropdown chevrons point down when closed and up when open. `.dropup` chevrons point up when closed and down when open. Verify that single-select controls retain their native arrow.

Automated tools can help identify problems, but they do not replace manual keyboard, zoom, and assistive-technology testing.

## Skip Links

Use `.skip-link` to provide a native link that lets keyboard users bypass repetitive content such as site navigation. Unlike `.screen-reader-text`, the skip link becomes visible whenever it receives focus. It remains outside normal document flow, and the framework's standard keyboard focus indicator applies.

```html
<body>
	<a class="skip-link" href="#main-content">Skip to main content</a>
	<header>...</header>
	<main id="main-content" tabindex="-1">...</main>
	<footer>...</footer>
</body>
```

Place the link before the content it bypasses, normally as the first keyboard-focusable element. Match its fragment to a unique destination ID, and use `tabindex="-1"` on the main content target to support focus without adding another ordinary Tab stop. The link relies on native fragment navigation, not JavaScript.

Verify that Tab reveals the link, Enter navigates to the destination and moves focus appropriately, subsequent keyboard navigation continues within or after the destination rather than returning to the skipped navigation, and the link hides when focus leaves it. Check visibility with long translated labels, increased text size, zoom, both writing directions, and any site-specific sticky headers or stacking contexts. Sites are responsible for ensuring the destination is not obscured and for preserving contrast after local overrides.

## Demo Site Accessibility

The demo uses the core `.skip-link` class for its keyboard-accessible "Skip to main content" link, targeting the main content landmark.

## Scope

MiddleClass does not currently claim formal WCAG conformance. The project should continue improving its defaults while keeping the framework small, semantic, and easy for sites to override.

See [Classes](classes.md) for the supported accessible component markup and [Testing](testing.md) for the broader manual regression checklist.
