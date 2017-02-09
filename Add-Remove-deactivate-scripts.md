###Remove parent scripts

_you can place this directly into child theme's functions.php_

```php
    /***************************************
        # REMOVE PARENT SCRIPTS
    ****************************************/
    // Stylesheet is loading automatically from the stylesheet directory

    add_action( 'wp_enqueue_scripts', 'wps_remove_scripts', 11 );
    function wps_remove_scripts() {
        wp_dequeue_script('site_js'); // Partent main js, here we initiate all the js plugins and custom scripts.
    }
```

###Add parent scripts

_you can place this directly into child theme's functions.php_

```php
    /***************************************
        #ADD CHILD THEME SCRIPTS
    ****************************************/

    add_action( 'wp_enqueue_scripts', 'wps_add_child_scripts' );
    function wps_add_child_scripts() {
      wp_enqueue_script( 'theme_scripts', get_stylesheet_directory_uri().'/js/min/site.min.js', array(), '1.0.1', true );  
    }
```
