Many of CantusDB's pages are rendered using a view, which provides data with which to populate the [template](https://github.com/DDMAL/CantusDB/wiki/Templates) associated with the page. For those pages that do not have an associated view, refer to the documentation on [flat pages](https://github.com/DDMAL/CantusDB/wiki/Flatpages).

## `main_app`

Views related to `main_app` [models](https://github.com/DDMAL/CantusDB/wiki/Models), as well as those related to [User](https://github.com/DDMAL/CantusDB/wiki/User-Model), are defined in `/main_app/views/` ([view directory](https://github.com/DDMAL/CantusDB/blob/develop/django/cantusdb_project/main_app/views/)).

### Century views

Views related to [Centuries](https://github.com/DDMAL/CantusDB/wiki/Century-Model) are defined in `/main_app/views/century.py` ([view file](https://github.com/DDMAL/CantusDB/blob/develop/django/cantusdb_project/main_app/views/century.py)).

#### CenturyDetailView

The Century Detail View ([code](https://github.com/DDMAL/CantusDB/blob/develop/django/cantusdb_project/main_app/views/century.py)) displays a list of [Sources](https://github.com/DDMAL/CantusDB/wiki/Source-Model) belonging to a particular [Century](https://github.com/DDMAL/CantusDB/wiki/Century-Model).

It can be accessed by clicking on the "Century" link in the right sidebar of the [Source Detail View](#SourceDetailView), or directly at `/century/<id>` (example: [http://206.12.93.196/century/3841](http://206.12.93.196/century/3841)).

It uses the `chant_detail.html` template ([code](https://github.com/DDMAL/CantusDB/blob/develop/django/cantusdb_project/main_app/templates/century_detail.html)).

### Chant views

Views related to [Chants](https://github.com/DDMAL/CantusDB/wiki/Chant-Model) are defined in `/main_app/views/chant.py` ([view file](https://github.com/DDMAL/CantusDB/blob/develop/django/cantusdb_project/main_app/views/chant.py)).

#### ChantDetailView

The Chant Detail View ([code](https://github.com/DDMAL/CantusDB/blob/develop/django/cantusdb_project/main_app/views/chant.py)) displays information on a single [Chant](https://github.com/DDMAL/CantusDB/wiki/Chant-Model) object.

It can be accessed at `/chant/<id>` (example: [http://206.12.93.196/chant/243157](http://206.12.93.196/chant/243157)).

It uses the `chant_detail.html` template ([code](https://github.com/DDMAL/CantusDB/blob/develop/django/cantusdb_project/main_app/templates/chant_detail.html)). 

#### ChantListView

The Chant List View ([code](https://github.com/DDMAL/CantusDB/blob/develop/django/cantusdb_project/main_app/views/chant.py)) displays a list of [Chant](https://github.com/DDMAL/CantusDB/wiki/Chant-Model) objects from a specified [Source](https://github.com/DDMAL/CantusDB/wiki/Source-Model), which can be filtered by [Feast](https://github.com/DDMAL/CantusDB/wiki/Feast-Model), [Genre](https://github.com/DDMAL/CantusDB/wiki/Genre-Model), folio and/or text using optional GET parameters.

It can be accessed via `/chants/?source=<id>`, followed by any combination of `&feast=<id>`, `&genre=<id>`, `&folio=<folio>` and `&search_text=<text>` (examples: [http://206.12.93.196/chants/?source=123610](http://206.12.93.196/chants/?source=123610), [http://206.12.93.196/chants/?source=123610&feast=1975&search_text=audivi&genre=162](http://206.12.93.196/chants/?source=123610&feast=1975&search_text=audivi&genre=162)).

It uses the `chant_list.html` template ([code](https://github.com/DDMAL/CantusDB/blob/develop/django/cantusdb_project/main_app/templates/chant_list.html)).

#### ChantByCantusIDView

The Chant by Cantus ID View ([code](https://github.com/DDMAL/CantusDB/blob/develop/django/cantusdb_project/main_app/views/chant.py)) displays a list of all [Chants](https://github.com/DDMAL/CantusDB/wiki/Chant-Model) with a given Cantus ID.

It can be accessed via `/id/<cantus ID>` (example: [http://206.12.93.196/id/007957](http://206.12.93.196/id/007957)).

It uses the `chant_seq_by_cantus_id.html` template ([code](https://github.com/DDMAL/CantusDB/blob/develop/django/cantusdb_project/main_app/templates/chant_seq_by_cantus_id.html)).

#### ChantSearchView

The Chant Search View ([code](https://github.com/DDMAL/CantusDB/blob/develop/django/cantusdb_project/main_app/views/chant.py)) displays a list of [Chants](https://github.com/DDMAL/CantusDB/wiki/Chant-Model) matching the provided search terms.

It can be accessed via `/chant-search/` (example: [http://206.12.93.196/chant-search/](http://206.12.93.196/chant-search/)).

It uses the `chant_search.html` template ([code](https://github.com/DDMAL/CantusDB/blob/develop/django/cantusdb_project/main_app/templates/chant_search.html)), which is also used by the [chant search manuscript](#chantsearchmsview) view.

#### MelodySearchView

The Melody Search View ([code](https://github.com/DDMAL/CantusDB/blob/develop/django/cantusdb_project/main_app/views/chant.py)) allows users to search for [chants](https://github.com/DDMAL/CantusDB/wiki/Chant-Model) beginning with or containing a specified melody.

It can be accessed via `/melody/` (example: [http://206.12.93.196/melody/](http://206.12.93.196/melody/)).

It uses the `melody_search.html` template ([code](https://github.com/DDMAL/CantusDB/blob/develop/django/cantusdb_project/main_app/templates/melody_search.html)).

#### ChantSearchMSView

The Chant Search Manuscript View ([code](https://github.com/DDMAL/CantusDB/blob/develop/django/cantusdb_project/main_app/views/chant.py)) searches for [chants](https://github.com/DDMAL/CantusDB/wiki/Chant-Model) in a specified [source](https://github.com/DDMAL/CantusDB/wiki/Source-Model).

It can be accessed via `/chant-search-ms/<source id>` (example: [http://206.12.93.196/chant-search-ms/123610](http://206.12.93.196/chant-search-ms/123610)).

It uses the `chant_search.html` template ([code](https://github.com/DDMAL/CantusDB/blob/develop/django/cantusdb_project/main_app/templates/chant_search.html)), which is also used by the [Chant Search View](#chantsearchview).

#### ChantCreateView

The Chant Create View ([code](https://github.com/DDMAL/CantusDB/blob/develop/django/cantusdb_project/main_app/views/chant.py)) allows users to create new [chants](https://github.com/DDMAL/CantusDB/wiki/Chant-Model) in a specified [source](https://github.com/DDMAL/CantusDB/wiki/Source-Model).

It can be accessed via `/chant-create/<source id>` (example: [http://206.12.93.196/chant-create/699578](http://206.12.93.196/chant-create/699578)).

It uses the `chant_create.html` template ([code](https://github.com/DDMAL/CantusDB/blob/develop/django/cantusdb_project/main_app/templates/chant_create.html)).

The chant create view has a number of functions defined within it, which serve to streamline the user experience of creating chants:
- **`get_initial()`** gathers information on the chant that was most recently created in that source, allowing the `folio`, `feast`, `sequence_number`, and `image_link` fields to be pre-populated upon page load.
- **`get_suggested_chants()`** takes the chant that was most recently created in the source, and gathers a list of Cantus IDs of chants that often follow that chant in other sources. These Cantus IDs, along with sample texts, are then displayed in the right sidebar of the page - if the user clicks on the button beneath one of these Cantus IDs, it populates many of the fields on the page using data taken from Cantus Index.
- **`get_suggested_feasts()`** takes the feast of the chant that was most recently created in the source, and gathers a list of feasts that tend to follow that feast in other manuscripts. This allows a list of commonly-following feasts to be displayed as links beneath the "Feast:" selector, which populate that selector when clicked.

#### ChantDeleteView

The Chant Delete View ([code](https://github.com/DDMAL/CantusDB/blob/develop/django/cantusdb_project/main_app/views/chant.py)) was created for testing purposes, providing detail on when a chant object was created and last modified, and prompting the user to confirm they wish to delete the chant.

It can be accessed by replacing the `/chant/` in the url of any [chant detail](#ChantDetailView) page with `/chant-delete/` (e.g. [http://206.12.93.196/chant/699579](http://206.12.93.196/chant/699579) > [http://206.12.93.196/chant-delete/699579](http://206.12.93.196/chant-delete/699579)).

It uses the `chant_confirm_delete.html` template ([code](https://github.com/DDMAL/CantusDB/blob/develop/django/cantusdb_project/main_app/templates/chant_confirm_delete.html)).

#### CISearchView

The Cantus Index Search View  ([code](https://github.com/DDMAL/CantusDB/blob/develop/django/cantusdb_project/main_app/views/chant.py)) displays data from [Cantus Index](http://cantusindex.org) on all chants containing a specified string. It is not meant to be accessed directly, rather, it is meant to be launched by clicking the "Search ID" button in the "Input Tool" sidebar on the [chant create](#ChantCreateView) view, where it is used to populate the "Manuscript Reading Full Text" field.

If you need to access it directly, it can be reached via `/ci-search/<string>` (example: [http://206.12.93.196/ci-search/puer](http://206.12.93.196/ci-search/puer)).

It uses the `ci_search.html` template ([code](https://github.com/DDMAL/CantusDB/blob/develop/django/cantusdb_project/main_app/templates/ci_search.html)).

#### ChantIndexView

The Chant Index View ([code](https://github.com/DDMAL/CantusDB/blob/develop/django/cantusdb_project/main_app/views/chant.py)) displays a table listing all chants in a specified [source](https://github.com/DDMAL/CantusDB/wiki/Source-Model).

It can be accessed via `/index/?source=<id>` (example: [http://206.12.93.196/index/?source=123610](http://206.12.93.196/index/?source=123610)).

It uses the `chant_index.html` template ([code](https://github.com/DDMAL/CantusDB/blob/develop/django/cantusdb_project/main_app/templates/chant_index.html)).

#### SourceEditChantsView

The Source Edit Chants View is the main view for editing [chants](https://github.com/DDMAL/CantusDB/wiki/Chant-Model).

It can be accessed via `/edit-chants/<source id>` (example: [http://206.12.93.196/edit-chants/699578](http://206.12.93.196/edit-chants/699578)). Optional `?folio=<folio>` and `?feast=<feast ID>` query strings can be appended to the URL, which filter results from the source by feast and folio respectively. To actively edit a chant, a `?pk=<chant ID>` query string is included in the URL; in order for this to work, either a feast or a folio must be specified among the query parameters.

It uses the `chant_edit.html` template ([code](https://github.com/DDMAL/CantusDB/blob/develop/django/cantusdb_project/main_app/templates/chant_edit.html)).

This view used to be called (confusingly, as there was also a ChantEditView in the past) ChantEditVolpianoView. It is now called the Source Edit Chants View: the main part of its URL is a Source ID, and it allows editing of all chants within a source. It lives in views/chants.py because it is the primary view for editing chants.

#### ChantProofreadView

The Chant Proofread View is similar to the [Source Edit Chants View](#sourceeditchantsview) - the main difference is that in addition to many of the fields on the Source Edit Chants View, there are checkboxes to change the proofread status of several fields. URLs are formed in the same manner as the Source Edit Chants View, substituting `/proofread-chant` for `/edit-chants`.

It uses the `chant_proofread.html` template ([code](https://github.com/DDMAL/CantusDB/blob/develop/django/cantusdb_project/main_app/templates/chant_proofread.html)).

#### ChantEditSyllabificationView

The Chant Edit Syllabification View is used to edit the syllabified text of a chant, so that it displays properly when aligned with the chant's volpiano.

It is usually accessed via a link at the bottom of the [Source Edit Chants View](#sourceeditchantsview). It can be accessed via `/edit-syllabification/<chant id>` (example: [http://206.12.93.196/edit-syllabification/702098](http://206.12.93.196/edit-syllabification/702098)).

It uses the `chant_syllabification_edit.html` template ([code](https://github.com/DDMAL/CantusDB/blob/develop/django/cantusdb_project/main_app/templates/chant_syllabification_edit.html)).

### Feast views

Views related to [Feasts](https://github.com/DDMAL/CantusDB/wiki/Feast-Model) are defined in `/main_app/views/feast.py` ([view file](https://github.com/DDMAL/CantusDB/blob/develop/django/cantusdb_project/main_app/views/feast.py)).

#### FeastDetailView

The Feast Detail View ([code](https://github.com/DDMAL/CantusDB/blob/develop/django/cantusdb_project/main_app/views/feast.py)) displays information on a single [Feast](https://github.com/DDMAL/CantusDB/wiki/Feast-Model) object. It also displays a list of chants associated with the feast, and a list of sources that include chants for that feast.

It can be accessed at `/feast/<id>` (example: [http://206.12.93.196/feast/2311](http://206.12.93.196/feast/2311)).

It uses the `feast_detail.html` template ([code](https://github.com/DDMAL/CantusDB/blob/develop/django/cantusdb_project/main_app/templates/feast_detail.html)).

#### FeastListView

The Feast List View ([code](https://github.com/DDMAL/CantusDB/blob/develop/django/cantusdb_project/main_app/views/feast.py)) displays a filterable list of all [Feasts](https://github.com/DDMAL/CantusDB/wiki/Feast-Model) in the database.

It can be accessed at `/feasts/` (example: [http://206.12.93.196/feasts](http://206.12.93.196/feasts)). Filtering is specified by appending various query parameters to the url.

It uses the `feast_list.html` template ([code](https://github.com/DDMAL/CantusDB/blob/develop/django/cantusdb_project/main_app/templates/feast_list.html)).

### Genre views

Views related to [Genres](https://github.com/DDMAL/CantusDB/wiki/Genres-Model) are defined in `/main_app/views/genre.py` ([view file](https://github.com/DDMAL/CantusDB/blob/develop/django/cantusdb_project/main_app/views/genre.py)).

#### GenreDetailView

The Genre Detail View ([code](https://github.com/DDMAL/CantusDB/blob/develop/django/cantusdb_project/main_app/views/genre.py)) displays information on a single [Genre](https://github.com/DDMAL/CantusDB/wiki/Genre-Model) object. It also displays a list of Cantus IDs associated with that genre, along with a representative [Chant](https://github.com/DDMAL/CantusDB/wiki/Chant-Model) with that Cantus ID.

It can be accessed at `/genre/<id>` (example: [http://206.12.93.196/genre/122](http://206.12.93.196/genre/122)).

It uses the `genre_detail.html` template ([code](https://github.com/DDMAL/CantusDB/blob/develop/django/cantusdb_project/main_app/templates/genre_detail.html)).

#### GenreListView

The Genre List View ([code](https://github.com/DDMAL/CantusDB/blob/develop/django/cantusdb_project/main_app/views/genre.py)) displays a filterable list of all [Genres](https://github.com/DDMAL/CantusDB/wiki/Genre-Model) in the database.

It can be accessed at `/genres/` (example: [http://206.12.93.196/genres](http://206.12.93.196/genres)). Filtering is specified by appending a `?mass_office` query parameter to the url.

It uses the `genre_list` template ([code](https://github.com/DDMAL/CantusDB/blob/develop/django/cantusdb_project/main_app/templates/genre_list.html)).

### Indexer views

Views related to [Indexers](https://github.com/DDMAL/CantusDB/wiki/Indexer-Model) are defined in `/main_app/views/indexer.py` ([view file](https://github.com/DDMAL/CantusDB/blob/develop/django/cantusdb_project/main_app/views/indexer.py)).

#### IndexerDetailView

#### IndexerListView

### Notation views

[Notation](https://github.com/DDMAL/CantusDB/wiki/Notation-Model) only has a single view: the Notation Detail View. It is defined in `/main_app/views/notation.py` ([view file](https://github.com/DDMAL/CantusDB/blob/develop/django/cantusdb_project/main_app/views/notation.py)).

#### NotationDetailView

The Notation Detail View displays a list of [Sources](https://github.com/DDMAL/CantusDB/wiki/Source-Model) using that [Notation](https://github.com/DDMAL/CantusDB/wiki/Notation-Model).

It can be accessed at `/notation/<id>` (example: [http://206.12.93.196/notation/3895](http://206.12.93.196/notation/3895)).

It uses the `notation_detail.html` template ([code](https://github.com/DDMAL/CantusDB/blob/develop/django/cantusdb_project/main_app/templates/notation_detail.html)).

### Office views

Views related to [Offices](https://github.com/DDMAL/CantusDB/wiki/Office-Model) are defined in `/main_app/views/office.py` ([view file](https://github.com/DDMAL/CantusDB/blob/develop/django/cantusdb_project/main_app/views/office.py)).

#### OfficeDetailView

The Office Detail View ([code](https://github.com/DDMAL/CantusDB/blob/develop/django/cantusdb_project/main_app/views/office.py)) displays information on a single [Office](https://github.com/DDMAL/CantusDB/wiki/Office-Model) object. Modelled after OldCantus, it is very spare.

It can be accessed at `/office/<id>` (example: [http://206.12.93.196/office/4153](http://206.12.93.196/office/4153)).

It uses the `office_detail.html` template ([code](https://github.com/DDMAL/CantusDB/blob/develop/django/cantusdb_project/main_app/templates/office_detail.html)).

#### OfficeListView

The Office List View ([code](https://github.com/DDMAL/CantusDB/blob/develop/django/cantusdb_project/main_app/views/office.py)) displays a list of all [Offices](https://github.com/DDMAL/CantusDB/wiki/Office-Model) in the database.

It can be accessed at `/offices/` (example: [http://206.12.93.196/offices/](http://206.12.93.196/offices/)).

It uses the `office_list.html` template ([code](https://github.com/DDMAL/CantusDB/blob/develop/django/cantusdb_project/main_app/templates/office_list.html)).

### Provenance views

[Provenance](https://github.com/DDMAL/CantusDB/wiki/Notation-Model) only has a single view: the Provenance Detail View. It is defined in `/main_app/views/provenance.py` ([view file](https://github.com/DDMAL/CantusDB/blob/develop/django/cantusdb_project/main_app/views/provenance.py)).

#### ProvenanceDetailView

The Provenance Detail View displays a list of [Sources](https://github.com/DDMAL/CantusDB/wiki/Source-Model) of a certain [Provenance](https://github.com/DDMAL/CantusDB/wiki/Provenance-Model).

It can be accessed at `/provenance/<id>` (example: [http://206.12.93.196/provenance/3622](http://206.12.93.196/provenance/3622)).

It uses the `provenance_detail.html` template ([code](https://github.com/DDMAL/CantusDB/blob/develop/django/cantusdb_project/main_app/templates/provenance_detail.html)).

### Sequence views

Views related to [Sequences](https://github.com/DDMAL/CantusDB/wiki/Sequences-Model) are defined in `/main_app/views/sequence.py` ([view file](https://github.com/DDMAL/CantusDB/blob/develop/django/cantusdb_project/main_app/views/sequence.py)).

#### SequenceDetailView

#### SequenceListView

#### SequenceEditView

### Source views

Views related to [Sources](https://github.com/DDMAL/CantusDB/wiki/Source-Model) are defined in `/main_app/views/source.py` ([view file](https://github.com/DDMAL/CantusDB/blob/develop/django/cantusdb_project/main_app/views/source.py)).

#### SourceDetailView

#### SourceListView

#### SourceCreateView

#### SourceEditView

#### Source Edit Chants View
The Source Edit Chants View is the primary view for editing chants. For more information, see [SourceEditChantsView](#sourceeditchantsview) above.

### User views

User views are defined in `/main_app/views/user.py` ([view file](https://github.com/DDMAL/CantusDB/blob/develop/django/cantusdb_project/main_app/views/user.py)).

#### UserDetailView

#### UserSourceListView

#### CustomLogoutView

#### UserListView

#### CustomLoginView

### Other views
Other views are defined in `/main_app/views/views.py` ([view file](https://github.com/DDMAL/CantusDB/blob/develop/django/cantusdb_project/main_app/views/views.py)).

#### `redirect_node_url`

The Node Redirect view exists for backwards compatibility with OldCantus, where Chant, Source, Sequence, Article and Indexer pages could be accessed by a `/node/<pk>` URL in addition to their `/chant/<pk>` etc. URLs. In OldCantus, all these items were stored in the same table, so they were all guaranteed to have unique primary keys. The Node Redirect view in NewCantus checks whether an object with a matching PK exists in any of our Chant/Source/etc. pages, and if it finds one, redirects users to the proper Chant/Source/etc. page. It only works for items that were originally created in OldCantus - this redirect does not work for items originally created in NewCantus.

For discussion about this view and how best to implement it, refer to [Issue 563](https://github.com/DDMAL/CantusDB/issues/563).

#### Items Count Page

#### Contact Us Page

#### Change Password Page

#### `csv_export` API

See [APIs > CantusDB APIs > `csv_export`](https://github.com/DDMAL/CantusDB/wiki/APIs#csv_export).

#### `json_node_export` API

See [APIs > CantusDB APIs > `json_node_export`](https://github.com/DDMAL/CantusDB/wiki/APIs#json_node_export).

#### `json_sources_export` API

See [APIs > CantusDB APIs > `json_sources_export`](https://github.com/DDMAL/CantusDB/wiki/APIs#json_sources_export).

#### `json_nextchants` API

See [APIs > CantusDB APIs > `json_nextchants`](https://github.com/DDMAL/CantusDB/wiki/APIs#json_nextchants).

## `articles`

Views related to [Articles](https://github.com/DDMAL/CantusDB/wiki/Article-Model) are defined in `/articles/views.py` ([view file](https://github.com/DDMAL/CantusDB/blob/develop/django/cantusdb_project/main_app/views.py)).

### ArticleDetailView

### ArticleListView

## `users`

See [User views](#user-views) above.