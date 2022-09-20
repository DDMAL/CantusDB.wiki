Feast ([code](https://github.com/DDMAL/CantusDB/blob/develop/django/cantusdb_project/main_app/models/feast.py)) is a model in the `main_app` app. It inherits from [BaseModel](https://github.com/DDMAL/CantusDB/wiki/BaseModel-model).

Each feast object represents a liturgical celebration that occurs during the church year, or a service commemorating a particular event. Each [Chant](https://github.com/DDMAL/CantusDB/wiki/Chant-model) in the database is associated with a single feast.

## Fields
* **`name`**: a string. Examples include "Pro ordinatione Episcopi", "Mederici", "Comm. Apostolorum TQ"
* **`description`**: A string, providing more information and occasionally explaining short forms in the `name` field. Examples include "Chants for the ordination of a bishop", "Medericus (Merry), Abbot", "Common of Apostles, Lent"
* **`feast_code`**
* **`notes`**
* **`month`**
* **`day`**
* **`prefix`**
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
