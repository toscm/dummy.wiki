The path of `IMLUI_CONFIG_DIR` is determined as follows:

`IMLUI_CONFIG_DIR` =

1. `<config-dir>` if parameter `config_dir` of function [[serve_web_app]] was specified and is not `NULL`,
2. `${IMLUI_CONFIG_DIR>}` if environment variable `IMLUI_CONFIG_DIR` exists and is not empty, else
3. `${XDG_CONFIG_HOME}/imlui` if environment variable `XDG_CONFIG_HOME` exists and is not empty, else
4. `${HOME}/.config/imlui` if environment variable `HOME` exists and is not empty, else
5. `${USERPROFILE}/.config/imlui`if environment variable `USERPROFILE` exists and is not empty, else
6. `<current-working-directory>`
