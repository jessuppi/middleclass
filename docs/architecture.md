# Architecture

MiddleClass is a lightweight, classless-first CSS framework for semantic static websites.

Its architecture gives ordinary HTML useful defaults while reserving a small optional class layer for layout and presentation choices that HTML semantics cannot express by themselves.

This document describes the current direction. Details may evolve, but changes should preserve the framework's simplicity, readability, and semantic foundation.

## Design Philosophy

MiddleClass occupies a middle ground between purely classless stylesheets, utility-first frameworks, and comprehensive component libraries. It combines semantic HTML defaults with a small, deliberate public class API.

The goal is pragmatism, not architectural purity. MiddleClass should not reject genuinely useful features simply because they are somewhat opinionated, nor introduce abstractions merely because modern CSS makes them possible.

Modern implementation techniques should simplify development while preserving the familiarity and readability of conventional HTML and CSS.

## Classless First

Classless-first means a useful document should look intentional before component classes are added.

MiddleClass styles ordinary elements such as:

- headings, paragraphs, lists, and links
- navigation
- blockquotes, code, figures, and horizontal rules
- tables
- forms and native buttons
- details and summary elements
- native popover surfaces

The framework should not require a special class merely to make a standard semantic element usable.

```html
<article>
	<h1>Release notes</h1>
	<p>The document remains ordinary HTML.</p>
	<button type="button">Continue</button>
</article>
```

Classless-first does not mean that every layout or component must be inferred from element names.

## Document Layout Defaults

MiddleClass treats the conventional `header`-`main`-`footer` page structure as a classless document concern rather than something every site should rebuild locally.

The document body is a full-height vertical flex container, and the main content region grows to consume unused viewport space:

```css
body {
	display: flex;
	min-height: 100vh;
	min-height: 100dvh;
	flex-direction: column;
}

:where(body) > main {
	flex: 1;
}
```

This keeps the footer at the bottom of the current dynamic viewport on short pages while allowing longer documents to grow and scroll normally. The `100vh` fallback supports older browsers; `100dvh` lets the document minimum adapt as mobile browser toolbars expand or retract. Short pages may resize as the viewport changes, whereas `.viewport-fold` deliberately uses `100svh` to keep the initial hero layout stable. The footer remains in ordinary document flow; it is not fixed to the viewport and does not cover page content.

Document-level width, main growth and padding, and footer padding, border and muted text apply only to direct children of `body`. Nested semantic headers and footers, such as those inside an article, do not receive these page-level styles. The `:where(body)` selector scopes the rules without increasing their specificity, keeping site overrides straightforward.

Sites with additional page wrappers or specialized application shells should define their own document layout in a stylesheet loaded after `middleclass.css`. Layout classes such as `.viewport-fold` remain available independently of the document-level defaults.

## Why Classes Still Exist

HTML describes meaning and document structure. It does not provide semantic elements for every common layout or visual role.

For example, HTML has no element whose meaning is:

- a centered maximum-width container
- a narrow reading column
- a wrapping row of related controls
- responsive equal-width columns
- an item placed at the inline end of a horizontal flex layout
- a visually contained card
- a warning notice
- a secondary or outlined button
- a native disclosure presented as an overlaid dropdown menu
- a dropdown aligned to a different logical edge or opening direction

MiddleClass uses a limited class API for these cases rather than attaching strong visual assumptions to generic elements such as `div`, `section`, or `article`.

```html
<div class="columns">
	<article class="card">...</article>
	<article class="card">...</article>
</div>
```

This keeps semantic HTML useful without forcing MiddleClass to guess the author's intent.

## Class Admission Rules

A new public class should normally satisfy all of these conditions:

- It represents a common layout, component, state, or presentation concept.
- HTML does not already express the concept clearly by itself.
- The class is useful across unrelated sites rather than one specific page.
- Its name describes intent instead of a low-level CSS declaration.
- Its behavior can remain small, predictable, and easy to override.
- It is valuable enough to justify expanding the public API.

A class should not be added merely because one declaration is convenient to reuse.

