# Welcome to the Javascript-block-local-function-declarations- wiki!

<sub>This repository is part of a larger <a href="https://github.com/Incrementis/Repository-INDEX-/wiki/Effective-Javascript-Repositories">project!</a></sub>


[:arrow_backward: PREVIOUS PROJECT](https://github.com/Incrementis/Javascript-recursive-function-/wiki)|
[NEXT PROJECT  :arrow_forward: ](https://github.com/Incrementis/Javascript-function-eval-/wiki)
***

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
The user interaction part should look like the content as seen below by starting "**index.html**" in a web browser.


![ERROR: No image found!](https://github.com/Incrementis/block-local-function-declarations-/blob/master/wiki_images/Figure1.JPG)

The program has two buttons:

* "_WORKING_" shows how it should be done 

* "_BROKEN_" shows a possible bug which incorrect implementation could cause

Note that all files should be placed in the same folder so that the functionality of the code is guaranteed.