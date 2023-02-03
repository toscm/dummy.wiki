Welcome to the IMLUI Wiki!

IMLUI is an R package that makes it possible to share your datasets and/or statistical models via a nice and shiny web interface. Users of the web interface will not only be able to view and apply your models, but also to create additional visualizations and explanations to make the result of a classification more understandable.

Some of the cool features that IMLUI provides are:

* Responsive Design, i.e. it works on mobile devices as well as on traditional monitors
* Fast response times due to process wide caching of models and datasets
* Possibility to handle authentication through 3rd party Identity providers
* Fine grained permission system for models, datasets, pages and methods
* Possibility to store state between sessions
* Possibility to bookmark the exact state of each page
* Easy Installation and configuration procedure

For a more detailed overview of IMLUI, visit the pages listed in the Sidebar.






### UI Layout


### Module Reference

# Modules



### Variable Reference

#### penv

* Name: Process/package environment.
* Description: Initalized during package loading in function `.onLoad()`.
* Type: *environment*.
* Symbol: `penv`

##### datasets

* Name: Datasets cache object.
* Description: Initalized during package loading in function `.onLoad()`. Can be updated only by function `getdata()` which is called only by reactives `ses$r$model$params[<model_symbol>]()` and `ses$r$dataset$df[dataset_symbol]()`.
* Type: `mcache`
* Symbol: `penv$datasets`

##### models

