WPS Prime theme default CSS layout is set up in [inc/settings/wps-front-layout-setup.php](https://github.com/Zsolt-R/wps-prime/blob/master/inc/settings/wps-front-layout-setup.php), and uses a series of pluggable filter functions to add layout classes and hook theme components to get a full theme. To use your own CSS classes you can override these functions by copying them to the child theme and add your own layout CSS classes.

List of css layout filter functions, [find it here](https://github.com/Zsolt-R/wps-prime/blob/master/inc/settings/wps-front-layout-setup.php)

    header_layout_left( $classes );
    header_layout_right( $classes );    
    theme_main_nav_class( $classes );
    main_layout( $classes );
    sidebar_layout( $classes );

The wrapper functions that add html wrapper elements, [find it here](https://github.com/Zsolt-R/wps-prime/blob/master/inc/settings/wps-front-layout-setup.php)

     page_top();
     page_end()

Main navigation, [find it here](https://github.com/Zsolt-R/wps-prime/blob/master/theme-components/objects/theme-site-nav.php)

    theme_site_navigation();

Page links next/previous, [find it here](https://github.com/Zsolt-R/wps-prime/blob/master/theme-components/default/wps-front-template-tags.php#L9)

    wps_prime_paging_nav( $type = 'link' );

Post pagination, [find it here](https://github.com/Zsolt-R/wps-prime/blob/master/theme-components/default/wps-front-template-tags.php#L47)

     wps_prime_post_nav();

Prints HTML with meta information for the current post-date/time and author, [find it here](https://github.com/Zsolt-R/wps-prime/blob/master/theme-components/default/wps-front-template-tags.php#L73)

    wps_prime_posted_on();

Prints HTML with meta information for the categories, tags and comments, [find it here](https://github.com/Zsolt-R/wps-prime/blob/master/theme-components/default/wps-front-template-tags.php#L111)

    wps_prime_entry_footer();

Footer micro copy, [find it here](https://github.com/Zsolt-R/wps-prime/blob/master/theme-components/layout-elements/theme-footer-parts.php)

    footer_micro();

***

***

**DEMO** The main layout function that adds custom CSS class to the template has the following structure:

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

**DEMO**
Function that add the necessary html and CSS class wrappers to construct the main layout. The current CSS framework INUIT UI layout model: wrapper -> layout -> layout__item. To add the Wrapper and the Layout we use this function to hook the necessary html elements on the top of the main content area, and the page_end() function add the closing div's.

    /**
     * Page html Wrappers
     */
    if ( ! function_exists( 'page_top' ) ) {
    
    	/**
    	 * Add page wrapper html element
    	 */
    	function page_top() {
    
    		global $wp_query, $wpdb;
    
    		// Whitelist Elements to be removed upon condition!
    		if ( is_page_template( 'templates/template-fullwidth.php' ) ) {
    			return;
    		} else {
    			echo'<div class="wrapper"><div class="layout">';
    		}
    	}
    }
    
    if ( ! function_exists( 'page_end' ) ) {
    
    	/**
    	 * Add page wrapper html element
    	 */
    	function page_end() {
    
    		global $wp_query, $wpdb;
    
    		// Whitelist Elements to be removed upon condition!
    		if ( is_page_template( 'templates/template-fullwidth.php' ) ) {
    			return;
    		} else {
    			echo '</div></div>';
    		}
    	}
    }