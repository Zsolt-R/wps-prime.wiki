**REMOVE PARENT SCRIPTS & STYLES**

Don't want to use the default scripts and styles, you can remove them all together
```php
    add_action( 'wp_enqueue_scripts', 'remove_styles', 100 );
    add_action( 'wp_enqueue_scripts', 'remove_scripts', 100 );
    
    function remove_styles() {
        // Deregister Parent Theme Style.
        wp_deregister_style( 'wps_prime-style' ); // Parent theme stylesheet.
    }
    
    function remove_scripts() {
        // Deregister Parent Theme Script.
        wp_dequeue_script('picturefill_core'); // Picturefill, a responsive image polyfill.
        wp_dequeue_script('site_js'); // Partent main js, here we initiate all the js plugins and custom scripts.
    }
```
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