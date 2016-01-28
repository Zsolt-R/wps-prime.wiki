WPS Theme default layout is set up in [inc/settings/wps-front-layout-setup.php](https://github.com/Zsolt-R/wps-prime/blob/master/inc/settings/wps-front-layout-setup.php), and uses a series of pluggable functions.

The main layout function that adds custom CSS class to the template has the following structure:

    if ( ! function_exists( 'main_layout' ) ) {

	    /**
	     * Setting for id="primary"
	     *
	     * @param array $classes Storred css classes.
	     * @return array
	     */
	     function main_layout( $classes ) {

		   global $wp_query, $wpdb;

		    // Element to be removed.
		    $whitelist = array();

		    // Add 'class-name' to the $classes array!
		    $classes[] = 'layout__item';
		    $classes[] = 'lap-and-up-7/10';
		    $classes[] = 'content-area';

		    // Whitelist Elements to be removed upon condition!
		    if ( is_page_template( 'templates/template-nosidebar.php' ) ) {
			    $whitelist[] = 'lap-and-up-7/10';

		    }
		     if ( is_page_template( 'templates/template-fullwidth.php' ) ) {

			    $whitelist[] = 'lap-and-up-7/10';
			    $whitelist[] = 'layout__item';
		    }

		    // Remove Classes!
		    $classes = array_diff( $classes, $whitelist );

		    // Return the $classes array!
		    return $classes;
	    }
    }

    /**
     * Main Content Area Classes
     */
    add_filter( 'main_class', 'main_layout' );