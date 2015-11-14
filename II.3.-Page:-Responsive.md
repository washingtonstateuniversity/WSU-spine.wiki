## Primary Viewport Targets
The framework is set by default to constrain content at 990px (not "mobile first") and respond to smaller widths as follows.

* large ( >= 990px ), for desktops and iPads and the like in landscape
* medium ( < 990px ), for tablets and phablets
* small ( < 792px ), for smart phones

### X-Large Viewports
When necessary, x-large sizes are available. The max-width can be enlarged in increments of three columnar units (198px, the equivalent of one spine) using classes on `#binder`: .max-1188, .max-1386, .max-1584, .max-1782, .max-1980.

```html
<div id="binder" class="hybrid max-1188">
```

## Responsive behavior

In an effort to be as flexible as possible, the Spine framework supports both fixed and fluid grid behavior, as well as a hybrid that is both/and.

### Hybrid 
When `.hybrid` is assigned to #binder, each grid column is a fixed pixel width above 792px wide and a fluid percentage width below. This popular approach enables designs with set, predictable dimensions on the desktop and tablets while making the full width of small devices available. By default, _the base font size jumps up on small devices and with it, any units within `main` that are em-based._ Hybrid behavior is the **default**. <sup>[e.g.](https://repo.wsu.edu/spine/1/tests/grid_fluid.html)</sup>

### Fluid 
When `.fluid` is assigned to `#binder`, grid columns are always percentages and bend before breaking and stacking. Fluid `.row`s are set to `width: 100%` so that  fluid layouts always expand to the full width of the `#binder`. In conjunction with the max-widths available for the `#binder`, designs can be created to fluidly fill screens up to 1980px wide. By default, _the base font size jumps up on small devices and with it, any units within `main` that are em-based._ <sup>[e.g.] (https://repo.wsu.edu/spine/1/tests/grid_fluid.html)</sup>

### Fixed
Fixed behavior is available for designs that require consistency in proportion and relative positioning at all device sizes. Grid columns are always pixel based and change size only once for the small view (full widths and third widths becoming 396px wide). The base font size of `main` remains constant. To minimize the distance between breakpoints, only when `.fixed` and additional view is available between medium and small that reveals the spine and "small" layouts. <sup>[e.g.] (https://repo.wsu.edu/spine/1/tests/grid_fixed.html)</sup>


## Targetable Sizes
The Spine  framework automatically appends sizes to the `#binder` to obviate the need to write media queries. These classes, unlike the media queries, are entirely device-width agnostic. Size classes appended to `#jacket` are: .size-small ( < 396px ), .size-gt-small ( > 396px ), .size-lt-smallish ( < 694px ), .size-lt-medium ( < 792px ), .size-gt-medium ( > 792px ), .size-lt-large ( < 990px ), .size-gt-large ( > 1188px ), .size-lt-xlarge ( < 1188px ), .size-gt-xlarge ( > 1188px )

```html
<div id="jacket" class="size-large size-lt-xlarge size-gt-small size-gt-smallish size-gt-medium">
```

This eases targeting various device sizes:

```css
.size-lt-large main .column { padding: 2em; } 
```

See the "sizing" function in [ui.spine.framework.js](https://github.com/washingtonstateuniversity/WSU-spine/blob/master/scripts/ui.spine.framework.js#L149).

### Showing and Hiding

Using the dynamic, javascript dependent sizing attached to `#jacket`, the visibility of elements can be targeted to certain views as follows ("lt" means "less than", and "gt" means "greater than").

```css
.size-lt-small-only,
.size-small-only,
.size-gt-small-only,
.size-lt-medium-only,
.size-medium-only,
.size-gt-medium-only,
.size-lt-large-only,
.size-large-only,
.size-gt-large-only,
.size-lt-xlarge-only,
.size-xlarge-only,
.size-gt-xlarge-only
```

Alternately, manual controls that rely only on media queries can be employed as follows.

```css
.at-medium-display-block,
.at-medium-display-none,
.at-small-display-block,
.at-small-display-none,
...etcetera
```