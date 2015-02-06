### Ajax handeling
There are a few case that you will want to make adjustments to content via an ajax call.  The `spine` makes use of `$.observeDOM()` for a few reasons.  The nice thing is that it can be accessed and used in the site UI design.  `$.observeDOM()` is a very useful spine feature that can be used for many things.  An example is to add a watch to the content area, lets say a multipage form for our example.  You wouldn't want to submit an empty form, so you could put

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

###Simple reusable confirmation modal
####Perfect for your Custom Apps and web forms
This modal is not only using the jQuery UI but it solves it reproduces most all of the same feature you would expect from native confirmation box (eg: you can't scroll or click anything, you are basicly frozen in place as you should be).
```js
(function($){
	$.wsu_js={
		confirmation_message:function (html_message,callback){
			if($("#mess").length<=0){
				$('body').append('<div id="mess">');
			}
			$("#mess").html( (typeof html_message === 'string' || html_message instanceof String) ? html_message : html_message.html() );
			$( "#mess" ).dialog({
				autoOpen: true,
				resizable: false,
				width: 350,
				minHeight: 25,
				modal: true,
				draggable : false,
				create:function(){
					$('.ui-dialog-titlebar').remove();
					$('body').css({overflow:"hidden"});
				},
				buttons:{
					Yes:function(){
						if($.isFunction(callback.yes)){
							callback.yes();
						}
						$( this ).dialog( "close" );
					},
					No: function() {
						if($.isFunction(callback.no)){
							callback.no();
						}
						$( this ).dialog( "close" );
					}
				},
				close: function() {
					$.wsu_js.close_dialog_modle($( "#mess" ));
				}
			});
		},
		close_dialog_modle: function(jObj){
			jObj.dialog( "destroy" );
			jObj.remove();
			if($(".ui-dialog.ui-widget.ui-widget-content").length<=0){
				$('body').css({overflow:"auto"});
			}
		},
	};
})(jQuery);
```

Example usage is like this (deleting something from the DOM here in this example)
```js

$('.filter-removal').off().on('click',function(e){
	e.preventDefault();
	var self = $(this);
	var area = self.closest('li');
	$.wsu_js.confirmation_message("Are you sure?",{
		"yes":function(){
			area.fadeOut(350,function(){
				area.remove();
			});
		},
		"no":function(){}
	});
});



```

**Note:** you would want to not use the object straight like that 9 of 10 times, but in theory it is just copy paste ready.  



###Scratchpad