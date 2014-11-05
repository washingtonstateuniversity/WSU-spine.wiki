Listed below are some of the public functions that can be used outside of the general spine implementation.  These functions can be used to provide powerful and dynamic User Interfaces.

### `$().stripClass`
This function works to clear a set of class via a pattern instead of requiring you to be exact.  In the spine we have
```js
	jacket.stripClass("size-").addClass('foo bar');
```
Which in this case the `$('#jacket')` element is having all classes that match the `size-` pattern are removed.  The function is also chainable so in our example we add new classes.  There are many usage cases, and please [suggest a Snippet](https://github.com/washingtonstateuniversity/WSU-spine/wiki/Snippets) if you have a great example you use.


### `$().refresh`
This function works to refresh all data of a jQuery element that has been put in to memory already.  When you have already do the tree look up on an element, it's nice to only refresh it's data instead of looking it up again.  In the spine we have
```js
			spine = self._get_globals("spine").refresh();
```
Which in this case the `self._get_globals("spine")` is the `#spine` element which is stored with in a globally accessible variable.  When we want to grab that element, we don't have to look it up again, we just grab the new data.  There are many usage cases, and please [suggest a Snippet](https://github.com/washingtonstateuniversity/WSU-spine/wiki/Snippets) if you have a great example you use.

### `$.runTemplate()`
(More information to come...)

### `$.whenAll()`
(More information to come...)

### `$.is_iOS()`
(More information to come...)

### `$.is_Android()`
(More information to come...)

### `$.observeDOM()`
(More information to come...)

### `$.spine._get_globals()`
(More information to come...)

### `$.spine._set_globals()`
(More information to come...)
