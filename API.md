###  Server API URL: https://memo-silver-app.herokuapp.com/

* /memos (get)
* /memos/:id (get, post put, delete).

**model: **
``_const NotifSchema = new Schema({_``
  ``_name: {_``
    ``_type: String,_``
    ``_required: [true, 'Name field is required'],_``
  ``_},_``
  ``_description: {_``
    ``_type: String,_``
  ``_},_``
  ``_status: {_``
    ``_type: Boolean,_``
    ``_default: false_``
  ``_}_``
``_},{timestamps: true});_``

***


