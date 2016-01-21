## Size
The Spine framework attempts to center content within the browser window. Accordingly, the content is wrapped in a container (#binder) with a default width of 990px. Media queries and "fixed" and "hybrid" grids assume this width for their default behavior. Additionally, extra large sizes are available by affixing one of the following classes to `#binder`:

```css
.max-1188 { max-width: 1188px; }
.max-1386 { max-width: 1386px; }
.max-1584 { max-width: 1584px; }
.max-1782 { max-width: 1782px; }
.max-1980 { max-width: 1980px; }
```

## Layouts

For a live example, please see the testing pages located on the [WSU repo](http://repo.wsu.edu/spine/develop/tests/columns.html).  

The Spine framework includes both **layouts** with built-in logic for each breakpoint as well as a columnar **[grid](#grid)** that can be used to build custom layouts with manually controlled behavior at each break. For example, using the `.row.quarters` layout, the framework guesses that in a small view the desired behavior is that each quarter occupy a half width and so `width:50%` is applied in the _small view_ media query. In contrast, using the manual grid, `.column.three-twelfths` will also provide a quarter width column, but clearing, floats, and widths for each breakpoint require manual control with a set of [built in classes](https://github.com/washingtonstateuniversity/WSU-spine/wiki/Layouts-and-Grids#grid).

Preset layouts include:
<table width="640px">
<tr>
	<th width="640px" colspan="12">twelve columns</th>
</tr>
<tr>
	<td width="8%">1</td>
	<td width="8%">1</td>
	<td width="9%">1</td>
	<td width="8%">1</td>
	<td width="8%">1</td>
	<td width="9%">1</td>
	<td width="8%">1</td>
	<td width="8%">1</td>
	<td width="9%">1</td>
	<td width="8%">1</td>
	<td width="8%">1</td>
	<td width="9%">1</td>
</tr>
</table>

<table width="640px">
<tr>
	<th width="640px">.row.single</th>
</tr>
<tr>
	<td width="100%" bgcolor="gray">12</td>
</tr>
</table>

<table width="640px">
<tr>
	<th width="640px" colspan="2">.row.halves</th>
</tr>
<tr>
	<td width="50%" bgcolor="gray">6</td>
	<td width="50%" bgcolor="gray">6</td>
</tr>
</table>

<table width="640px">
<tr>
	<th width="640px" colspan="3">.row.thirds</th>
</tr>
<tr>
	<td width="33%" bgcolor="gray">4</td>
	<td width="34%" bgcolor="gray">4</td>
	<td width="33%" bgcolor="gray">4</td>
</tr>
</table>

<table width="640px">
<tr>
	<th width="640px" colspan="4">.row.quarters</th>
</tr>
<tr>
	<td width="25%" bgcolor="gray">3</td>
	<td width="25%" bgcolor="gray">3</td>
	<td width="25%" bgcolor="gray">3</td>
	<td width="25%" bgcolor="gray">3</td>
</tr>
</table>

<table width="640px">
<tr>
	<th width="640px" colspan="2">.row.side-left</th>
</tr>
<tr>
	<td width="34%" bgcolor="gray">4</td>
	<td width="66%" bgcolor="gray">8</td>
</tr>
</table>

<table width="640px">
<tr>
	<th width="640px" colspan="2">.row.side-right</th>
</tr>
<tr>
	<td width="66%" bgcolor="gray">8</td>
	<td width="34%" bgcolor="gray">4</td>
</tr>
</table>

<table width="640px">
<tr>
	<th width="640px" colspan="2">.row.margin-left</th>
</tr>
<tr>
	<td width="25%" bgcolor="gray">3</td>
	<td width="75%" bgcolor="gray">9</td>
</tr>
</table>

<table width="640px">
<tr>
	<th width="640px" colspan="2">.row.margin-right</th>
</tr>
<tr>
	<td width="75%" bgcolor="gray">9</td>
	<td width="25%" bgcolor="gray">3</td>
</tr>
</table>

<table width="640px">
<tr>
	<th width="640px" colspan="3">.row.triptych</th>
</tr>
<tr>
	<td width="25%" bgcolor="gray">3</td>
	<td width="50%" bgcolor="gray">6</td>
	<td width="25%" bgcolor="gray">3</td>
</tr>
</table>


When using layouts, child columns should be numbered "column one", "column two", etc.

```html
<div class="row thirds">
	<div class="column one"></div>
	<div class="column two"></div>
	<div class="column three"></div>
</div>
```

### Spacing

For a live example, please see the testing pages located on the [WSU repo](http://repo.wsu.edu/spine/develop/tests/spacing.html).  

#### Gutters

Gutters are the horizontal spacing between columns. Because gutters in the middle of a layout are additive, whereas those on the sides are not, inner gutters have to be a fraction of the outer. Columns within halves, thirds, and quarters each require separate style rules. This happens automatically with each of our default layouts by adding `.gutter` to the `.row`. Guttering can only be applied to a `.row`, however guttering can be canceled on an individual column with `.column.gutterless`. Gutters can be 2em, wide (4em), or narrow (1em). <sup>[ref](https://github.com/washingtonstateuniversity/WSU-spine/blob/master/styles/sass/skeleton/_gutter.scss)</sup>

```css
.halves.gutter.wide .column.one,
.halves.gutter.wide .column:nth-of-type(2n+3),
.side-left.gutter.wide .column.one,
.side-right.gutter.wide .column.one {
  padding-left: 4em;
  padding-right: 2em; }

.gutter.narrow .column,
.guttered.narrow {
  padding-left: 0.5em;
  padding-right: 0.5em; }
```

#### Padding

Classes for adding padding to complement or parallel gutters are available in several combinations. Padding can use the default spacing of 2ems, wide/tall (4ems), or narrow/short (1em). Top, right, bottom, and left can also be targeted individually with each of the available widths.

```css
.pad .column,
.padded {
	padding: 2em; }
```

**Sides** (left and/or right)

```css
.pad-sides.wide .column,
.padded-sides.wide {
	padding-left: 4em;
	padding-right: 4em; }
.pad-right.wide .column,
.padded-right.wide {
	padding-right: 4em; }
```

**Ends** (top and/or bottom)

```css
.pad-ends.tall .column,
.padded-ends.tall {
	padding-top: 4em;
	padding-bottom: 4em; }
.pad-top.tall .column,
.padded-top.tall {
	padding-top: 4em; }
```

As usual, classes can be applied on a row or column by column basis. To apply to child columns of a row, use the active verb `.pad` on the `.row`. To apply to a column, use the passive adjective `.padded` on the `.column`. View all [padding classes](https://github.com/washingtonstateuniversity/WSU-spine/blob/master/styles/sass/skeleton/_pad.scss).

#### Equalizing
Adding `.equalize` to a `.row` will equalize the height of each column by making them all the height of the tallest column. Equalizing is canceled in "small" device views when columns are stacked.

```html
<section class="row thirds equalize">
	<div class="column one"></div>
	<div class="column two"></div>
	<div class="column three"></div>
</section>
```

## Grid

Twelfths include both a humane and programmatic class for automatic numbering: twelfths-1, twelfths-2, etc. For x-large sizes and the cropped spine, there's no harm in having more than twelve twelfths in a row.

```css
.one-twelfths, .twelfths-1 {
  width: 66px; }
.one-twelfths-max, .twelfths-1-max {
  max-width: 66px; }
.one-twelfths-tall, .twelfths-1-tall {
  height: 66px; }
.two-twelfths, .twelfths-2 {
  width: 132px; }
```

When using a fluid grid, twelfths are set in percents and are only available for widths.

```css
.fluid .one-twelfths, .fluid .twelfths-1 {
  width: 8.33333%; }
.fluid .two-twelfths, .fluid .twelfths-2 {
  width: 16.66667%; }
.fluid .three-twelfths, .fluid .twelfths-3 {
  width: 25.0%; }
.fluid .four-twelfths, .fluid .twelfths-4 {
  width: 33.33333%; }
```

Manual control of the grid for responsive behavior at each size is as follows:

```css
.at-medium-max-width { max-width: 100% !important; }
.at-medium-full-width { width: 100% !important; }
.at-medium-half-width { width: 50% !important; }
.at-medium-third-width { width: 33.3334% !important; }
.at-medium-clear { clear: both !important; }
.at-medium-float-none { float: none !important; }
```

These classes are available at large, medium, and small views and can be applied on a `.column` by `.column` basis or applied to a `.row` which will apply the rule to all child columns.

## Notes

Each class is targeted at a `.row` class and its child `.column` elements. This way, rows and columns can be applied to any set of parent and child elements, whether you want to use a `<section>` or `<ul>` for a row and a `<div>` or `<li>` for each column.