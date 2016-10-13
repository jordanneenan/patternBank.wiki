![Form row](http://i.imgur.com/Ch6uAA1.png)

The form row relies on the WordPress plugin '[Gravity Forms](http://www.gravityforms.com/)' (premium) to handle all form building and integration with third party APIs such as Campaign Monitor.

### Usage
To include a form in a template, add:



	include_once(ABSPATH .'wp-content/themes/patternBank/rows/form/form.php');

	callGravityForm([INT Form ID]);
