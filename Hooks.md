### HEAD hooks 
location: [header.php](https://github.com/Zsolt-R/wps-prime/blob/master/header.php#L19)

    - wp_head            (default WP hook mainly for scripts & styles)


### BODY Hooks 
location: [header.php](https://github.com/Zsolt-R/wps-prime/blob/master/header.php#L23)

    - body_start         (hook immediately after the opening body tag <body>)


### HEADER Hooks layout
location: [header.php](https://github.com/Zsolt-R/wps-prime/blob/master/header.php)

    - before_header      (before header hook - #masthead)
    - mast_head_start    (master header start hook - inside #masthead)
    - theme_header       (here are the main logo & navigation - inside #masthead)
    	  - header-left  (here is the logo hooked *on default child theme) location: [template-components/theme-header-layout.php](https://github.com/Zsolt-R/wps-prime/blob/master/template-components/theme-header-layout.php)
    	  - header-right (here is the navigation hooked *on default child theme) location: [template-components/theme-header-layout.php](https://github.com/Zsolt-R/wps-prime/blob/master/template-components/theme-header-layout.php)
    - mast_head_end      (master header end hook - inside /#masthead)


### INTERMEDIATE Hooks after header before content
location: [header.php](https://github.com/Zsolt-R/wps-prime/blob/master/header.php)

    - after_header       (between header and content - immediately after #masthead)    
    - before_content     (between header and content - just before #content)


### MAIN CONTENT Hooks layout
     - content_start     (main content start - immediately after #content) 
location: [header.php](https://github.com/Zsolt-R/wps-prime/blob/master/header.php)

     - content_end       (main content end - inside /#content) 
location: [footer.php](https://github.com/Zsolt-R/wps-prime/blob/master/footer.php)  


### INTERMEDIATE Hooks after content before footer
location: footer.php

    - after_content      (between content and footer - immediately after /#content) 
    - before_footer      (between content and footer - just before /#colophon)

### FOOTER Hooks layout   
location: footer.php     

     - after_footer      (after footer - immediately after /#colophon)
     - wp_footer         (default WP hook mainly for scripts & styles that live at the end of the page just before the closing </body> tag)

[Visual actions/filters reference](http://themes.wpshapers.com/wps-prime/wp-content/uploads/2015/11/wps-prime-theme-actions-hook-reference.jpg)