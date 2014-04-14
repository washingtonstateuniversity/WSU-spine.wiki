An "Overview" menu link is optional and the "Overview" text can be altered. To use a menu item as a header for subpages without itself being a link to a page, simply make the href a hash.

    <li>
        <a href="#">Section of Links</a>
        <ul>
            <li>Subpage</li>
            <li>Subpage</li>
        </ul>
    </li>

To alter the text used for the "Overview" page, provide an alternate title.

    <li>
        <a href="http://...." title="Name of this section">Sectional Page</a>
        <ul>
            <li>Subpage</li>
            <li>Subpage</li>
        </ul>
    </li>

## Special Cases
#### Home Links
Having a home link is expected, standard practice. The Spine framework styles the first nav link by Add `.homeless` to `#spine` in cases when there is no home link.