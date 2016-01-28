WPS Prime layout css classes are added using predefined filter functions embedded in key locations:

###Header left and right area
The header is split in 2, the left side is the area where we hook the main logo, the right side is used to add main navigation

Filter:

    header_layout_left_class( $class = '' )
    header_layout_right_class( $class = '' )

Location: [theme-components/layout-elements/theme-header-layout.php](https://github.com/Zsolt-R/wps-prime/blob/master/theme-components/layout-elements/theme-header-layout.php) 

    echo '<div '. header_layout_left_class() .'>';
    echo '<div '. header_layout_right_class() .'>';

### Main Navigation

Filter:

    main_nav_class( $class = '' )
    
Location: [theme-components/layout-elements/theme-header-layout.php](https://github.com/Zsolt-R/wps-prime/blob/master/theme-components/layout-elements/theme-header-layout.php)

    echo '<nav id="site-navigation"'. main_nav_class() .' role="navigation" data-ui-component="site-main-navigation">';

### Main Content

Filter:

    main_class( $class = '' )

Location: [page.php](https://github.com/Zsolt-R/wps-prime/blob/master/page.php) 

    <div id="primary" <?php main_class(); ?> data-ui-components="content-area">

### Main Sidebar
    sidebar_class( $class = '' )