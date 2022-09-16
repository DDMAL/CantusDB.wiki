## CantusDB APIs
CantusDB's APIs are defined in `main_app/views/views.py` ([code](https://github.com/DDMAL/CantusDB/blob/develop/django/cantusdb_project/main_app/views/views.py)).

### `csv_export`
The CSV Export API is used to share information for all chants/sequences in a source in CSV format. It can be accessed via `/csv/<source_id>` (for example, [http://206.12.93.196/csv/123610](http://206.12.93.196/csv/123610)). It corresponds to OldCantus's [csv](#csv) API.

### `json_melody_export`
The JSON Melody Export API exports information on all chants/sequences in the database with a given Cantus ID in JSON format. It can be accessed via `/json-melody/<cantus_id>` (for example, [http://206.12.93.196/json-melody/002085](http://206.12.93.196/json-melody/002085)). It corresponds to OldCantus's [json-melody](#json-melody) API. It corresponds to OldCantus's [json-melody](#json-melody) API.

### `json_node_export`
The JSON Node Export API exports all information on a [Chant](https://github.com/DDMAL/CantusDB/wiki/Chant-model), [Sequence](https://github.com/DDMAL/CantusDB/wiki/sequence-model), [Source](https://github.com/DDMAL/CantusDB/wiki/source-model) or [Indexer](https://github.com/DDMAL/CantusDB/wiki/indexer-model) in JSON format. It can be accessed via `/json-node/<id>` (for example, [http://206.12.93.196/json-node/123610](http://206.12.93.196/json-node/123610)). It corresponds to OldCantus's [json-node](#json-node) API.

### `json_sources_export`
The JSON Sources Export API exports information on each published source in the database in JSOn format. For each source, it includes the source's `id` along with a link to the source's [CSV Export](https://github.com/DDMAL/CantusDB/wiki/APIs#csv_export). It can be accessed via `/json-sources` (for example, [http://206.12.93.196/json-sources/](http://206.12.93.196/json-sources/)). It corresponds to OldCantus's [json-sources](#json-sources) API.

### `json_nextchants`
The JSON Next Chants API exports information on which chants tend to follow chants with a given Cantus ID. It returns a list of Cantus IDs along with a tally of how many times chants with that Cantus ID followed chants with the given Cantus ID in the database. It can be accessed via `/json-nextchants/<cantus_id>` (for example, [http://206.12.93.196/json-nextchants/007840b](http://206.12.93.196/json-nextchants/007840b)). It corresponds to OldCantus's [json-nextchants](#json-nextchants) API.

## OldCantus APIs

### `csv`
Corresponds to CantusDB's [csv_export](#csv_export) API. It can be accessed via `/sites/default/files/csv/<source_id>` (for example, [https://cantus.uwaterloo.ca/sites/default/files/csv/123610](https://cantus.uwaterloo.ca/sites/default/files/csv/123610)).

### `json-melody`
Corresponds to CantusDB's [json_melody_export](#json_melody_export) API. It can be accessed via `/json-melody/<cantus_id>` (for example, [https://cantus.uwaterloo.ca/json-melody/002085](https://cantus.uwaterloo.ca/json-melody/002085)).

### `json-node`
Corresponds to CantusDB's [json_node_export](#json_node_export) API. It can be accessed via `/json-node/<pk>` (for example, [https://cantus.uwaterloo.ca/json-node/123610](https://cantus.uwaterloo.ca/json-node/123610)).

OldCantus's `json-node` API is used extensively in the scripts used to [migrate data from OldCantus to Cantus DB](https://github.com/DDMAL/CantusDB/wiki/Data-migration-from-the-old-cantus-to-the-new-cantus).

### `json-sources`
Corresponds to CantusDB's [json_sources](#json_sources) API. It can be accessed via `/json-sources/` (for example, [https://cantus.uwaterloo.ca/json-sources/](https://cantus.uwaterloo.ca/json-sources/)).

### `json_nextchants`
Corresponds to CantusDB's [json_nextchants](#json_nextchants) API. It can be accessed via `/json-nextchants/<cantus_id>` (for example, [http://cantus.uwaterloo.ca/json-nextchants/007840b](http://cantus.uwaterloo.ca/json-nextchants/007840b)).
