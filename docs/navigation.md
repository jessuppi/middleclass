# Navigation

MiddleClass keeps interactive behavior lightweight. For navigation that needs expandable sections, prefer native HTML disclosure elements before adding JavaScript.

## Responsive Header Layout

Use the optional [`.header-bar`](classes.md#header-bar) class for a brand, primary navigation and optional search form. The default layout is full width within standard gutters; combine it with `.container` for a constrained header.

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

Prefer content-driven wrapping and intrinsic sizing over viewport breakpoints. Keep the DOM order meaningful, let the header grow naturally, and avoid fixed heights or hero clearance based on assumed header dimensions.

For compact navigation, use the existing native dropdown at all widths, or combine a few visible links with grouped dropdowns. These patterns need neither duplicated links nor a breakpoint. A layout class cannot reliably detect whether a complete navigation list fits and replace it with a disclosure using CSS alone.

If a site genuinely needs a different navigation presentation at a particular width, prefer an existing documented framework threshold where suitable. Use a local threshold only when justified by the actual content, and test it with larger text and translated labels. MiddleClass does not define a universal desktop/mobile menu threshold or a configurable breakpoint system.

Brand artwork, colors, sticky positioning, search destinations and hero presentation remain site responsibilities.

## Details Navigation

The native `details` and `summary` elements are a useful baseline for simple navigation groups:

```html
<details>
	<summary>Websites</summary>
	<ul>
		<li><a href="/static-websites/">Static Websites</a></li>
		<li><a href="/business-websites/">Business Websites</a></li>
	</ul>
</details>
```

This provides:

- keyboard-operable controls
- ordinary links that work without scripting
- progressive enhancement opportunities
- minimal CSS requirements

## Dropdown Enhancement

Unclassed `<details>` elements are ordinary in-flow disclosures. For an overlaid navigation panel, MiddleClass already supports `<details class="dropdown">` with a direct `<summary>` followed by a direct `<ul>` of links. Its CSS positions the panel without shifting surrounding content and allows pointer clicks outside the open panel to dismiss it without JavaScript.

Long panels scroll within a bounded viewport-relative height. Links are vertically centered, have a minimum height of `2.75rem`, and retain visible inset keyboard focus. The height cap is not a measurement of the available space around the trigger; check panel reachability in short viewports and at zoom.

The `.dropdown-start` and `.dropup` modifiers adjust panel alignment and opening direction; they do not automatically detect viewport space. See [Classes](classes.md) for supported markup and [Accessibility](accessibility.md) for keyboard and navigation guidance.

For behavior beyond the built-in disclosure and dropdown, such as specialized Escape-key handling or coordinated state across several menus, keep any scripting site-specific and test it with keyboard and assistive technology. Do not add application-style `menu` or `menuitem` roles to ordinary website navigation. Standard navigation should remain a normal `nav` containing ordinary links.

## When Not to Use It

For a small number of important links, plain navigation links are usually better. Use disclosure navigation when grouping related destinations improves clarity.

MiddleClass intentionally avoids bundling navigation JavaScript so sites can choose the appropriate level of interaction for their needs.
