#### Dark Footer
Add 'bg--dark p' class to footer colophon. That will apply the dark background and 'p' class is used to create a reasonable space around the widget areas.
 
```php

add_action( 'after_setup_theme', 'child_theme_setup', 11);

/**
 * Child theme setup function
 */
function child_theme_setup() {

 // Dark footer.
  add_filter('site_footer_class','theme_footer_class'); 
 
}

function theme_footer_class($classes){
    $classes[] = 'bg--dark pt';
    return $classes;
  }
```

#### Remove a widget area from the footer
```php
add_action( 'widgets_init', 'remove_some_widgets', 11 );

// Remove the fourth Footer Widget Area. 
function remove_some_widgets(){
    //  Unregister footer sidebar.
    unregister_sidebar( 'sidebar-footer-4' );
}
```
Now make a copy of the sidebar-footer.php to your child theme and update it to reflect the 3 remaining widget areas.

```php
<?php
if ( ! (is_active_sidebar( 'sidebar-footer-1' ) || is_active_sidebar( 'sidebar-footer-2' ) || is_active_sidebar( 'sidebar-footer-3' ) ) ) {
	return;
}
?>
<div class="layout">
    <div class="layout__item lap-and-up-1/3">
        <div class="widget-area" role="complementary">
			<?php dynamic_sidebar( 'sidebar-footer-1' ); ?>
        </div>
    </div>
    <div class="layout__item lap-and-up-1/3">
        <div class="widget-area" role="complementary">
			<?php dynamic_sidebar( 'sidebar-footer-2' ); ?>
        </div>
    </div>
    <div class="layout__item lap-and-up-1/3">
        <div class="widget-area" role="complementary">
			<?php dynamic_sidebar( 'sidebar-footer-3' ); ?>
        </div>
    </div>
   </div>
```
### Change the header layout (left and right) default proportions
```php
this goes to functions.php

add_action( 'after_setup_theme', 'child_theme_setup', 11);

/**
 * Child theme setup function
 */
function child_theme_setup() {


  /* Layout header left */
  add_filter( 'header_layout_left_class', 'theme_header_layout_left' );

  /* Layout header right */
  add_filter( 'header_layout_right_class', 'theme_header_layout_right' );
}
```

```php
this goes to inc/settings/child-front-layout-setup.php
/**
 *
 * @param array $classes Holds all the main navigation classes in an array.
*/
function theme_header_layout_left( $classes ){

		// Element to be removed.
		$whitelist = array();

		$whitelist[] = 'lap-and-up-1/10'; 
		$classes[] = 'lap-and-up-3/10';

		// Remove Classes!
		$classes = array_diff( $classes, $whitelist );

		// Return the $classes array!
		return $classes;
}

/**
 *
 * @param array $classes Holds all the main navigation classes in an array.
*/
function theme_header_layout_right( $classes ){

		// Element to be removed.
		$whitelist = array();

		$whitelist[] = 'lap-and-up-8/10'; 
		$classes[] = 'lap-and-up-7/10';

		// Remove Classes!
		$classes = array_diff( $classes, $whitelist );

		// Return the $classes array!
		return $classes;
}
```
### Dark footer button and links force color change
Because we have a 2 level css specificity (.bg--opaq a, .bg--dark a) to handle text and link with dark background, the buttons color might inherit the specific bg--dark link color. To tackle this use an extra span wrap with color invert class and this will restore the btn original text color.
```
[button label='<span class="txt--color-invert">Talk <strong>To Us</strong></span>' link="#"]
```