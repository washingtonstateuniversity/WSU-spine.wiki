### Responsive Sizes
The framework is set by default to constrain content at 990px and respond to smaller widths as follows.

* large ( >= 990px )
* medium ( < 990px )
* small ( < 792px )

When necessary, x-large sizes are available. The max-width can be enlarged in increments of three columnar units (198px, the equivalent of one spine) using classes on `#binder`: .max-1188, .max-1386, .max-1584, .max-1782, .max-1980.

```html
<div id="binder" class="hybrid max-1188">
```

### Targetable Sizes
The Spine  framework automatically appends sizes to the `#binder` to obviate the need to write media queries. These classes, unlike the media queries, are entirely device-width agnostic. Size classes appended to `#jacket` are: .size-small ( < 396px ), .size-gt-small ( > 396px ), .size-lt-smallish ( < 694px ), .size-lt-medium ( < 792px ), .size-gt-medium ( > 792px ), .size-lt-large ( < 990px ), .size-gt-large ( > 1188px ), .size-lt-xlarge ( < 1188px ), .size-gt-xlarge ( > 1188px )

```html
<div id="jacket" class="size-large size-lt-xlarge size-gt-small size-gt-smallish size-gt-medium">
```

This eases targeting various device sizes:

```css
.size-lt-large main .column { padding: 2em; } 
```

See the "sizing" function in [ui.spine.framework.js](https://github.com/washingtonstateuniversity/WSU-spine/blob/master/scripts/ui.spine.framework.js).