Symbol: `models`
Name: `list`
Description: DEPRECATED, use [penv$datasets](#datasets) instead

##### db

Name: Database object
Symbol: `db`
Description: Used for interacting with imlui_DB. Initalized in `init_server_data` by calling `DB$new()`.

##### sctr

TODO

##### imlui_config

TODO

#### ses

* Type: `environment`.
* Name: Session environment.
* Description: Contains all data specific for a single user session. Initalized in `server()` by calling `init_server_data()`. Updated by almost every other function during a user session. For details see below.
* Members:
  + `input`: *reactiveValues*. Populated by `shiny::runApp` based on messages from browser via websocket and passed as readonly object to `server`.
    + `dim`: *2 dimensional numeric vector*. Contains width and height of HTML body.
  + `output`: *reactiveValues object*. Populated by `server` and passed as readonly object to `shiny::runApp` where it (potentially) triggers messages via websocker to browser.
  + `session`: *ShinySession object*. Populated by `shiny::runApp` based on messages from browser via websocket and passed as readonly object to `server`.
    + `clientData`: *reactiveValues object*.
    + `token`: randomly generated token of length 32, that is guaranteed to be unique for each session
  + `const`: *list*. Values constant for a single session, like `url_hostname`, `url_port` determined at runtime after server has started.
  + `rv`: *reactiveValues object*.
    + `user`: *list of strings*. Elements are:
      - `id`:
      - `group_ids`:
      - `display_name`:
      - `github_id`:
      - `avatar_url`:
      - `password`:
      - `gitlab_id`:
      - `google_id`:
      - `spanglab_gitlab_id`:
      - `spanglab_auth_id`:
    + `db`: *list of dataframes*. Each dataframe corresponds to a table in imlui_DB.
  + `r`: *list of reactives and other lists*.
    + `model`: *list*.
      + `ids`: *reactive*. Returns a vector of all model IDs from imlui_DB for which the current user has access.
      + `symbols`: *reactive*. Returns a vector of all model symbols from imlui_DB for which the current user has access.
      + `displaynames`: *reactive*. Returns a vector of all model displaynames from imlui_DB for which the current user has access. The vector names are set to `ses$r$model$symbols()`.
      + `pkgs`: *reactive*. Returns a vector of all model pkgs from imlui_DB for which the current user has access. The vector names are set to `ses$r$model$symbols()`.
      + `params`: *list* __TODO: remove and use `pkg$datasets` for caching instead__
        + `<model_symbol_1>`: *reactive*.
        + `<model_symbol_2>`: *reactive*.
        + ...
      + `features`: *list* __TODO: remove and use `pkg$datasets` for caching instead__
        + `<model_symbol_1>`: *reactive*.
        + `<model_symbol_2>`: *reactive*.
        + ...
      + `symbols_list`: *reactive*.
      + `params_list`: *reactive*.
      + `features_list`: *reactive*.
    + `dataset`: *list*
      + ... __TODO__
    + `size`: *list*
      + ... __TODO__
  + `app` __not yet implemented, just an idea (use shiny modules and nest their environment)__
    + `input`
    + `output`
    + `session`
    + `rv`
    + `r`
    + `login_page`
    + `model_analysis_page`
    + `dataset_analysis_page`
    + `dataset_analysis_page`

### Function Reference

TODO

### Event Handler Reference

In shiny there are two ways to implement reactivity: *observers* and *reactive expressions*. In contrast to to reactive expressions, observer do not return any values and therefore do not cache their return values. Also, observers are immediately executed, as soon as their dependencies change. Reactives are executed only when their return value is used. There is no clear-cut decision boundary of when to prefer one method over the other, but as a rule of thumb I'm going to do it as follows: everything that writes to `output` should be a reactive expression. Everything that stores a state (in `ses$rv` or `pkg`) should be an observer. Everything in between can be either one, although *button-press-actions* and *one-time-startup-actions* should (almost certainly) be implemented as observers.

Actions for handling returns from oauth 2.0 providers (should be run during startup, initialized in `init_hndl_su`):

* `hndl_oauth_github` (previously `act_set_auth_state_if_returning_from_github_login`)
* `hndl_oauth_auth_spang_lab`
* `hndl_oauth_google`
* `hndl_oauth_gitlab`
* `hndl_oauth_gitlab_spang_lab`

Actions for handling button presses (initialized in `init_hndl_btn`):

* `hndl_btn_login` (previously `act_set_auth_state_based_on_credentials`)
* `hndl_btn_login_github` (previously `act_start_github_oauth2_flow`)
* `hndl_btn_login_auth_spang_lab`
* `hndl_btn_login_google`
* `hndl_btn_login_gitlab`
* `hndl_btn_login_gitlab_spang_lab`
* `hndl_btn_logout` (previously `act_act_remove_cookie_and_reload_session`)

Actions for handling state changes (initialized in `init_hndl_sc`):

* `hndl_sc_user_id` (previously `act_restore_appstate`)
* `hndl_sc_client_data` (previously `hndl_sc_client_data`)
* `hndl_sc_login_jscookie`

Actions to be run on session end (initialized in `init_hndl_exit`):

* `hndl_exit` (previously `act_store_appstate`)

Actions to be run on "boomarked" event (initialized in `init_hndl_bookmark`):

* `shiny::updateQueryString`

Actions depending on multiple reactive values and setting one reactive value (could also be implemented as reactive)

* `hndl_sc_auth_completed`: should be called as soon as all elements of `ses$rv$login_checked` are TRUE. Sets `ses$rv$user$id <- "public"` if it is still `NULL`. Note: I guess `rv$user$id` and `rv$login_checks$*` could also be implemented as reactives, which get executed as soon as `user$id` is requested. Not sure which version is more efficient. Maybe they are in fact equal. Also, this function might be better named `hndl_startup_completed`. TODO: think about an architecture with different stages of a session, like "startup", "mainloop", "shutdown" etc.

## Notes

### How to submit to CRAN

According to <https://r-pkgs.org/release.html> the following steps are necessary

```R
devtools::document() # Update documentation
rcmdcheck::rcmdcheck( # Run `R CMD check` for this package
    args=c("--no-manual", "--as-cran"),
    build_args=c("--no-manual"),
    check_dir="check"
)
devtools::revdep() # Run `R CMD check` for all dependencies
devtools::spell_check() # Check spelling of package
devtools::release() # Builds, tests and submits the package to CRAN.
# Manual submission can be done at: https://cran.r-project.org/submit.html
```

### Shiny bugfix/workaround: Autoreload for Packages

__The goal__: enable the autoreload feature of shiny, so we can see changes in our code immediately. However, autoreload only works if `shiny::runApp` is called with an actual directory as first argument (not an object of class `shiny.appobj`). This is necessary, so shiny can watch the directory for file changes and in return restart the session (and resource the files).

__Problem 1__: our app is written as package and therefore assumes the presence of packages and functions imported in [NAMESPACE](NAMESPACE) as well as the existence of package `imlui` when calling function such as `system.file` or `package.version`. That means, to be able to source (and use) all files (and functions) from folder [R](R), we need to make sure all imports from [NAMESPACE](NAMESPACE) are available and system functions like `system.file` know about the `imlui` package.

__Solution__: call `devtools::load_all()` first, before calling `runApp()`. This is ok, because the files in folder [R](R) are sourced afterwards and therefore will shadow the functions from the initial `devtools::load_all()` command.

__Problem 2__: all code executed during `.onLoad()` (which is called by `devtools::load_all()`) is executed in the package environment. I.e. if we assign variables within our package environment inside this function, those values will not be available in the environment created by `shiny::runApp()`.

__Solution__: as a workaround we can inject some code into our source files changing the behaviour of `.onLoad()` to assign values to `.GlobalEnv` instead of `.packageEnv`, if executed during development. That's not nice, but the only pragmatic workaround I can see. We will use the variable `imlui_DEV_MODE` to specify whether we are in development mode (TRUE) or not (anything else incl. undefined).

__Problem 3__: file changes within __R__ cause the session to reload, but the changes are not directly visible. This is a known issue and described e.g. in:

* <https://stackoverflow.com/questions/59836751/r-shiny-optionsshiny-autoreload-true-doesnt-work-with-change-in-a-module>
* <https://github.com/de-data-lab/voucher-eligibility/issues/178>
* <https://github.com/ThinkR-open/golem/issues/263>
* <https://github.com/vreederene-90/autoreload.fix>

The reason is, that the return value of the function sourcing the `R/*` files and `app.R` is cached based on the timestamp of `app.R`. In the code of the corresponding function (`shinyAppDir_appR`), there is even an open TODO, saying "TODO: we should support hot reloading on R/*.R changes."

Detailed Code analysis: the following describes what happens, when `shiny::runApp(<some_dir>)` is called, starting from line `appParts <- as.shiny.appobj(appDir)` of function `runApp` from file `runApp.R`.

1. `appParts <- as.shiny.appobj(appDir)`: An object of class `shiny.appobj` is created from the path `appDir`. This is done by calling
2. `as.shiny.appobj(x=appDir)`, which returns the result of
3. `as.shiny.appobj.character(x=x)`, which returns the result of
4. `shinyAppDir(appDir=x)`, which returns the result of
5. `shinyAppDir_appR("app.R", appDir, options = options)`, which returns
   ```R
   structure(
     list(
       staticPaths = staticPaths,
       httpHandler = joinHandlers(...),
       serverFuncSource = dynServerFuncSource,
       onStart = onStart,
       onStop = onStop,
       options = joinOptions(appObjOptions, options)
     ),
     class = "shiny.appobj"
   )
   ```

   Here, both, `onStart` and `options` contain calls to `appObj()`, which is a function returned by `cachedFuncWithFile(appDir, fileName, func, case.sensitive = F)`. `appObj` calls `func` whenever the timestamp of `app.R` changes and elsewise returns the cached result of the last execution. `func` itself first sources all files from the "R" folder into an environment called `shared` and then sources `app.R` into a new environment, that has `shared` as a parent. At last it returns the result of the `source("app.R")` command.

__Solution__: we need to replace the function `cachedFuncWithFile` with a function that not only monitores `app.R` for changes but all files in the package folder (with a relevant extension). We can have a look at the source code of `shiny::initAutoReloadMonitor` (file "shiny.app.R") for inspiration.

### Best practices for Testing

1. Important: whenever feasible, use mock functions to create testcases:
<https://cran.r-project.org/web/packages/mockery/vignettes/mocks-and-testthat.html>.

2. Either test trivial functons (e.g. by creating mocks for every function call and checking that all functions have been evaluated) or add "no-coverage" comments to the file, so our coverage check knows that those have files are untested on purpose. (Thought: probably it's better to "comment out" trivial functions instead of writing test cases, as this reduces the cost of modifying the code later on and there's not much to be gained from testing a function that is "too simple to fail".)

### UI Principles

+ __Dont' make me think__: the webapp should be self-explanatory and intuitive to use, i.e. users should understand the purpose of the app and each component in it without having to think about it.
+ __Take advantage of conventions__: use standardized appearance for elements if there is one
+ __Names should simple and concise__
+ __Clarity trumps consistency__
+ __Make it obvious what's clickable__: everything that can be clicked must be clearly recognizable as such.
+ The site must work on all common devices, i.e. Smartphones, Tablets and Monitors.
+ __Keep the noise down__: remove (or hide) ALL unnecessary information from a page. Omit needless words.
+ __Format text to support scanning__:
  + Use plenty of heading
  + Format heading correctly, i.e. huge size differences and much closer to the section they introduce than to the section they follow.
  + Avoid long paragraphs (known as "wall of words")
  + Use listings wherever possible
  + Highlight key terms (sparingly)
+ __Add help Icons to every (plain text) user Input__
+ __Prefer examples over theoretic explanations__
+ __The Homepage must answer the five W-questions__:
  + What is this site?
  + What can I do here?
  + What do they have here?
  + Why should I be here and not somewhere else?
  + Where do I start?
  Ideas:
    + Carousel of DLBCL, machine learning, etc. and overlay text "Predict, Compare, Explain - use machine learning methods to make prediction for DLBLC. Accompanied with intuitive visualizations and explanations". Figure caption should contain links to "Predict", "Compare", "Explain".
    + Page Header with
      + a tagline (h1): "Making machine learning interpretable"
      + a welcome blurb (h2), i.e., a terse description of the site, displayed in a prominent block on the Home page: "imlui provides a grafical user interface to apply and explain machine learning methods to diffuse large b-cell (DLBCL) data"
      + learn more content, i.e., multiple images or videos with short texts like
        + VID: "[Get Stared](lnk). Short introduction video explaining how to get the most out of the IML UI for DLBCL."
        + IMG: "[Compare](link) multiple models on the same set of samples."
        + IMG: "[Predict](lnk) new samples. Choose from more than 15 different models published from 1998-2022."

The above principles are inspired by / derived from the direct citations of the book "Don't make me think" from Krug, 2014, 3rd edition:

+ *[...] as far as is humanly possible, when I look at a Web page it should be self-evident. Obvious. Self-explanatory. I should be able to "get it" - what it is and how to use it - without expending any effort thinking about it.*
+ Things to avoid are:
  - *cute or clever names, marketing-induced names, company-specific names, and unfamiliar technical names.*
  - *links and buttons that aren't obviously clickable*
+ *The fact that the people who built the site didn't care enough to make things obvious - and easy - can erode our confidence in the site and the organization behind it.*
+ *We don't read pages. We scan them.*
+ *We don't make optimal choices. We satisfice.* (I.e., *In reality, [...] we don't choose the best option - we choose the first reasonable option [...].)
+ *Faced with the fact that your users are whizzing by, there are some important things you can do to make sure they see and understand as much of what they need to know - and of what you want them to know - as possible:*
  - *Take advantage of conventions*
    - *Users expect the logo identifying the site to be in the top-left corner [...] and the primary navigation to be across the top or down the left side*.
    - *Many elements have a standardized appearance, like the icon that tells you it's a link to a video, the search icon, and the social networking sharing options.*
  - *Create effective visual hierarchies*
  - *Break pages up into clearly defined areas*
  - *Make it obvious what's clickable*
  - *Eliminate distractions*
  - *Format content to support scanning*
