Most of CantusDB's pages are outlined in a template, and these templates are rendered in a [view](https://github.com/DDMAL/CantusDB/wiki/Views). For those pages that do not have an associated template, refer to the documentation on [flat pages](https://github.com/DDMAL/CantusDB/wiki/Flatpages).

## General templates
Templates applying to the entire CantusDB project are found in `/cantusdb_project/templates/` ([view directory](https://github.com/DDMAL/CantusDB/blob/develop/django/cantusdb_project/templates/))
- **`base.html`** ([code](https://github.com/DDMAL/CantusDB/blob/develop/django/cantusdb_project/templates/base.html))
  - nearly all CantusDB's other templates extend `base.html`
- **`flatpages/default.html`** ([code](https://github.com/DDMAL/CantusDB/blob/develop/django/cantusdb_project/templates/flatpages/default.html)) (see also [Flatpages](https://github.com/DDMAL/CantusDB/wiki/Flatpages))
  - `default.html` extends `base.html`

## `main_app`
Templates relating to [views in `main_app`](https://github.com/DDMAL/CantusDB/wiki/Views#main_app) are found in `/cantusdb_project/main_app/templates/` ([view directory](https://github.com/DDMAL/CantusDB/tree/develop/django/cantusdb_project/main_app/templates))
- **`403.html`** ([code](https://github.com/DDMAL/CantusDB/blob/develop/django/cantusdb_project/main_app/templates/403.html))
  - `403.html` extends [`base.html`](#general-templates).
- **`404.html`** ([code](https://github.com/DDMAL/CantusDB/blob/develop/django/cantusdb_project/main_app/templates/404.html))
  - `404.html` extends [`base.html`](#general-templates).
- **`chant_confirm_delete.html`** ([code](https://github.com/DDMAL/CantusDB/blob/develop/django/cantusdb_project/main_app/templates/chant_confirm_delete.html))
- **`chant_create.html`** ([code](https://github.com/DDMAL/CantusDB/blob/develop/django/cantusdb_project/main_app/templates/chant_create.html))
  - `chant_create.html` is used to display the ChantCreate form ([code](https://github.com/DDMAL/CantusDB/blob/develop/django/cantusdb_project/main_app/forms.py)). It extends [`base.html`](#general-templates).
- **`chant_detail.html`** ([code](https://github.com/DDMAL/CantusDB/blob/develop/django/cantusdb_project/main_app/templates/chant_detail.html))
  - `chant_detail.html` is used to display the [chant detail view](https://github.com/DDMAL/CantusDB/wiki/Views#chantdetailview). It extends [`base.html`](#general-templates).
- **`chant_edit.html`** ([code](https://github.com/DDMAL/CantusDB/blob/develop/django/cantusdb_project/main_app/templates/chant_edit.html))
  - `chant_edit.html` is used to display the [chant edit volpiano view](https://github.com/DDMAL/CantusDB/wiki/Views#chanteditvolpianoview). It extends [`base.html`](#general-templates).
- **`chant_form.html`** ([code](https://github.com/DDMAL/CantusDB/blob/develop/django/cantusdb_project/main_app/templates/chant_form.html))
- **`chant_list.html`** ([code](https://github.com/DDMAL/CantusDB/blob/develop/django/cantusdb_project/main_app/templates/chant_list.html))
  - `chant_list.html` is used to display the [chant list view](https://github.com/DDMAL/CantusDB/wiki/Views#chantlistview). It extends [`base.html`](#general-templates).
- **`chant_proofread.html`** ([code](https://github.com/DDMAL/CantusDB/blob/develop/django/cantusdb_project/main_app/templates/chant_proofread.html))
- **`chant_search.html`** ([code](https://github.com/DDMAL/CantusDB/blob/develop/django/cantusdb_project/main_app/templates/chant_search.html))
- **`chant_seq_by_cantus_id.html`** ([code](https://github.com/DDMAL/CantusDB/blob/develop/django/cantusdb_project/main_app/templates/chant_seq_by_cantus_id.html))
- **`chant_syllabification_edit.html`** ([code](https://github.com/DDMAL/CantusDB/blob/develop/django/cantusdb_project/main_app/templates/chant_syllabification_edit.html))
- **`ci_search.html`** ([code](https://github.com/DDMAL/CantusDB/blob/develop/django/cantusdb_project/main_app/templates/ci_search.html))
- **`contact_form.html`** ([code](https://github.com/DDMAL/CantusDB/blob/develop/django/cantusdb_project/main_app/templates/contact_form.html))
- **`content_overview.html`** ([code](https://github.com/DDMAL/CantusDB/blob/develop/django/cantusdb_project/main_app/templates/content_overview.html))
- **`feast_detail.html`** ([code](https://github.com/DDMAL/CantusDB/blob/develop/django/cantusdb_project/main_app/templates/feast_detail.html))
- **`feast_list.html`** ([code](https://github.com/DDMAL/CantusDB/blob/develop/django/cantusdb_project/main_app/templates/feast_list.html))
- **`full_index.html`** ([code](https://github.com/DDMAL/CantusDB/blob/develop/django/cantusdb_project/main_app/templates/full_index.html))
- **`genre_detail.html`** ([code](https://github.com/DDMAL/CantusDB/blob/develop/django/cantusdb_project/main_app/templates/genre_detail.html))
- **`genre_list.html`** ([code](https://github.com/DDMAL/CantusDB/blob/develop/django/cantusdb_project/main_app/templates/chant_search.html))
- **`global_search_bar.html`** ([code](https://github.com/DDMAL/CantusDB/blob/develop/django/cantusdb_project/main_app/templates/global_search_bar.html))
- **`indexer_detail.html`** ([code](https://github.com/DDMAL/CantusDB/blob/develop/django/cantusdb_project/main_app/templates/indexer_detail.html))
- **`indexer_list.html`** ([code](https://github.com/DDMAL/CantusDB/blob/develop/django/cantusdb_project/main_app/templates/indexer_list.html))
- **`items_count.html`** ([code](https://github.com/DDMAL/CantusDB/blob/develop/django/cantusdb_project/main_app/templates/items_count.html))
- **`melody_search.html`** ([code](https://github.com/DDMAL/CantusDB/blob/develop/django/cantusdb_project/main_app/templates/melody_search.html))
- **`office_detail.html`** ([code](https://github.com/DDMAL/CantusDB/blob/develop/django/cantusdb_project/main_app/templates/office_detail.html))
- **`office_list.html`** ([code](https://github.com/DDMAL/CantusDB/blob/develop/django/cantusdb_project/main_app/templates/office_detail.html))
- **`pagination.html`** ([code](https://github.com/DDMAL/CantusDB/blob/develop/django/cantusdb_project/main_app/templates/pagination.html))
- **`sequence_detail.html`** ([code](https://github.com/DDMAL/CantusDB/blob/develop/django/cantusdb_project/main_app/templates/sequence_detail.html))
- **`sequence_edit.html`** ([code](https://github.com/DDMAL/CantusDB/blob/develop/django/cantusdb_project/main_app/templates/sequence_edit.html))
- **`sequence_list.html`** ([code](https://github.com/DDMAL/CantusDB/blob/develop/django/cantusdb_project/main_app/templates/sequence_list.html))
- **`source_create_form.html`** ([code](https://github.com/DDMAL/CantusDB/blob/develop/django/cantusdb_project/main_app/templates/source_create_form.html))
- **`source_detail.html`** ([code](https://github.com/DDMAL/CantusDB/blob/develop/django/cantusdb_project/main_app/templates/source_detail.html))
- **`source_edit.html`** ([code](https://github.com/DDMAL/CantusDB/blob/develop/django/cantusdb_project/main_app/templates/source_edit.html))
- **`source_list.html`** ([code](https://github.com/DDMAL/CantusDB/blob/develop/django/cantusdb_project/main_app/templates/source_list.html))
- **`user_detail.html`** ([code](https://github.com/DDMAL/CantusDB/blob/develop/django/cantusdb_project/main_app/templates/user_detail.html))
- **`user_list.html`** ([code](https://github.com/DDMAL/CantusDB/blob/develop/django/cantusdb_project/main_app/templates/user_list.html))
- **`user_source_list.html`** ([code](https://github.com/DDMAL/CantusDB/blob/develop/django/cantusdb_project/main_app/templates/user_source_list.html))

## `articles`
Templates relating to [views in `articles`](https://github.com/DDMAL/CantusDB/wiki/Views#articles) are found in `/cantusdb_project/articles/templates/` ([view directory](https://github.com/DDMAL/CantusDB/tree/develop/django/cantusdb_project/articles/templates))
- **`article_detail.html`** ([code](https://github.com/DDMAL/CantusDB/blob/develop/django/cantusdb_project/main_app/templates/article_detail.html))
- **`article_list.html`** ([code](https://github.com/DDMAL/CantusDB/blob/develop/django/cantusdb_project/main_app/templates/article_list.html))