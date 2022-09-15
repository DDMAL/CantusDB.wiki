#stub

## CantusDB APIs
CantusDB's APIs are defined in `main_app/views/views.py` ([code](https://github.com/DDMAL/CantusDB/blob/develop/django/cantusdb_project/main_app/views/views.py))

### `csv_export`
The CSV Export API exports information for all chants/sequences in a source in CSV format.
The CSV Export API can be accessed via `/csv/<source_id>` (for example, [http://206.12.93.196/csv/123610](http://206.12.93.196/csv/123610)).

### `json_melody`
The JSON Melody API exports information on all chants/sequences in the database with a given Cantus ID in JSON format.
The JSON Melody API can be accessed via `/json-melody/<cantus_id>` (for example, [http://206.12.93.196/json-melody/002085](http://206.12.93.196/json-melody/002085)).

## OldCantus APIs