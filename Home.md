Welcome to the <b>WSU Spine framework</b>.

Start with the [standard markup](https://github.com/washingtonstateuniversity/WSU-spine/blob/master/spine.html).
 
### Styles
 
```html
<link href="//repo.wsu.edu/spine/1/spine.min.css" />
```

This single CSS file includes a CSS reset, default styles, responsive styles, and finally the styling for the spinal column itself.
 
### Scripts

First, the Spine relies on jQuery and jQuery UI. For the time being, we're sticking with jQuery 1.10.2 to preserve support for IE8. Additional scripts needed for a specific site can be added, including libraries like Modernizr.

```html
<script src="http://ajax.googleapis.com/ajax/libs/jquery/1.10.2/jquery.min.js"></script>
<script src="http://ajax.googleapis.com/ajax/libs/jqueryui/1.10.3/jquery-ui.min.js"></script>
```

Secondly, we need the Spine-specific javascript.

```html
<script src="//repo.wsu.edu/spine/1/spine.min.js"></script>
```

### Markup

In addition to these assets, the Spine requires some minimal markup.

```html
	<html>
		<body>
			<div id="jacket">
			<div id="binder">
				<main>
					Content
				</main>
				<div id="spine" class="spine-column">
					<div id="glue" class="spine-glue">
						University Signature
						Tools
						Nav (Unordered List)
						Social Channels
						Global Footer
					</div>
				</div>
			</div>
			</div>
		</body>
	</html>
```

The `#jacket` is the outermost wrapper and fills the window width. The `#binder` is a container that serves to constrain the maximum width of content. Both are necessary for Spine positioning and responsive behavior.

And now for [the spinal column](https://github.com/washingtonstateuniversity/WSU-spine/wiki/I.1.-Spine:-Options)...