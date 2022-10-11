Segment ([code](https://github.com/DDMAL/CantusDB/blob/develop/django/cantusdb_project/main_app/models/segment.py)) is a [model](https://github.com/DDMAL/CantusDB/wiki/Models) in the `main_app` app. It inherits from [BaseModel](https://github.com/DDMAL/CantusDB/wiki/BaseModel-model).

Each [source](https://github.com/DDMAL/CantusDB/wiki/Source-model) is associated with a segment object. OldCantus was composed of two databases: CANTUS Database proper, and the Bower Sequence Database. Cantus Database has one segment for each of these two old databases: Sources indexed as part of CANTUS Database proper are assigned to the segment with ID `4063`, while sources indexed as part of the Bower database are assigned to the segment with ID `4064`. When new sources are created, they are automatically assigned to the 4063 segment.

## Views
Segment objects have a single view: the [Segment Detail View](https://github.com/DDMAL/CantusDB/wiki/Views#segmentdetailview).

## Fields
* **`name`**: a string. Either "CANTUS Database" or "Bower Sequence Database".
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
