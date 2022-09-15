## CantusDB APIs
CantusDB's APIs are defined in `main_app/views/views.py` ([code](https://github.com/DDMAL/CantusDB/blob/develop/django/cantusdb_project/main_app/views/views.py))

### `csv_export`
The CSV Export API is used to share information for all chants/sequences in a source in CSV format. It can be accessed via `/csv/<source_id>` (for example, [http://206.12.93.196/csv/123610](http://206.12.93.196/csv/123610)).

### `json_melody_export`
The JSON Melody Export API is used to share information on all chants/sequences in the database with a given Cantus ID in JSON format. It can be accessed via `/json-melody/<cantus_id>` (for example, [http://206.12.93.196/json-melody/002085](http://206.12.93.196/json-melody/002085)).

### `json_node_export`
The JSON Node Export API is used to share all information on a [Chant](https://github.com/DDMAL/CantusDB/wiki/Chant-model), [Sequence](https://github.com/DDMAL/CantusDB/wiki/sequence-model), [Source](https://github.com/DDMAL/CantusDB/wiki/source-model) or [Indexer](https://github.com/DDMAL/CantusDB/wiki/indexer-model). It can be accessed via `/json-node/<id>` (for example, [http://206.12.93.196/json-node/123610](http://206.12.93.196/json-node/123610)).

### `json_sources_export`
The JSON Sources Export API is used to share information on each published source in the database. For each source, it includes the source's `id` along with a link to the source's [CSV Export](https://github.com/DDMAL/CantusDB/wiki/APIs#csv_export). It can be accessed via `/json-sources` (for example, [http://206.12.93.196/json-sources/](http://206.12.93.196/json-sources/)).

## OldCantus APIs