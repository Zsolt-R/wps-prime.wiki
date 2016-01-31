### Disable & Remove google font call and typography style (set from the option panel)

Don't want to use the custom font functionality? This will disable  the google font call and the generated style for the typography. They will be removed from the header and you will have a small performance boost.

    // Deregister custom theme font.
    function remove_parent_styles(){
     	wp_deregister_style('theme_main_font');	
    }
    add_action( 'wp_enqueue_scripts', 'remove_parent_styles',100 );

