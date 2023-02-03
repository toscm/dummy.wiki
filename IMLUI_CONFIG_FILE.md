All configuration options for imlui live in a single yaml configuration file `IMLUI_CONFIG_FILE`. The following paths are checked for such a file:

1. `<config-file>`
2. `$IMLUI_CONFIG_FILE`
3. `<config-dir>`/imlui_config.yml
4. `$IMLUI_CONFIG_DIR`/imlui_config.yml
5. `${PWD}`/imlui_config.yml
6. `$XDG_CONFIG_HOME`/imlui/imlui_config.yml
7. `$HOME`/.config/imlui/imlui_config.yml
8. `$USERPROFILE`/.config/imlui/imlui_config.yml

If multiple config files exist, only the first one is used. If no config file exists, `<IMLUI_PACKAGE_DIR>/assets/yml/imlui_config.yml` is copied to `<IMLUI_CONFIG_DIR>` and that path is returned.
