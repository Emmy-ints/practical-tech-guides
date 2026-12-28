# ARIA Roles Explained: When to Use Them and When Not To

## Use native HTML first

Buttons, links and headings already carry meaning for assistive technology. Use native elements before reaching for ARIA.

The first rule of ARIA is not to use it when a native element works.

## Common roles

Roles such as navigation, dialog and alert describe what a region is for. Use them only where native elements cannot express the purpose.

Test with a screen reader.

## Avoid common mistakes

Do not add roles that contradict the element, and do not hide focusable elements from assistive technology.

Keep ARIA attributes in step with the page state.

## A worked example

A developer replaces a clickable div with a real button, which removes the need for extra role attributes. A screen reader then announces the control correctly.

## Common mistakes to avoid

Adding ARIA roles to every element, and changing native meaning, confuse users. Do not hide focusable controls from assistive technology.

## Final thoughts

Native HTML first, ARIA only where needed, and test with a screen reader. [SoftwareSolutions.net](https://softwaresolutions.net/) also has an ARIA roles cheat sheet.
