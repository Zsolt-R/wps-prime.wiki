WPS prime theme is built using a hooking system that "glues" all the components together. You can find the [hook-build here](https://github.com/Zsolt-R/wps-prime/blob/master/theme-hook-build.php).

To remove the default elements, you can simply unhook them from the predefined locations. Rather than alter default theme files/templates we can simply hook and unhook components and doing so we keep all the layout settings in one place.

**Remove all the default components** 

    function remove_wps_default_components(){
    	remove_action( 'theme_header', 'layout_header',1 ); // Remove the theme header (including logo and nav)
    	remove_action( 'layout_header__img', 'theme_site_logo',10 ); // Remove theme logo
    	remove_action( 'layout_header__body', 'theme_site_navigation',10 ); // Remove theme main navigation
    	remove_action( 'footer_end','footer_micro', 69 ); // Remove footer micro-copy
    }
    add_action('after_setup_theme','remove_wps_default_components',11);
