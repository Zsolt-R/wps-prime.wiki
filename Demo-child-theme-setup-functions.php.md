A child theme functions.php might look like the following demo.
Set WordPress max content width, setup options global and use it easier in the script. The demo functions call functions laid out in the following child theme folder structure:
- assets
  - img
  - js
   - min
     - jquery.fancybox.pack.js
     - min.theme-scripts.js
     - slideout.min.js
   - theme-scripts.js
  - sass
- inc
  - theme-components
     - child-theme-footer-disclaimer.php
     - child-theme-main-nav.php
     - child-theme-mobile-sidenav.php
  - child-custom-menu-walker.php
  - child-theme-frontend-classes.php
  - child-theme-responsive-image.php
  - child-theme-shortcodes.php
  - child-theme-widgets.php
- piklist
  - parts
    - meta-boxes
      - page-title-visibility.php
    - settings
      - child_theme_settings.php
- footer.php
- functions.php
- header.php
- sidebar-footer.php
- style.css

***


    /**
     * Child theme functions
     *
     * @package wps-child-theme
     */
    
    $content_width = 1200; /* pixels */
    
    //Theme options setup global.
    $theme_options = get_option('wps_prime_settings');
    
    
    add_action( 'after_setup_theme', 'child_theme_setup');
    /**
     * Child theme setup function
     */
    function child_theme_setup() {
    
      /* Override partent theme main navigation */
      require get_stylesheet_directory() . '/inc/theme-components/child-theme-main-nav.php';
    
      /* Custom Footer disclaimer*/
      require get_stylesheet_directory() . '/inc/theme-components/child-theme-footer-disclaimer.php';
    
      /*	Add Theme Shortcodes */
      require get_stylesheet_directory() . '/inc/child-theme-shortcodes.php';
      
      /* Child theme frontent class filter functions */
      require get_stylesheet_directory() . '/inc/child-theme-frontend-classes.php';
      
      /* Child theme widgets */
      require get_stylesheet_directory() . '/inc/child-theme-widgets.php';  
      
      /**
       * Child theme components 
       */
      /* Mobile Navigation and toggle button */
      require get_stylesheet_directory() . '/inc/theme-components/child-theme-mobile-sidenav.php';
    
      // add toggle button
      add_action('layout_header__img','side_nav_toggle_button',0);
    
      // Theme NAV. add child theme nav (mobile)
      add_action('body_start','child_theme_site_sidenav');
    
      /**
       *Add  frontend class filters
      */
      /* Title Visibility */
      add_filter('body_class','theme_page_title_visibility_body_class');
      
      /* Main Navigation adjustments */
      add_filter('main_nav_class','theme_main_navigation_extra_class');
    
      /* */
      add_filter( 'header_layout_right_class', 'theme_header_layout_right' );
    
    
      /* Responsive images */
      require get_stylesheet_directory() . '/inc/child-theme-responsive-image.php';
      
      /* Custom Menu Walker */
      require get_stylesheet_directory() . '/inc/child-custom-menu-walker.php';
    }
    
    
    /***************************************
        # REMOVE PARENT SCRIPTS & STYLES
    ****************************************/
    
    add_action( 'wp_enqueue_scripts', 'remove_styles', 100 );
    add_action( 'wp_enqueue_scripts', 'remove_scripts', 100 );
    
    function remove_styles() {
        // Deregister Parten theme Style.
        wp_deregister_style( 'wps_prime-style' );
    }
    
    function remove_scripts() {
        // Deregister Partent theme Script.
        wp_dequeue_script('picturefill_core');
        wp_dequeue_script('site_js');  
    }
    
    
    // Remove footer Sidebars   
    function remove_some_widgets(){
        //  Unregister footer sidebars.
        unregister_sidebar( 'sidebar-footer-4' );
    }
    add_action( 'widgets_init', 'remove_some_widgets', 11 );
    
    /***************************************
        #ADD CHILD THEME SCRIPTS & STYLES
    ****************************************/
    
    add_action( 'wp_enqueue_scripts', 'add_child_styles' );
    add_action( 'wp_enqueue_scripts', 'add_child_scripts' );
    
    
    function add_child_styles() {
        wp_enqueue_style( 'child-style', get_stylesheet_directory_uri().'/style.css', array(), '1.0.1' );
    }
    
    function add_child_scripts() {
    
        // Slideout mobile navigation.
        wp_enqueue_script('site_slideout_js', get_stylesheet_directory_uri() . '/assets/js/min/slideout.min.js', array('jquery'), '1.0.0', true );
       
        // Site fancybox js.
        wp_enqueue_script('site_fancybox_js', get_stylesheet_directory_uri() . '/assets/js/min/jquery.fancybox.pack.js', array('jquery'), '2.1.5', true );
       
        // Site scripts init.
        wp_enqueue_script( 'theme_scripts', get_stylesheet_directory_uri().'/assets/js/min/min.theme-scripts.js', array('site_slideout_js'), '1.0.1', true );
    
         // Load picturefill from parent theme without #deferload - not to be used with W3 Total cache.
        wp_enqueue_script( 'picturfill_core', get_template_directory_uri().'/assets/js/min/picturefill.min.js', array(), '3.0.1', true );
    
    }
    
    add_action('content_end','global_content_end_area');
    
    function global_content_end_area(){
     global $theme_options;
     echo '<div class="wrapper"><div class="layout"><div class="layout__item">'.do_shortcode($theme_options['global_content_end_area']).'</div></div></div>';
    }