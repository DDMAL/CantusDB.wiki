BaseModel ([code](https://github.com/DDMAL/CantusDB/blob/develop/django/cantusdb_project/main_app/models/base_model.py)) is an abstract [model](https://github.com/DDMAL/CantusDB/wiki/Models) in the `main_app` app. It inherits from `django.db.models.Model`.

All models in `main_app` inherit from BaseModel: [Century](https://github.com/DDMAL/CantusDB/wiki/Century-Model), [Feast](https://github.com/DDMAL/CantusDB/wiki/Feast-Model), [Genre](https://github.com/DDMAL/CantusDB/wiki/Genre-Model), [Indexer](https://github.com/DDMAL/CantusDB/wiki/Indexer-Model), [Notation](https://github.com/DDMAL/CantusDB/wiki/Notation-Model), [Office](https://github.com/DDMAL/CantusDB/wiki/Office-Model), [Provenance](https://github.com/DDMAL/CantusDB/wiki/Provenance-Model), [RismSiglum](https://github.com/DDMAL/CantusDB/wiki/RismSiglum-Model), [Segment](https://github.com/DDMAL/CantusDB/wiki/Segment-Model), and [Source](https://github.com/DDMAL/CantusDB/wiki/Source-Model) inherit from BaseModel directly, while [Chant](https://github.com/DDMAL/CantusDB/wiki/Chant-Model) and [Sequence](https://github.com/DDMAL/CantusDB/wiki/Sequence-Model) inherit from it through [BaseChant](https://github.com/DDMAL/CantusDB/wiki/BaseChant-Model).

## Fields
* **`date_created`**: a DateTime field, representing when the object was initially created
* **`date_updated`**: a DateTime feild, representing when the object was most recently updated
* **`created_by`**: a ForeignKey field, pointing to a [User](https://github.com/DDMAL/CantusDB/wiki/User-Model) object
* **`last_updated_by`**: a ForeignKey field, pointing to a [User](https://github.com/DDMAL/CantusDB/wiki/User-Model) object

## Methods
* **`save()`**: Overwrites/extends `django.db.models.Model`'s `save()` method, running `.full_clean()` on the object before saving it.
* **`display_name`** (property): returns an object's string representation. `dispay_name` can be used when rendering objects in templates.
* **`get_absolute_url()`**: returns the URL of the object's detail page. This method will return a string for every object, but the string will only be a working url if the object's model has an associated detail view (see [Views](https://github.com/DDMAL/CantusDB/wiki/Views)).
  * In the past, `get_absolute_url` was used in templates in order to link to objects' detail pages, but there are better ways to do this - when tempted to use `{{ chant.get_absolute_url }}` in a template to link to a Chant Detail View, for example, use `{% url 'chant-detail' chant.id %}` instead. The `get_absolute_url` method is retained for ease of testing, and **should not be used in templates unless there is no other option.** One exception is the Content Overview page, where objects of any class may appear in the list of recently updated objects.
* **`get_verbose_name()`**: a classmethod. Calling an object's `.get_verbose_name()` will return the object's model's verbose name.
* **`get_verbose_name_plural()`**: a classmethod. Calling an object's `.get_verbose_name_plural()` will return the object's model's plural verbose name.
* **`get_fields_and_properties()`**: a classmethod. Calling an object's `.get_fields_and_properties()` will return a list of all its properties and methods.