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
