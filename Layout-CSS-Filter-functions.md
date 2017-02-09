WPS Prime layout css classes are added using predefined filter functions embedded in key locations:

_see how are the CSS classes are applied_ [link](https://github.com/Zsolt-R/wps-prime/wiki/Pluggable-CSS-class-markup-functions-used-on-front-end-architecture)

***

###Body Class

Location: [wps-prime/header.php](https://github.com/Zsolt-R/wps-prime/blob/master/header.php)

`<body <?php body_class(); ?>>`

[direct-link](https://github.com/Zsolt-R/wps-prime/blob/master/header.php#L22) 

Filter: **body_class**          

***

###Header Class

Location: [wps-prime/header.php](https://github.com/Zsolt-R/wps-prime/blob/master/header.php)

`<header id="masthead"<?php echo wps_site_header_class(); ?> role="banner">`

[direct-link](https://github.com/Zsolt-R/wps-prime/blob/master/header.php#L28)

Filter: **wps_site_header_class**            

***

###Header left and right area
The header is split in 2, the left side is the area where we hook the main logo, the right side is used to add main navigation

Location: [wps-prime/template-components/theme-header-layout.php](https://github.com/Zsolt-R/wps-prime/blob/master/template-components/theme-header-layout.php)

`<div'. wps_header_layout_left_class() .'>` 

[direct-link](https://github.com/Zsolt-R/wps-prime/blob/master/template-components/theme-header-layout.php#L21) 

Filter:  **wps_header_layout_left_class** 

`<div'. wps_header_layout_right_class() .'>`

[direct-link](https://github.com/Zsolt-R/wps-prime/blob/master/template-components/theme-header-layout.php#L28) 

Filter: **wps_header_layout_right_class** 


***

### Main Navigation

Location: [wps-prime/template-components/components/theme-site-nav.php](https://github.com/Zsolt-R/wps-prime/blob/master/template-components/components/theme-site-nav.php)

`<nav id="site-nav"'. wps_site_nav_class() .' role="navigation" data-ui-component="site-main-nav">`

[direct-link](https://github.com/Zsolt-R/wps-prime/blob/master/template-components/components/theme-site-nav.php#L17) 

Filter: **wps_site_nav_class**
  

***

### Main MOBILE Navigation

Location: [wps-prime/template-components/components/theme-site-nav.php](https://github.com/Zsolt-R/wps-prime/blob/master/template-components/components/theme-site-nav.php)

`<nav id="site-mobile-nav"'. wps_site_mobile_nav_class() .' role="navigation-mobile" data-ui-component="site-main-nav-mobile">` 

[direct-link](https://github.com/Zsolt-R/wps-prime/blob/master/template-components/components/theme-site-nav.php#L32) 

Filter: **wps_site_mobile_nav_class** 

***

### Content

Location: [wps-prime/header.php](https://github.com/Zsolt-R/wps-prime/blob/master/header.php)

`<div id="content"<?php echo wps_site_content_class(); ?>>`

[direct-link](https://github.com/Zsolt-R/wps-prime/blob/master/header.php#L35) 

Filter: **wps_site_content_class**

***

### Primary Content

Location*: 
- [wps-prime/index.php](https://github.com/Zsolt-R/wps-prime/blob/master/index.php)
- [wps-prime/page.php](https://github.com/Zsolt-R/wps-prime/blob/master/page.php)
- [wps-prime/single.php](https://github.com/Zsolt-R/wps-prime/blob/master/single.php)
- [wps-prime/archive.php](https://github.com/Zsolt-R/wps-prime/blob/master/archive.php)
- [wps-prime/search.php](https://github.com/Zsolt-R/wps-prime/blob/master/search.php)
- [wps-prime/404.php](https://github.com/Zsolt-R/wps-prime/blob/master/404.php)
- [wps-prime/templates/template-fullwidth.php](https://github.com/Zsolt-R/wps-prime/blob/master/templates/template-fullwidth.php)
- [wps-prime/templates/template-nosidebar.php](https://github.com/Zsolt-R/wps-prime/blob/master/templates/template-nosidebar.php)

*on custom child themes this filter might pop up in other template files too, make a global folder search to identify all the locations where this filter is used.

`<div id="primary" <?php echo wps_main_content_class(); ?>>`

[direct-link on index.php](https://github.com/Zsolt-R/wps-prime/blob/master/index.php#L17) 

Filter: **wps_main_content_class**

***


### Sidebar

Location: [wps-prime/sidebar.php](https://github.com/Zsolt-R/wps-prime/blob/master/sidebar.php)

`<aside id="secondary" <?php echo wps_main_sidebar_class(); ?> role="complementary">`

[direct-link](https://github.com/Zsolt-R/wps-prime/blob/master/sidebar.php#L15) 

Filter: **wps_main_sidebar_class**

***

### Footer

Location: [wps-prime/sidebar.php](https://github.com/Zsolt-R/wps-prime/blob/master/sidebar.php)

`<aside id="secondary" <?php echo wps_site_footer_class(); ?> role="complementary">`

[direct-link](https://github.com/Zsolt-R/wps-prime/blob/master/sidebar.php#L15) 

Filter: **wps_site_footer_class**

***