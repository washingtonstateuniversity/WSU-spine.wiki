## Body
* Like `html`, the Spine framework leaves the body tag alone for overriding, manipulation and tagging by CMS's and plugins.

## Jacket
* Classes for inheritable styling are attached here.
* The `#jacket` is intended to fill the window width.
* Top-of-page content like billboards that need to fill the width can easily be placed here and will not be constrained or respond to responsive classes.

## Binder
* Classes related to sizing and grid behavior are attached here.
* The `#binder` is intended to constrain content to, by default, 990px wide. When using `.fixed` behavior, the #binder always constrains content to the next smallest breakpoint.

## Main
* Main contains a page's `main` content, determines positioning in relation to the spinal column, and serves accessibility needs.
* Along with the `#binder`, responsive flexing and folding depends upon the `main` element.

### Main Header (Optional)
In the new WSU web standards the historic #siteID header is no longer required. However, if a similar header approach is desired, the Spine framework has built-in basic styles for a similar header called the Main Header.

```html
<main>
<header class="main-header">
	<div class="header-group">
		<sup class="sup-header"><a href="http://site.wsu.edu/">Sup Header</a></sup>
		<sub class="sub-header">Sub Header</sub>
	</div>
</header>
...
</main>
```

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