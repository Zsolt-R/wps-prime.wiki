**Disable & Remove google font call and typography style (set from the option panel)**

Don't want to use the custom font functionality? This will disable  the google font call and the generated typography style. They will never render on the front end.

    // Deregister custom theme font.
    function remove_parent_styles(){
     	wp_deregister_style('theme_main_font');	
    }
    add_action( 'wp_enqueue_scripts', 'remove_parent_styles',100 );

