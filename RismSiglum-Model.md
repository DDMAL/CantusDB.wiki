RismSiglum ([code](https://github.com/DDMAL/CantusDB/blob/develop/django/cantusdb_project/main_app/models/rism_siglum.py)) is a [model](https://github.com/DDMAL/CantusDB/wiki/Models) in the `main_app` app. It inherits from [BaseModel](https://github.com/DDMAL/CantusDB/wiki/BaseModel-model).

RismSiglum objects are associated with [sources](https://github.com/DDMAL/CantusDB/wiki/Source-model). A RISM siglum is a unique code identifying a document and indicating where it is held. RISM stands for Répertoire International des Sources Musicales. More information about RISM sigla can be found at [https://rism.info](https://rism.info).

There are no views associated with RismSiglum objects. In addition to having an associated RismSiglum object, [Source](https://github.com/DDMAL/CantusDB/wiki/Source-model) models contain a [`siglum` field](https://github.com/DDMAL/CantusDB/wiki/Source-model#fields), which usually duplicates the data in the RismSiglum's [`name` field](#fields) along with an appended shelfmark.

Data for the creation of RismSiglum objects seems to have come from this [XML file](https://github.com/DDMAL/CantusDB/blob/develop/xml_exports/list_of_sigla.xml), though the script to do this seems to have been lost. The XML file contains `<description>` tags for individual sigla, which could be used to populate RismSiglum objects' [`description` fields](#fields), but this seems never to have occurred.

## Fields
* **`name`**: A string, consisting of a RISM City/Institution code (for more information, see [https://rism.info/community/sigla/about.html](https://rism.info/community/sigla/about.html)).
* **`description`**: An optional string. They seem rarely, if ever, to be used - of the three RISM sigla in the database, only three have a non-`None` `description`, and for all three, it is an empty string.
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
