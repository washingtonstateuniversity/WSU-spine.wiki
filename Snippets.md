### Ajax handeling
There are a few case that you will want to make adjustments to content via an ajax call.  The `spine` makes use of `$.observeDOM()` for a few reasons.  The nice thing is that it can be accessed and used as from a deployment stand point.  `$.observeDOM()` is a very useful spine feature that can be used for many things.  An example is to add a watch to the content area, lets say a multipage form for our example.  You wouldn't want to submit an empty form, so you could put

```js
var post_ready, form;

post_ready = false; //if nothing happened why post?
form = $('main form');

$.observeDOM( form, function(){
	//you could put data checks here to and create a `var valid = false;` or such
	post_ready = true;
});
form.on( "submit",  function(e){
	e.preventDefault();
	if( post_ready ){
		$.post(form.attr('action'), form.serialize() ,function(){
			//you callback
		});
	}
});

```
Really, with a little more checks, you could have a full validated form submission with very little code.

### Video 
To constrain embedded videos for responsive behavior at small sizes, the following styles can be applied to a container div.

```css
.iframe-16-9 {
   position: relative;
   padding-bottom: 56.25%; /* 16:9 */
   padding-top: 25px;
   height: 0;
}
```

###Scratchpad