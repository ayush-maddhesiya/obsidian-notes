
## Base Code 
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>htnml Events </title>
</head>
<body style="background-color: #414141; color: aliceblue;">
    <h2>Amazing image</h2>
    <div >
        <ul id="images">
            <li><img width="200px" id="photoshop" src="https://images.pexels.com/photos/3561339/pexels-photo-3561339.jpeg?auto=compress&cs=tinysrgb&w=1600&lazy=load" alt="photoshop"></li>
            <li><img width="200px" id="japan" src="https://images.pexels.com/photos/3532553/pexels-photo-3532553.jpeg?auto=compress&cs=tinysrgb&w=1600&lazy=load" alt=""></li>
            <li><img width="200px" id="river" src="https://images.pexels.com/photos/3532551/pexels-photo-3532551.jpeg?auto=compress&cs=tinysrgb&w=1600&lazy=load" alt=""></li>
            <li><img width="200px" id="owl" src="https://images.pexels.com/photos/3532552/pexels-photo-3532552.jpeg?auto=compress&cs=tinysrgb&w=1600&lazy=load" alt="" ></li>
            <li><img width="200px" id="prayer" src="https://images.pexels.com/photos/2522671/pexels-photo-2522671.jpeg?auto=compress&cs=tinysrgb&w=1600&lazy=load" alt=""></li>
            <li><a style="color: aliceblue;" href="https://google.com" id="google">Google</a></li>
        </ul>
   </div>
</body>
<script>

```

#### Onclick
this usual give us less feauture , so we should use Eventlisteners
```js
document.getElementById('owl').onclick = function(){
	alert("Owl clicked")
}
```
Better Aproach
```js

document.getElementById('owl').addEventListener('click', function () {
	alert("owl click ")
}, false)


// third parameter is ussaul( by default) is False....

//what are they false and True??

 
```


### console.log(event...)
```js
document.getElementById('owl').addEventListener('click', function (event) {
	console.log(event)
}, false)



```

when you `console.log(event)` from a click handler, you get a **MouseEvent object**, which has many useful properties.


//type , timestamp , defaultPrevented
//srcElement , currentTarget,
//clientX , clientY , ScreenX , ScreenY
//altkey , clrtlkey, shiftkey ,keycode


### 🖱️ Example Setup

```js
<button id="owl">Click Me</button>

<script>
document.getElementById('owl').addEventListener('click', function (event) {
    console.log(event);
}, false);
</script>

```
Now, when you click the button, the browser logs a **MouseEvent** object.  
Here’s what each key property means 👇

---

### 🔹 1. `type`

**What it is:** The type of event triggered.

```js
console.log(event.type); // "click"
```

→ Useful for knowing what kind of user action occurred.

---

### 🔹 2. `timeStamp`

**What it is:** The time (in milliseconds) when the event was created.

```js
console.log(event.timeStamp); // e.g. 2058.699999988079
```

→ Helps measure performance or timing between events.

---

### 🔹 3. `defaultPrevented`

**What it is:** Shows if `event.preventDefault()` was called.

```js
console.log(event.defaultPrevented); // false
```

→ Returns `true` if the event’s default action (like form submission) was canceled.

---

### 🔹 4. `srcElement`

**What it is:** The element that actually triggered the event.

```js
console.log(event.srcElement); // <button id="owl">Click Me</button>
```

→ Same as `event.target` in modern browsers.

---

### 🔹 5. `currentTarget`

**What it is:** The element the event listener is attached to.

```js
console.log(event.currentTarget); // <button id="owl">Click Me</button>
```


→ Useful in event bubbling to distinguish from `target`.

---

### 🔹 6. `clientX` / **7. `clientY`**

**What they are:** X/Y coordinates of the mouse **relative to the visible viewport**.

```js
console.log(event.clientX, event.clientY); // e.g. 150 320
```

→ Used to position popups, tooltips, etc.

---

### 🔹 8. `screenX` / **9. `screenY`**

**What they are:** X/Y coordinates of the mouse **relative to the user’s screen**.

```js
console.log(event.screenX, event.screenY); // e.g. 420 800

```
→ Reflects physical position on the screen (monitor).

---

### 🔹 10. `altKey`, **`ctrlKey`**, **`shiftKey`**

**What they are:** Boolean values showing if these modifier keys were held down.

`console.log(event.altKey);   // true if Alt pressed console.log(event.ctrlKey);  // true if Ctrl pressed console.log(event.shiftKey); // true if Shift pressed`

→ Helpful for shortcuts or multi-key actions.

---

### 🔹 11. `keyCode` _(only for keyboard events)_

**What it is:** Numeric code representing which key was pressed.

```js
document.addEventListener('keydown', e => {     console.log(e.keyCode); // e.g. 13 for Enter, 65 for 'A' });
```

→ Used for detecting key input (though `key` is preferred now).

---

Here are **10 common and important ones** with short explanations:

1. **`type`** → `"click"` — shows the type of event triggered.
2. **`target`** → the actual DOM element that was clicked.
3. **`currentTarget`** → the element the event listener is attached to (can differ if event bubbling).
4. **`clientX`** → x-coordinate of the click relative to the **viewport**.
5. **`clientY`** → y-coordinate of the click relative to the **viewport**.
6. **`pageX`** → x-coordinate of the click relative to the **whole page**.
7. **`pageY`** → y-coordinate of the click relative to the **whole page**.
8. **`timeStamp`** → time (in ms) when the event was created.
9. **`altKey`, `ctrlKey`, `shiftKey`** → booleans indicating if modifier keys were pressed.
10. **`bubbles`** → tells whether the event propagates (bubbles up) through the DOM.
--------------
### Bubbling and Event propgation

Case 1 .
```js
document.getElementById('images').addEventListener('click', function(e){
         console.log("clicked inside the ul");
    }, false)

    document.getElementById('owl').addEventListener('click', function(e){
      console.log("owl clicked");
}, false)
```

concept of bubble is use , inner will printed first and outer one, 
same like bubble grow inside out..

Output:
```
owl clicked
clicked inside the ul
```


Case 2 . 
> by putting therid para/argument **true**
Output:
```
clicked inside the ul
owl clicked
```


Case 3
```js
document.getElementById('images').addEventListener('click', function(e){
         console.log("clicked inside the ul");
 }, false)

 document.getElementById('owl').addEventListener('click', function(e){
        console.log("owl clicked");
       e.stopPropagation()
 }, false)
```

Output:
> owl clicked

## preventDefault();

```js
 document.getElementById('google').addEventListener('click',function(e){
         e.preventDefault();
         e.stopPropagation()
         console.log("google clicked");
     }, false)
```

now this will not redict to new page , that event is stopped.
Output:
> google clicked

------
---
```js
document.querySelector('#images').addEventListener('click', function(e){
        console.log(e.target.tagName);
        if (e.target.tagName === 'IMG') {
            console.log(e.target.id);
            let removeIt = e.target.parentNode
            removeIt.remove()
        }
    
        
    })
```

// need to drawn your attention..