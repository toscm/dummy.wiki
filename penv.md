Object `penv` is used by [[R]] to store process wide states. It is of type [[environment]] and gets initialized during package loading in function [[.onLoad()]]. It contains the following members:

- [datasets](#datasets)
- [db](#db)
- [sctr](#sctr)
- [imlui\_config](#imlui_config)

## datasets

Object of type `list`, class `c("cache_mem", "cachem")`. Used only be by function `getdata()`.

## db

Object of type `list` class `DB` used for interacting with [[IMLUI_DATABASE]]. Initalized in function [[init_server_data]].

## sctr

Object of type `integer`, class `integer` used for counting and identifying currently active session.

## imlui_config

TODO