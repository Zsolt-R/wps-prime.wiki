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
