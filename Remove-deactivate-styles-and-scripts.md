### Remove main font family (set from the option panel)

    // Deregister custom theme font.
    function remove_parent_styles(){
     	wp_deregister_style('theme_main_font');	
    }
    add_action( 'wp_enqueue_scripts', 'remove_parent_styles',100 );

