The Spine framework includes both **layouts** with built-in logic for each breakpoint as well as a columnar **grid** that can be used to build custom layouts with manually controlled behavior through each break. For example, using the `.row.quarters` layout, the framework guesses that in a small view the desired behavior is that each quarter occupy a full width and so `float:none` and `width:100%` are applied in the _small view_ media query. In contrast, using the manual grid, `.column.three-twelfths` will also provide a quarter width column, but clearing, floats, and widths for each breakpoint are controlled with a set of built in classes.

Preset layouts include: single (12 units), halves (6-6), thirds (4-4-4), quarters (3-3-3-3), 

Each class is targeted at a `.row` class and its child `.column` elements. This way, rows and columns can be applied to any set of parent and child elements, whether you want to use a `<section>` or `<ul> for a row and a `<div>` or `<li>` for each column.

    <section class="row halves"></section>

## Manually Controlling the Columnar Grid

`.at-medium-max-width { max-width: 100% !important; }
.at-medium-full-width { width: 100% !important; }
.at-medium-half-width { width: 100% !important; }
.at-medium-third-width { width: 100% !important; }
.at-medium-clear { clear: both !important; }
`