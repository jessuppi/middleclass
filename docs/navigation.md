# Navigation

MiddleClass keeps interactive behavior lightweight. For navigation that needs expandable sections, prefer native HTML disclosure elements before adding JavaScript.

A full-height introductory header can combine [`.viewport-fold`](classes.md#viewport-fold) with [`.center-vertical`](classes.md#center-vertical) on its final direct child. This keeps navigation at its natural height while vertically centering the hero within the remaining space; horizontal alignment and padding remain independent.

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

Plain links, permanent native dropdowns and combinations of the two remain available without a breakpoint. CSS cannot reliably detect whether a complete navigation list fits and automatically replace it with a disclosure. For sites that want visible links on wider screens and a compact dropdown on smaller screens, use the following opt-in pattern.

Brand artwork, colors, sticky positioning, search destinations and hero presentation remain site responsibilities.

## Responsive Navigation

Apply `.nav-expanded` to the direct list items that should be visible at `72rem` and wider (normally 1152 CSS pixels), and `.nav-compact` to the corresponding item containing a native dropdown below that threshold.

```html
<header>
	<div class="header-bar">
		<a class="brand" href="/">Example</a>
		<nav aria-label="Primary navigation">
			<ul>
				<li class="nav-expanded"><a href="/about/">About</a></li>
				<li class="nav-expanded"><a href="/contact/">Contact</a></li>
				<li class="nav-compact">
					<details class="dropdown">
						<summary>Menu</summary>
						<ul>
							<li><a href="/about/">About</a></li>
							<li><a href="/contact/">Contact</a></li>
						</ul>
					</details>
				</li>
			</ul>
		</nav>
	</div>
</header>
```

The classes apply only to direct children of `nav > ul`; unmarked items retain their normal behavior. The inactive presentation uses `display: none`, removing it from keyboard traversal and the accessibility tree. Keep destinations, labels, order and relevant current-page attributes synchronized between presentations. Where templates generate the navigation, prefer one shared source of link data.

Use the shared threshold rather than calculating a different breakpoint for each site. Intrinsic header wrapping still accommodates longer content. A local exception may be justified if a particular header cannot remain usable at the shared threshold, but should not be the default. There is no configurable breakpoint system.

Test both presentations, keyboard focus during resizing, larger text and translated labels. A native disclosure retains its open state when hidden and shown again; CSS alone does not reset it or transfer keyboard focus between presentations. With CSS unavailable, both sets of links may appear, but the native disclosure and ordinary links remain usable.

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

Long panels scroll within a bounded viewport-relative height. Links are vertically centered and have a minimum height of `2.75rem`. Ordinary links use inset keyboard focus outlines; button-style links retain the standard external focus outline. The height cap is not a measurement of the available space around the trigger; check panel reachability in short viewports and at zoom.

The `.dropdown-start` and `.dropup` modifiers adjust panel alignment and opening direction; they do not automatically detect viewport space. See [Classes](classes.md) for supported markup and [Accessibility](accessibility.md) for keyboard and navigation guidance.

For behavior beyond the built-in disclosure and dropdown, such as specialized Escape-key handling or coordinated state across several menus, keep any scripting site-specific and test it with keyboard and assistive technology. Do not add application-style `menu` or `menuitem` roles to ordinary website navigation. Standard navigation should remain a normal `nav` containing ordinary links.

## When Not to Use It

For a small number of important links, plain navigation links are usually better. Use disclosure navigation when grouping related destinations improves clarity.

MiddleClass intentionally avoids bundling navigation JavaScript so sites can choose the appropriate level of interaction for their needs.