Prefer the smallest reusable abstraction that solves a demonstrated problem, without duplicating functionality already available through semantic HTML or existing framework classes. Before introducing a component or layout class, consider whether a smaller composable primitive can provide the same functionality.

Public classes should describe recognizable purposes or behaviors rather than particular devices, page locations, industries, or site-specific design patterns. Avoid both overly specialized naming and excessive abstraction that makes ordinary HTML harder to understand.

General-purpose layout classes should remain independent of the content they arrange wherever practical. Avoid implicit behavior based on particular child element types unless that behavior is fundamental to the class's documented purpose.

MiddleClass should avoid utility classes such as `.mt-4`, `.flex`, `.rounded`, or `.text-center`. Those classes expose individual declarations and encourage large class lists rather than readable semantic markup.

Prefer intrinsic sizing and natural wrapping over viewport-based layout switches. The optional `.header-bar` standardizes common header arrangement without deciding which destinations a site exposes. The opt-in `.nav-expanded` and `.nav-compact` classes provide a shared navigation presentation switch at `72rem` without changing intrinsic layout or unmarked navigation items.

Prefer purpose-specific responsive behavior over general-purpose visibility utilities. A breakpoint suitable for navigation is not necessarily appropriate for other content or components. Avoid generic mobile-only and desktop-only classes unless recurring requirements justify their inclusion.

Page-specific names such as `.homepage-box` or `.pricing-blue-column` belong in the site's own stylesheet, not the framework.

## Current Class Layers

The current public class API has four narrow roles. Additional roles should emerge only when the API develops a genuinely distinct group; the framework does not target a fixed number of layers.

### Layout

- `.container`
- `.reading-width`
- `.viewport-fold`
- `.center-vertical`
- `.stack`
- `.cluster`
- `.columns`
- `.push-end`
- `.header-bar`

### Typography

- `.brand`
- `.eyebrow`

### Components and Variants

- `.button`
- `.secondary`
- `.outline`
- `.icon-link`
- `.floating-button`
- `.card`
- `.notice`
- `.success`
- `.warning`
- `.danger`
- `.dropdown`
- `.dropdown-start`
- `.dropup`
- `.floating-panel`

### Supporting Behavior

- `.table-wrap`
- `.muted`
- `.screen-reader-text`
- `.skip-link`
- `.nav-expanded`
- `.nav-compact`

These classes are optional. Semantic element defaults remain the foundation of the framework. See [Classes](classes.md) for the canonical usage reference.

## Selector Strategy

MiddleClass keeps selectors understandable and intentionally low in specificity.

Use:

- element selectors for semantic defaults
- single classes for public layouts and components
- limited compound selectors for variants and states
- pseudo-classes for interaction states
- direct-child selectors only when immediate structure matters

Avoid:

- ID selectors
- deeply nested selectors
- long chains of classes
- selectors tied to one page's DOM structure
- unnecessary `!important` declarations

The `.screen-reader-text` accessibility utility may use narrowly targeted implementation exceptions where required for reliable visually hidden content.

A site should normally be able to override MiddleClass by loading its own stylesheet after `middleclass.css`, without specificity escalation.

## One-File Source

The distributed framework remains one readable CSS file.

MiddleClass does not require:

- a build step
- a package manager
- a preprocessor
- generated utility classes
- JavaScript
- framework adapters
- bundled fonts or general-purpose icon libraries

The source file is the product, not an intermediate build artifact.

The embedded Font Awesome down-chevron is a framework control affordance shared by native single-selects and dropdown triggers. It provides a consistent shape without requiring extra markup, but it does not expose general icon classes, provide unrelated symbols, or establish an expandable icon-library API. Sites may replace the shared image through `--mc-chevron-down` or override dropdowns separately through `--mc-dropdown-chevron`.

For author-provided icons, MiddleClass favors inline SVG rather than mandatory wrapper classes or a bundled general-purpose icon library. An inline SVG inside a button, link, or navigation item should normally use `fill="currentColor"` or `stroke="currentColor"` so it inherits surrounding colors and interaction states. Framework styles may normalize common component sizing and alignment, while unusual presentation belongs in the site's own stylesheet. MiddleClass should embed an icon only when one of its own components requires that visual affordance automatically.

