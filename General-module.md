![General module](http://i.imgur.com/XljxL1E.png)

The PHP file for the general module is found in /rows/general_module/general_module.php

The Sass file can be found in /sass/rows/_general-module.scss

The general module row makes use of the [Masonry jQuery plugin](http://masonry.desandro.com/). You will find the carousel config in /js/rows/general-module.js.

The general module is built in such a way that each element can be added or removed, and reordered and still work within the module. This makes it very versatile in that it can be used outside of a columnar layout - such as as a module within a sidebar.


### Settings
Added to the '.general_modules' parent element.

* 'gm_thirds' - Sets the width of the modules to 33.33%, there isn't any other setting as of yet.
* 'center_align' - align the title, caption, copy and button to the center of the promo
* 'equal_height' - Sets the '.content' within each module to the height of the tallest, making them all the same height
* 'masonry' - makes use of the masonry layout (use instead of 'equal_height')

### Usage
To include the general module in a template, add:



	include_once(ABSPATH .'wp-content/themes/patternBank/rows/general_module/general_module.php');

	callGeneralModule();

The ACF field that needs adding to your page or post is called 'General module' - and is a simple repeater.