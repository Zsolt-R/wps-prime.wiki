Built in font administration allows you to easily add or remove Google-fonts to/from the theme option panel. WPS Prime will take care of calling the selected Google-fonts and will generate & add the appropriate css style to the front end.

You can add the following code to your functions file. Before you add or remove the fonts you must get an instance of the font list generation class called WpsGenerateThemeFonts::get_instance().

### Add Google fonts

    $myfont = WpsGenerateThemeFonts::get_instance();

    $myfont->add_font('Open Sans',
                      'sans-serif;font-weight: 300',
                      'http://fonts.googleapis.com/css?family=Open+Sans:300,400,600,800'
                      );

    $myfont->add_font('Merriweather',
	              'serif;font-weight: 300',
	              'http://fonts.googleapis.com/css?family=Merriweather:300,400,700,900'
                      );

### Remove Google fonts

    $myfont = WpsGenerateThemeFonts::get_instance();

    $myfont->remove_font( 'Open Sans' );
    $myfont->remove_font( 'Merriweather' );
