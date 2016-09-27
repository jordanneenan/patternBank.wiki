![Header mockup](http://i.imgur.com/5UhJi46.png)

The header is one of the more complex rows in terms of settings, and the jQuery and Sass behind it.

The PHP file can be found in the these's root directory and is called 'header.php'. It contains links to JS files, the main compiled CSS file, the logo and the Navigation elements.

The logo is set as text by default, but will likely need changing manually for most projects.

The Sass file for the general header and logo can be found in '/sass/components/_header.scss'. This is separate to the nav, due to the complexity of the nav styling, which can be fond in '/sass/components/_nav.scss'.

###Settings
Added to the 'header' element as classes.

**Desktop nav hover/active options**
* fade - fades the nav item
* underline - underlines the nav item
* solid_bg - sets a background colour on the nav item

**Mobile layout options**
* horizontal_scroll - Rearranges the nav to be scrollable left and right
* slide_down - adds a hamburger icon and hides the nav. Slides down when activated.

**General settings**
* absolute_pos - absolutely positions the whole header so it sits over other elements (such as the carousel). An example use case for this is when the carousel is set to full viewport height - having the nav relatively positioned above it would push the bottom of the carousel below the page fold, thus needing an absolute position on the header. This will likely need to be set for only that page - conditional logic is included in the file to facilitate this.