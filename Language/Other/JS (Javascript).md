## General
```
// comment
/*
	multi
	line
	comment
*/

=       : assignment
==      : check value
===     : check value + type

||      : or
&&      : and

? a:b   : ternary operator
```
## Console
- Print to console
```
console.log("Hello World");
console.log(typeof [var]);
```
- Warn / Error
```
console.error("Error");
console.warn("Warning");
```
## Variables
- var
	- global
- let
	- local
- const
	- non-reassigned local
## Data Types
- null
- undefined
```
const x = undefined;
let x;
```
- Number
- Boolean
- String
``` 
const s = 'kyame'
`my name is ${s}`

s.length                          : length

s.substring([start], [end])       : splice
s.split('[delimiter]')            : array
s.toUpperCase()                   : uppercase
s.toLowerCase()                   : lowercase
```
## Array
```
const array = new Array(value, value, value)

const array = ['a', 1];
array[1]                         : index
array.indexOf['[value]']         : position

array.length                     : length

array.push('[value]')            : append
array.pop('[value]')             : remove-last
array.unshift('[value]')         : insert-first

Array.isArray(array)             : check if array is an array
```
## Object Literal
```
const literal = {
	firstName: 'Kyame',
	lastName: 'Shiren',
	age: 1000,
	hobbies: ['coding', 'vaping']
	address: {
		street: 'street'
		city: 'city'
		state: 'state'
	}
}

literal.firstName, lastName                    : index
literal.hobbies[1]                             : position
literal.email = 'nan@nan.com'                  : position

const { firstName, lastName } = literal        : destructure object
const { address: { city }} = literal           : destructure object recursive

const literalJSON = JSON.stringify(literal)    : returns JSON from Array of objects
```
## Loops
- For
```
const array = [
	{
		value: 1
	}
	{
		value: 2
	}
	{
		value: 3
	}
];

for (let i = 0; i < 99; i++) {
	console.log(i);
}

for (let index of array) {
	console.log(index)
}

array.forEach (function (index) {                           : print each value in array
	console.log(index.value);
});

const values = array.map (function (index) {                : create new array from index.value
	return index.value;
})

const values = array.filter (function (index) {             : filter out objects in array
	return index.value === 2;
})
```
- While
```
let i = 0;
while (i < 99) {
	console.log(i);
	i++;
}
```
## Conditionals
- If
```
if (variable == value) {
	console.log('variable is value')
} else if (variable == other) {
	console.log('variable is other')
} else {
	console.log('variable is neither')
}
```
- Switch
```
switch (variable) {
	case 1:
		console.log('some shit');
		break;
	case 2:
		console.log('some shit');
		break;
	case 3:
		console.log('some shit');
		break;
	default:
		console.log('default');
		break;
}
```
## Functions
```
function name(arg, arg = default) {
	return x + y;
}

console.log(name(arg, arg));
```
### Arrow Functions
```
const function = (arg, arg = default) => {
	return x + y
;

const function = (arg, arg) => x + y;

array.forEach((item) => console.log(item));
```
## Constructor
```
function Constructor(var, var, var) {
	this.var = var;
	this.var = var;
	this.var = var;
	this.function = function() {
		return value
	}
}

const variable = new Constructor(var, var, var);
```
# DOM
## Single Element
```
document.getElementById('[id]');
```





















