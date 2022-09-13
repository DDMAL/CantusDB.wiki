The Chant model is a model in the `main_app` app. It is defined in [`/main_app/models/chant.py`](https://github.com/DDMAL/CantusDB/blob/develop/django/cantusdb_project/main_app/models/chant.py).

Chant inherits from the abstract [BaseChant](https://github.com/DDMAL/CantusDB/wiki/BaseChant-model) model: both the Chant model and the [Sequence](https://github.com/DDMAL/CantusDB/wiki/Sequence-model) model must have the same fields, or else errors will occur when a user searches for chants/sequences in the database. Thus, all fields, properties and attributes for both Chants and Sequences are declared in BaseChant in order to keep the two models' fields harmonized, even when only one of the two models uses a particular field.

## Fields
* `visible_status` (inherited from [BaseChant](https://github.com/DDMAL/CantusDB/wiki/BaseChant-Model))
* `title` (inherited from [BaseChant](https://github.com/DDMAL/CantusDB/wiki/BaseChant-Model))
* `incipit` (inherited from [BaseChant](https://github.com/DDMAL/CantusDB/wiki/BaseChant-Model))
* `siglum` (inherited from [BaseChant](https://github.com/DDMAL/CantusDB/wiki/BaseChant-Model))
* `folio` (inherited from [BaseChant](https://github.com/DDMAL/CantusDB/wiki/BaseChant-Model))
* `sequence` (inherited from [BaseChant](https://github.com/DDMAL/CantusDB/wiki/BaseChant-Model))
* `sequence_number` (inherited from [BaseChant](https://github.com/DDMAL/CantusDB/wiki/BaseChant-Model))
* `genre` (inherited from [BaseChant](https://github.com/DDMAL/CantusDB/wiki/BaseChant-Model))
* `rubrics` (inherited from [BaseChant](https://github.com/DDMAL/CantusDB/wiki/BaseChant-Model))
* `analecta_hymnica` (inherited from [BaseChant](https://github.com/DDMAL/CantusDB/wiki/BaseChant-Model))
* `indexing_notes` (inherited from [BaseChant](https://github.com/DDMAL/CantusDB/wiki/BaseChant-Model))
* `date` (inherited from [BaseChant](https://github.com/DDMAL/CantusDB/wiki/BaseChant-Model))
* `col1` (inherited from [BaseChant](https://github.com/DDMAL/CantusDB/wiki/BaseChant-Model))
* `col2` (inherited from [BaseChant](https://github.com/DDMAL/CantusDB/wiki/BaseChant-Model))
* `col3` (inherited from [BaseChant](https://github.com/DDMAL/CantusDB/wiki/BaseChant-Model))
* `ah_volume` (inherited from [BaseChant](https://github.com/DDMAL/CantusDB/wiki/BaseChant-Model))
* `source` (inherited from [BaseChant](https://github.com/DDMAL/CantusDB/wiki/BaseChant-Model))
* `cantus_id` (inherited from [BaseChant](https://github.com/DDMAL/CantusDB/wiki/BaseChant-Model))
* `image_link` (inherited from [BaseChant](https://github.com/DDMAL/CantusDB/wiki/BaseChant-Model))
* `json_info` (inherited from [BaseChant](https://github.com/DDMAL/CantusDB/wiki/BaseChant-Model))
* `marginalia` (inherited from [BaseChant](https://github.com/DDMAL/CantusDB/wiki/BaseChant-Model))
* `office` (inherited from [BaseChant](https://github.com/DDMAL/CantusDB/wiki/BaseChant-Model))
* `position` (inherited from [BaseChant](https://github.com/DDMAL/CantusDB/wiki/BaseChant-Model))
* `feast` (inherited from [BaseChant](https://github.com/DDMAL/CantusDB/wiki/BaseChant-Model))
* `mode` (inherited from [BaseChant](https://github.com/DDMAL/CantusDB/wiki/BaseChant-Model))
* `differentia` (inherited from [BaseChant](https://github.com/DDMAL/CantusDB/wiki/BaseChant-Model))
* `differentia_id` (inherited from [BaseChant](https://github.com/DDMAL/CantusDB/wiki/BaseChant-Model))
* `finalis` (inherited from [BaseChant](https://github.com/DDMAL/CantusDB/wiki/BaseChant-Model))
* `extra` (inherited from [BaseChant](https://github.com/DDMAL/CantusDB/wiki/BaseChant-Model))
* `chant_range` (inherited from [BaseChant](https://github.com/DDMAL/CantusDB/wiki/BaseChant-Model))
* `addendum` (inherited from [BaseChant](https://github.com/DDMAL/CantusDB/wiki/BaseChant-Model))
* `manuscript_full_text_std_spelling` (inherited from [BaseChant](https://github.com/DDMAL/CantusDB/wiki/BaseChant-Model))
* `manuscript_full_text_std_proofread` (inherited from [BaseChant](https://github.com/DDMAL/CantusDB/wiki/BaseChant-Model))
* `manuscript_full_text` (inherited from [BaseChant](https://github.com/DDMAL/CantusDB/wiki/BaseChant-Model))
* `manuscript_full_text_proofread` (inherited from [BaseChant](https://github.com/DDMAL/CantusDB/wiki/BaseChant-Model))
* `manuscript_syllabized_full_text` (inherited from [BaseChant](https://github.com/DDMAL/CantusDB/wiki/BaseChant-Model))
* `volpiano` (inherited from [BaseChant](https://github.com/DDMAL/CantusDB/wiki/BaseChant-Model))
* `volpiano_proofread` (inherited from [BaseChant](https://github.com/DDMAL/CantusDB/wiki/BaseChant-Model))
* `volpiano_notes` (inherited from [BaseChant](https://github.com/DDMAL/CantusDB/wiki/BaseChant-Model))
* `volpiano_intervals` (inherited from [BaseChant](https://github.com/DDMAL/CantusDB/wiki/BaseChant-Model))
* `cao_concordances` (inherited from [BaseChant](https://github.com/DDMAL/CantusDB/wiki/BaseChant-Model))
* `proofread_by` (inherited from [BaseChant](https://github.com/DDMAL/CantusDB/wiki/BaseChant-Model))
* `melody_id` (inherited from [BaseChant](https://github.com/DDMAL/CantusDB/wiki/BaseChant-Model))
* `search_vector` (inherited from [BaseChant](https://github.com/DDMAL/CantusDB/wiki/BaseChant-Model))
* `content_structure` (inherited from [BaseChant](https://github.com/DDMAL/CantusDB/wiki/BaseChant-Model))
* `next_chant` (inherited from [BaseChant](https://github.com/DDMAL/CantusDB/wiki/BaseChant-Model))
* `is_last_chant_in_feast` (inherited from [BaseChant](https://github.com/DDMAL/CantusDB/wiki/BaseChant-Model))

## Methods

* `get_ci_url()`
* `index_components()`
* `related_chants_by_cantus_id()`
* `get_next_chant()`