WPS Prime hook system is designed in a way that allows constructing a theme like a LEGO game. The base theme is separated in multiple parts/objects and these objects are stored in folders named after the type of elements. 

Later these elements are glued together to form a whole theme, this separation allow to better organize theme components by sorting them in folders named after each element by it's destination/functionality. 

You can have layout components that are used to create zones in the theme that will hold different theme objects like navigation, logo or any other well defined functional elements called (objects).

The default folder structure that holds all the components used to build the theme looks like this:

    theme-components
        default
          - wps-front-comment-list.php
          - wps-front-template-tags.php

        layout-elements
          - theme-footer-parts.php
          - theme-header-layout.php

        objects
          - theme-site-logo.php
          - theme-site-nav.php

The file that glues all the pieces together is called [theme-hook-build.php](https://github.com/Zsolt-R/wps-prime/blob/master/theme-hook-build.php), and this way we have full control over all the theme elements from one place and we don't need to alter the main theme files. To remove the default theme components just add remove_action or remove_filter and you can create your own build file.

***
**DEMO** This is how the default theme is built using template components
```php
     add_action( 'theme_header', 'layout_header',1 );

     add_action( 'layout_header__img', 'theme_site_logo',10 );

     add_action( 'layout_header__body', 'theme_site_navigation',10 );

     add_filter( 'body_start','conditional_remove_site_nav' );

     add_action( 'footer_end','footer_micro', 69 );
```
Conditionally disable/enable components
```php
     add_filter( 'body_start','conditional_remove_site_nav' );

     /**
      * Conditional remove sitenav function
      */
     function conditional_remove_site_nav() {
     
     	global $post;
     
     	// Conditional check!
     	if ( ! is_404() && ( null !== $post) ) {
     
     		// Get current template!
     		$template = get_page_template_slug( $post->ID );
     
     		// Check for template!
     		if ( 'templates/template-cleanpage.php' === $template ) {
     
     			remove_action( 'layout_header__body','theme_site_navigation',1 );
     			remove_action( 'theme_header','theme_site_navigation',99 );
     			remove_action( 'theme_header','theme_site_navigation',0 );
     		}
     	}
     }
```