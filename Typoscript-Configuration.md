# Typoscript Configuration

Almost every aspect or feature this extension offers can be controlled via typoscript.  

## Example configuration
This example configuration shows all possible configuration options.
```
config.t3essentials {
    page {
        viewport = initial-scale=1, maximum-scale=1
        sortHeadTags = 1
        js {
            inline {
                1 {
                    script = console.log('Hello World!');
                }
            }
        }
        css {
            critical = EXT:path/to/critical.css
        }
    }
    seo {
        setCanonicalUrl = 1
        hrefLang {
            enable = 0
            languages {
                de = 0
                en = 1
            }
        }
    }
    performance {
          enable = 1
          js {
              enable = 1
              moveJsToBottom = 1
          }
          css {
              enable = 1
              deferredLoadingScript = function t3essentialsLoadCss() { var e = document.createElement("link"); e.rel = "stylesheet"; e.type = "text/css"; e.href = "$$CSS-FILE$$"; document.body.appendChild(e); } if (window.addEventListener) window.addEventListener("load", t3essentialsLoadCss, false); else if (window.attachEvent) window.attachEvent("onload", t3essentialsLoadCss); else window.onload = t3essentialsLoadCss;
          }
          html {
              minify = 1
          }
          dnsPrefetch {
              autoAddLibraries = 1
              urls {
                  jquery = https://code.jquery.com
              }
          }
    }
    services {
        googleFonts {
            fonts {
                roboto {
                    name = Roboto
                    weights = 400,400i,700
                }
                oswald {
                    name = Oswald
                    weights = 400,700
                }
            }
            addAtBottom = 0
        }
        googleAnalytics {
            enable = 1
            trackingID = UA-XXXXXX-XX
            trackingScript = <script> (function(i,s,o,g,r,a,m){i['GoogleAnalyticsObject']=r;i[r]=i[r]||function(){ (i[r].q=i[r].q||[]).push(arguments)},i[r].l=1*new Date();a=s.createElement(o), m=s.getElementsByTagName(o)[0];a.async=1;a.src=g;m.parentNode.insertBefore(a,m) })(window,document,'script','https://www.google-analytics.com/analytics.js','ga'); ga('create', '$$TRACKING-ID$$', 'auto'); ga('send', 'pageview'); </script>
        }
    }
}
```


## Configuration options
Every option needs to be set in ```config.t3essentials```.  
To keep it simple, this part is not used in the following examples.  
Please refer to the full example configuration above if you want to know how to properly set the options in your typoscript setup.

### Page

#### ```page.viewport```
This option lets you conveniently set the ```<meta name="viewport">``` tag.  
The content of this option is used for the ```content``` attribute.

#### ```page.sortHeadTags```
If this option is enabled, all tags in the ```head``` will get sorted by the extension.  
The priority of the tags is as follows:

1. ```<title>```
2. ```<meta>```
3. ```<base>```
4. ```<link>```
5. ```<style>```
6. ```<!-- Comments -->```

All remaining tags will get added at the bottom of the ```head```.

#### ```page.js.inline````
This option expects an array as it's value.
The contents of every entry will be included as inline JavaScript right before the ```</body``` tag.

#### ```page.css.critical```
This option takes the path to your critical-path CSS-file.  
The content of this file is added as a inline ```<style>``` in the ```head```.



### SEO

#### ```seo.setCanonicalUrl```
If this option is enabled, a ```<link rel="canonical">``` tag will be added to the ```head```.  
The canonical URL is retrieved via the ```typolink_URL``` function.  
**Speaking URLs (e.g. from RealURL) are supported!**

#### ```seo.hrefLang```
If enabled, this option will add a ```<link rel="alternate" hreflang="">```tag to the ```head``` for every specified language. 
Languages are specified via the ```seo.hrefLang.languages``` option.   
  
**Example:**
```
seo.hrefLang.languages {
    de = 0
    en = 1
}
```

This example would generate the following output:
```html
<link rel="alternate" hreflang="de" href="http://your-awesome-project.com/de/">
<link rel="alternate" hreflang="en" href="http://your-awesome-project.com/en/">
```

The URLs are retrieved via the ```typolink_URL``` function.  
**Speaking URLs (e.g. from RealURL) are supported!**


### Performance

#### ```performance.enable```
All performance options can be completely enabled or disabled via this option.  
This is especially useful if you are working with TYPO3 context.

#### ```performance.js```
If enabled via ```performance.js.enable``` every script defined in the typoscript option ```page.includeJSFooter``` will get concatenated and the resulting file will be added with the attributes ```deferred``` and ```async``` right before the ```</body>``` tag.
The original script files will be removed from the HTML output.  
  
#### ```performance.js.moveJsToBottom```
If enabled, all scripts defined in the typoscript options ```page.includeJS``` and ```page.includeJSLibs``` will be moved to their footer counterpart. 
Because this option is executed before the concatenation from ```performance.js```, all scripts defined in ```page.includeJS``` will get concatenated as well.

#### ```performance.css```
If enabled, all stylesheets defined in the typoscript options ```page.includeCSS``` and ```page.includeCSSLibs``` will get concatenated and the resulting file will be loaded via JavaScript.  
You can find more information regarding the loading of the styles in the next section.

#### ```performance.css.deferredLoadingScript```
This option defines the script for loading the concatenated stylesheet from ```performance.css```.
By default the stylesheet will be loaded with the ```window.load``` event.  
If you want to use a different loading script you can specify it in this option. The marker ```$$CSS-FILE$$``` will be replaced by the file path of the concatenated stylesheet.

#### ```performance.html.minify```
If enabled, the HTML output of the generated page will get minified.  
The minification is very simple, meaning that only whitespaces and linebreaks will be removed.

#### ```performance.dnsPrefetch```
With this option you can add ```<link rel="dns-prefetch">``` link to the ```head```. 
The option ```performance.dnsPrefetch.urls``` takes an array of urls. The extension generates one link tag per entry.  
If the option ```performance.dnsPrefetch.autoAddLibraries``` is enabled, all domains will be extracted from ```page.includeJSFooterLibs```. Each domain will be added to the dns-prefetch link tags.



### Services

#### ```services.googleFonts```
With this option you can conveniently add font-families from Google Fonts to your project.  

**Example:**
```
services.googleFonts {
    fonts {
        roboto {
            name = Roboto
            weights = 400,400i,700
        }
        oswald {
            name = Oswald
            weights = 400,700
        }
    }
    subset = latin-ext
}
```

The above example would add the font-families "Roboto" and "Oswald" with the specified weights to your project.  
Please note that the contents of ```name``` and ```weights``` are directly used in the Google Fonts URL.  
If you need multiple subsets you can specify those in ```services.googleFonts.subset```.

#### ```services.googleAnalytics````
If enabled, this option adds Google Analytics tracking to your project.  
The Tracking ID needs to be specified in ```services.googleAnalytics.trackingID```.  
If you want a different script for tracking you can specify that script in ```services.googleAnalytics.trackingScript```. The marker ```$$TRACKING-ID$$``` will be replaced by the Tracking ID mentioned above.