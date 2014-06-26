## Overview
There are 4 default extensions to the spine prototype.  These extensions are:
* [`framework`](#framework)
* [`search`](#search)
* [`social`](#social)
* [`analytics`](#analytics)


### Example of `spineoptions` usage
```html
<script type="text/javascript">
	var spineoptions={
		search:{
			providers:{
				local:{
					url: "//search.wsu.edu/2013service/searchservice/search.asmx/AZSearch",
					dataType: "jsonp",
					featureClass: "P",
					style: "full",
					maxRows: 12
				} 
			},
			result:{
				appendTo: "#spine-shortcuts",
				showRelated:true,
				relatedHeader:"<hr/>",
				minLength: 2, 
				template:"<li>%s</li>"
			}
		},
		social:{
			provider:"WSU_share",
			script_url:"//repo.wsu.edu/wsu_share/1/",
			channels:[
				"facebook",
				"twitter",
				"Pinterest"
			]
		},
		analytics:{ 
			"google":{
				analytics:{
					"account_id":"UA-XXXXX-XX"
				},
				verification:"XXXXXXXXXXXXXXXXXXXXX"
			},
			"bing":{
				verification:"XXXXXXXXXXXXXXXXXXXXX"
			}
		}
	};
</script>
```

<!-- This is where we go into detail about the default spine extensions
## `framework`


## `search`


## `social`


## `analytics`

-->

