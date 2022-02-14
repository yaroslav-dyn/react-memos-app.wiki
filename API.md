###  Server API URL: https://memo-silver-app.herokuapp.com/

* /memos (get)
* /memos/:id (get, post put, delete).

**model: **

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


