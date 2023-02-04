TODO: generate this whole file completely automatically from code.

## Modules (alphabetically)

### app.R

### browser.R

### cli.R

### config.R

### db.R

### dyn.R

### hndl.R

In *shiny* there are two ways to implement reactivity: *observers* and *reactive expressions*. In contrast to to reactive expressions, observer do not return any values and therefore do not cache their return values. Also, observers are immediately executed, as soon as their dependencies change. Reactives are executed only when their return value is used. There is no clear-cut decision boundary of when to prefer one method over the other, but as a rule of thumb I'm going to do it as follows: everything that writes to `output` should be a reactive expression. Everything that stores a state (in [[ses]] or [[penv]]) should be an observer. Everything in between can be either one, although *button-press-actions* and *one-time-startup-actions* should (almost certainly) be implemented as observers.

Actions to be run on session end (initialized in `init_hndl_exit`):

* `hndl_exit` (previously `act_store_appstate`)

Actions to be run on "bookmarked" event (initialized in `init_hndl_bookmark`):

* `shiny::updateQueryString`

### hndl__oauth.R

Actions for handling returns from oauth 2.0 providers (should be run during startup, initialized in `init_hndl_su`):

* `hndl__oauth__github` (previously `act_set_auth_state_if_returning_from_github_login`)
* `hndl__oauth__auth_spang_lab`
* `hndl__oauth__google`
* `hndl__oauth__gitlab`
* `hndl__oauth__gitlab_spang_lab`

### hndl__btn.R

Actions for handling button presses (initialized in `init_hndl_btn`):

* `hndl__btn__login` (previously `act_set_auth_state_based_on_credentials`)
* `hndl__btn__login_github` (previously `act_start_github_oauth2_flow`)
* `hndl__btn__login_auth_spang_lab`
* `hndl__btn__login_google`
* `hndl__btn__login_gitlab`
* `hndl__btn__login_gitlab_spang_lab`
* `hndl__btn__logout` (previously `act_act_remove_cookie_and_reload_session`)

### hndl__sc.R

Actions for handling state changes (initialized in `init_hndl_sc`):

* `hndl__sc__user_id` (previously `act_restore_appstate`)
* `hndl__sc__client_data` (previously `hndl_sc_client_data`)
* `hndl__sc__login_jscookie`
* `hndl__sc__auth_completed`: should be called as soon as all elements of `ses$rv$login_checked` are TRUE. Sets `ses$rv$user$id <- "public"` if it is still `NULL`. Note: I guess `rv$user$id` and `rv$login_checks$*` could also be implemented as reactives, which get executed as soon as `user$id` is requested. Not sure which version is more efficient. Maybe they are in fact equal. Also, this function might be better named 

### html.R

### html__navbar.R

### init.R

### init__hndl.R

### init__rs.R

### plot.R

### render.R

### s3.R

### ui.R

### ui__navbar.R

### ui__navbar__item.R

### ui__navbar__menu.R

### ui__tab.R

### ui__tab__models.R

### ui__tab__settings.R

### ui__tab__user.R

### ui__tab_datasets.R

### util.R


## Functions by Module

* app
  * [[app__serve]]
  * [[app__server]]
  * [[app__ui]]
  * [[app__app]]
* cli
  * [[cli__cli]]
  * [[cli__runserver]]
  * [[cli__visualize]]
* db
  * [[db__DB]]
* config
  * [[config__config]]
* init
  * [[init__const]]
  * [[init__hndl]]
  * [[init__outputs]]
  * [[init__rs]]
  * [[init__rvs]]
  * init__rs
    * [[init__rs__accessible_dataset_ids]]
    * [[init__rs__accessible_model_ids]]
    * [[init__rs__dataset]]
    * [[init__rs__model]]
    * [[init__rs__prediction]]
    * [[init__rs__size]]
  * init__hndl
    * [[init__hndl__bookmark]]
    * [[init__hndl__btn]]
    * [[init__hndl__exit]]
    * [[init__hndl__sc]]
    * [[init__hndl__su]]
