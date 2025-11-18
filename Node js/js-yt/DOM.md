[[DOM -yt]]


## Base Code.
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    
    <title>DOM learning</title>
    <style>
        .bg-black{
            background-color: #212121;
            color: #fff;
        }
    </style>
</head>
<body class="bg-black">
    <div >
        <h1  id="title" class="heading">DOM learning on Chai aur code <span style="display: none;">test text</span></h1>
        <h2>Lorem ipsum dolor sit.</h2>
        <h2>Lorem ipsum dolor sit.</h2>
        <h2>Lorem ipsum dolor sit.</h2>
        <p>Lorem ipsum dolor sit amet.</p>
        <input type="password" name="" id="">

        <ul>
            <li class="list-item">one</li>
            <li class="list-item">two</li>
            <li class="list-item">three</li>
            <li class="list-item">four</li>
        </ul>
    </div>
</body>
</html>
```

### How to get element
```js
document.getElement('title')
Output:
//<h1 id="title" class="heading">DOM learning on Chai aur code <span style="display: none;">test text</span></h1>
```

```js
document.getElementById('title').getAttribute('id')
//Output
'title'
```

```js
document.getElementById('title').getAttribute('class')
//Output
'heading'
```

```js
document.getElementById('title').setAttribute('class','test')

//Output..
//<h1 id="title" class="test">DOM learning on Chai aur code <span style="display: none;">test text</span></h1>

```

![[Pasted image 20251103221552.png]]

Note : we three way to get text
### 🧠 1. `textContent`

**Definition:**  
Returns **all the text inside an element**, **including text inside hidden elements**, but **without any HTML tags**.

**Example:**
```html
<h1 id="title">
  DOM learning on Chai aur code <span style="display: none;">test text</span>
</h1>

<script>
  const title = document.getElementById("title");
  console.log(title.textContent);
</script>

```

**Output:**
```js
DOM learning on Chai aur code test text
```

✅ **Notes:**
- It shows all text, even hidden text.
- It ignores HTML tags completely.
### 🧩 2. `innerHTML`
**Definition:**  
Returns **the HTML content** of the element as a string — including tags and text.
**Example:**
```html
<h1 id="title">
  DOM learning on Chai aur code <span style="display: none;">test text</span>
</h1>

<script>
  const title = document.getElementById("title");
  console.log(title.innerHTML);
</script>

```
Output:
```html
DOM learning on Chai aur code <span style="display: none;">test text</span>
```

**Notes:**
- Keeps HTML tags as they are.
- Commonly used to **insert or modify HTML** dynamically.
### 👀 3. `innerText`

**Definition:**  
Returns **only the visible text** from an element — it **ignores hidden text (like `display: none`)** and respects CSS visibility.
**Example:**

```html
<h1 id="title">
  DOM learning on Chai aur code <span style="display: none;">test text</span>
</h1>

<script>
  const title = document.getElementById("title");
  console.log(title.innerText);
</script>

```

**Output:**

```html
DOM learning on Chai aur code
```

✅ **Notes:**

- Shows only what’s visible on the page.
- Takes into account CSS (like `display`, `visibility`, etc.).
- Forces a layout reflow (slower than `textContent`).
----------
---
## querySelector
 