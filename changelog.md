# Changelog

## 0.10.0

- added default styling for native HTML popovers with theme-aware surfaces, viewport-constrained dimensions, internal scrolling, native default positioning and dismissal behavior; closed popovers remain hidden when combined with display-setting layout classes
- added the opt-in `.floating-button` class for fixed corner buttons and `.floating-panel` for native popovers placed in the same logical viewport corner, with safe-area-aware gutters
- reused existing design tokens and button variants without JavaScript, new public variables or breakpoints; existing native popovers may need local overrides if their sites already provide custom positioning or surfaces

## 0.9.4

- normalized shared input, select and textarea defaults to zero selector specificity so later low-specificity site styles can override them consistently without changing default values or native control behavior

## 0.9.3

- added the opt-in `.center-vertical` layout utility for vertical centering without changing horizontal alignment, height, or padding

## 0.9.2

- restored visible dropdown and dropup chevrons in forced colors using the system `ButtonText` color
- limited forced-color overrides to the chevron itself, preserving native text and focus styling along with existing open and closed arrow directions

## 0.9.1

- improved dark-theme border contrast against stronger secondary surfaces
- preserved external keyboard focus outlines for button-style links inside dropdowns

## 0.9.0

- added the opt-in `.skip-link` class for native bypass links that remain visually hidden until focused, without occupying normal document space
- reused existing theme colors, spacing, logical positioning and keyboard focus styling without adding JavaScript, variables or breakpoints

## 0.8.1

- corrected text color inheritance at explicit light and dark theme boundaries so ordinary nested content inherits the selected theme's foreground color
- retained independent background styling; theme attributes do not automatically paint a background

## 0.8.0

- added the opt-in `.icon-link` class for icon-only links, with centered `1.25rem` image or SVG children and a minimum `2.75rem` inline and block interactive target
- retained existing link colors, native semantics, focus styling and independent group layout without adding an icon library or breakpoint

## 0.7.3

- corrected `.stack` margin normalization so direct table wrappers and range inputs no longer add their default block margins to the stack gap
- retained ordinary spacing outside stacks and the special visually hidden text styles; range input layout defaults are easier to override

## 0.7.2

- scoped document-level header, main and footer widths, main growth and padding, and footer padding, border and muted text to direct children of `body`, including the narrow-viewport main padding rule
- nested semantic headers and footers no longer receive page-level styling; selector specificity remains unchanged through `:where(body)`
- sites using additional page wrappers may need local layout rules to restore previously inherited document-level defaults

## 0.7.1

- removed the narrow-viewport button expansion rule from `.cluster` so buttons, button-style links and button-type inputs follow the same natural wrapping layout as other items
- sites relying on automatic button expansion at `40rem` and below can restore that behavior in their own stylesheet

## 0.7.0

- added the opt-in `.nav-expanded` and `.nav-compact` navigation classes to switch between visible links and a compact native dropdown at a shared `72rem` viewport breakpoint

## 0.6.0

- added the opt-in `.header-bar` layout for intrinsic wrapping of branding, navigation and optional search forms, using shared gutters, spacing, alignment and minimum control heights without a header breakpoint
- supported full-width and constrained header bars without changing ordinary navigation defaults or automatically switching between desktop and mobile menus
- improved native dropdowns with viewport-bounded scrollable panels, narrower-screen sizing, wrapping labels, vertically centered 2.75rem link targets and inset focus outlines

## 0.5.2

- changed the default document body minimum height to `100dvh` with a `100vh` fallback so short pages adapt to mobile browser toolbar changes and keep the footer at the bottom of the dynamic viewport
- retained natural scrolling for longer documents and the stable `100svh` minimum for `.viewport-fold`

## 0.5.1

- fixed chevron inheritance across nested light and dark themes so native single-select controls use the appropriate icon color and dropdowns resolve the shared icon at each theme boundary
- retained existing chevron customization variables; inherited custom chevrons reset to the theme defaults at explicit theme boundaries unless overridden there

