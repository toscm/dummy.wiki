* PRECONDITIONS:
  * App is started (as described in usecase [Start the web app](#start-the-web-app)).
  * A user connected to the web app, as described in usecase [Connect to Web App](#connect-to-web-app)
* REQUIRED STEPS:
  * CONCURRENT 1
    * __BROWSER(i)__ pushes value of cookie `login_jscookie` onto __WEB_SOCKET__, i.e. `input$login_jscookie <- <value>`
    * __R/runApp__ checks dependencies of `hndl`, `r` and `output` and executes function `hndl_sc_login_cookie(ses)` because value `input$login_jscookie` has changed
    * __R/hndl_sc_login_cookie__ checks if the session ID `sid = input$login_jscookie` exists in table `user_session_mapping`
    * ALTERNATIVE 1: `sid` exists
      * __R/hndl_sc_login_cookie__ executes `uid <- db$get_uid_of_sid(sid)` to get the user ID corresponding to `sid` from [Database](#database)
      * __R/hndl_sc_login_cookie__ executes `js$setcookie(session$token)` to update the session id stored in cookie `login_jscookie` of __BROWSER(i)__
      * __R/hndl_sc_login_cookie__ executes `db$insert_cookie(uid, session$token)` to update session id stored in [Database](#database) (incl. expiry date)
      * __R/hndl_sc_login_cookie__ executes `ses$rv$user$id` to update the user ID in the current session environment
    * ALTERNATIVE 2: `sid` does not exist
      * __R/hndl_sc_login_cookie__ executes `js$rmcookie()` to remove the invalid browser cookie
    * __R/hndl_sc_login_cookie__ sets `rv$login_checked$cookie` to TRUE
  * CONCURRENT 2
    * __R/runApp__ executes all startup handlers, initalized during `init_hndl_su`, i.e. `hndl_oauth(ses)`
    * __R/hndl_oauth__ executes `hndl_oauth_github(ses)` to check if user comes back from github [OAuth2.0 Flow](#login-via-oauth20)
    * __R/hndl_oauth__ executes `hndl_oauth_auth_spang_lab(ses)` to check if user comes back from auth.spang-lab OAuth2.0 Flow
    * __R/hndl_oauth__ executes `rv$login_checked$auth_spang_lab <- TRUE` to mark that OAuth2.0 route as checked
    * __R/hndl_oauth__ executes `hndl_oauth_google(ses)` to check if user comes back from google OAuth2.0 Flow
    * __R/hndl_oauth__ executes `rv$login_checked$google <- TRUE` to mark that OAuth2.0 route as checked
    * __R/hndl_oauth__ executes `hndl_oauth_gitlab(ses)` to check if user comes back from gitlab OAuth2.0 Flow
    * __R/hndl_oauth__ executes `rv$login_checked$gitlab <- TRUE` to mark that OAuth2.0 route as checked
    * __R/hndl_oauth__ executes `hndl_oauth_gitlab_spang_lab(ses)` to check if user comes back from gitlab.spang-lab OAuth2.0 Flow
    * __R/hndl_oauth__ executes `rv$login_checked$gitlab_spang_lab <- TRUE` to mark that OAuth2.0 route as checked
  * __R/runApp__ checks dependencies of `hndl`, `r` and `output` and executes function `hndl_sc_auth_completed(ses)` because all entries of `rv$login_checked` are TRUE
  * __R/hndl_sc_auth_completed__ fills `rv$user` with user information from [Database](#database) based on `ses$rv$user$id`
  * __R/hndl_sc_auth_completed__ executes `insertUI` to display the actual Landing Page
  * PLANNED
    * __R/hndl_sc_auth_completed__ inits `rv$datasets` with dataset information from [Database](#database) to which __USER(i)__ has access to
    * __R/hndl_sc_auth_completed__ inits `rv$models` with model information from [Database](#database) to which __USER(i)__ has access to

TODO CONTINUE HERE