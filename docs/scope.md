# Scope

MiddleClass provides a clean, responsive CSS foundation for semantic static websites.

Development is guided by practical requirements shared across real-world static websites, particularly the maintainer's own adopting sites. Improvements should remain broadly useful to other developers without trying to accommodate every conceivable use case. Prefer modern native HTML and CSS solutions that reduce recurring site-specific styling without adding unnecessary framework complexity.

MiddleClass favors modern browser capabilities while preserving the familiarity of conventional HTML and CSS. Responsive behavior should generally follow available space, content requirements, and intrinsic sizing rather than assumptions about device categories.

The framework should remain approachable to developers accustomed to traditional stylesheet-based web development. Modern implementation techniques should reduce complexity rather than introduce unnecessary terminology, markup, or architectural requirements.

The project is intended to:

- make ordinary semantic HTML look intentional without requiring component classes
- remain one readable CSS file with no build step
- keep selectors understandable and easy for site stylesheets to override
- provide a small, deliberate public class API for layout and presentation choices that HTML cannot express by itself
- support static hosting such as GitHub Pages and Cloudflare Pages
- avoid unnecessary tooling, dependencies, and rigid component markup structures

## Boundaries

MiddleClass is a CSS foundation, not an application framework. The project does not plan to include:

- JavaScript widgets
- utility-class generation
- CSS preprocessors
- package-manager requirements
- framework adapters
- general-purpose icon libraries
- bundled fonts
- application state or routing

The embedded Font Awesome down-chevron is a narrowly scoped control affordance shared by native single-selects and dropdown triggers, not an author-facing icon collection.

See [Architecture](architecture.md) for the public API boundaries and criteria for accepting new framework features.
