Genre ([code](https://github.com/DDMAL/CantusDB/blob/develop/django/cantusdb_project/main_app/models/genre.py)) is a [model](https://github.com/DDMAL/CantusDB/wiki/Models) in the `main_app` app. It inherits from [BaseModel](https://github.com/DDMAL/CantusDB/wiki/BaseModel-model).

Genres are associated with individual [Chants](https://github.com/DDMAL/CantusDB/wiki/Chant-model). A chant's genre indicates information about its form, as well as about when it should be sung during an [office](https://github.com/DDMAL/CantusDB/wiki/Office-model) or mass.

## Views

Genre has a [Detail](https://github.com/DDMAL/CantusDB/wiki/Views#genredetailview) view and a [List](https://github.com/DDMAL/CantusDB/wiki/Views#genrelistview) view.

## Fields
* **`name`**: a short string: one or several characters identifying a specific genre. Examples: `R`, `Ite`, `L`
* **`description`**: a string: the name of the genre spelled out in full, sometimes along with a brief description. Examples: `Responsory`, `Ite missa est`, `Lesson (when fully written out and notated)`.
* **`mass_office`**: a string. Evidently, it represents whether chants of the genre are sung during a office or during a mass. Examples: `Office`, `Mass`, `Old Hispanic`, `Mass, Office`.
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
