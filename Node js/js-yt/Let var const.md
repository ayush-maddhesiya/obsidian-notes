![[js-yt]]

## Const -> for constaint like || pi, 
let ->  is new, scope based, 
var -> old , non scoped , [never used this]

### cheack out console.table once



> In JavaScript, the **call stack** and the **memory heap** are two core parts of the runtime environment that help manage how your code executes and how data is stored.

	###🧠 **Memory Heap**

The **memory heap** is the place where **objects and reference types** are stored.

### ✔ Characteristics:

- It’s an **unstructured memory region**.
- Used for allocating **variables whose size is not known at compile time**, especially:
    - Objects `{ }`
    - Arrays `[ ]`
    - Functions (as values)
- The engine allocates and frees memory here using **garbage collection**.

### 💡 Example:

```js
const user = {   
name: "Alex",   
age: 28 
};
```

Here, the object is stored in the **heap**, and the variable `user` on the stack holds a reference to it.

---

# 📞 **Call Stack**

The **call stack** is the structure where JavaScript keeps track of **function execution**.

### ✔ Characteristics:

- JavaScript is **single-threaded**, so it has **one call stack**.
- A stack is LIFO (**Last-In, First-Out**).
- When a function is called → it’s **pushed** onto the stack.
- When it returns → it’s **popped** off the stack.
- If too many nested calls happen → you get a **"Stack Overflow"** error.
    

### 💡 Example:
```js
function a() {
  b();
}

function b() {
  console.log("hello");
}

a();

```

### Call stack flow:

1. `a()` is pushed
2. Inside `a`, `b()` is pushed
3. `b` runs and logs "hello"
4. `b` is popped
5. `a` is popped
6. Stack becomes empty again
