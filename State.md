# Program State

- [penv](#penv)
  - [penv$datasets](#penvdatasets)
  - [penv$db](#penvdb)
  - [penv$sctr](#penvsctr)
  - [penv$imlui\_config](#penvimlui_config)
- [ses](#ses)
  - [ses$input](#sesinput)
  - [ses$output](#sesoutput)
  - [ses$session](#sessession)
  - [ses$const](#sesconst)
  - [ses$rv](#sesrv)
  - [ses$r](#sesr)

## penv

Object `penv` is used by [[Actors#R]] to store process wide states. It is of type `environment` and gets initialized during package loading in function `.onLoad()`. It contains the following members:

### penv$datasets

Object of type `list`, class `c("cache_mem", "cachem")`. Used only be by function `getdata()`.

### penv$db

Object of type `list` class `DB` used for interacting with [[Database]]. Initialized in function `init_server_data()`.

### penv$sctr

Object of type `integer`, class `integer` used for counting and identifying currently active session.

### penv$imlui_config

**🛠️TODO**

## ses

* Type: `environment`.
* Name: Session environment.
* Description: Contains all data specific for a single user session. Initialized in `server()` by calling `init_server_data()`. Updated by almost every other function during a user session. For details see below.

### ses$input

*reactiveValues*. Populated by `shiny::runApp` based on messages from browser via websocket and passed as readonly object to `server`.

- `dim`: *2 dimensional numeric vector*. Contains width and height of HTML body.

### ses$output

*reactiveValues object*. Populated by `server` and passed as readonly object to `shiny::runApp` where it (potentially) triggers messages via websocket to browser.

### ses$session

*ShinySession object*. Populated by `shiny::runApp` based on messages from browser via websocket and passed as readonly object to `server`.

- `clientData`: *reactiveValues object*.
- `token`: randomly generated token of length 32, that is guaranteed to be unique for each session

### ses$const

*list*. Values constant for a single session, like `url_hostname`, `url_port` determined at runtime after server has started.

### ses$rv

*reactiveValues object*.

- `user`: *list of strings*. Elements are:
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
- `db`: *list of dataframes*. Each dataframe corresponds to a table in imlui_DB.

### ses$r

*list of reactives and other lists*.

- `model`: *list*.
  - `ids`: *reactive*. Returns a vector of all model IDs from imlui_DB for which the current user has access.
  - `symbols`: *reactive*. Returns a vector of all model symbols from imlui_DB for which the current user has access.
  - `displaynames`: *reactive*. Returns a vector of all model displaynames from imlui_DB for which the current user has access. The vector names are set to `ses$r$model$symbols()`.
  - `pkgs`: *reactive*. Returns a vector of all model pkgs from imlui_DB for which the current user has access. The vector names are set to `ses$r$model$symbols()`.
  - `params`: *list* __TODO: remove and use `pkg$datasets` for caching instead__
    - `<model_symbol_1>`: *reactive*.
    - `<model_symbol_2>`: *reactive*.
    - ...
  - `features`: *list* __TODO: remove and use `pkg$datasets` for caching instead__
    - `<model_symbol_1>`: *reactive*.
    - `<model_symbol_2>`: *reactive*.
    - ...
  - `symbols_list`: *reactive*.
  - `params_list`: *reactive*.
  - `features_list`: *reactive*.
- `dataset`: *list*
  - ...
- `size`: *list*
  - ...
