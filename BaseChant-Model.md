BaseChant ([code](https://github.com/DDMAL/CantusDB/blob/develop/django/cantusdb_project/main_app/models/base_chant.py)) is an abstract model in the `main_app` app. It inherits from [BaseModel](https://github.com/DDMAL/CantusDB/wiki/BaseModel-model).

Both [Chant](https://github.com/DDMAL/CantusDB/wiki/Chant-model) and [Sequence](https://github.com/DDMAL/CantusDB/wiki/Sequence-Model) inherit from BaseChant: the two models must have the same fields, or else errors will occur when a user searches for chants/sequences in the database. Thus, all fields, properties and attributes for both Chants and Sequences are declared in BaseChant in order to keep the two models' fields harmonized, even when only one of the two models uses a particular field.

## Fields
* **`visible_status`**: corresponds to the "status" field in OldCantus. It is not used in NewCantus, because whether a chant/sequence is visible to non-logged-in users is controlled by a chant/sequence's Source's [`published` field](https://github.com/DDMAL/CantusDB/wiki/Source-Model#fields).
* **`title`**: This field is used only for [Sequences](https://github.com/DDMAL/CantusDB/wiki/Sequence-Model). When [migrating data from OldCantus to NewCantus](https://github.com/DDMAL/CantusDB/wiki/Data-migration-from-the-old-cantus-to-the-new-cantus), this field corresponds to the OldCantus "title" field.
* **`incipit`**: A short string storing the first few words of a chant ("incipit" means "it begins" in Latin). When [migrating data from OldCantus to NewCantus](https://github.com/DDMAL/CantusDB/wiki/Data-migration-from-the-old-cantus-to-the-new-cantus), for [chants](https://github.com/DDMAL/CantusDB/wiki/Chant-Model), this field corresponds to the OldCantus "title" field. For [sequences](https://github.com/DDMAL/CantusDB/wiki/Sequence-Model), this field corresponds to the OldCantus "incipit" field.
* **`siglum`**: A string. Appears to duplicate the chant's [Source](https://github.com/DDMAL/CantusDB/wiki/Source-Model)'s `siglum`
* **`folio`**: the folio of a manuscript the chant/sequence in question can be found on (colloquially, which page the chant/sequence is on). A folio value usually takes the form of three numeric digits followed by an `r` or `v` (for example, `012v`) though other formats exist. In the standard format, the three numeric digits indicate the leaf, and `r` ("**r**ecto") indicates the chant/sequence is on the front of that leaf while `v` ("**v**erso") indicates it is on the back of the leaf.
* **`sequence`**: This field is used only for [Sequences](https://github.com/DDMAL/CantusDB/wiki/Sequence-Model), where it represents the relative position of a Sequence on a folio. It occasionally includes leading zeroes and/or leading/trailing non-numeric characters, so it is a CharField rather than a PositiveIntegerField.
* **`sequence_number`**: This field is used only for [Chants](https://github.com/DDMAL/CantusDB/wiki/Chant-Model), where it represents the relative position of a Chant on a folio. In contrast to the `sequence` property, `sequence_number` is always an integer, so it is a PositiveIntegerField.
* **`genre`**: A ForeignKey field, pointing to a [Genre](https://github.com/DDMAL/CantusDB/wiki/Genre-Model) object
* **`rubrics`** Used only for [Sequences](https://github.com/DDMAL/CantusDB/wiki/Sequence-Model). A string; it appears to be a transcription of text written in red ink immediately before the sequence begins in the manuscript. Examples: "De sancto matheo evengelesta et ceteris evangelistis. Sequencia", "In die sancti nicholai episcopi ad missam sequencia", "Prosa de sancto Laurentio"
* **`analecta_hymnica`**: Used only for [Sequences](https://github.com/DDMAL/CantusDB/wiki/Sequence-Model). A string, usually a series of numeric digits, a colon, and more digits. Seems to represent volume-page# pairs in the [Analecta Hymnica Medii Aevi](https://library.hds.harvard.edu/links/analecta-hymnica-medii-aevi)
* **`indexing_notes`**: A string, used to "record any questions, comments, or information while you are indexing" (for more information, see [Fields and Content Descriptions > Indexing Notes](http://206.12.93.196/field-descriptions/#IndexingNotes)).
* **`date`**
* **`col1`**, **`col2`**, **`col3`**: These fields are used only for [Sequences](https://github.com/DDMAL/CantusDB/wiki/Sequence-Model). No one is exactly sure what they do - the seem to have been inherited from the [Bower Sequence Database](https://github.com/DDMAL/CantusDB/wiki/Segment-Model).
* **`ah_volume`**: Used only for [Sequences](https://github.com/DDMAL/CantusDB/wiki/Sequence-Model). A string, usually one or two numeric digits. Generally matches the first half of the `analecta_hymnica` field.
* **`source`**: A ForeignKey field, pointing to a [Source](https://github.com/DDMAL/CantusDB/wiki/Source-Model) object. Since chants in OldCantus sometimes do not include a source, `source` is optional.
* **`cantus_id`**: a short string, usually consisting of six numeric digits (for example, `007450`), but occasionally including several pre/appended non-numeric characters (for example, `007840b`); additional rare variants on these formats also exist (for example, `a02856.1`). Cantus IDs allow researchers to compare similar chants in different manuscripts. For every Cantus ID, a canonic version of the chant is stored on Cantus Index (see, for example, [http://cantusindex.org/id/a02856.1](http://cantusindex.org/id/a02856.1))
* **`image_link`**: a url to a digital image archive storing the image of the folio or page the chant is located on.
* **`json_info`**: stores a json object encoding all the information from OldCantus on a given chant/sequence. This field is populated by the `sync_chants` and `sync_sequences` [management commands](https://github.com/DDMAL/CantusDB/wiki/Management-Commands) as they pull data from OldCantus's `json-node` [API](https://github.com/DDMAL/CantusDB/wiki/APIs#oldcantus-apis).
* **`marginalia`**: a short string that is "utilized in some records to clarify the location of a chant on the page or folio". For more information, see [Fields and Content Descriptions > Marginalia, Other Information](http://206.12.93.196/field-descriptions/#Marginalia).
* **`office`**: A ForeignKey field, pointing to an [Office](https://github.com/DDMAL/CantusDB/wiki/Office-Model) object. Represents the chant's liturgical occasion.
* **`position`**: A string that "identifies the liturgical role of a particular chant"; for more information, see [Fields and Content Descriptions > Position](http://206.12.93.196/field-descriptions/#Position).
* **`feast`**: A ForeignKey field, pointing to a [Feast](https://github.com/DDMAL/CantusDB/wiki/Feast-Model) object
* **`mode`**: A short string indicating the mode of a chant/sequence (a chant/sequence's mode efficiently encodes both its final note as well as its approximate range). For more information, see [Fields and Content Description > Mode](http://206.12.93.196/field-descriptions/#Mode)
* **`differentia`**: A short string describing a chant's differentia. (neumes that follow certain chants that indicate the melodic formula used to sing the following piece of music in a service, often written above the letters "euouae", an abbreviation of "seculorum amen". For more information, see [Fields and Content Descriptions > Differentia](http://206.12.93.196/field-descriptions/#Differentia))
* **`differentia_new`**: a field inherited from OldCantus; we're not sure exactly what it's for.
* **`finalis`**: a single uppercase character indicating the final note of a chant/sequence
* **`extra`**: a string: "When an indexer desires to include non-standard information in a file, it can be placed in this field". (For more information, see [Fields and Content Descriptions > Extra](http://206.12.93.196/field-descriptions/#Extra)) 
* **`chant_range`**: a short string of volpiano encoding a chant/sequence's lowest and highest notes
* **`addendum`**: a string, containing "extra information not normally included in the Cantus format" such as concordance information and psalm usages. For more information, see [Fields and Content Descriptions > Addendum](http://206.12.93.196/field-descriptions/#Addendum).
* **`manuscript_full_text_std_spelling`**: stores a standardized version of a chant/sequence's text. Since latin spelling varied from place to place and from century to century, this field stores a version of the text using classical latin spellings of words, allowing researchers to search for chants/sequences containing a given word without having to worry about variant spellings. Compare to the `manuscript_full_text` field below.
* **`manuscript_full_text_std_proofread`**: a boolean value indicating whether a chant/sequence's `manuscript_full_text_std_spelling` has been proofread
* **`manuscript_full_text`**: stores the text of a chant/sequence, as it appears in the manuscript. Compare to the `manuscript_full_text_std_spelling` field above.
* **`manuscript_full_text_proofread`**: a boolean value indicating whether a chant/sequence's `manuscript_full_text` has been proofread
* **`manuscript_syllabized_full_text`**: an optional field storing a syllabized version of `manuscript_full_text_proofread`. It is manually set by contributors in the ChantEditSyllabificationView in situations where the syllables of a chant are not automatically parsed correctly when rendering a chant/sequence's volpiano along with its syllables.
* **`volpiano`**: a string encoding the pitches to which the words of a chant/sequence are sung. See [Volpiano](https://github.com/DDMAL/CantusDB/wiki/Volpiano).
* **`volpiano_proofread`**: a boolean value indicating whether a chant/sequence's `volpiano` has been proofread
* **`volpiano_notes`**: a standardized version of `volpiano`, with extraneous characters (such as clefs, accidentals, spaces and barlines) removed, repeated notes reduced to single notes, and characters indicating liquescent neumes converted to their non-liquescent version. `volpiano_notes` is used in MelodySearchView.
* **`volpiano_intervals`**: a string encoding the melodic intervals implied by a chant/sequence's `volpiano_notes`
* **`cao_concordances`**: (CAO is an abbreviation of _Corpus Antiphonalium Officii_)
* **`proofread_by`**
* **`melody_id`**: similar to `cantus_id` above, a chant/sequence's Melody ID allows researchers to compare chants/sequences with similar melodies. Most Melody IDs consist of a Cantus ID, followed by an `m`, followed by a single numeric digit (for example, `001216m1`) Canonic versions of melodies can be found on Cantus Index (for example, [http://cantusindex.org/melody/001216m1](http://cantusindex.org/melody/001216m1))
* **`search_vector`**: used to optimize search functionality. `update_chant_search_vector()` in `signals.py` should keep this field up-to-date as chants in the database are added/modified; the search vectors for all chants in the database can be updated by running the `populate_chant_fields` management command.
* **`content_structure`**
* **`next_chant`** (only used for [Chants](https://github.com/DDMAL/CantusDB/wiki/Chant-model)): the chant that immediately follows this chant in a source. `next_chant` facilitates the operation of several functions, saving the value of the `.get_next_chant()` [Chant method](https://github.com/DDMAL/CantusDB/wiki/Chant-model#methods) so that it does not need to be calculated on the fly. Its value is populated by the `populate_next_chant_fields` ([code](https://github.com/DDMAL/CantusDB/blob/develop/django/cantusdb_project/main_app/management/commands/populate_next_chant_fields.py)) management command.
* **`prev_chant`** (only used for [Chants](https://github.com/DDMAL/CantusDB/wiki/Chant-model)): a given chant's `prev_chant` is automatically set when another chant's `next_chant` points to the given chant.
* **`is_last_chant_in_feast`**: used only for [Chants](https://github.com/DDMAL/CantusDB/wiki/Chant-model). This boolean field is used to optimize the `.get_suggested_feasts()` function in the chant-create view. It is populated using the `populate_is_last_chant_in_feast` ([code](https://github.com/DDMAL/CantusDB/blob/develop/django/cantusdb_project/main_app/management/commands/populate_is_last_chant_in_feast.py)) management command.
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
