BaseChant ([code](https://github.com/DDMAL/CantusDB/blob/develop/django/cantusdb_project/main_app/models/base_chant.py)) is an abstract model in the `main_app` app. It inherits from [BaseModel](https://github.com/DDMAL/CantusDB/wiki/BaseModel-model).

Both [Chant](https://github.com/DDMAL/CantusDB/wiki/Chant-model) and [Sequence](https://github.com/DDMAL/CantusDB/wiki/Sequence-Model) inherit from BaseChant: the two models must have the same fields, or else errors will occur when a user searches for chants/sequences in the database. Thus, all fields, properties and attributes for both Chants and Sequences are declared in BaseChant in order to keep the two models' fields harmonized, even when only one of the two models uses a particular field.

## Fields
* `visible_status`
* `title`
* `incipit`
* `siglum`
* `folio`
* `sequence`
* `sequence_number`
* `genre`
* `rubrics`
* `analecta_hymnica`
* `indexing_notes`
* `date`
* `col1`
* `col2`
* `col3`
* `ah_volume`
* `source`
* `cantus_id`
* `image_link`
* `json_info`
* `marginalia`
* `office`
* `position`
* `feast`
* `mode`
* `differentia`
* `differentia_id`
* `finalis`
* `extra`
* `chant_range`
* `addendum`
* `manuscript_full_text_std_spelling`
* `manuscript_full_text_std_proofread`
* `manuscript_full_text`
* `manuscript_full_text_proofread`
* `manuscript_syllabized_full_text`
* `volpiano`
* `volpiano_proofread`
* `volpiano_notes`
* `volpiano_intervals`
* `cao_concordances`
* `proofread_by`
* `melody_id`
* `search_vector`
* `content_structure`
* `next_chant` (only used for [Chants](https://github.com/DDMAL/CantusDB/wiki/Chant-model)): the chant that immediately follows this chant in a source.  
* `prev_chant` (only used for [Chants](https://github.com/DDMAL/CantusDB/wiki/Chant-model)): a given chant's `prev_chant` is automatically set when another chant's `next_chant` points to the given chant.
* `is_last_chant_in_feast` (only used for [Chants](https://github.com/DDMAL/CantusDB/wiki/Chant-model))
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
