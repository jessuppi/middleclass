# Branding

MiddleClass uses a compact `.MC` monogram as its primary logo. The mark is intentionally simple, geometric, and suitable for headers, documentation, and other web surfaces.

## Brand Assets

| Repository path | Purpose |
| --- | --- |
| [`assets/middleclass-logo.svg`](../assets/middleclass-logo.svg) | Canonical horizontal `.MC` monogram for web branding |
| [`assets/middleclass-icon.svg`](../assets/middleclass-icon.svg) | Canonical standalone class dot and browser favicon |

Preserve established asset paths and approved artwork unless a change is explicitly authorized.

## Logo Construction

The logo consists of three elements:

- a blue period representing CSS class syntax
- a dark `M`
- a dark `C`

The standalone `MiddleClass` wordmark is not part of the primary logo. Use the `.MC` mark by itself.

The current SVG is a true vector asset built from SVG circle and path geometry. Do not replace it with an embedded PNG, JPEG, or other raster image.

The letterforms use a subtly softened geometric style:

- the `M` keeps its strong geometric silhouette but uses gently rounded outer corners and softened inner joins
- the `C` uses a smooth curved path with rounded terminals
- the smoothing should remain subtle; the mark should not become bubbly, playful, or resemble a rounded display font

## Geometry

The rendered geometry is intentionally normalized:

- `M`: 92 units wide × 78 units high
- `C`: 92 units wide × 78 units high
- both letters share the same top and bottom bounds
- both letters bottom-align at `y=126`
- the blue period also bottoms at `y=126`
- period center: `y=111`
- period radius: `15`

The equal letter width and height are intentional. The `C` is proportioned wider than a conventional typographic C so that the two-letter monogram has balanced geometric dimensions.

Do not independently resize, stretch, raise, lower, sharpen, or further round the M, C, or period. If the logo is resized, scale the complete SVG uniformly.

## Colors

The primary colors are:

- period and favicon dot: `#2563EB`
- letters: `#0F172A`

| Artwork | Fill | Contrast considerations |
| --- | --- | --- |
| Blue period and favicon dot | `#2563EB` | Check visibility against both light and dark backgrounds |
| Dark M and C | `#0F172A` | Intended for light backgrounds; may be difficult to distinguish on dark surfaces |

Keep these fixed colors for the standard logo and icon unless a deliberate alternate branding variant is introduced later. Use 3:1 as a reference when assessing essential brand-artwork visibility, not a guarantee that every element meets it on every background. Choose suitable presentation backgrounds rather than automatically inverting or recoloring the artwork. Evaluate ordinary interface text and controls separately.

## SVG Canvas

The primary logo asset uses a normalized zero-origin canvas:

```svg
viewBox="0 0 221.9 81.9"
```

A shared `translate(-31.05 -46.05)` group positions the original circle and letter paths within that canvas. The canvas normalization targeted approximately 1.95 units of padding (2.5% of the nominal 78-unit monogram height) on each edge. This is a construction target, not a verified statement of exact visible padding: actual bounds must account for the C's 18-unit stroke, rounded terminals and curve extrema. The original circle and path coordinates, colors, stroke settings and relative element positions remain unchanged.

The `.MC` mark is a single monogram, not an emblem beside a separate wordmark. Emblem-to-wordmark height and gap ratios therefore do not apply. Preserve its intentional internal asymmetry. For future canvas refinements, measure the complete rendered monogram and adjust the shared canvas or translation without independently stretching or repositioning its components.

When embedding the logo, size the SVG through its rendered width or height rather than editing its internal coordinates.

## Web Usage

Preferred logo HTML:

```html
<img src="/assets/middleclass-logo.svg" alt="MiddleClass">
```

When the logo is already inside a link whose purpose is clear from surrounding context, keep the accessible name concise and avoid adding duplicate visible branding text purely for labeling.

The SVG should remain the canonical source for web use. Raster exports may be created when a platform requires them, but they should be generated from the SVG rather than becoming the source artwork.

## Favicon

The favicon intentionally uses only the blue class dot rather than the full `.MC` mark. This keeps the icon simple and legible at very small browser-tab sizes.

The canonical favicon asset is:

