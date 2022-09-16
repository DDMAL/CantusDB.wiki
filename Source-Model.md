Source ([code](https://github.com/DDMAL/CantusDB/blob/develop/django/cantusdb_project/main_app/models/source.py)) is a model in the `main_app` app. It inherits from [BaseModel](https://github.com/DDMAL/CantusDB/wiki/BaseModel-model).

A Source object represents a single manuscript or manuscript fragment containing [chants](https://github.com/DDMAL/CantusDB/wiki/Chant-model)/[sequences](https://github.com/DDMAL/CantusDB/wiki/sequence-model).

## Fields
* `published`: dictates whether or not a source, or the chants/sequences contained within it, can be viewed by users who are not logged in. OldCantus previously used two fields to dictate whether sources/chants/sequences should be visible to anonymous users; these fields have been combined into one in CantusDB
* `title`
* `siglum`
* `rism_siglum`: a ForeignKey field, pointing to a [RismSiglum](https://github.com/DDMAL/CantusDB/wiki/RismSiglum-Model) object.
* `provenance`: a ForeignKey field, pointing to a [Provenance](https://github.com/DDMAL/CantusDB/wiki/Provenance-Model) object. Represents the geographic area from which the source came.
* `provenance_notes`: a string clarifying or adding information about the source's provenance.
* `full_source`
* `date`
* `century`: a ForeignKey field, pointing to a [Century](https://github.com/DDMAL/CantusDB/wiki/Century-Model) object. Represents when the manuscript was created.
* `notation`: a ForeignKey field, pointing to a [Notation](https://github.com/DDMAL/CantusDB/wiki/Notation-Model) object. Represents, in short, how the neumes in the source are written.
* `cursus`
* `current_editors`
* `inventoried_by`
* `melodies_entered_by`
* `proofreaders`
* `other_editors`
* `segment`: a ForeignKey field, pointing to a [Segment](https://github.com/DDMAL/CantusDB/wiki/Segment-Model) object. Represents the database for which the source was initially indexed.
* `source_status`: how far through the process of indexing/transcribing/proofreading/publishing the source is. A list of possible values of `source_status` is stored in the [`source_status_choices` attribute](#Attributes) below.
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
* `save()`
* inherited from [BaseModel](https://github.com/DDMAL/CantusDB/wiki/BaseModel-Model):
  * `display_name` (property)
  * `get_absolute_url()`
  * `get_verbose_name()`
  * `get_verbose_name_plural()`
  * `get_fields_and_properties()`
