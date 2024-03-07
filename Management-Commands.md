CantusDB's `main_app` app has several management commands which are kept in the `CantusDB/django/cantusdb_project/main_app/management/commands/` [directory](https://github.com/DDMAL/CantusDB/tree/develop/django/cantusdb_project/main_app/management/commands).

## `populate` commands

Nota bene: Most of the commands below have been replaced by the `touch_all_chants.py` command. Most of the fields implicated below are automatically updated on chant save by a function in `signals.py`; by saving each chant in the database, the values of each of these fields is brought up-to-date.

This section is a bit work-in-progress at this point; we should do a census of all the management commands currently in `main_app/management/commands` to ensure their documentation is all up to date.

### `populate_chant_and_melody_counts`
([code](https://github.com/DDMAL/CantusDB/blob/develop/django/cantusdb_project/main_app/management/commands/populate_chant_and_melody_counts.py))

### `populate_chant_fields`
([code](https://github.com/DDMAL/CantusDB/blob/develop/django/cantusdb_project/main_app/management/commands/populate_chant_fields.py))

### `populate_is_last_chant_in_feast`
([code](https://github.com/DDMAL/CantusDB/blob/develop/django/cantusdb_project/main_app/management/commands/populate_is_last_chant_in_feast.py))

### `populate_next_chant_fields`
([code](https://github.com/DDMAL/CantusDB/blob/develop/django/cantusdb_project/main_app/management/commands/populate_next_chant_fields.py))

## other commands