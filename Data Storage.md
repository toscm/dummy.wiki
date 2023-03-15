Imlui uses a relational database system for storing all information except raw datasets, which are stored in folder `<IMLUI_DATA_DIR>`. Supported database types are [PostgreSQL](https://www.postgresql.org/) (recommended for multi user instances) and [SQLite](https://www.sqlite.org/index.html) (default for local usage). The corresponding database type, hostname, port, username and password must be specified in file [IMLUI_CONFIG_FILE], section `database`. If no `database` configuration is specified, a new SQLite database is created at `<IMLUI_CONFIG_DIR>/imlui_database.sqlite`. For details see page [[Configuration]]. The used database tables are described in the following subsections.

## Users

🛠️TODO

<!-- Links -->

[IMLUI_CONFIG_FILE]: Configuration#imlui_config_file