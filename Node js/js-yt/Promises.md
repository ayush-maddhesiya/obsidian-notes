 The **`Promise`** object represents the eventual completion (or failure) of an asynchronous operation and its resulting value.

A `Promise` is in one of these states:

- _pending_: initial state, neither fulfilled nor rejected.
- _fulfilled_: meaning that the operation was completed successfully.
- _rejected_: meaning that the operation failed.



before promise we used to have to lib called **Bluebird** 
[Article](https://blog.kuzzle.io/bluebird-native-async_await-javascript-promises-performances-2020)

```js
const promiseOne = new Promise(function(resolve, reject){
    //Do an async task
    // DB calls, cryptography, network
    setTimeout(function(){
        console.log('Async task is compelete');
        resolve()
    }, 1000)
})

promiseOne.then(function(){
    console.log("Promise consumed");
})
```

Output:
```
Async task is compelted!!
index.html:27 Promise Comsumed
```

Case 2
```js
new Promise(function(resolve, reject){
    setTimeout(function(){
        console.log("Async task 2");
        resolve()
    }, 1000)

}).then(function(){
    console.log("Async 2 resolved");
})
```

Output:
> samething..

## Case 3
```js
const promiseThree = new Promise(function(resolve, reject){
    setTimeout(function(){
	        resolve({username: "Chai", email: "chai@example.com"})
    }, 1000)
})

promiseThree.then(function(user){
    console.log(user);
})

```

Output :
```  
    {username: 'Chai', email: 'chai@example.com'}

```

## Note::
```js
const promiseFour = new Promise((res, rej)=>{

	setTimeout(()=>{

		const error = false;  // true

	if( !error){

		res({username:"ayush",age:"22"})

	}else{

		rej("Error: Something went wrong.")

	}

	}, 1000)

})

  

promiseFour.then((user)=>{

	console.log(user);

	return user.username

})

.then((username)=>{

	console.log("Username :", username);

})

.catch(function(error){

	console.log(error);

})

.finally(() => console.log("The promise is either resolved or rejected"))
```


Output: false Error
```
{ username: 'ayush', age: '22' }
Username : ayush
The promise is either resolved or rejected
```

Output: true Error
```
Error: Something went wrong.
The promise is either resolved or rejected
```

## Case 4
```js
const promiseFive = new Promise(function(resolve, reject){
    setTimeout(function(){
        let error = true
        if (!error) {
            resolve({username: "javascript", password: "123"})
        } else {
            reject('ERROR: JS went wrong')
        }
    }, 1000)
});

async function consumePromiseFive(){
    try {
        const response = await promiseFive
        console.log(response);
    } catch (error) {
        console.log(error);
    }
}
```