+ *Eye-tracking studies of Web page scanning suggest that users decide very quickly in their initial glances which parts of the page are likely to have useful information and then rarely look at the other parts - almost as though they weren't there. (Banner blindness - the ability of users to completely ignore areas they think will contain ads - is just the extreme case.)*

## Ideas

### High performance Architecture

1. Seperate UI `imlui-js` with [webhooks](https://zapier.com/blog/what-are-webhooks/) programmed in React Tailwind or similar and hosted via `webpack-cli serve --mode=production` or similar, implementing the following logic:
   1. If neither session-token-cookie nor access-token-cookie is present send `GET start-r-session` to backend server and display "Connecting to imlui Server ..." or something
   2. After session-token is retrieved, store session-token as cookie. Now user can interact with the API as unauthenticaed user or he can authenticate himself via `GET access-token ? username=x & password=y`. In that case
      1. The retrieved access-token is stored as cookie.
      2. The latest appstate of that user (URL encoded) is retrieved with `GET app-state`
      3. The private plus the personal `session-process`.
      4. TO BE CONTINUED
2. Seperate backend `imlservr`, programmed with R `plumber`, `breakr` or [fiery](https://fiery.data-imaginist.com/index.html) OR seperate backend `imlservjs` programmed in Type-/Javascript, implementing the following API:
   1. `GET start-session"` --> starts new R process which listens on `"https://.../<session-token>"` for commands and returns session-token (to be stored as cookie)
   2. `GET stop-session ? session-token=<session-token>"` --> stops the R process (automatically called when browser session, i.e., tab, is closed)
   3. `GET login ? username=asdf & password=qwer"` --> returns access_token (to be stored as cookie)
   4. `GET start-private-session?session-token=<session-token>"` --> stops the R process (automatically called when browser session, i.e., tab, is closed)
   5. `GET login?username=asdf&password=qwer"` --> returns access_token (to be stored as cookie)
   6. `GET get-fep?session-token=<session-token>&access-token=<asdf>&"`

### Improve current architecture

Create separate environments for process data, e.g. `pdat` and session data, e.g. `sdat`. Then replace list of reactives for datasets with normal functions. The normal function stores the dataset in `pdat` if not yet available and then returns it. If already available, it directly returns it. Furthermore it stores the timestamp of the last access to that dataset. When a session is closed, datasets that haven't been used for 7 days or longer get deleted.

### Naming Conventions

```txt
M  <- Vector of Model Names                         [lamis,             tric,            ...]
MF  <- List of Vectors of Feature Names             [lamis=(MYC, BCR1), tric=(ABC, DEF), ...]
MP  <- List of Vectors of Parameter Values          [lamis=(0.1, -1.3), tric=(2, 3),     ...]
D   <- Vector of Dataset Names                      [lamis_test,             lamis_train,             ...]
DS  <- List of Vectors of Sample Names              [lamis_test=(s1, s2),    lamis_train=(a1, a2),    ...]
DF  <- List of Vectors of Feature Names             [lamis_test=(ABC, BCL2), lamis_train=(ABC, BCL2), ...]
DX  <- List of Dataframes of covariate values       [lamis_test= data.frame(ABC=c(s1=2, s2=3), BCL2=c(a1=3, a2=4)), .]
MDY <- Dataframe of Dataframes of prediction values
 ___________________________________________
|       | (Models)lamis_test1 | tric_train  |
|_______|_____________________| ____________|
|(Data- |  _________________  |  _________  |
| sets) | |  | classA|classB| | |   | A| B| |
|       | |s1| 0.7   |0.3   | | |x12| 0| 1| |
|lamis  | |s2| 0.2   |0.8   | | |x14| 0| 1| |
|       | |_________________| | |_________| |
|       |  _________________  |  _________  |
| tric  | |  | Score        | | |   | Sc. | |
|       | |s1|   122        | | |x12|  40 | |
|       | |s2|    88        | | |x14|  30 | |
|       | |_________________| | |_________| |
|_______|_____________________|_____________|
```

