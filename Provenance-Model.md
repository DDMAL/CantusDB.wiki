Provenance ([code](https://github.com/DDMAL/CantusDB/blob/develop/django/cantusdb_project/main_app/models/provenance.py)) is a [model](https://github.com/DDMAL/CantusDB/wiki/Models) in the `main_app` app. It inherits from [BaseModel](https://github.com/DDMAL/CantusDB/wiki/BaseModel-model).

Provenance objects are associated with [sources](https://github.com/DDMAL/CantusDB/wiki/Source-model). A provenance object represents the geographic area from which a source came.

Occasionally, more detail is required to specify a source's provenance. In situations where existing Provenance objects are too simple or too coarse-grained to accurately represent a source's provenance, further information is stored in a source's [`.provenance_notes` field](https://github.com/DDMAL/CantusDB/wiki/Source-Model#fields).

There are no views associated with Provenance objects. Provenance objects were present in OldCantus, and seem to have been used to ensure that sources' provenance fields are standardized throughout the database (whereas they might not be standardized if they are represented as text fields).

## Fields
* **`name`**: a string, representing the name of the place from which a source came. Examples include `York`, `Trier region`, `Lubiąż`
* inherited from [BaseModel](https://github.com/DDMAL/CantusDB/wiki/BaseModel-Model):
  * **`date_created`**
  * **`date_updated`**
  * **`created_by`**
  * **`last_updated_by`**

## Methods
* inherited from [BaseModel](https://github.com/DDMAL/CantusDB/wiki/BaseModel-Model):
  * **`save()`**
  * **`display_name`** (property)
  * **`get_absolute_url()`**
  * **`get_verbose_name()`**
  * **`get_verbose_name_plural()`**
  * **`get_fields_and_properties()`**