* hndl
  * [[hndl__oauth]]
  * [[hndl__exit]]
  * hndl__oauth
    * [[hndl__oauth__auth_spang_lab]]
    * [[hndl__oauth__github]]
    * [[hndl__oauth__gitlab_spang_lab]]
    * [[hndl__oauth__gitlab]]
    * [[hndl__oauth__google]]
  * hndl__btn
    * [[hndl__btn__login_auth_spang_lab]]
    * [[hndl__btn__login_github]]
    * [[hndl__btn__login_gitlab_spang_lab]]
    * [[hndl__btn__login_gitlab]]
    * [[hndl__btn__login_google]]
    * [[hndl__btn__login]]
    * [[hndl__btn__logout]]
  * hndl__sc
    * [[hndl__sc__client_data]]
    * [[hndl__sc__login_cookie]]
    * [[hndl__sc__auth_completed]]
    * [[hndl__sc__user_id]]
* ui
  * [[ui__landing_page]]
  * [[ui__breadcrumb]]
  * [[ui__footer]]
  * [[ui__tabset]]
  * [[ui__navbar]]
  * [[ui__tab]]
  * ui__navbar
    * [[ui__navbar__left]]
    * [[ui__navbar__right]]
    * [[ui__navbar__brand]]
    * ui__navbar__item
      * [[ui__navbar__item_login]]
    * ui__navbar__menu
      * [[ui__navbar__menu_datasets]]
      * [[ui__navbar__menu_models]]
      * [[ui__navbar__menu_settings]]
      * [[ui__navbar__menu_user]]
  * ui__tab
    * [[ui__tab__contact]]
    * [[ui__tab__home]]
    * [[ui__tab__login]]
    * ui__tab_datasets
      * [[ui__tab__datasets_descriptions]]
      * [[ui__tab__datasets_msd]]
      * [[ui__tab__datasets_pca]]
      * [[ui__tab__datasets_predictions]]
      * [[ui__tab__datasets_survival_curves]]
      * [[ui__tab__datasets_tsne]]
      * [[ui__tab__datasets_umap]]
      * [[ui__tab__datasets]]
    * ui__tab__models
      * [[ui__tab__models_descriptions]]
      * [[ui__tab__models_fep]]
      * [[ui__tab__models_non_redundance_betas]]
      * [[ui__tab__models_predictions]]
      * [[ui__tab__models_replacement_factor]]
      * [[ui__tab__models_survival_curves]]
      * [[ui__tab__models]]
    * ui__tab__settings
      * [[ui__tab__settings_datasets]]
      * [[ui__tab__settings_models]]
      * [[ui__tab__settings_papers]]
      * [[ui__tab__settings_user]]
      * [[ui__tab__settings]]
    * ui__tab__user
      * [[ui__tab__user_profile]]
      * [[ui__tab__user_settings]]
* plot
  * [[plot__fep]]
  * [[plot__msdp]]
  * [[plot__php]]
* dyn
  * [[dyn__activate_func_tracing]]
  * [[dyn__mocks]]
* s3
  * [[s3__reactivevalues_all]]
* html
  * [[html__col]]
  * [[html__inp]]
  * [[html__internal_anchor]]
  * [[html__navbar]]
  * [[html__row]]
  * [[html__sidebar_analyze]]
  * [[html__tab_settings]]
  * [[html__tab]]
  * [[html__tabset]]
  * navbar
    * [[html__navbar__anchor]]
    * [[html__navbar__collapse_button]]
    * [[html__navbar__header]]
    * [[html__navbar__item]]
    * [[html__navbar__left]]
    * [[html__navbar__menu]]
    * [[html__navbar__right]]
    * [[html__navbar__submenu]]
* render
  * [[render__svg]]
  * [[render__tbl]]
* browser
  * [[browser__Browser]]
* util
  * [[util__as_svg]]
  * [[util__configure_bookmarking]]
  * [[util__evaljs]]
  * [[util__get_data]]
  * [[util__get_help_file]]
  * [[util__in_devmode]]
  * [[util__init_penv]]
  * [[util__nv2css]]
  * [[util__set_login_cookie]]
  * [[util__trace_func_entry]]
  * [[util__constants]]
  * [[util__imports]]
  * [[util__onload]]
  * [[util__opts]]
  * [[util__patch_pkgload]]
  * [[util__patch_shiny]]
  * [[util__print_funcs]]
  * [[util__trace_func_exit]]
  * [[util__utils]]
  * [[util__cli]]

## Functions alphabetically

