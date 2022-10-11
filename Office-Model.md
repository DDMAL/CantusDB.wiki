Office ([code](https://github.com/DDMAL/CantusDB/blob/develop/django/cantusdb_project/main_app/models/office.py)) is a [model](https://github.com/DDMAL/CantusDB/wiki/Models) in the `main_app` app. It inherits from [BaseModel](https://github.com/DDMAL/CantusDB/wiki/BaseModel-model).

Offices are associated with individual [chants](https://github.com/DDMAL/CantusDB/wiki/Chant-Model). Office objects represent liturgical events that occur at set times during the day; any particular chant is sung on a specific day of the year at a specific office on that day. For more information on liturgical offices, refer to the Wikipedia article on [canonical hours](https://en.wikipedia.org/wiki/Canonical_hours#Western_rites).

## Views

Office has a [Detail](https://github.com/DDMAL/CantusDB/wiki/Views#officedetailview) view and a [List](https://github.com/DDMAL/CantusDB/wiki/Views#officelistview) view.

## Fields
* **`name`**: a short string: a one- or two-character abbreviation used to identify a specific office (for example, `C` represents Compline while `V2` represents Second Vespers.
* **`description`**: a string: the name of the office spelled in full (e.g. `Compline`, `Second Vespers`), or a description/clarification of the `name` field (for example, the description of the office with name `AD` is `Unknown Office (à déterminer)`)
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
