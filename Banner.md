![Banner row](http://i.imgur.com/w3Mlunk.jpg)

The PHP file for the banner is found in /rows/banner/banner.php

The Sass file can be found in /sass/rows/_banner.scss

### Settings
Added to the '.banner' parent element.

* 'left_align' - align the title, copy and button to the left of the slide
* 'full_height' - will set the banner to viewport height


### Usage
To include the carousel in a template, add:



	include_once(ABSPATH .'wp-content/themes/patternBank/rows/banner/banner.php');

	callBanner(get_queried_object_id());

The 'get_queried_object_id()' is a WordPress function that retrieves the ID of the page, archive or post to use in the ACF repeater. This may not actually be needed...it depends on the situation, but it's there for bullet proofing.

The ACF field that needs adding to your page or post is called 'Banner'.