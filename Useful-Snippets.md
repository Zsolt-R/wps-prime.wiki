### Dark Footer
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