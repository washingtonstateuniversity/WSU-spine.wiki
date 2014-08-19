## Colors

Available spine colors are: `.crimson`, `.gray`, `.gray-lightest`, `.gray-lightly`, `.gray-lighter`, `.gray-light`, `.gray-dark`, `.gray-darker`, `.gray-darkest`. Colors correspond to the crimson and gray shades specified in our [brand standards](http://brand.wsu.dev/visual/colors/). Assign your preferred color class to `#spine`.

Currently, spine coloring is handled by `#spine #glue:before`. As is the general rule, css targeted at the spine is a bad idea, and especially so with `#glue:before`. Rather than overriding, unawares of potential side-effects, please take the time to [raise an issue](https://github.com/washingtonstateuniversity/WSU-spine/issues?state=open) here if you are running into a bug with styling the spinal column.

## Bleed

The spine can be bled off page left by assigning `.bleed` to `#spine`. Bleed does not apply to the cropped spine. This may be considered the default state of the spinal column. Removing `.bleed` will return #spine to its 198px width.

## Opacity

With care, each of the spine colors can be given a subtle transparency to great effect. For each color other than crimson, this effect can be achieved by adding a "vellum" class to your chosen color: `.vellum-05` (opacity: 95), `.vellum-10` (opacity: 90),`.vellum-15`(opacity: 85).

### Crimson Transparency
Using the opacity attribute to achieve transparency on a crimson spine will not end well. The resulting colors are very likely to turn pink or at least be washed out, both of which are unacceptable. Therefore, to achieve transparency with a crimson spine, a `background-image` will be necessary, at least until filters like `darken` and `multiply` become widely available via CSS. When adding a spine background image, remember to account for each of the views of the spine on smaller devices.

## Cropped
On site home pages only, the spinal column may be cropped. Adding `.cropped` to `#spine` will crop the spinal column at 198px height, just below the tools. Spine tools are still available and function identically to the full spine. The cropped spine is only "cropped" at large and x-large sizes since the spine is hidden at smaller views.

### Spineless
Because the absence of the full spine opens up the 198px usually occupied by the spine, adding `.spineless` to `#binder` removes the 198px left margin on <main> to enable our layouts and grid columns to fill the full 990px or more of the #binder.

### Navigation
Currently, you are on your own to provide an alternate navigational scheme with a cropped spine.

### Looseleaf Footer
Because the contents of the spine footer are still required on a homepage, we've made it easy to replicate the styling of the spine footer in a more horizontal layout by simply using the same markup and adding `.looseleaf` to `.spine-footer` in its new location on the page.