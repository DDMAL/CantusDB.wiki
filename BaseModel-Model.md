BaseModel ([code](https://github.com/DDMAL/CantusDB/blob/develop/django/cantusdb_project/main_app/models/base_model.py)) is an abstract model in the `main_app` app. It inherits from `django.db.models.Model`.

All models in `main_app` inherit from BaseModel: [BaseChant](https://github.com/DDMAL/CantusDB/wiki/BaseChant-Model), [Century](https://github.com/DDMAL/CantusDB/wiki/Century-Model), [Feast](https://github.com/DDMAL/CantusDB/wiki/Feast-Model), [Genre](https://github.com/DDMAL/CantusDB/wiki/Genre-Model), [Indexer](https://github.com/DDMAL/CantusDB/wiki/Indexer-Model), [Notation](https://github.com/DDMAL/CantusDB/wiki/Notation-Model), [Office](https://github.com/DDMAL/CantusDB/wiki/Office-Model), [Provenance](https://github.com/DDMAL/CantusDB/wiki/Provenance-Model), [RismSiglum](https://github.com/DDMAL/CantusDB/wiki/RismSiglum-Model), [Segment](https://github.com/DDMAL/CantusDB/wiki/Segment-Model), and [Source](https://github.com/DDMAL/CantusDB/wiki/Source-Model) inherit from BaseModel directly, while [Chant](https://github.com/DDMAL/CantusDB/wiki/Chant-Model) and [Sequence](https://github.com/DDMAL/CantusDB/wiki/Sequence-Model) inherit from it through BaseChant.

## Fields
* **`date_created`**
* **`date_updated`**
* **`created_by`**: a ForeignKey field, pointing to a [User](https://github.com/DDMAL/CantusDB/wiki/User-Model) object
* **`last_updated_by`**: a ForeignKey field, pointing to a [User](https://github.com/DDMAL/CantusDB/wiki/User-Model) object

## Methods
* **`save()`**
* **`display_name`** (property): returns an object's string representation. `dispay_name` can be used when rendering objects in templates.
* **`get_absolute_url()`**
* **`get_verbose_name()`**
* **`get_verbose_name_plural()`**
* **`get_fields_and_properties()`**