## Typoscript Configuration

Almost every aspect or feature this extension offers can be controlled via typoscript.  

### Example configuration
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

This example configuration shows all possible configuration options.