WPS Prime layout css classes are added using predefined filter functions embedded in key locations:

***

###Body Class
`<body <?php body_class(); ?>>`

**body_class**          (add body CSS class) [link](https://github.com/Zsolt-R/wps-prime/blob/master/header.php#L22) 


***

###Header Class

`<header id="masthead"<?php echo site_header_class(); ?> role="banner">`

**site_header_class**          (add main theme header CSS class) [link](https://github.com/Zsolt-R/wps-prime/blob/master/header.php#L28) 

***

###Header left and right area
The header is split in 2, the left side is the area where we hook the main logo, the right side is used to add main navigation

`<div'. header_layout_left_class() .'>` 

**header_layout_left_class** [link](https://github.com/Zsolt-R/wps-prime/blob/master/template-components/theme-header-layout.php#L21) 


`<div'. header_layout_right_class() .'>`

**header_layout_right_class** [link](https://github.com/Zsolt-R/wps-prime/blob/master/template-components/theme-header-layout.php#L28) 

Location: 


***

### Main Navigation

Filter:

    main_nav_class( $class = '' )
    
Location: [theme-components/layout-elements/theme-header-layout.php](https://github.com/Zsolt-R/wps-prime/blob/master/theme-components/layout-elements/theme-header-layout.php)

    echo '<nav id="site-navigation"'. main_nav_class() .' role="navigation" data-ui-component="site-main-navigation">';

### Main Content

Filter:

    main_class( $class = '' )

Location: [page.php](https://github.com/Zsolt-R/wps-prime/blob/master/page.php) 

    <div id="primary" <?php echo main_class(); ?> data-ui-components="content-area">

### Main Sidebar

Filter:

    sidebar_class( $class = '' )

Location: [sidebar.php](https://github.com/Zsolt-R/wps-prime/blob/ccd58e9d8b167d62b5d893d14939955b7f242899/sidebar.php) 

    <div id="secondary" <?php echo sidebar_class(); ?> data-ui-components="widget-area" role="complementary">