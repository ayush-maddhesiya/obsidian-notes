## **MongoDB Questions**

**1. What is MongoDB and how is it different from a relational database?**

- **MongoDB** is a NoSQL, document-oriented database.
    
- Data is stored in **BSON (Binary JSON) format** as documents in collections.
    
- **Differences with relational DBs:**
    
    - No fixed schema (flexible schema).
        
    - Documents instead of rows, collections instead of tables.
        
    - Supports embedded documents and arrays for complex data.
        
    - Horizontal scaling (sharding) is easier.
        

---

**2. Explain the difference between `findOne()` and `find()` in MongoDB.**

- `findOne()` returns **a single document** matching the query.
    
- `find()` returns a **cursor of all matching documents**, can return multiple results.
    
- Example:
    

`db.users.findOne({ name: "John" }); // returns one user db.users.find({ age: { $gt: 25 } }); // returns all users older than 25`

---

**3. What are indexes in MongoDB and why are they important?**

- Indexes improve **query performance** by allowing faster lookups.
    
- Without indexes, MongoDB must perform a **collection scan** for every query.
    
- Types of indexes: single field, compound, text, geospatial, unique.
    
- Example:
    

`db.users.createIndex({ email: 1 }); // ascending index on email`

---

**4. How does MongoDB handle relationships between collections?**

- **Two approaches:**
    
    1. **Embedding**: Store related data inside the document. Efficient for reads.
        
    2. **Referencing**: Store references (ObjectId) to another collection. Efficient for writes.
        
- Example (referencing):
    

`const userSchema = new Schema({ name: String }); const postSchema = new Schema({ title: String, userId: { type: Schema.Types.ObjectId, ref: 'User' } });`

---

**5. Explain aggregation in MongoDB and give an example.**

- Aggregation is used to **process data and return computed results**, similar to SQL `GROUP BY`.
    
- MongoDB uses the **aggregation pipeline**, a series of stages.
    
- Example: Count posts per user
    

`db.posts.aggregate([   { $group: { _id: "$userId", totalPosts: { $sum: 1 } } } ]);`

---

## **Mongoose Questions**

**6. What is Mongoose and why is it used with Node.js?**

- Mongoose is an **ODM (Object Data Modeling) library** for MongoDB and Node.js.
    
- It provides:
    
    - Schema-based structure
        
    - Data validation
        
    - Middleware (hooks)
        
    - Methods & statics
        
- Simplifies interactions with MongoDB in Node.js apps.
    

---

**7. How do you define a Mongoose schema and model?**

`const mongoose = require('mongoose'); const Schema = mongoose.Schema;  const userSchema = new Schema({   name: { type: String, required: true },   email: { type: String, unique: true, required: true },   age: Number });  const User = mongoose.model('User', userSchema);`

- `Schema` defines structure/validation.
    
- `Model` represents the collection and provides CRUD methods.
    

---

**8. Explain the difference between `save()` and `create()` in Mongoose.**

- `save()`
    
    - Used on **model instances**.
        
    - Example:
        
    
    `const user = new User({ name: 'Alice' }); await user.save();`
    
- `create()`
    
    - Shortcut that **instantiates and saves in one step**.
        
    - Example:
        
    
    `await User.create({ name: 'Bob' });`
    

---

**9. What are Mongoose middleware (hooks) and give an example use case.**

- Middleware are **functions that run before/after certain operations** (`save`, `remove`, `update`, etc.).
    
- Example: Hashing a password before saving:
    

`userSchema.pre('save', async function(next) {   if(this.isModified('password')) {     this.password = await hashPassword(this.password);   }   next(); });`

---

**10. How can you validate data using Mongoose schemas?**

- Validation is **defined in the schema**.
    
- Built-in validators: `required`, `min`, `max`, `enum`, `match`.
    
- Custom validators can be defined.  
    Example:
    

`const userSchema = new Schema({   email: { type: String, required: true, match: /.+\@.+\..+/ },   age: { type: Number, min: 18 } });`

---

## **Node.js with MongoDB / Mongoose Questions**

**11. How do you connect a Node.js application to MongoDB using Mongoose?**

`const mongoose = require('mongoose');  mongoose.connect('mongodb://localhost:27017/mydb', {   useNewUrlParser: true,   useUnifiedTopology: true }) .then(() => console.log('Connected to MongoDB')) .catch(err => console.error('Connection error', err));`

---

**12. How would you handle errors during database operations in Node.js?**

- Use `try-catch` blocks with async/await or `.catch()` with promises.
    
- Example:
    
```js
try {
  const user = await User.findById(id);
} catch(err) {
  console.error('DB error:', err.message);
}

```
---

**13. What are the advantages of using async/await with Mongoose in Node.js?**

- Cleaner and readable asynchronous code.
    
- Easier error handling with `try-catch`.
    
- Avoids callback hell or promise chaining.
    

---

**14. How do you perform population in Mongoose to reference documents from another collection?**

- `populate()` replaces the reference (`ObjectId`) with the actual document.  
    Example:
    

```js
const post = await Post.findById(postId).populate('userId', 'name email');
console.log(post.userId.name); // populated user name

```

---

**15. How would you implement pagination in a Node.js app using MongoDB/Mongoose?**

- Use `limit` and `skip`.
    
- Example:
    

```js
const page = 2;
const limit = 10;
const users = await User.find()
                        .skip((page - 1) * limit)
                        .limit(limit);

```

- Optional: Use `sort()` for ordered pagination.