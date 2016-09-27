The config is a Sass file containing variables that quickly let the developer add the general styles to the site. These variables control colours, typography, spacing and layout. These filter down through all of the rows and make sure the whole site follows a consistent form.

The config file can be found in the Pattern Bank theme directory, in sass/_config.scss. The file contains these variables:
###Layout
* $siteWidth - this can be a percentage, em, rem, or pixel value. This variable controls the overall maximum website width.
* $rowWidth - this can be a percentage, em, rem, or pixel value. This variable controls the maximum width of the rows in proportion to the site width variable.
* $contentConstraint - this can be a percentage, em, rem, or pixel value. This variable sets the maximum width of the content within the row.

* $gutter - This controls the horizontal spacing
** $gutterHalf
** $gutterDouble
* $spacing

* $mediaSmallDesktop
* $mediaTablet
* $mediaMobile
* $mediaSmallMobile

###Typography
* $fontSize
* $fontLineHeight


###Colours
* $black
* $white

* $primary
* $secondary
* $tertiary

* $darkGrey
* $grey:
* $lightGrey


###Misc
* $transitionTime