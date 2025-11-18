```js
const user = {

name : "youtube with js",

price : 199,

auther : "hitest"

}

  
  

function displayUserInfo(user) {

console.log(`Name: ${user.name}`);

console.log(`Price: $${user.price}`);

console.log(`Author: ${user.auther}`);

}

  

displayUserInfo(user);
```

Output
Name: youtube with js
Price: $199
Author: hitest

---
Scopes
var : never use this 
let : used in modern
const : used for pi , and constant value ( rollnumber)
```js
if (true){

	let a = 10;

	const b = 20;

	var c = 30;

}

  

console.log(`A is ${a}`) // this will throw an error because 'a' is not defined outside the block

console.log(`B is ${b}`) // this will throw an error because 'b' is not defined outside the block

console.log(`C is ${c}`) // this will log 'C is 30' because 'c' is function-scoped and accessible here
```
-----
----
Video number 22:
Scope and hoisting( mini )
```js
function one() {

	const username = "exampleUser";

	function two() {

		const website = "exampleSite";

		console.log(username);

		}

	two();

	console.log(website);

}

  

one();
```
Output:
exampleUser
file:///home/maddy/Desktop/code/projects/basic-react/src/main.js:9
    console.log(website);
                ^

ReferenceError: website is not defined

```js
if( true){

const username = "Alice";

if(username === "Alice"){

const website = " example.com";

console.log(`Username is ${username} and website is ${website}`);

}

  

console.log(website); // this will cause a ReferenceError

}

  

console.log(username); // this will also cause a ReferenceError
```

Output:
Username is     Alice and website is  example.com
file:///home/maddy/Desktop/code/projects/basic-react/src/main.js:8
    console.log(website);  // this will cause a ReferenceError
                ^

ReferenceError: website is not defined

### Hoisting
```js
// Hoisting

//we can declare function in two ways

  
  

//1. Function Declaration

function addOne(num) {

return num + 1;

}

  

console.log(addOne(5)); // Output: 6

  

//2. Function Expression

const addTwo = function(num) {

return num + 2;

};

  

console.log(addTwo(5)); // Output: 7
```

### But
```js
// Hoisting

//We can declare function in two ways

  

console.log(addOne(5)); // Output: 6

  

//1. Function Declaration

function addOne(num) {

return num + 1;

}

  
  

console.log(addTwo(5)); // Error: Cannot access 'addTwo' before initialization [[ concept: Hoisting ]]

  

//2. Function Expression

const addTwo = function(num) {

return num + 2;

};
```

## Arrow function
in 2k15 , es6 version , ( new way)
## This keyword
```js
const user = {

username: 'Hitesh',

price: 999,

isAdmin: true,

  

welcomeMessage: function() {

console.log(`Welcome, ${this.username}!`);

console.log(this);

//output:

// {

// username: 'Hitesh',

// price: 999,

// isAdmin: true,

// welcomeMessage: [Function: welcomeMessage]

// }

// Welcome, John!

// {

// username: 'John',

// price: 999,

// isAdmin: true,

// welcomeMessage: [Function: welcomeMessage]

// }

// undefined

}

}

// what is `this` keyword in JavaScript?

// used to ref currect contect object

  

user.welcomeMessage(); // Welcome, Hitesh!

user.username = 'John';

user.welcomeMessage(); // Welcome, John!

  

console.log(this);

//Output: {}

//but at same time in Browser "Window" and more..

// In global context, `this` refers to the global object (window in browsers)
```

##### Arrow Functions

```js
const addOne = () =>{
	return num1+num2
}
```


Implict return
```js
const addOne = () => num1 + num2
```

Implict return
```js
const addOne = () => (num1 + num2)
```

### IIFE
Immediately Invoked Function Expressions
```js
(function chai (){

console.log("This is best with chai!");

})()
```

>**We use IIFE when we need code to run immediately while keeping variables private and avoiding global scope pollution.**
---

## 🔒 How does an IIFE prevent global scope pollution?

