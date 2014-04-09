## Body
* Like `html`, the Spine framework leaves the body tag alone for overriding, manipulation and tagging by end user CMS's and plugins.

## Jacket
* Classes for inheritable styling are attached here.
* The `#jacket` is intended to fill the window width.
* Top-of-page content like billboards that need to fill the width can easily be placed here and will not be constrained or respond to responsive classes.

## Binder
* Classes related to sizing and grid behavior are attached here.
* The Spine framework, in addition to the media queries that control the majority of responsive behavior, automatically appends size classes to the binder to allow for alternate styling and displaying at different window widths. Unlike the media queries, these classes are device-width agnostic.
* The `#binder` is intended to constrain content to, by default, 990px wide. And additionally, for fixed widths, to constrain content at each descending breakpoint.

## Main
* Main contains a page's `main` content, determines positioning in relation to the spinal column, and serves accessibility needs.
* Along with the `#binder`, responsive flexing and folding depends upon the `main` element.

