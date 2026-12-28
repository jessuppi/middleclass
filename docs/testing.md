# Testing

MiddleClass is a small CSS framework without a build step or JavaScript test runner. Testing primarily means reviewing source changes and manually exercising the [demo page](https://jessuppi.github.io/middleclass/) in browsers. The demo includes a dedicated **Layout and rhythm tests** section with intentionally repetitive content to reveal layout regressions; it is a test fixture, not a feature requirement for sites using the framework.

## What to Test

For any change to `middleclass.css`, first review the affected selectors, variables, and public classes against [Architecture](architecture.md), [Classes](classes.md), and [Spacing](spacing.md). Then check the changed behavior in the demo.

### Document and Layout

- Standard `header`–`main`–`footer` flow with direct body children, including the footer on short pages and main padding at narrow and wide viewports
- Nested article headers and footers must not receive page-level width, padding, borders or muted text automatically; verify the document footer remains styled and later site styles can override the document defaults without increasing specificity
- `.container`, `.reading-width`, `.viewport-fold`, `.center-vertical`, `.stack`, `.cluster`, `.columns`, `.push-end`, and `.header-bar`
- `.stack` with direct table wrappers, range inputs, headings, paragraphs and notices: verify that the stack gap alone controls block spacing, ordinary table wrappers and range inputs outside stacks retain their default margins, and visually hidden text retains its accessibility styles
- `.cluster` with buttons, button-style links, button-type inputs and ordinary content: check natural item sizing and wrapping at narrow and wide viewports, including around 40rem, without automatic button expansion
- Full-width and constrained `.header-bar` layouts with text brands, image logos, visible navigation links, native dropdowns and optional search forms; resize continuously and check natural wrapping, DOM order, logical alignment and absence of page-wide overflow
- Responsive navigation just below, at and above 72rem: verify matching destinations, only the intended presentation visible, unmarked links unchanged, keyboard focus and disclosure state when resizing, and natural wrapping at larger font sizes
- Vertical rhythm between paragraphs, headings, lists, tables, and figures
- Padded edges for cards, notices, blockquotes, fieldsets, and disclosures
- Long URLs, code samples, narrow tables, and nested content without page-wide overflow

### Interactive and Accessible States

- Buttons and links in default, hover, focus, active, and disabled states as applicable
- `.icon-link` with direct SVG and image children, standalone and grouped using `.cluster` or semantic navigation: verify centered `1.25rem` icons, minimum `2.75rem` inline and block target sizes, natural wrapping, keyboard focus, accessible names, and light/dark icon contrast; ordinary links and button icons must retain their existing behavior
- Native form controls, labels, single-selects, and multiple-selects
- Shared text input, select and textarea defaults: verify unchanged default borders, spacing, sizing and behavior, then load a later site rule such as `:where(input[type="text"], select, textarea) { border-color: #999; border-radius: 0.5rem; }` and confirm all three receive the overrides without `!important`; check that single-select chevrons, textarea resizing, disabled controls and button-type inputs remain unaffected by the shared selector change
- `details` disclosures and `.dropdown`, `.dropdown-start`, and `.dropup` combinations
- Native popovers and `.floating-panel`: verify closed panels remain hidden both alone and when combined with `.stack` or `.columns`, ordinary triggers and floating buttons open the intended panel, explicit close and Escape/outside dismissal work, normal page interaction remains available, native autofocus moves focus to a visible element inside the panel without opening a mobile text keyboard, Tab and Shift+Tab navigate correctly, obscured controls can be revealed with Escape without advancing focus, focus returns appropriately, and reopening retains unsubmitted field contents. Check centered and corner placement, internal scrolling, focus outlines, long content, short landscape viewports, mobile browser toolbars and safe areas, 320px width, 200% zoom, RTL, light/dark and forced colors. Confirm no ordinary form, button or dropdown changes and that the floating control does not obscure important content or intercept the skip link. Test the site's fallback access where popovers are unsupported.
- Keyboard tab order, visible `:focus-visible`, and closing native dropdowns
- Long dropdown lists in short landscape viewports, at zoom, and near viewport edges; check panel scrolling, link reachability, inset focus outlines on ordinary links, external focus outlines on `.button` links, long labels and ordinary versus `.button` link styling
- Confirm the demo's `.skip-link` is the first keyboard-focusable element, is visually hidden and does not intercept pointer clicks when unfocused, becomes visible with the standard keyboard focus outline, and activates the matching main content target with Enter. Verify subsequent Tab navigation bypasses the skipped header, the link hides on blur, and normal page layout is unchanged. Repeat in light/dark and forced-colors modes, narrow viewports, at 200% zoom, with long labels, and in right-to-left layouts. Check visibility over navigation and when returning focus after scrolling.
- Light/dark themes, custom theme overrides, and forced-colors behavior where supported
- Explicit light regions inside dark regions and dark regions inside light regions: verify ordinary paragraphs and unstyled descendants inherit the nearest explicit theme's `--mc-text`, headings and links retain their own theme colors, local color overrides remain possible, and theme attributes do not add a background; repeat with both system color preferences
- Native single-select chevron contrast and dropdown icon inheritance in explicit light sections inside dark themes and explicit dark sections inside light themes, under both system color preferences; verify that root-level overrides and explicit theme-boundary overrides work, including the native single-select fallback in forced-colors mode

### Viewports and Browsers

- A narrow viewport around 320px, common phone widths, and desktop widths
- A short standard document on mobile with browser toolbars expanded and retracted: confirm the footer reaches the bottom of the current viewport in both settled states, without unnecessary scrolling or a gap below the footer. Short pages may resize as toolbars change. Test a longer document and landscape orientation to confirm natural scrolling without clipping.
- `.viewport-fold` on mobile with browser toolbars expanding and collapsing during scrolling: confirm the fold stays stable, preceding header content keeps its natural height, the last direct child fills remaining space, and tall content can extend the fold without clipping
- `.center-vertical` on a growing viewport-fold region and in containers with available height: confirm vertical centering preserves horizontal alignment, and content remains accessible without clipping on short screens, at 200% zoom, and when content exceeds the available height
- Browser zoom at 200% and increased default text size
- Current stable Chrome, Edge, Firefox, and Safari as practical
- Right-to-left layout when the change affects logical directions

See [Browser Support](browser-support.md) for the target policy and [Accessibility](accessibility.md) for additional checks. Do not claim a browser was tested if it was not.

### Demo SEO and Transparency

When changing demo metadata or publishing a framework release, manually check the following against [SEO](seo.md) and [Releases](releases.md):

- The page title and meta description agree with the Open Graph and Twitter title and description.
- The canonical URL points to the public demo, and the published social preview image is accessible. Open Graph, Twitter, and `SoftwareSourceCode.image` reference the same image URL.
- JSON-LD is valid and describes the actual project. The software author, copyright holder, website publisher, and footer author link reference the same developer identity; the HTML author meta tag uses the same name.
- The stylesheet version, demo download label, and structured-data version agree.
- Documentation, license, and GitHub Issues links work.
- No unintended indexing restrictions or unnecessary external identity references have been introduced.

Check the published demo where possible; source review alone does not establish that the live deployment passes these checks.

## Regression Review Workflow

1. Read the relevant docs and identify which public behavior or variable may change.
2. Edit the smallest necessary section of `middleclass.css`; avoid unrelated formatting changes.
3. Inspect the demo's feature tour and **Layout and rhythm tests** area at several sizes.
4. Test impacted keyboard, form, theme, and browser cases.
5. Review the change for unintended effects on semantic elements and existing classes.
6. When framework behavior changes, update the relevant documentation and [Changelog](../changelog.md) as appropriate, following the [Releases](releases.md) guide.

This is a **manual checklist**, not a claim that an automated suite exists or that any specific check has already passed. When real-device or cross-browser checks cannot be performed, record the limitation instead of marking them complete.

## Core vs. Demo

Changes to the demo's copy, metadata, images, documentation links, or SEO do **not** require modifying the distributed CSS or bumping its version. Demo-specific presentation used to showcase the framework should not become a new public class unless it meets the [class admission rules](architecture.md).
