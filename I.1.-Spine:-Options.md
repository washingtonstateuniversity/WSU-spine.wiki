## Colors

Available spine colors are: .crimson, .gray, .gray-lightest, .gray-lightly, .gray-lighter, .gray-light, .gray-dark, .gray-darker, .gray-darkest. Colors correspond to the crimson and gray shades specified in our [brand standards](http://brand.wsu.dev/visual/colors/). Assign your preferred color class to `#spine`.

Currently, spine coloring is handled by `#spine #glue:before`. As is the general rule, css targeted at the spine is a bad idea, and especially so with `#glue:before`. rather than overriding, please take the time to raise an issue here if you are running into a bug with styling the spinal column.

## Bleed

The spine can be bled off page left by assigning `.bleed` to `#spine`. Bleed does not apply to the cropped spine.

## Opacity

With care, each of the spine colors can be given a subtle transparency to great effect. For each color other than crimson, this effect can be achieved by adding a "velum" class to your chosen color: `.velum-05` (opacity: 95), `.velum-10` (opacity: 90),`.velum-15`(opacity: 85).

### Crimson Transparency
Using the opacity attribute to achieve transparency on a crimson spine will not end well. The resulting colors are very likely to turn pink or at least be washed out, both of which are unacceptable. Therefore, to achieve transparency with a crimson spine, a `background-image` will be necessary, at least until filters like `darken` and `multiply` become widely available via CSS. When adding a spine background image, remember to account for each of the views of the spine on smaller devices.

## Cropped and Spineless