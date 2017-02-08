### HEAD hooks 
location: [header.php](https://github.com/Zsolt-R/wps-prime/blob/master/header.php#L19)

    - wp_head               (default WP hook mainly for scripts & styles)


### BODY Hooks 
location: [header.php](https://github.com/Zsolt-R/wps-prime/blob/master/header.php#L23)

    - wps_body_start        (hook immediately after the opening body tag <body>)


### HEADER Hooks layout
location: [header.php](https://github.com/Zsolt-R/wps-prime/blob/master/header.php)

    - wps_before_header     (before header hook - #masthead)
    - wps_mast_head_start   (master header start hook - inside #masthead)
    - wps_theme_header      (here are the main logo & navigation - inside #masthead)
    - wps_theme_header_left (here is the logo hooked *on default child theme) location: template-components/theme-header-layout.php
    - wps_theme_header_right (here is the navigation hooked *on default child theme) location: template-components/theme-header-layout.php
    - wps_mast_head_end     (master header end hook - inside /#masthead)


### INTERMEDIATE Hooks after header before content
location: [header.php](https://github.com/Zsolt-R/wps-prime/blob/master/header.php)

    - wps_after_header      (between header and content - immediately after #masthead)    
    - wps_before_content    (between header and content - just before #content)


### MAIN CONTENT Hooks layout
     - wps_content_start    (main content start - immediately after #content) location: header.php
     - wps_content_end      (main content end - inside /#content) location: footer.php


### INTERMEDIATE Hooks after content before footer
location: [footer.php](https://github.com/Zsolt-R/wps-prime/blob/master/footer.php)

    - wps_after_content     (between content and footer - immediately after /#content) 
    - wps_before_footer     (between content and footer - just before /#colophon)

### FOOTER Hooks layout   
location: [footer.php](https://github.com/Zsolt-R/wps-prime/blob/master/footer.php)    

     - wps_after_footer     (after footer - immediately after /#colophon)
     - wp_footer            (default WP hook mainly for scripts & styles that live at the end of the page just before the closing </body> tag)