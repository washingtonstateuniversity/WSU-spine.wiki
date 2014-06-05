Be default, each Spine tool section is hidden and generated on page load behind the scenes. T

###Search
By default, the search tool uses a custom implementation of jQuery UI's autocomplete to provide search result shortcuts from the [WSU A-Z Index](http://index.wsu.edu) on the second key press. On submit, search routes to [search.wsu.edu](http://search.wsu.edu) with tabs for local, wsu.edu, and staff and faculty results. To use an alternate source for shortcuts... To use an alternate search provider... Additionaly, the search tool can be wholly overridden (see below).

###Contact


###Share

###Print

###Custom Tools
####Bring your own markup
To provide a site specific tool section, insert a matching `ID` in your markup and spine.js will not generate that section. So, for example, if an `id` of `#wsu-search` exists within `#spine`, spine.js will leave it to you to provide the search form, search input, and form action.