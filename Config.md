The config is a Sass file containing variables that quickly let the developer add the general styles to the site. These variables control colours, typography, spacing and layout. These filter down through all of the rows and make sure the whole site follows a consistent form.

The config file can be found in the Pattern Bank theme directory, in sass/_config.scss. The file contains these variables:
###Layout
* $siteWidth - this can be a percentage, em, rem, or pixel value. This variable controls the overall maximum website width.
* $rowWidth - this can be a percentage, em, rem, or pixel value. This variable controls the maximum width of the rows in proportion to the site width variable.
* $contentConstraint - this can be a percentage, em, rem, or pixel value. This variable sets the maximum width of the content within the row.

* $gutter - This controls the horizontal spacing. This variable is halved and doubled in the sass/_layout.scss file as $gutterHalf and $gutterDouble.

* $spacing - This controls the vertical spacing. This variable is quartered, halve, doubled and tripled in the sass/_layout.scss file as $gutterHalf and $gutterDouble.

###Media queries
These media queries set a base set of general device sizes. Use these for non-specific content breaks, though do not hesitate to add custom query sizes for specific components.
* $mediaSmallDesktop - 1000px by default
* $mediaTablet - 768px by default
* $mediaMobile - 550px by default
* $mediaSmallMobile - 440px by default

###Typography
* $fontSize
* $fontLineHeight


###Colours
* $black - adjust the base black.
* $white - adjust the base white.

These colours are give a highlighted and shadowed variable in sass/_colours.scss. For example, the primary colour also has $primaryHighlight and $primaryShadow.
* $primary - primary colour. 
* $secondary - secondary colour. 
* $tertiary - tertiary colour.


* $darkGrey 
* $grey 
* $lightGrey


###Misc
* $transitionTime - Controls the CSS transition time across the site.