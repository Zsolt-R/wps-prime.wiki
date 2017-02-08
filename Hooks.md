### HEAD hooks 
location: header.php

    - wp_head            (default WP hook mainly for scripts & styles)


### BODY Hooks 
location: header.php 

    - body_start         (hook immediately after the opening body tag <body>)


### HEADER Hooks layout
location: header.php

    - before_header      (before header hook - #masthead)
    - mast_head_start    (master header start hook - inside #masthead)
    - theme_header       (here are the main logo & navigation - inside #masthead)
    	  - header-left  (here is the logo hooked *on default child theme) location: template-components/theme-header-layout.php
    	  - header-right (here is the navigation hooked *on default child theme) location: template-components/theme-header-layout.php
    - mast_head_end      (master header end hook - inside /#masthead)


### INTERMEDIATE Hooks after header before content
location: header.php

    - after_header       (between header and content - immediately after #masthead)    
    - before_content     (between header and content - just before #content)


### MAIN CONTENT Hooks layout
     - content_start     (main content start - immediately after #content) location: header.php
     - content_end       (main content end - inside /#content) location: footer.php     

### INTERMEDIATE Hooks after content before footer
    - after_content     (main content end - inside /#content) location: footer.php

### FOOTER Hooks layout
 
       - before_footer
       - after_footer
     - wp_footer          (default WP hook mainly for scripts & styles)

[Visual actions/filters reference](http://themes.wpshapers.com/wps-prime/wp-content/uploads/2015/11/wps-prime-theme-actions-hook-reference.jpg)