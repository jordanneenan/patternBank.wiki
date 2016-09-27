![Carouseol mockup](http://i.imgur.com/5UhJi46.png)

The PHP file for the carousel is found in /rows/carousel.carousel.php

The Sass file can be found in /sass/rows/_carousel.scss

The carousel row makes use of the [Slick Carousel jQuery plugin](http://kenwheeler.github.io/slick/). You will find the carousel config in /js/rows/carousel.js - where you can change the delay time, animation speed, removing the pips and arrows, add callback functions and much more. For a full list of settings, visit the plugin page.

The carousel always displays at full viewport height - so a fixed height adjustment will have to be added in the Sass file if needed. To do this, simply change the '$carouselHeight' variable in the carousel Sass file. It is likely that this variable will need to be updated for each screen resolution.


### Settings
Added to the '.carousel' parent element.

* 'left-align' - align the title, copy and button to the left of the slide


### Usage
To include the carousel in a template, add:



	include_once(ABSPATH .'wp-content/themes/patternBank/rows/carousel/carousel.php');

	callCarousel(get_queried_object_id());

The 'get_queried_object_id()' is a WordPress function that retrieves the ID of the page, archive or post to use in the ACF repeater.

The ACF field that needs adding to your page or post is called 'Carousel' - and is a simple repeater.