## 0.5.0

- added the opt-in `.viewport-fold` layout for a header and growing hero that fill at least the stable small viewport height (`100svh`, with a `100vh` fallback), avoiding toolbar-induced resizing on mobile
- kept the default `body` and `main` document layout unchanged; the fold's last direct child expands into remaining space while taller content may extend the layout

## 0.4.6

- reduced `pre` block padding from `--mc-space-5` (`1.5rem`) to `--mc-space-4` (`1rem`) for more compact code blocks; inline `code` padding and block margins remain unchanged

## 0.4.5

- reduced reserved spacing between native single-select text and the chevron from approximately `1em` to `0.5em`, matching the compact visual gap used by dropdown triggers while retaining the chevron size and right padding
- standardized single-line input and single-select line-height at `1.2` to better match button and dropdown trigger heights, without changing textarea or multi-line select line-height

## 0.4.4

- styled native single-select controls with the shared Font Awesome down-chevron while preserving native listbox and multiple-select presentation
- added dark-theme chevron coloring, right-to-left positioning, and a forced-colors fallback that restores the browser-native select appearance

## 0.4.3

- reduced default `main` bottom padding from `3rem` to `2rem` on wider screens; mobile spacing remains `2rem`

## 0.4.2

- changed `.reading-width` to a max-width constraint so it can be combined with `.container` without overriding responsive page gutters

## 0.4.1

- gave `.notice` the standard `--mc-space-5` (`1.5rem`) bottom margin used by paragraphs and other ordinary block content

## 0.4.0

- set default top margins to `3rem` for `h2` and `2rem` for `h3` through `h6` so section and subsection headings have clearer separation from preceding content
- retained the `0` default top margin on `h1`
- retained the existing `1rem` bottom margin for all heading levels
- kept `.stack` gap behavior unchanged by continuing to normalize direct-child block margins

## 0.3.2

- fixed `.stack` direct-child margin normalization so later typography rules such as `.eyebrow` no longer override stack `gap` spacing

## 0.3.1

- made the document body a full-height column flex container and set `main` to `flex: 1`, so standard `header`-`main`-`footer` pages keep the footer at the bottom of short viewports without project-specific CSS

## 0.3.0

- added the public `.brand` typography class for prominent site or product names in navigation
- added the public `.eyebrow` typography class for compact contextual text above headings

## 0.2.0

- introduced a built-in dropdown chevron using Font Awesome Free's `chevron-down` icon so sites that use icons can ship a polished, consistent control without adding icon markup or recreating the shape in each project
- retained the original icon path in a percent-encoded SVG data URI with a cropped `viewBox`, then applied it as a CSS mask over `currentColor` for consistent sizing, alignment, theming, open-state rotation, and dropup orientation
- added `--mc-chevron-down-font-awesome` for the bundled asset, `--mc-chevron-down` for the shared framework default, and inheritable `--mc-dropdown-chevron` overrides for dropdown-specific customization
- added the Font Awesome source, modification details, and complete upstream license notices in root-level `notices.md`

## 0.1.1

- added outside-click closing for dropdown menus without JavaScript
- removed default top margins from `h2` through `h6` so preceding flow elements own vertical spacing
- normalized padded semantic component edges, including content after legends and disclosure summaries, and trailing figure caption spacing
- normalized trailing nested list spacing so parent-level items keep the standard gap

## 0.1.0

- added the initial classless-first stylesheet for semantic static websites
- added light, dark, and system-aware color themes with explicit theme overrides
- added the public `--mc-*` custom-property namespace for colors, typography, spacing, sizing, and layout
- added responsive containers, reading widths, stacks, clusters, columns, and logical alignment
- added buttons and variants, cards, notices, responsive tables, disclosures, and dropdown menus
- added accessible focus styles, form controls, disabled states, touch-friendly sizing, and visually hidden text
- added narrow-screen behavior, long-content safeguards, and predictable document and component spacing
- added the live demonstration page, MIT license, and project documentation
