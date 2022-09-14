Source ([code](https://github.com/DDMAL/CantusDB/blob/develop/django/cantusdb_project/main_app/models/source.py)) is a model in the `main_app` app. It inherits from [BaseModel](https://github.com/DDMAL/CantusDB/wiki/BaseModel-model).

## Fields
* `published`
* `title`
* `siglum`
* `rism_siglum`
* `provenance`
* `provenance_notes`
* `full_source`
* `date`
* `century`
* `notation`
* `cursus`
* `current_editors`
* `inventoried_by`
* `melodies_entered_by`
* `proofreaders`
* `other_editors`
* `segment`
* `source_status`
* `complete_inventory`
* `summary`
* `liturgical_occasions`
* `description`
* `selected_bibliography`
* `image_link`
* `indexing_notes`
* `indexing_date`
* `json_info`
* `fragmentarium_id`
* `dact_id`
* `number_of_chants`
* `number_of_melodies`
* inherited from [BaseModel](https://github.com/DDMAL/CantusDB/wiki/BaseModel-Model):
  * `date_created`
  * `date_updated`
  * `created_by`
  * `last_updated_by`

### Attributes
* `cursus_choices`: a list of possible values of the `cursus` field
* `source_status_choices`: a list of possible values of the `source_status` field

## Methods
* inherited from [BaseModel](https://github.com/DDMAL/CantusDB/wiki/BaseModel-Model):
  * `save()`
  * `display_name` (property)
  * `get_absolute_url()`
  * `get_verbose_name()`
  * `get_verbose_name_plural()`
  * `get_fields_and_properties()`
