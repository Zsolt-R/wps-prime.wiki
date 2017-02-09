###Theme Components

WPS Prime theme components are hooked into place in theme-hook-components.php, these components live in pluggable functions that can be overridden from child themes. 

[wps-prime/template-components/theme-front-setup/theme-hook-components.php](https://github.com/Zsolt-R/wps-prime/blob/master/template-components/theme-front-setup/theme-hook-components.php)

#### Add site main content structural html wrappes

_these wrap the site main content and main sidebar_
 
    wps_page_top  (add <div class="o-wrapper"><div class="grid-1"> after <div id="content" ...>)
    wps_page_end  (add </div><!-- /o-wrapper --></div><!-- /grid-1--> before </div><!-- /#content -->)

***

### Adjust site structural spacing
    wps_theme_page_margin_setup          (reset padding vertical added  to <div id="content" class="site-content">)
    wps_theme_page_spacing_body_classes  (add #content padding reset info classes to <body>)

*** 

### Pluggable (theme components) function list

The wrapper functions that add html wrapper elements, [find it here](https://github.com/Zsolt-R/wps-prime/blob/master/inc/settings/wps-front-layout-setup.php)

     page_top();
     page_end();

Header layout [link](https://github.com/Zsolt-R/wps-prime/blob/master/template-components/theme-header-layout.php)

     wps_layout_header();


Site logo [link](https://github.com/Zsolt-R/wps-prime/blob/master/template-components/components/theme-site-logo.php)

    wps_theme_site_logo();


Main navigation [link](https://github.com/Zsolt-R/wps-prime/blob/master/template-components/components/theme-site-nav.php#L10)

     wps_main_site_nav();

Main mobile navigation [link](https://github.com/Zsolt-R/wps-prime/blob/master/template-components/components/theme-site-nav.php#L25)

     wps_main_site_nav_mobile();

Main mobile navigation toggle button [link](https://github.com/Zsolt-R/wps-prime/blob/master/template-components/components/theme-site-nav.php#L40)

     wps_main_site_mobile_nav_toggler();

Paging navigation links next/previous, [link](https://github.com/Zsolt-R/wps-prime/blob/master/template-components/theme-front-template-tags.php#L10)

     wps_prime_paging_nav( $type = 'link' );


Post pagination, [link](https://github.com/Zsolt-R/wps-prime/blob/master/template-components/theme-front-template-tags.php#L48)

     wps_prime_post_nav();


Prints HTML with meta information for the current post-date/time and author, [link](https://github.com/Zsolt-R/wps-prime/blob/master/template-components/theme-front-template-tags.php#L74)

     wps_prime_posted_on();


Prints HTML with meta information for the categories, tags and comments, [link](https://github.com/Zsolt-R/wps-prime/blob/master/template-components/theme-front-template-tags.php#L118)

    wps_prime_entry_footer();


Page pre content area [link](https://github.com/Zsolt-R/wps-prime/blob/master/template-components/components/theme-page-pre-content.php)

    wps_theme_page_pre_content();


Footer micro copy, [link](https://github.com/Zsolt-R/wps-prime/blob/master/template-components/components/theme-footer-site-microcopy.php)

     wps_footer_micro();