* [[app__app]]
* [[app__serve]]
* [[app__server]]
* [[app__ui]]
* [[browser__Browser]]
* [[cli__cli]]
* [[cli__runserver]]
* [[cli__visualize]]
* [[config__config]]
* [[db__DB]]
* [[dyn__activate_func_tracing]]
* [[dyn__mocks]]
* [[hndl__btn__login_auth_spang_lab]]
* [[hndl__btn__login_github]]
* [[hndl__btn__login_gitlab_spang_lab]]
* [[hndl__btn__login_gitlab]]
* [[hndl__btn__login_google]]
* [[hndl__btn__login]]
* [[hndl__btn__logout]]
* [[hndl__exit]]
* [[hndl__oauth__auth_spang_lab]]
* [[hndl__oauth__github]]
* [[hndl__oauth__gitlab_spang_lab]]
* [[hndl__oauth__gitlab]]
* [[hndl__oauth__google]]
* [[hndl__oauth]]
* [[hndl__sc__auth_completed]]
* [[hndl__sc__client_data]]
* [[hndl__sc__login_cookie]]
* [[hndl__sc__user_id]]
* [[html__col]]
* [[html__inp]]
* [[html__internal_anchor]]
* [[html__navbar__anchor]]
* [[html__navbar__collapse_button]]
* [[html__navbar__header]]
* [[html__navbar__item]]
* [[html__navbar__left]]
* [[html__navbar__menu]]
* [[html__navbar__right]]
* [[html__navbar__submenu]]
* [[html__navbar]]
* [[html__row]]
* [[html__sidebar_analyze]]
* [[html__tab_settings]]
* [[html__tab]]
* [[html__tabset]]
* [[init__const]]
* [[init__hndl__bookmark]]
* [[init__hndl__btn]]
* [[init__hndl__exit]]
* [[init__hndl__sc]]
* [[init__hndl__su]]
* [[init__hndl]]
* [[init__outputs]]
* [[init__rs__accessible_dataset_ids]]
* [[init__rs__accessible_model_ids]]
* [[init__rs__dataset]]
* [[init__rs__model]]
* [[init__rs__prediction]]
* [[init__rs__size]]
* [[init__rs]]
* [[init__rvs]]
* [[plot__fep]]
* [[plot__msdp]]
* [[plot__php]]
* [[render__svg]]
* [[render__tbl]]
* [[s3__reactivevalues_all]]
* [[ui__breadcrumb]]
* [[ui__footer]]
* [[ui__landing_page]]
* [[ui__navbar__brand]]
* [[ui__navbar__item_login]]
* [[ui__navbar__left]]
* [[ui__navbar__menu_datasets]]
* [[ui__navbar__menu_models]]
* [[ui__navbar__menu_settings]]
* [[ui__navbar__menu_user]]
* [[ui__navbar__right]]
* [[ui__navbar]]
* [[ui__tab__contact]]
* [[ui__tab__datasets_descriptions]]
* [[ui__tab__datasets_msd]]
* [[ui__tab__datasets_pca]]
* [[ui__tab__datasets_predictions]]
* [[ui__tab__datasets_survival_curves]]
* [[ui__tab__datasets_tsne]]
* [[ui__tab__datasets_umap]]
* [[ui__tab__datasets]]
* [[ui__tab__home]]
* [[ui__tab__login]]
* [[ui__tab__models_descriptions]]
* [[ui__tab__models_fep]]
* [[ui__tab__models_non_redundance_betas]]
* [[ui__tab__models_predictions]]
* [[ui__tab__models_replacement_factor]]
* [[ui__tab__models_survival_curves]]
* [[ui__tab__models]]
* [[ui__tab__settings_datasets]]
* [[ui__tab__settings_models]]
* [[ui__tab__settings_papers]]
* [[ui__tab__settings_user]]
* [[ui__tab__settings]]
* [[ui__tab__user_profile]]
* [[ui__tab__user_settings]]
* [[ui__tab]]
* [[ui__tabset]]
* [[util__as_svg]]
* [[util__cli]]
* [[util__configure_bookmarking]]
* [[util__constants]]
* [[util__evaljs]]
* [[util__get_data]]
* [[util__get_help_file]]
* [[util__imports]]
* [[util__in_devmode]]
* [[util__init_penv]]
* [[util__nv2css]]
* [[util__onload]]
* [[util__opts]]
* [[util__patch_pkgload]]
* [[util__patch_shiny]]
* [[util__print_funcs]]
* [[util__set_login_cookie]]
* [[util__trace_func_entry]]
* [[util__trace_func_exit]]
* [[util__utils]]

