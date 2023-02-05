## Get started

The easiest way to start imlui is by entering the following command in a R session:

```R
imlui::serve_web_app()
```

Congratulations! Now imlui is served on port 8080 of your local PC. That means, you can access it via URL <http://localhost:8080>. However, right now, the website can only be accessed from you local machine and as soon as you close the R session, the site won't be served any more. Read on for information on how to improve those things.


## Go online

```R
library(imlui)
# Option 1 (directly starts a webserver)
# Option 2 (returns a shinyApp object that can be used with shinyserver)
imlui::serve_web_app(port=8080, Config-File=NULL, config_dir=NULL)
```

## Autostart

### Autostart on Linux and MacOS

**🛠️TODO**

### Autostart on Windows

**🛠️TODO**
