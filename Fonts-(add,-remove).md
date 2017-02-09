Built in font administration allows you to easily add or remove Google-fonts to/from the theme option panel. WPS Prime will take care of calling the selected Google-fonts and will generate & add the appropriate css style to the front end.

You can add the following code to your functions file. Before you add or remove the fonts you must initiate the font administration function `wps_fonts_setup()`

### Add Google fonts
```php
    $wpsMychildThemeFont =  wps_fonts_setup();

    $wpsMychildThemeFont->add_font(
                      'Open Sans',  // Font Family
                      'sans-serif', // Typeface
                      'http://fonts.googleapis.com/css?family=Open+Sans:300,400,600,800', // Google font link
                      'font-weight: 300', // Regular body font width
                      'font-weight: 600'  // Heading font width
                      );

    $wpsMychildThemeFont->add_font(
                      'Merriweather',  // Font Family
	              'serif',         // Typeface
	              'http://fonts.googleapis.com/css?family=Merriweather:300,400,700,900', // Google font link
                      'font-weight: 300', // Regular body font width
                      'font-weight: 700'  // Heading font width
                );
```
### Remove Google fonts
```php
    $wpsMychildThemeFont =  wps_fonts_setup();

    $wpsMychildThemeFont->remove_font( 'Open Sans' );
    $wpsMychildThemeFont->remove_font( 'Merriweather' );
```