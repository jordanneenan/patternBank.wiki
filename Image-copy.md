![Image copy row](http://i.imgur.com/ij17qhG.png)

The PHP file for the Image copy row is found in /rows/image_copy/image_copy.php

The Sass file can be found in /sass/rows/_image-copy.scss

The image copy row is one of the more complex rows in Pattern Bank. It allows you to insert a 2 column layout with each column containing either an image or a copy block (consisting of a title, paragraph and button).

The layout options are copy/image, image/copy, image/image, and copy/copy.


### Usage
To include the general module in a template, add:


	include_once(ABSPATH .'wp-content/themes/patternBank/rows/image_copy/image_copy.php');

	callImageCopy([STR ACF field name], [STR Text align], [STR Image layout]);

The ACF field that needs adding to your page or post is called 'Image copy' - and is a flexible content field - though the rows within this field have been limited to 1 layout, which means that if you need to add a second row of this type to a page, the field will have to be duplicate (there is a better way to do this...we will look into it one day).


### Settings

Added to the callImageCopy() function.
* ACF field name - the name of the ACF field for this row eg: 'copy_image'
* Text align - Align the text within a column 'center-copy', 'default' (left aligned)
* Image layout - 'full-width' (bgSize: cover), 'cropped' (limits the size of the image within the column)