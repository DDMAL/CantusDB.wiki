Century ([code](https://github.com/DDMAL/CantusDB/blob/develop/django/cantusdb_project/main_app/models/century.py)) is a [model](https://github.com/DDMAL/CantusDB/wiki/Models) in the `main_app` app. It inherits from [BaseModel](https://github.com/DDMAL/CantusDB/wiki/BaseModel-model).

Century objects are associated with [sources](https://github.com/DDMAL/CantusDB/wiki/Source-model). A century object represents the period of time during which a manuscript was created.

Century objects were present in OldCantus, and ensure that sources' century fields are standardized throughout the database (whereas they might not be standardized if they were to be represented as text fields). Data on when a manuscript was created is also stored in sources' [`date` fields](https://github.com/DDMAL/CantusDB/wiki/Source-Model#fields).

## Views

Century objects have a single view: The [Century Detail View](https://github.com/DDMAL/CantusDB/wiki/Views#centurydetailview).

## Fields
* **`name`**: a string. Examples include '09th century', '9th century (875-900)', '10th century', '10th century (1st half)', '10th century (900-925)', and so on.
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
