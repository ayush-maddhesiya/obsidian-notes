fetch is also new( 5 yr old). 
before this xml was used called XMLHttpRequest.

> in this we had State

![[Pasted image 20251103143359.png]]

##  XMLHttpRequest:

```html
<!DOCTYPE html>

<html lang="en">

<head>

<meta charset="UTF-8">

<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Document</title>

</head>

<body style="background-color: #212121;">

0 UNSENT Client has been created. open() not called yet.

1 OPENED open() has been called.

2 HEADERS_RECEIVED send() has been called, and headers and status are available.

3 LOADING Downloading; responseText holds partial data.

4 DONE The operation is complete.

</body>

  

<script>

  

const reqUrl = "https://api.github.com/users/ayush-maddhesiya";

const xhr = new XMLHttpRequest();

xhr.open('GET',reqUrl)

xhr.send();

xhr.onreadystatechange = ()=>{

console.log(xhr.readyState);

if( xhr.readyState == 4){

const data = JSON.parse(xhr.responseText)

console.log(data.location);

}

}

</script>

  

</html>
```

> Output:
> 		2
		  3
		 4
		 Indore


------
--------
 Story of Console.log()
 You will shokted to know that it **Console.log()** is  not give in JS doc/guideline anywhere properly.
 it like document , which not core part of **js** 
	So , ****console.log()**** is debugger tool,  broswer dev tool, so this is found in run time env
 