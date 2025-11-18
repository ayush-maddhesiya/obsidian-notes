for of

["","",""]  array consist of String also
[{},{},{}]  array consist of Object also

const arr = [1,2,3,4,5]

```js
for (const it of object){
	
}
// here it is iterot
// and Object not just a obj it is used in broader term

obj => arr , string
```
example
```js
const arr = [1,2,3,4,5]
for( const val of arr){
	console.log(num);
}
```
Example
```js
const greetings = "Hello World!"
for( const greet of greeting){
	console.log(greet);
}
```

##### Map
Map is an obj that hold key value pair, and also remeber original insertion of keys ( no dupilcate , only unqiue)
Example
```js
const map  = new Map()
map.set('IN', "India")
map.set('USA',"United State of Amrica")
map.set("Fr","France")

//loop


for( const key of map){
	console.log(key);
}

Output:
[ 'IN', 'India' ]
[ 'USA', 'United State of Amrica' ]
[ 'Fr', 'France' ]


```
Example  for key | val
```js
const map  = new Map()
map.set('IN', "India")
map.set('USA',"United State of Amrica")
map.set("Fr","France")

//loop


for( const [key,val] of map){
	console.log(key ,"->",val);
}


Output
IN -> India
USA -> United State of Amrica
Fr -> France

```

#### Note: Object not itreable
```js
const objects = {
    game1: "superman",
    game2: "mario",
    game3: "siperman"
}


for( const [key,val] of objects){
	console.log(key ,"->",val);
}

OUtput:Error

ERROR!
/tmp/Zpp4QbmcNf/main.js:8
for( const [key,val] of objects){
                        ^

TypeError: objects is not iterable
```

### In Object ( we use For in)
Example:
```js
const objects = {
    game1: "superman",
    game2: "mario",
    game3: "siperman"
}


for( const key in objects){
	console.log(`Game num is ${key} is name is like this ${objects[key]}`);
}

Output:
Game num is game1 is name is like this superman
Game num is game2 is name is like this mario
Game num is game3 is name is like this siperman>>
```

### Note can i use "for in" on Array also

let see
```js
const arr = [  90, 80, 70,60,50];


for( const key in arr){
    console.log(key)
}

Output:
0
1
2
3
4
```
 we will only get keys
 Sooo
 ```js
 const arr = [  90, 80, 70,60,50];


for( const key in arr){
    console.log(arr[key])
}

Output:
90
80
70
60
50

 ```
#### NOTE : can we use for in on maps
no becoz they are not itrateable

## forEach
```js
const coding = ["js", "rb", "py", "cpp" , "java", "go"]

coding.forEach((item)=>{
    console.log(`this is also one the Programming type in ${item}`)
})


Output:
this is also one the Programming type in js
this is also one the Programming type in rb
this is also one the Programming type in py
this is also one the Programming type in cpp
this is also one the Programming type in java
this is also one the Programming type in go
```

#### One more way to excute :
```js
 
 const coding = ["js", "rb", "py", "cpp" , "java", "go"]
 
 const println = (item)=>{
     console.log(item)
 }
 
 coding.forEach(println)
 
 
 output:
		js
		rb
		py
		cpp
		java
		go
		 
```


forEach appect three argument:
```js


const coding = ["js", "rb", "py", "cpp" , "java", "go"]
 
coding.forEach((item, Index, Array)=>{
    console.log(`Item is (${item}) and Index --${Index}-- and total Array [ ${Array} ]`)
})



Output:
Item is (js) and Index --0-- and total Array [ js,rb,py,cpp,java,go ]
Item is (rb) and Index --1-- and total Array [ js,rb,py,cpp,java,go ]
Item is (py) and Index --2-- and total Array [ js,rb,py,cpp,java,go ]
Item is (cpp) and Index --3-- and total Array [ js,rb,py,cpp,java,go ]
Item is (java) and Index --4-- and total Array [ js,rb,py,cpp,java,go ]
Item is (go) and Index --5-- and total Array [ js,rb,py,cpp,java,go ]

```

Itratin over Array of Objects
```js

const coding = [
    {
        programming : "python",
        extention: ".py"
    },
    {
        programming : "cpp",
        extention: ".c++"
    },
    {
        programming : "java",
        extention: ".java"
    },
    {
        programming : "js",
        extention: ".javascript"
    }
]
 
coding.forEach((item)=>{
    console.log(` Name is ${item.programming} and file extension is ${item.extention}`)
})





Output:
	 Name is python and file extension is .py
	 Name is cpp and file extension is .c++
	 Name is java and file extension is .java
	 Name is js and file extension is .javascript
 
 
```

