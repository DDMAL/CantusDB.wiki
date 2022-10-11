Chant ([code](https://github.com/DDMAL/CantusDB/blob/develop/django/cantusdb_project/main_app/models/chant.py)) is a [model](https://github.com/DDMAL/CantusDB/wiki/Models) in the `main_app` app. It is defined in `/main_app/models/chant.py` ([view file](https://github.com/DDMAL/CantusDB/blob/develop/django/cantusdb_project/main_app/models/chant.py)).

Chant inherits from the abstract [BaseChant](https://github.com/DDMAL/CantusDB/wiki/BaseChant-model) model: both the Chant model and the [Sequence](https://github.com/DDMAL/CantusDB/wiki/Sequence-model) model must have the same fields. The reason is that we want both chants and sequences to appear in chant-search results and thus have to do a `union` operation on two querysets from the two models. Django allows us to do that only if they have the exact same fields. Thus, all fields, properties and attributes for both Chants and Sequences are declared in BaseChant in order to keep the two models' fields harmonized, even when only one of the two models uses a particular field.

## Views

Chant has many views:

* [Chant Detail View](https://github.com/DDMAL/CantusDB/wiki/Views#chantdetailview)
* [Chant List View](https://github.com/DDMAL/CantusDB/wiki/Views#chantlistview)
* [Chant by Cantus ID View](https://github.com/DDMAL/CantusDB/wiki/Views#chantbycantusidview)
* [Chant by Cantus ID View](https://github.com/DDMAL/CantusDB/wiki/Views#chantbycantusidview)
* [Chant Search View](https://github.com/DDMAL/CantusDB/wiki/Views#chantsearchview)
* [Melody Search View](https://github.com/DDMAL/CantusDB/wiki/Views#melodysearchview)
* [Chant by Cantus ID View](https://github.com/DDMAL/CantusDB/wiki/Views#chantbycantusidview)
* [Chant Search Manuscript View](https://github.com/DDMAL/CantusDB/wiki/Views#chantsearchmsview)
* [Chant Create View](https://github.com/DDMAL/CantusDB/wiki/Views#chantcreateview)
* [Chant Delete View](https://github.com/DDMAL/CantusDB/wiki/Views#chantdeleteview)
* [Cantus Index Search View](https://github.com/DDMAL/CantusDB/wiki/Views#cisearchview)
* [Chant Index View](https://github.com/DDMAL/CantusDB/wiki/Views#chantindexview)
* [Chant Edit Volpiano View](https://github.com/DDMAL/CantusDB/wiki/Views#chanteditvolpianoview)
* [Chant Proofread View](https://github.com/DDMAL/CantusDB/wiki/Views#chantproofreadview)
* [Chant Edit Syllabification View](https://github.com/DDMAL/CantusDB/wiki/Views#chanteditsyllabificationview)

## Fields
* inherited from [BaseChant](https://github.com/DDMAL/CantusDB/wiki/BaseChant-model#fields):
  * **`visible_status`**
  * **`title`**
  * **`incipit`**
  * **`siglum`**
  * **`folio`**
  * **`sequence`**
  * **`sequence_number`**
  * **`genre`**
  * **`rubrics`**
  * **`analecta_hymnica`**
  * **`indexing_notes`**
  * **`date`**
  * **`col1`**
  * **`col2`**
  * **`col3`**
  * **`ah_volume`**
  * **`source`**
  * **`cantus_id`**
  * **`image_link`**
  * **`json_info`**
  * **`marginalia`**
  * **`office`**
  * **`position`**
  * **`feast`**
  * **`mode`**
  * **`differentia`**
  * **`differentia_id`**
  * **`finalis`**
  * **`extra`**
  * **`chant_range`**
  * **`addendum`**
  * **`manuscript_full_text_std_spelling`**
  * **`manuscript_full_text_std_proofread`**
  * **`manuscript_full_text`**
  * **`manuscript_full_text_proofread`**
  * **`manuscript_syllabized_full_text`**
  * **`volpiano`**
  * **`volpiano_proofread`**
  * **`volpiano_notes`**
  * **`volpiano_intervals`**
  * **`cao_concordances`**
  * **`proofread_by`**
  * **`melody_id`**
  * **`search_vector`**
  * **`content_structure`**
  * **`next_chant`**
  * **`is_last_chant_in_feast`**
  * **`date_created`**
  * **`date_updated`**
  * **`created_by`**
  * **`last_updated_by`**

## Methods

* **`get_ci_url()`**: i.e. "get Cantus Index url". Returns a link (as a string) to the Cantus Index page that corresponds to the chant's Cantus ID.
* **`index_components()`**: gathers infomation on a chant/sequence's `incipit`, `full_text`, `full_text_std_spelling`, `source`, `genre`, `feast` and `office`, packaging it into a dictionary. It is used in the `update_chant_search_vector()` function in `signals.py` ([code](https://github.com/DDMAL/CantusDB/blob/develop/django/cantusdb_project/main_app/signals.py)).
* **`related_chants_by_cantus_id()`**: Returns a Queryset of all chants in the database with the same Cantus ID as the current chant.
* **`get_next_chant()`**: Returns the chant that immediately follows the current chant in its manuscript, based on the chants' [Source](https://github.com/DDMAL/CantusDB/wiki/Source-model), `folio` and `sequence_number`. Whereas this method used to be used to calculate several in the operation of CantusDB on the fly, these views/functions have been refactored to use chants' [`next_chant`](https://github.com/DDMAL/CantusDB/wiki/BaseChant-model#methods) method so as to run more quickly. Now, `get_next_chant()` is mostly used to populate this field, within the `populate_next_chant_fields` ([code](https://github.com/DDMAL/CantusDB/blob/develop/django/cantusdb_project/main_app/management/commands/populate_next_chant_fields.py)) management command
* inherited from [BaseChant](https://github.com/DDMAL/CantusDB/wiki/BaseChant-model#methods):
  * **`save()`**
  * **`display_name`** (property)
  * **`get_absolute_url()`**
  * **`get_verbose_name()`**
  * **`get_verbose_name_plural()`**
  * **`get_fields_and_properties()`**