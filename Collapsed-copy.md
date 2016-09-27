![Collapsable copy](http://i.imgur.com/BSMzlFG.png)

The PHP file for the collapsable copy is found in /rows/collapsable_copy/collapsable_copy.php

The Sass file can be found in /sass/rows/_collapsable-copy.scss

### Settings
There are no settings for this row at this time, though it may be worth adding a 'data-height' attribute so we can set the collapsed height when the function is called.


### Usage
To include this row in a template, add:



	include_once(ABSPATH .'wp-content/themes/patternBank/rows/collapsable_copy/collapsable_copy.php');

	callCollapsedCopy();



The ACF field that needs adding to your page or post is called 'Collapsable copy'.