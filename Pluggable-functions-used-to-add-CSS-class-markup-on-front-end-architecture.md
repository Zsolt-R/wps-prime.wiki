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

Add CSS class to site main navigation (id="site-nav") `.site-nav` [link](https://github.com/Zsolt-R/wps-prime/blob/master/template-components/theme-front-setup/theme-front-layout-setup.php#L247)

    wps_theme_main_nav_class();


Add CSS class to site main navigation (id="site-nav") `.site-nav` [link](https://github.com/Zsolt-R/wps-prime/blob/master/template-components/theme-front-setup/theme-front-layout-setup.php#L247)

    wps_theme_main_nav_class();


Add CSS class to site main mobile navigation (id="site-mobile-nav") `.site-nav-mobile` [link](https://github.com/Zsolt-R/wps-prime/blob/master/template-components/theme-front-setup/theme-front-layout-setup.php#L266)
   
    wps_theme_main_mobile_nav_class();


Add CSS class to page main content area (id="primary") `.col ._lap-and-up-9 .content-area` [link](https://github.com/Zsolt-R/wps-prime/blob/master/template-components/theme-front-setup/theme-front-layout-setup.php#L79) 

_values might change based on custom child themes_

    wps_main_layout();

Add CSS class to page sidebar area (id="secondary") `.col ._lap-and-up-3 .widget-area` [link](https://github.com/Zsolt-R/wps-prime/blob/master/template-components/theme-front-setup/theme-front-layout-setup.php#L123) 

_values might change based on custom child themes_

    wps_sidebar_layout();

Add CSS class to site footer area (id="colophon") `.site-footer` [link](https://github.com/Zsolt-R/wps-prime/blob/master/template-components/theme-front-setup/theme-front-layout-setup.php#L172) 

    wps_site_footer_layout();

