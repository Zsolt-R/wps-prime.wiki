###Theme Components

WPS Prime theme components are hooked into place in theme-hook-components.php, these components live in pluggable functions that can be overridden from child themes. 

[wps-prime/template-components/theme-front-setup/theme-hook-components.php](https://github.com/Zsolt-R/wps-prime/blob/master/template-components/theme-front-setup/theme-hook-components.php)



###Theme CSS class settings functions

Main layout CSS classes are added to the theme theme using the functions in wps-front-layout-setup.php file and these can be overridden from child theme. [find it here](https://github.com/Zsolt-R/wps-prime/blob/master/inc/settings/wps-front-layout-setup.php)

***

### Add site layout CSS classes
    wps_site_main_header($classes)
    wps_header_layout_left($classes)
    wps_header_layout_right($classes)
    wps_main_layout($classes)
    wps_sidebar_layout($classes)
    wps_site_content_layout($classes)
    wps_site_footer_layout($classes)
    wps_theme_main_nav_class($classes)
    wps_theme_main_mobile_nav_class($classes)

***

#### Add site main content structural html wrappes

_these wrap the site main content and main sidebar_
 
    wps_page_top                        (add <div class="o-wrapper"><div class="grid-1"> after <div id="content" ...>)
    wps_page_end                        (add </div><!-- /o-wrapper --></div><!-- /grid-1--> before </div><!-- /#content -->)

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


***

###Pluggable (CSS filter) function list
_These functions add the classes needed to adjust the front end architecture_

Add CSS class to site header `.site-header` [link](https://github.com/Zsolt-R/wps-prime/blob/master/template-components/theme-front-setup/theme-front-layout-setup.php#L15)

    wps_site_main_header();

Add CSS class to site header left area `.col ._palm-8 ._lap-and-up-3` [link](https://github.com/Zsolt-R/wps-prime/blob/master/template-components/theme-front-setup/theme-front-layout-setup.php#L35) 

_values might change based on custom child themes_

    wps_header_layout_left();


Add CSS class to site header right area `.col ._palm-4 ._lap-and-up-9` [link](https://github.com/Zsolt-R/wps-prime/blob/master/template-components/theme-front-setup/theme-front-layout-setup.php#L55) 

_values might change based on custom child themes_

    wps_header_layout_right();

Add CSS class to site main navigation (id="site-nav") `.site-nav`[link](https://github.com/Zsolt-R/wps-prime/blob/master/template-components/theme-front-setup/theme-front-layout-setup.php#L247)

    wps_theme_main_nav_class();


Add CSS class to site main navigation (id="site-nav") `.site-nav`[link](https://github.com/Zsolt-R/wps-prime/blob/master/template-components/theme-front-setup/theme-front-layout-setup.php#L247)

    wps_theme_main_nav_class();


Add CSS class to site main mobile navigation (id="site-mobile-nav") `.site-nav-mobile`[link](https://github.com/Zsolt-R/wps-prime/blob/master/template-components/theme-front-setup/theme-front-layout-setup.php#L266)
   
    wps_theme_main_mobile_nav_class();


Add CSS class to page main content area (id="primary") `.col ._lap-and-up-9 .content-area` [link](https://github.com/Zsolt-R/wps-prime/blob/master/template-components/theme-front-setup/theme-front-layout-setup.php#L79) 

_values might change based on custom child themes_

    wps_main_layout();

Add CSS class to page sidebar area (id="secondary") `.col ._lap-and-up-3 .widget-area` [link](https://github.com/Zsolt-R/wps-prime/blob/master/template-components/theme-front-setup/theme-front-layout-setup.php#L123) 

_values might change based on custom child themes_

    wps_sidebar_layout();

Add CSS class to site footer area (id="colophon") `.site-footer` [link](https://github.com/Zsolt-R/wps-prime/blob/master/template-components/theme-front-setup/theme-front-layout-setup.php#L172) 

    wps_site_footer_layout();

