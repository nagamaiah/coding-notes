# Mongoose

Schema modeling and MongoDB access with Mongoose for Node.js.

## Quick reference
- Define validation and indexes with the schema.
- Handle asynchronous errors explicitly and check server/driver compatibility.

## Notes

```js
import mongoose from 'mongoose';

const userSchema = new mongoose.Schema({
  email: { type: String, required: true, unique: true },
  displayName: { type: String, required: true }
}, { timestamps: true });

const User = mongoose.model('User', userSchema);
```

Use schema validation as one layer, not a replacement for request validation or authorization. Create indexes deliberately and handle duplicate-key errors.

## Documentation
- [https://mongoosejs.com/docs/](https://mongoosejs.com/docs/)

> Check the linked documentation for the version used by your project; framework commands and behavior may change between releases.
