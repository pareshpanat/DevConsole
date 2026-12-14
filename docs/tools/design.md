# Design

[All tools](README.md) · [Docs hub](../index.md)

- [Color Contrast Checker](#color-contrast-checker)
- [CSS Gradient Generator](#css-gradient-generator)
- [Box Shadow Generator](#box-shadow-generator)
- [Border Radius Generator](#border-radius-generator)
- [Color Palette Generator](#color-palette-generator)

## Color Contrast Checker

Check text and background colors against WCAG AA and AAA, and get a suggested color that passes.

**Open it:** https://www.devconsole.org/tools/contrast-checker

When a pair fails, the checker suggests the nearest text color that reaches 4.5:1 and can apply it in one click. Light grey text on white is the most common failure, and it is hard to read for many people, especially outdoors.

**Do disabled buttons and logos need to pass?** WCAG exempts inactive controls, decoration and logotypes.

**Is a high ratio enough for accessibility?** It is one part. Don't rely on color alone to carry meaning, and make sure keyboard focus is visible.

## CSS Gradient Generator

Design linear, radial and conic gradients with up to eight color stops and copy the CSS.

**Open it:** https://www.devconsole.org/tools/css-gradient-generator

Gradients are drawn by the browser, so they stay sharp at any size and cost no download. If the middle of a two color gradient looks grey or muddy, add a stop with a brighter in between color.

**How do I make a hard edge?** Give two stops the same position.

**Can text on a gradient be accessible?** Yes, if it has enough contrast against the lightest and the darkest part behind it.

## Box Shadow Generator

Build layered CSS box shadows with offset, blur, spread, opacity and inset controls.

**Open it:** https://www.devconsole.org/tools/box-shadow-generator

Realistic elevation usually comes from two or more faint layers: a small tight one close to the element and a larger soft one further down. One dark, heavy shadow tends to look dated.

**Do shadows affect layout?** No. They are painted outside the box without taking up space.

**How do I shadow a transparent PNG's outline?** Use `filter: drop-shadow()`, which follows the visible shape instead of the rectangle.

## Border Radius Generator

Round each corner separately or together, in pixels or percent, and copy the CSS.

**Open it:** https://www.devconsole.org/tools/border-radius-generator

Use pixels for a consistent corner regardless of size. Use percentages for shapes: `50%` turns a square into a circle and a rectangle into an ellipse. A very large pixel value such as `9999px` gives a pill shape.

**How do nested rounded boxes look right?** Make the inner radius equal to the outer radius minus the gap between them.

**Can corners be elliptical?** Yes, with the `a / b` syntax in CSS. This generator makes circular corners.

## Color Palette Generator

Turn one color into a scale of tints and shades plus harmonies, and export CSS variables or Tailwind config.

**Open it:** https://www.devconsole.org/tools/color-palette-generator

Export the scale as CSS custom properties, a Tailwind color object or JSON. Color harmonies, such as complementary and analogous sets, suggest accents that sit well with the base color.

**Which shade should body text use?** Usually one of the darkest on a light background. Confirm it with the contrast checker.

**How many colors does an interface need?** Often one brand color, a set of neutrals, and separate colors for success, warning and error.
