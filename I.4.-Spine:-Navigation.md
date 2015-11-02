## Current Location
All of a site's navigation should be present within the `.sitenav` unordered list. Denoted the current link with a `.current` class on the link's parent li element. Based on the location of the `.current` class, the Spine framework tags the active branch within the navigation tree and collapses non-active branches.

```html
<ul>
	<li class="current"><a href="/go">Go</a></li>
	<li><a href="/cougs">Cougs</a></li>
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


Alternatively you can set the text used for the "Overview" page by provide a `data-overview` attribute.

```html
    <li>
        <a href="http://example.com" title="Name of this section" data-overview="All pages in section">Sectional Page</a>
        <ul>
            <li>Subpage</li>
            <li>Subpage</li>
        </ul>
    </li>
```
Which produces

```html
    <li>
        <a href="" title="Name of this section" data-overview="All pages in section">Sectional Page</a>
        <ul>
            <li><a href="http://example.com" title="Name of this section">All pages in section</a></li>
            <li>Subpage</li>
            <li>Subpage</li>
        </ul>
    </li>
```


## Special Cases
#### Prevent the Home Link
Having a home link is expected, standard practice. Accordingly, the Spine framework styles the first nav link by default. In special cases (such as a home page), add `.homeless` to `nav.spine-sitenav` to prevent the insertion of the home link icon.