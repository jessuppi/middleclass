# Troubleshooting

This guide covers common integration issues when using the local `middleclass.css` file. Start by checking the HTML structure and the order of linked stylesheets before changing framework selectors.

## Styles Are Missing

- Confirm the stylesheet URL resolves from the **deployed page**, not only in a local preview. An example `/assets/middleclass.css` path is appropriate only if the website actually serves that file there.
- Verify that the page includes a `<link rel="stylesheet">` element and that the file was copied to the deployed output.
- Remember that sites hosted under a subdirectory may need a different path from sites hosted at a domain root.
- Load any project-specific stylesheet **after** MiddleClass so local overrides can take effect.

See the [README](../readme.md) for basic installation and [Customization](customization.md) for override patterns.

## Custom Styles Do Not Take Effect

- Check the browser's computed styles, source order, and selector specificity before adding `!important`.
- Public CSS custom properties use the `--mc-` prefix. Change them at an appropriate scope; consult [CSS variables](variables.md).
- Theme colors may come from automatic `prefers-color-scheme` styling or explicit `data-theme="light"` / `data-theme="dark"` attributes. Inspect which applies before overriding just one color.
- Prefer a separate site stylesheet to modifying the upstream framework file.

## Spacing or Width Looks Wrong

- `.container` supplies centered responsive page width and gutters; `.reading-width` limits text width and does not automatically center content. They can be combined.
- `.stack` owns spacing between its direct children by suppressing their external block margins. Nested content retains its own rhythm. Avoid adding extra child margins without checking the combined result.
- Headings from `h2` through `h6` intentionally have top margins; `h1` does not. The visual rhythm is a policy, not an accidental browser default.
- Cards, notices, fieldsets, and disclosures normalize child margins at their padded edges. Avoid compensating with arbitrary extra padding.
- For wide tables, use `.table-wrap`; for long links or code, inspect the containing layout for overflow.

Read [Spacing](spacing.md), [Sizing and units](sizing.md), and [Classes](classes.md) before introducing a global spacing override.

## Footer Does Not Stay at the Bottom

The built-in full-height page behavior assumes the common `header`–`main`–`footer` structure as direct body children. Additional wrappers, custom body rules, or a different application shell can alter it. Either use the conventional markup or override the document layout deliberately in the site's own stylesheet.

The default `body` minimum is `100dvh` with a `100vh` fallback. Short pages should place the footer at the bottom of the current viewport after mobile browser toolbars settle; longer pages scroll normally. If a gap or unnecessary scrolling persists, check for custom fixed heights, viewport-height overrides, or changes to the flex layout. Use `.viewport-fold` for a stable header-plus-hero layout rather than applying a fixed height to the document. See [Sizing and units](sizing.md) for the distinction between dynamic and small viewport units.

## Responsive Navigation Does Not Switch Correctly

- Confirm that the loaded stylesheet supports `.nav-expanded` and `.nav-compact` (introduced in 0.7.0).
- Apply these classes to direct list items of `nav > ul`. Expanded items appear at `72rem` and wider; compact items appear below `72rem`. Unmarked items are unaffected.
- Inspect computed `display` values, selector specificity, and local media queries. Remove obsolete site-specific visibility rules when adopting the shared pattern, unless a local exception is genuinely required.
- Check both presentations at different viewport widths, browser zoom levels, and default font sizes. Keep their navigation destinations synchronized and allow the header to wrap naturally.

See [Navigation](navigation.md#responsive-navigation) and [Sizing and units](sizing.md#breakpoints).

## Dropdown or Select Looks Wrong

- A supported dropdown is native `<details class="dropdown">` containing a direct `<summary>` followed by a direct `<ul>` of links. Different nesting can prevent the expected appearance.
- `.dropdown-start` and `.dropup` are optional direction modifiers; neither automatically detects room in the viewport.
- Check for clipping by ancestor `overflow` rules when an overlay panel is cut off.
- Single-select controls use a decorative chevron; multiple selects and listbox-style selects retain native appearance. Native controls can vary by browser, and forced-colors mode intentionally restores native single-select presentation.
- If a custom chevron is invisible, check `--mc-chevron-down` for native single-selects and `--mc-dropdown-chevron` for dropdowns, along with the relevant theme colors. Selects render the image directly as a background, while dropdowns use it as a mask.

See [Classes](classes.md), [Customization](customization.md), and [Browser Support](browser-support.md).

## Popover or Floating Control Looks Wrong

- Use a unique `id` on the native `popover` element and match it with the invoking button's `popovertarget` attribute. Use `popover="auto"` for Escape and outside-click dismissal.
- In supported browsers, MiddleClass keeps closed popovers hidden even when its layout classes are applied. If a closed panel is visible, check browser support and later site CSS for display overrides.
- Use `.floating-panel` only on a native popover. A `.floating-button` should be outside transformed or clipped ancestors. Coordinate the position of any other fixed controls in site CSS.
- If the panel covers the launcher, move initial focus to visible panel content with native `autofocus`, and provide an explicit close button. Verify keyboard focus remains visible and the dismissed panel returns focus appropriately.
- Mobile virtual keyboards may reduce or cover the visual viewport without resizing the CSS dynamic viewport. Test actual devices, keep the panel internally scrollable, and avoid automatically focusing a text field when the panel first opens unless that is intentional. Provide an ordinary contact or form page as an alternative when needed.

## Accessibility or Browser Differences

Use semantic elements and explicit form labels; CSS cannot repair missing HTML meaning. Test keyboard focus, text resizing, zoom, and narrow screens following [Accessibility](accessibility.md) and [Testing](testing.md). MiddleClass targets current stable modern browsers, not Internet Explorer or compatibility modes. An older browser may ignore a modern visual enhancement while retaining usable content.

## Is This a Framework Problem?

Reproduce the issue with plain semantic HTML and the unmodified `middleclass.css`. Temporarily remove site-specific overrides, wrappers, and scripts, then compare against the [demo](https://jessuppi.github.io/middleclass/). If the issue occurs only in site-specific code, fix it in that site's markup or stylesheet rather than adding a one-off rule to the framework. The demo's metadata, SEO setup, and hosting configuration do not apply to sites using MiddleClass.
