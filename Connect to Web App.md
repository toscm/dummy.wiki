* PRECONDITIONS: App is started (as described in usecase [Start the web app](#start-the-web-app)).
* REQUIRED STEPS:
  * __USER(i)__ enters the IP adress or the domain name of the imlui website in the adress bar of __BROWSER(i)__
  * __BROWSER(i)__ sends HTTP GET request `web_app_html=?` to __HTTPUV__
  * __HTTPUV__ pushes message `ui=?` into __SOCKET__
  * CONCURRENT 1
    * __HTTPUV__ creates __WEB_SOCKET__
  * CONCURRENT 2
    * __R/runApp__ pops message `ui=?` from __SOCKET__
    * __R/runApp__ executes function `ui <- web_app_ui()`
    * __R/runApp__ pushes the result `ui` back onto __SOCKET__
  * CONCURRENT 1
    * __HTTPUV__ pops result `ui` from __SOCKET__ and sends back the HTML code of the web app `web_app_html = ui` to the browser
    * __BROWSER(i)__ renders `web_app_html` (which looks currently empty, because it only contains some javascript code)
    * __BROWSER(i)__ executes the javascript code from `web_app_html` , e.g. `shiny.js`, which causes the browser to establish a connection with __WEB_SOCKET__
  * CONCURRENT 2
    * __R/runApp__ establishes a connection with __WEB_SOCKET__
    * __R/runApp__ inits objects `input`, `output` and `session`
    * __R/runApp__ executes function `server(input, output, session)`
    * __R/server__ creates session specific environment `ses`
    * __R/server__ reads objects `db` and `sctr` from `penv` and increments `penv$sctr` by one
    * __R/server__ initializes the following vars inside `ses`: `input`, `output`, `session`, `db`, `browser`, `const`, `rv`, `r`, `hndl`
