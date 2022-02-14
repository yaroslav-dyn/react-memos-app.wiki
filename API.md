###  Server API URL: https://memo-silver-app.herokuapp.com/

* /memos (get)
* /memos/:id (get, post, put, delete).

**model:**

`const NotifSchema = new Schema({
  name: {
    type: String,
    required: [true, 'Name field is required'],
  },
  description: {
    type: String,
  },
  status: {
    type: Boolean,
    default: false
  }
},{timestamps: true});`

***

* /ideas (get)
* /idea/:id (get, post, put, delete).

** model: **

`const ideasSchema = new Schema({
  name: {
    type: String,
  },
  text: {
    type: String,
  },
  group: {
    type: String,
    required: [true, 'Name field is required'],
  },
  isDefault: {
    type: Boolean,
    default: false
  }
},{timestamps: true});`

