Indexer ([code](https://github.com/DDMAL/CantusDB/blob/develop/django/cantusdb_project/main_app/models/indexer.py)) is a [model](https://github.com/DDMAL/CantusDB/wiki/Models) in the `main_app` app. It inherits from [BaseModel](https://github.com/DDMAL/CantusDB/wiki/BaseModel-model). It is about to be replaced/merged with the [User model](https://github.com/DDMAL/CantusDB/wiki/User-model).

## Views

Indexer has a [Detail](https://github.com/DDMAL/CantusDB/wiki/Views#indexerdetailview) view and a [List](https://github.com/DDMAL/CantusDB/wiki/Views#indexerlistview) view.

## Fields
* `given_name`
* `family_name`
* `institution`
* `city`
* `country`
* inherited from [BaseModel](https://github.com/DDMAL/CantusDB/wiki/BaseModel-Model):
  * `date_created`
  * `date_updated`
  * `created_by`
  * `last_updated_by`

## Methods
* inherited from [BaseModel](https://github.com/DDMAL/CantusDB/wiki/BaseModel-Model):
  * `save()`
  * `display_name` (property)
  * `get_absolute_url()`
  * `get_verbose_name()`
  * `get_verbose_name_plural()`
  * `get_fields_and_properties()`
