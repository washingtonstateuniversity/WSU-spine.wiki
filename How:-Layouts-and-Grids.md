The Spine framework includes both **layouts** with built-in logic for each breakpoint as well as a columnar **grid** that can be used to build custom layouts with manually controlled behavior through each break. For example, using the `.row.quarters` layout, the framework guesses that in a small view the desired behavior is that each quarter occupy a full width and so `float:none` and `width:100%` are applied in the _small view_ media query. In contrast, using the manual grid, `.column.three-twelfths` will also provide a quarter width column, but clearing, floats, and widths for each breakpoint require manual control with a set of built in classes.

## Layouts

Preset layouts include:
* single (12 units)
* halves (6-6)
* thirds (4-4-4)
* quarters (3-3-3-3)
* side-left (8-4)
* side-right (4-8)
* margin-left (9-3)
* margin-right (3-9)
* triptych (3-6-3)

When using layouts, child columns should be numbered "column one", "column two", etc.

	<div class="row thirds">
		<div class="column one"></div>
		<div class="column two"></div>
		<div class="column three"></div>
	</div>

    <section class="row halves"></section>

## Grid

* .at-medium-max-width { max-width: 100% !important; }
* .at-medium-full-width { width: 100% !important; }
* .at-medium-half-width { width: 50% !important; }
* .at-medium-third-width { width: 33.3334% !important; }
* .at-medium-clear { clear: both !important; }
* .at-medium-float-none { float: none !important; }

These classes are available at large, medium, and small views and can be applied on a `.column` by `.column` basis or applied to a `.row` which will apply the rule to all child columns.

## Notes

Each class is targeted at a `.row` class and its child `.column` elements. This way, rows and columns can be applied to any set of parent and child elements, whether you want to use a `<section>` or `<ul>` for a row and a `<div>` or `<li>` for each column.