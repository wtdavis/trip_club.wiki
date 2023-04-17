## Users

```javascript
const userSchema = new Schema({
  username: {
    type: String,
    required: true
  },
  email: {
    type: String,
    required: true
  },
  hashedPassword: {
    type: String,
    required: true
  }
}, {
  timestamps: true
});
```


## Trips

```javascript
const tripSchema = new Schema({
    author_id: {
        type:Schema.Types.ObjectId,
        ref: 'User',
        required: true
    },
    title: {
        type: String,
        required: true
    },
    description: { 
        type: String
    },
    // events: {
    //     type: Array,
    //     ref: 'Event'
    // },

    // collaborators: {
        // type: Array,
        // ref: 'User'
        // }
    cost: {
        type: Number
    },
    startDate: {
        type: Date
    },
    endDate: {
        type: Date
    },
    // images: {
    //     type: Array,
    // }
}, {
    //tells mongoose to add and maintain 'createdAt' and 'updatedAt'
    //datetime timestamps
    timestamps: true
});
```