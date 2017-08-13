# Welcome to the block-local-function-declarations- wiki!

In Javascript, it should be possible to redefine a function whithin an another function. It is important to know that the new defined function should only be usable within the scope of that function which contains the new definition.
For a better understanding an example shall follow:

```javascript
function outerFunction()
{
	return "Outer function";
}


function anotherFunction()
{
	//Redefining
	function  outerFunction()
	{
		return "Redefined function";
	}
	
	console.log(outerFunction());
}


anotherFunction();		//Outputs "Redefined function"
console.log(outerFunction());	//Outputs "Outer function"
```

In addition, redefining a function within a block(e.g. within a _**if**_ statement) should not work like expected in other languages, because Javascript does not support _**block scoping**_ ([NOT COMPLETELY TRUE](https://developer.mozilla.org/en/docs/Web/JavaScript/Reference/Statements/let)). 

The problem in this example is that the first definition of _**outerFunction**_ once redefined, could not be used within _**anotherFunction**_. This could lead to flawed behaviour of a system.

To prevent this, a solution could be as follows:

```javascript
function outerFunction()
{
	return "Outer function";
}



function anotherFunction()
{
	var innerFunction = outerFunction;
	
	//Redefining
	innerFunction = function()
	{
		return "Redefined function";
	}
	
	console.log(innerFunction());//Outputs "Redefined function"
	console.log(outerFunction());//Outputs "Outer function"
}


anotherFunction();				
```
The essential change in the code seen above is 
```javascript
var innerFunction = outerFunction;
```
This should be self-explanatory(if not please Email me and I will try to take time to write an explanation).

## Content

STILL IN WORK!!