Documentation and the demonstration page may use separate files, but the framework itself remains directly readable and copyable.

## Stylesheet Order

`middleclass.css` is organized from broad foundations to narrower behavior:

1. variables and color themes
2. reset rules
3. document defaults
4. layout classes
5. typography
6. links and focus
7. navigation
8. content elements
9. tables
10. forms
11. buttons
12. components
13. responsive adjustments

New rules should be placed in the most relevant existing section. A new section should be added only when it represents a distinct framework concern.

## Variables and Local Customization

Public CSS variables use the `--mc-` prefix and hold shared framework values such as colors, spacing, widths, radii, typography settings, and shared control-chevron images.

Variables provide the normal customization layer. Sites should prefer overriding a documented variable when changing a shared framework choice and use site-specific CSS for isolated behavior.

Component-specific variables may customize an individual `.stack`, `.cluster`, `.columns`, or `.dropdown` instance without creating additional classes.

The `--mc-chevron-down` variable replaces the shared down-chevron used by native single-selects and dropdowns. The `--mc-dropdown-chevron` variable can override dropdowns independently; selector-scoped `--mc-chevron-down` overrides can likewise target selects without changing dropdowns.

See [CSS variables](variables.md) for the current variable reference and [Sizing and units](sizing.md) for unit policy.

## Public API Boundaries

The public API consists of documented classes, documented CSS variables, supported theme attributes, and the semantic element behavior users reasonably depend on.

Internal selector structure and one-off property values are implementation details unless documented otherwise.

MiddleClass is pre-1.0 and does not promise API stability. Documented classes, variables, theme attributes, and semantic element behavior may change between minor releases. Changes should remain deliberate, narrowly scoped, and recorded in the changelog.

## Accessibility Baseline

Semantic HTML is preferred because native elements provide meaning and behavior that CSS should not recreate.

Framework additions should preserve:

- visible keyboard focus
- readable contrast
- native form behavior
- reasonable touch targets
- text resizing and browser font preferences
- assistive-technology access to visually hidden text

A visual component should not require replacing a native interactive element with a generic element.

See [Accessibility](accessibility.md) for the current framework baseline, author responsibilities, and basic testing guidance.

## Browser Approach

MiddleClass targets modern browsers without transpilation or compatibility bundles.

For now, modern browsers means the current stable releases of Chrome, Edge, Firefox, and Safari. Internet Explorer and legacy browser-specific compatibility work are out of scope.

Progressive CSS features are acceptable when they simplify the source and fail safely where practical. A new feature should not create a serious usability failure in an otherwise supported browser merely to save a small amount of CSS.

## Evaluating New Features

Before adding an element style, class, variable, or component, ask:

1. Does it solve a common problem for semantic static sites?
2. Can ordinary HTML already express the intent adequately?
3. Does it require a framework class, or does it belong in site-specific CSS?
4. Can it remain understandable in one readable stylesheet?
5. Does it preserve accessibility and predictable overrides?
6. Is the long-term API cost justified by its usefulness?

Recurring layout and presentation needs across adopting websites should inform framework improvements when a small, broadly useful default or public class can replace duplicated site-specific CSS. Prefer existing design tokens, intrinsic sizing and native browser behavior before adding new configuration options or breakpoint rules. Keep isolated requirements local rather than generalizing them into the framework.

Repeated requirements across adopting websites are valuable evidence of missing framework functionality, but duplication alone does not justify a new public class. Distinguish broadly useful structural, accessibility, and interaction patterns from recurring personal design preferences.

Established conventions in other CSS frameworks may inform design decisions, but MiddleClass should not adopt features merely because other frameworks provide them.

When the answer is uncertain, leaving the feature out is usually safer. Sites can add local CSS more easily than the framework can remove an unnecessary public API later.

## Out of Scope

MiddleClass is not intended to become:

- a comprehensive utility framework
- a JavaScript component library
- an application shell or routing system
- a generated design-system pipeline
- a general-purpose icon library
- a collection of highly specialized page templates
- a replacement for site-specific styling

The goal is a dependable semantic foundation with a deliberately small extension layer.