Because **variables inside a function** (including an IIFE) are **not global** — they are **scoped to that function**.

### Example without IIFE:

```js
var count = 0;
var name = "Bob";
console.log(count); // accessible globally

```

All of these variables are in global scope.

### Example with IIFE:

```js
(function() {
  var count = 0;
  var name = "Bob";
  console.log("Inside IIFE:", name);
})();

```
Now:

- `count` and `name` exist **only inside** the IIFE.
- They **cannot** be accessed from outside:
    `console.log(name); // ❌ ReferenceError: name is not defined`
    

Thus, you’ve **isolated** your code in its own “private scope” — no pollution!

## Call Stack
#### js execttion context

....rewatch

-----------
					
					----------chat Gpt------------
**Hoisting** in JavaScript means:

👉 **JavaScript moves variable and function declarations to the top of their scope before the code runs.**

So you can use them **before** they appear in the code (with some rules).
## 📌 Simple explanation

### ✔ **Function declarations**
They are fully hoisted — you can call the function _before_ it’s written.
```js
sayHi(); // works

function sayHi() {
  console.log("Hello");
}

```

### ✔ **var variables**
They are hoisted but **initialized as `undefined`**.
```js
console.log(x); // undefined
var x = 10;

```


### ✔ **let and const variables**
They are hoisted too, **but NOT initialized**, so using them early gives a **ReferenceError** (because of the "temporal dead zone").
```js
console.log(y); // ❌ ReferenceError
let y = 20;

```
## 🎯 One-sentence summary:

**Hoisting means JavaScript prepares all declarations first, so your code can reference them before they appear—but behavior differs for `var`, `let`, `const`, and functions.**

					---------------chat------------


# ✅ **1. Understanding the `user` object**

You created an object:

```js
const user = {
  username: 'Hitesh',
  price: 999,
  isAdmin: true,

  welcomeMessage: function() {
    console.log(`Welcome, ${this.username}!`);
    console.log(this);
  }
}

```

Inside `welcomeMessage()`, you used `this.username`.

👉 **Here, `this` refers to the object that calls the method.**

---

# ✅ **2. Calling `user.welcomeMessage()`**

`user.welcomeMessage();`

Since **`user`** is calling the function:

- `this` → points to the **user object**
- `this.username` → `"Hitesh"`

Output:

`Welcome, Hitesh! { username: 'Hitesh', price: 999, isAdmin: true, welcomeMessage: [Function] }`

---

# ✅ **3. Changing username**

`user.username = 'John'; user.welcomeMessage();`

Now the object’s username is `"John"`.

Since the same object calls the method:

- `this.username` → `"John"`
    

Output:

`Welcome, John! { username: 'John', price: 999, isAdmin: true, welcomeMessage: [Function] }`

---

# 🧠 **KEY RULE: `this` depends on HOW the function is called.**

**Not where it is written.  
Not who wrote it.  
But who calls it.**

---

# ✅ **4. What happens with `console.log(this)` in global scope?**

At the bottom:

`console.log(this);`

You said the output is:

`{}`

This is because you are running the code in **Node.js**, not a browser.

### ✔ In Node.js global scope:

- `this` → `{}` (empty object)
    

### ✔ In Browser global scope:

- `this` → `window`
    

So in a browser:

`console.log(this);  // window object`

---

# 🧠 Why the difference?

### **Browser JavaScript**

Global object = `window`  
So `this === window` in global scope.

### **Node.js**

Global object = `global`  
But in a file/module, Node wraps your code inside a module function for safety.  
Inside this module wrapper, `this` is `{}`.

---

# 🔥 FINAL SUMMARY

### ✔ Inside `user.welcomeMessage()`

`this` → **the object that calls the method** (`user`)

### ✔ After changing username

`this.username` uses the **updated property**

### ✔ In global scope

- In Node → `{}`
    
- In Browser → `window`
    

---

If you'd like, I can also explain:  
✅ How `this` changes with arrow functions  
✅ How `this` works in event listeners  
✅ How `bind()`, `call()`, and `apply()` change `this`
