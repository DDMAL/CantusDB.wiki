CantusDB's `main_app` app has several management commands which are kept in the `CantusDB/django/cantusdb_project/main_app/management/commands/` [directory](https://github.com/DDMAL/CantusDB/tree/develop/django/cantusdb_project/main_app/management/commands).

## `populate` commands

### `populate_chant_and_melody_counts`
([code](https://github.com/DDMAL/CantusDB/blob/develop/django/cantusdb_project/main_app/management/commands/populate_chant_and_melody_counts.py))

### `populate_chant_fields`
([code](https://github.com/DDMAL/CantusDB/blob/develop/django/cantusdb_project/main_app/management/commands/populate_chant_fields.py))

### `populate_is_last_chant_in_feast`
([code](https://github.com/DDMAL/CantusDB/blob/develop/django/cantusdb_project/main_app/management/commands/populate_is_last_chant_in_feast.py))

### `populate_next_chant_fields`
([code](https://github.com/DDMAL/CantusDB/blob/develop/django/cantusdb_project/main_app/management/commands/populate_next_chant_fields.py))

### `populate_volpiano_new_fields`
([code](https://github.com/DDMAL/CantusDB/blob/develop/django/cantusdb_project/main_app/management/commands/populate_volpiano_new_fields.py))

## `sync` commands

Management commands beginning with `sync` are used to [migrate data](https://github.com/DDMAL/CantusDB/wiki/Data-migration-from-the-old-cantus-to-the-new-cantus) from OldCantus to CantusDB. They include:

* **`sync_chants`** ([code](https://github.com/DDMAL/CantusDB/blob/develop/django/cantusdb_project/main_app/management/commands/sync_chants.py))
* **`sync_feasts`** ([code](https://github.com/DDMAL/CantusDB/blob/develop/django/cantusdb_project/main_app/management/commands/sync_feasts.py))
* **`sync_genres`** ([code](https://github.com/DDMAL/CantusDB/blob/develop/django/cantusdb_project/main_app/management/commands/sync_genres.py))
* **`sync_indexers`** ([code](https://github.com/DDMAL/CantusDB/blob/develop/django/cantusdb_project/main_app/management/commands/sync_indexers.py))
* **`sync_sequences`** ([code](https://github.com/DDMAL/CantusDB/blob/develop/django/cantusdb_project/main_app/management/commands/sync_sequences.py))
* **`sync_sources`** ([code](https://github.com/DDMAL/CantusDB/blob/develop/django/cantusdb_project/main_app/management/commands/sync_sources.py))
* honorary `sync` commands:
  * [`add_all_users`](#add_all_users)

## other commands

### `add_all_users`
`add_all_users` ([code](https://github.com/DDMAL/CantusDB/blob/develop/django/cantusdb_project/main_app/management/commands/add_all_users.py)) is used to [migrate](https://github.com/DDMAL/CantusDB/wiki/Data-migration-from-the-old-cantus-to-the-new-cantus) users from OldCantus to CantusDB.

### `add_prefix`
`add_prefix` ([code](https://github.com/DDMAL/CantusDB/blob/develop/django/cantusdb_project/main_app/management/commands/add_prefix.py)) need not be run. It was once used to populate the [`prefix` field](https://github.com/DDMAL/CantusDB/wiki/Feast-Model#fields) of [Feast](https://github.com/DDMAL/CantusDB/wiki/Feast-Model) objects. Researchers at OldCantus are in the process of deciding how to best represent Feasts, and until a standard is settled upon and fully implemented, we don't know how to properly label chants with prefixes.

### `update_differentia_new`
`update_differentia_new` ([code](https://github.com/DDMAL/CantusDB/blob/develop/django/cantusdb_project/main_app/management/commands/update_differentia_new.py)) is used to populate the [`differentia_new` field](https://github.com/DDMAL/CantusDB/wiki/BaseChant-Model#fields) of [Chant](https://github.com/DDMAL/CantusDB/wiki/Chant-Model) objects. OldCantus has a `field_differentia` field and a `field_differentia_new` for its Chant objects. `update_differentia_new` takes data stored in Chants' [`json_info` fields](https://github.com/DDMAL/CantusDB/wiki/BaseChant-Model#fields) and populates the corresponding field in CantusDB. ([`sync_chants`](#sync) has since been updated to automatically populate `differentia_new` for future syncs, so if you have run `sync_chants` since the middle of September 2022, there should be no need to run `update_differentia_new`.)