[`assets/middleclass-icon.svg`](../assets/middleclass-icon.svg)

### Favicon artwork bounds

Center the blue circle mathematically on a transparent square canvas. The circle spans 87.5% of the canvas, leaving 6.25% padding on each side.

| Property | Value |
| --- | --- |
| SVG viewBox | `0 0 512 512` |
| Center | `256,256` |
| Radius | 224 units |
| Diameter | 448 units |
| Padding on each edge | 32 units |
| Fill | `#2563EB` |

This sizing is derived from the [IBM Carbon icon contribution guidelines](https://v10.carbondesignsystem.com/contributing/contribute-icons/); it is a project convention, not a mandatory web standard. At 16px the dot measures 14px across with 1px of padding on each side. At 32px it measures 28px with 2px of padding. These proportions are a project design choice.

If a platform requires a maskable application icon, prepare a separate export. Keep essential artwork inside the [W3C maskable icon safe zone](https://www.w3.org/TR/appmanifest/#icon-masks), a centered circle with a radius of 40% of the shorter canvas dimension. Keep the browser favicon at the dimensions above.

Keep the favicon artwork to one native SVG circle. Omit letters, wordmarks, gradients and shadows.

### HTML integration

Preferred HTML:

```html
<link rel="icon" href="assets/middleclass-icon.svg" type="image/svg+xml" sizes="any">
```

Keep the dot perfectly centered. If additional favicon formats are ever required for a specific platform, derive them from this SVG while keeping `middleclass-icon.svg` as the canonical source.

## SVG Source Requirements

These requirements apply to both the horizontal logo and the standalone favicon.

- Use readable UTF-8 SVG with the standard namespace, a valid viewBox and a concise `<title>MiddleClass</title>`.
- Omit fixed root width and height attributes.
- Omit redundant root role and ARIA attributes, descriptions and unused IDs in external SVG brand assets. When embedding either asset with `<img>`, provide meaningful alt text or use `alt=""` for decorative use.
- Use native vector paths and shapes. Preserve approved geometry, coordinate precision, stroke widths, line caps and joins.
- Keep artwork static and self-contained, without scripts, event handlers, animation, embedded raster images, external resources, runtime font dependencies, unnecessary filters or editor metadata.
- Use two-space indentation, uppercase absolute path commands, comma-separated coordinate pairs, single spaces between commands and coordinate pairs, space-separated transform arguments, uppercase hexadecimal colors and a single trailing newline.
- Prefer up to six decimal places for numerical geometry, including path coordinates, stroke dimensions, viewBox values and transforms. Remove redundant trailing zeros, retain leading zeros for fractions (for example, `0.5`, not `.5`), and normalize negative zero to `0`. Retain more precision when necessary; verify visible bounds and stroke extents before rounding existing values.
- Order attributes by geometry, fill and stroke, followed by transforms where applicable. Preserve useful comments identifying the class dot and letterforms; component labels such as `Emblem` and `Wordmark` are only appropriate when those are genuinely separate components.
- Apply square canvas and artwork padding requirements exclusively to the standalone favicon.
- Do not impose arbitrary file-size targets or rewrite approved geometry solely for source-format uniformity.

## Integration and Verification

- Preserve the existing logo and favicon URLs, HTML accessible names and intrinsic aspect ratios when integrating or updating assets.
- Inspect both SVGs at 16, 32, 48 and 96px on relevant light and dark backgrounds; check the small favicon dot and the full `.MC` mark separately.
- For any approved geometry change, measure visible artwork bounds including stroke extents, confirm there is no clipping or distortion, and compare small-size raster previews before and after.
- Verify actual browser-tab rendering, header sizing, accessible naming, asset delivery and SVG MIME types after deployment. Source inspection and documentation alone do not establish that browser tests have passed.

## Graphics Direction

Future MiddleClass graphics should follow the same visual character as the logo:

- clean
- modern
- geometric
- subtly softened
- minimal
- web-oriented
- low-detail
- easy to recognize at small sizes

Avoid ornamental typography, glossy effects, faux-3D treatments, unnecessary gradients, overly rounded letterforms, and visual clutter. The branding should feel like a lightweight developer tool rather than a corporate or decorative identity.
