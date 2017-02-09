**REMOVE PARENT SCRIPTS & STYLES**

_you can place this directly into child theme's functions.php_

**Disable & Remove google font call and typography style (set from the option panel)**


Don't want to use the custom font functionality? This will disable  the google font call and the generated typography style. They will never render on the front end.
```php
    add_action( 'wp_enqueue_scripts', 'remove_parent_styles',100 );
    
    function remove_parent_styles(){
        // Deregister custom theme font.
     	wp_deregister_style('theme_main_font');	
    }    
```
**Remove unused widget areas**
```php
    // Remove a widget area      
    function remove_some_widgets(){
        //  Unregister footer sidebars.
        unregister_sidebar( 'sidebar-footer-4' );
    }
    add_action( 'widgets_init', 'remove_some_widgets', 11 );
```