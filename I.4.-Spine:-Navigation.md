## Current Location
The active link should be denoted with a "current" link on the link's parent li element.

```html
    <ul>
			<li><a href="/">Site Home</a></li>
			<li><a href="">Options</a>
				<ul>
					<li><a href="http://brand.wsu.edu/media/web/">The WSU Web Template</a></li>
					<li><a href="http://brand.wsu.edu/media/web/web-standards">Spine standards</a></li>
				</ul>
			</li>
			<li class="current"><a href="spine.html">The Spine framework</a></li>
			<li><a href="spine.min.html">Minimal Markup</a></li>
		</ul>
```

## Overview Links

An "Overview" menu link is optional and the "Overview" text can be altered. To use a menu item as a header for subpages without itself being a link to a page, simply make the href a hash.

```html
    <li>
        <a href="#">Section of Links</a>
        <ul>
            <li>Subpage</li>
            <li>Subpage</li>
        </ul>
    </li>
```

To alter the text used for the "Overview" page, provide an alternate `title` attribute.

```html
    <li>
        <a href="http://example.com" title="Name of this section">Sectional Page</a>
        <ul>
            <li>Subpage</li>
            <li>Subpage</li>
        </ul>
    </li>
```

## Special Cases
#### Prevent the Home Link
Having a home link is expected, standard practice. Accordingly, the Spine framework styles the first nav link by default. In special cases (such as a home page), add `.homeless` to `nav.spine-sitenav` to prevent the insertion of the home link icon.