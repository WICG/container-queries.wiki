This document defines some concepts related to the features and spec being discussed in this repository.

**Terms:**

- [Element Queries](#element-queries)
- [Container Queries](#container-queries)
- [Element-Percentage Units]()

# Element Queries

Element Queries are the idea of writing CSS that queries properties of an element in an HTML document for the purpose of styling. This can be done at the level of a selector (with something like like a pseudo-class or attribute selector) or at the level of a stylesheet (with a new custom at-rule that holds a stylesheet)

## Element Query Features

- `width` based on the element's `offsetWidth`
- `height` based on the element's `offsetHeight`
- `aspect-ratio` based on the container's `width/height`
- `characters` based on the number of characters of text in the element's `innerHTML` or `value`
- `children` based on the number of child elements
- `scroll` based on the element's `scrollLeft`, `scrollTop`, `scrollWidth`, and `scrollHeight`

> Should we add more features here?

# Container Queries

Container queries are the idea of defining an element in an HTML document as a 'container', and querying properties of that container for the purpose of styling the container and its child elements.

## Container Query Features

- `width` based on the container's `offsetWidth`

> Should `height` relating to the container's `offsetHeight` be included as a Container Query feature?

> Should `aspect-ratio` relating to the containers `width/height` be included as a Container Query feature?

> Should `aspect-ratio` relating to the container's `width/height` be included as a Container Query feature?

> Should `characters` relating to the number of characters of text in the element's `innerHTML` or `value` be included as a Container Query feature?

> Should `children` relating to the number of child elements be included as a Container Query feature?

> Should `scroll` relating to the element's `scrollLeft`, `scrollTop`, `scrollWidth`, and `scrollHeight` be included as a Container Query feature?

# Element-Percentage Units

A new set of units similar to the [viewport-percentage units](https://drafts.csswg.org/css-values/#viewport-relative-lengths) `vw`, `vh`, `vmin`, `vmax` that are based on percents of an element's width and height.

- `ew` equal to `offsetWidth / 100` in pixels
- `eh` equal to `offsetHeight / 100` in pixels
- `emin` equal to `Math.min(offsetWidth, offsetHeight) / 100` in pixels
- `emax` equal to `Math.max(offsetWidth, offsetHeight) / 100` in pixels