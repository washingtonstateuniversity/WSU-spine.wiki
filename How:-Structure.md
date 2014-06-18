## Body
* Like `html`, the Spine framework leaves the body tag alone for overriding, manipulation and tagging by CMS's and plugins.

## Jacket
* Classes for inheritable styling are attached here.
* The `#jacket` is intended to fill the window width.
* Top-of-page content like billboards that need to fill the width can easily be placed here and will not be constrained or respond to responsive classes.

## Binder
* Classes related to sizing and grid behavior are attached here.

### Responsive Sizes (media queries)
The binder is set by default to constrain content at 990px and respond to smaller widths as follows.

* large ( >990px )
* medium ( 792px< | <990px )
* small ( <792px )

When necessary, x-large sizes are available. The max-width can be enlarged in increments of three columnar units (198px, the equivalent of one spine) using classes on `#binder`: .max-1188, .max-1386, .max-1584, .max-1782, .max-1980.

```html
<div id="binder" class="hybrid max-1188">
```

### CSS Targetable Sizes
The Spine  framework, in addition to the media queries that control responsive behavior, automatically appends sizes to the `#binder` to obviate the need to write media queries. These classes are entirely device-width agnostic. Size classes appended to `#jacket` are: .size-small ( < 396 ), .size-gt-small ( > 396 ), .size-lt-smallish, .size-lt-medium ( < 792 ), .size-gt-medium ( > 792 ), .size-lt-large ( < 990 ), .size-gt-large ( > 1188 ), .size-lt-xlarge ( < 1188 ), .size-gt-xlarge ( > 1188 )

```html
<div id="jacket" class="size-large size-lt-xlarge size-gt-small size-gt-smallish size-gt-medium">
```

This eases targeting various device sizes:

```css
.size-lt-large main .column { padding: 2em; } 
```

See the "sizing" function in [ui.spine.framework.js](https://github.com/washingtonstateuniversity/WSU-spine/blob/master/scripts/ui.spine.framework.js).
* The `#binder` is intended to constrain content to, by default, 990px wide. And additionally, for fixed widths, to constrain content at each descending breakpoint.

## Main
* Main contains a page's `main` content, determines positioning in relation to the spinal column, and serves accessibility needs.
* Along with the `#binder`, responsive flexing and folding depends upon the `main` element.

### Main Header (Optional)


### Main Footer

## Spine
Structurally, the `#spine` follows `main`, even though in presentation, the spine precedes the `main` content. The decreases the chances of page content overlapping the spine and follows the best practice of leading with page-specific content.

The spine contains the following sections.
* .spine-**header**
    * #wsu-**signature**
* .spine-**actions**
    * .spine-**search**
    * .spine-**contact**
    * .spine-**share**
    * .spine-**print**
* .spine-**navigation**
    * .spine-**sitenav**
    * .spine-**offsitenav**
* .spine-**footer**
    * .spine-**social-channels**
    * .spine-**global-links**