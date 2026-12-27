<br /> **Table of Contents** :
>
> *[1. This in JavaScript](#this_in_javascript)* <br />
> *[2. Scope inside JavaScript](#scope_inside_javascript)* <br />
> *[3. Call by Value & Reference](#call_by_value_and_reference)* <br />
> *[4. Eval()](#eval)* <br />
> *[5. Closures](#closures)* <br />
> *[6. Array](#array)* <br />
> *[7. Using Math.max() on an Array](#using_math_max_on_an_array)* <br />
> *[8. Sorting Object Array](#sorting_object_array)* <br />
> *[9. Objects](#objects)* <br />
> *[10. JavaScript Constructor](#javascript_constructor)* <br />
> *[11. Prototypes](#prototypes)* <br />
> *[12. Number](#number)* <br />
> *[13. String Methods and Properties](#string_methods_and_properties)* <br />
> *[14. Boolean](#boolean)* <br />
> *[15. For loops](#for_loops)* <br />
> *[16. ES6 syntax](#es6_syntax)* <br />
> *[17. Callback functions](#callback_functions)* <br />
> *[18. AJAX](#ajax)* <br />
> *[19. JSON](#json)* <br />
> *[20. JS Errors](#js_errors)* <br />
> *[21. Pure Functions](#pure_functions)* <br />
> *[22. Higher Order Function](#higher_order_function)* <br />
> *[23. Math](#math)* <br />
> *[24. JavaScript Modules](#javascript_modules)* <br />
> *[25. IIFE (Immediately Invoked Function Expression)](#iife_immediately_invoked_function_expression)* <br />
> *[26. call(), apply(), Bind()](#call_apply_bind)* <br />
> *[27. map(), filter(), reduce()](#map_filter_reduce)* <br />
> *[28. Promise](#promise)* <br />
> *[29. Async/await](#async_await)* <br />
> *[30. Template Literals](#template_literals)* <br />
> *[31. Spread Operator](#spread_operator)* <br />
> *[32. Web Worker](#web_worker)* <br />
> *[33. Regular Expression](#regular_expression)* <br />
> *[34. The Proxy Object](#the_proxy_object)* <br />
> *[35. Map Object](#map_object)* <br />
> *[36. Sets in JavaScript](#sets_in_javascript)* <br />
> *[37. Fetch API](#fetch_api)* <br />
> *[38. JavaScript Libraries](#javascript_libraries)* <br />
> <br />

# 1. This in JavaScript <a id="this_in_javascript"></a>

**Simply Remember** : The JS `this` keyword refers to the object it belongs to.

## 1) In Object datatype

```javascript
const test = {
  prop : 212,
  func : function () {
    return this.prop;
  }
};

console.log(test.func()); // op = 42
```

## 2) Alone, this refers to the global object

```javascript
i.e console.log(this === window); // true
```

global object

```javascript
e.g this.b = "MDN"
console.log(window.b) // "MDN"
console.log(b) // "MDN"
```

or inside function

```javascript
function f1 () {
  return this;
}
f1() === window; // true
```

if we use strict mode This remain undefined

```javascript
i.e function f2 () {
  "use strict";
  return this;
}
f2() === undefined; // true
```

## 3) Inside, using with call and apply method

i)

```javascript
var obj = { a : 'custom' };
var a = 'Global';
function whatsThis () {
  return this.a; // The value of this dependent on how the function is called.
}
whatsThis(); // 'Global'
-||- whatsThis.call(obj); // 'Custom'
-||- whatsThis.apply(obj); // 'Custom'
```

ii)

```javascript
function add (c, d) {
  return this.a + this.b + c + d;
}
var o = { a : 4, b : 3 };

add.call(o, 5, 7) // 16
add.apply(o, [10, 20]); // 34
```

array of arguments

<br />

# 2. Scope inside JavaScript <a id="scope_inside_javascript"></a>

- JS has two types of scope.
  1) Local Scope
  2) Global Scope

code

```javascript
var a = "a"; // code a can be use here
// code b cannot use here
// code c can be use here. because it not declare with var keyword
function myFunction () {
  var b = "b";
  c = "c";

  // code a can be use here
  // code b can be use here
  // code c can be use here
}
```

<br />

# 3. Call by Value & Reference <a id="call_by_value_and_reference"></a>

## 1) Call by Value

```javascript
function callByValue (varOne) {
  console.log("Inside Call by Value Method");
  varOne = 100;
  console.log("varOne =" + varOne);
}

let varOne = 10;

console.log("Before call by value method");
console.log("varOne =" + varOne);

callByValue(varOne, varTwo)

console.log("After call by value method");
console.log("varOne =" + varOne);
```

o/p:

```text
Before Call by Value method.
varOne = 10
Inside Call by Value method.
varOne = 100
After Call by value method
varOne = 10.
```

## 2) Pass by Reference

```javascript
function turnOn (machine) {
  machine = {
    isOn : true
  };
}
var computer = {
  isOn : false
};
turnOn(computer)
console.log(computer.isOn); // false
```

object : Here computer is owner of this object.

<br />

# 4. Eval() <a id="eval"></a>

- The eval() function evaluates or executes an argument

```javascript
e.g var x = 10;
var y = 20;
var a = eval("x * y") + "<br>";
var b = eval("2 + 2") + "<br>";
var c = eval("x + 17") + "<br>";
var res = a + b + c;
```

o/p:

```text
200
4
27
```

- Never use Eval() to take input or pass the values over server.
- Because client or hacker may input malicious code, Like access the property of object.

<br />

# 5. Closures <a id="closures"></a>

JavaScript has Lexical scoping. Means when when a fn try to operate global member it can access, but any member or fn outside the local fn cannot access the code of that local inner fn. This thing is possible because of closure.

**Simply Remember** :

- school def : Closure is a function having access to the parent scope, even after the parent function has closed.
- tutorials teacher def : Closure is useful in hiding implementation details in javascript. In other words, it can be useful to create private variable or function.

Closures

- JavaScript variable can belong to the local or global scope.
- Global variables can be made local (private) with closures.

Example

```javascript
var add = function () {
  var counter = 0;
}
// Here we try to access local variable to increment value of counter, but we can't
// so here we use closure.

var add = function () { // self-invoking function
  var counter = 0;
  return function () {
    counter += 1;
    return counter;
  }
}

add(); // 1
add(); // 2
add(); // 3
```

The counter is protected by the scope of the anonymous function, and can only be changed using the add.

<br />

# 6. Array <a id="array"></a>

```javascript
var cars = ["Saab", "Volvo", "BMW"];
~~cars[0] =>~~
```

array methods

```javascript
1) cars.join() // saab, volvo, BMW
   cars.join("*") // saab * volvo * BMW
2) cars.toString() // saab,volvo,BMW
3) cars.push("maruti") // to push new element at last
   cars.pop("maruti") // to pop last element
4) cars.unshift("Lemon") // to add new element at beginning
   cars.shift("Lemon") // to remove new element at being beginning
5) cars.length = 3
6) cars.sort() // to sort values as strings.
   cars.reverse() // to reverse the array.
7) var points = [40, 100, 1, 5, 25, 10];
   points.sort(function (a, b) {
     return a - b
   });
```

<br />

# 7. Using Math.max() on an Array <a id="using_math_max_on_an_array"></a>

```javascript
function myArrayMax(arr) {
  return Math.max.apply(null, arr);
}
```

```javascript
Math.max.apply(null, [1, 2, 3]) is equivalent to
Math.max(1, 2, 3).
```

<br />

# 8. Sorting Object Array <a id="sorting_object_array"></a>

```javascript
var cars = [
  { type : "Volvo", year : 2016 },
  { type : "Saab", year : 2001 },
  { type : "BMW", year : 2010 }
];

cars.sort(function (a, b) { return
  a.year - b.year });
```

<br />

# 9. Objects <a id="objects"></a>

```javascript
var person = {
  firstName : "John",
  lastName : "Doe",
  age : 50,
  eyeColor : "blue"
};
```

JS objects are Mutable.

```javascript
var x = person
x.age = 10 // This will change both
           // x.age & person.age.
```

They are addressed by reference, not by value.

## Object accessors

### Getter

```javascript
var person = {
  first : "John",
  last : "Doe",
  language : "en",
  get lang () {
    return this.language;
  }
};
```

### Setter

```javascript
var person = {
  first : "John",
  last : "Doe",
  language : " ",
  set lang (lang) {
    this.language = lang;
  }
};
person.lang = "en";
```

Object.defineProperty() : method can also be used to add Getter and Setters.

```javascript
var obj = { counter : 0 };
1) Object.defineProperty(obj, "reset", {
     get : function () { this.counter = 0; }
   });
2) Object.defineProperty(obj, "increment", {
     get : function () { this.counter++; }
   });
3) Object.defineProperty(obj, "add", { // "subtract" is struck through, "add" is written above it
     set : function (value) { this.counter +=
       value; }
   });
```

```javascript
obj.reset
obj.add = 5
obj.increment;
```

<br />

# 10. JavaScript Constructor <a id="javascript_constructor"></a>

Alternatively, you can create an object with these two steps.

1) Define the object type by writing a constructor function
2) Create an instance of the object with new

Example :-

```javascript
function Person (first, last, age, eyecolor) {
  this.firstName = first;
  this.lastName = last;
  this.age = age;
  this.eyeColor = eyecolor;
  this.name = function () {
    return this.firstName + " " +
      this.lastName;
  };
}

myMother = new Person("Sally", "Rally",
  48, "green");
console.log(myMother.nationality);
```

Remember : you cannot add new property to a constructor function

<br />

# 11. Prototypes <a id="prototypes"></a>

- As we know that in JS object Constructor we cannot add a new property.
- So to add this new property we use concept of prototypes.

## Prototype Inheritance

All JavaScript object inherit properties & methods from a prototype.

e.g

```text
Date objects inherit from Date.prototype
Array objects inherit from Array.prototype
Person object inherit from Person.prototype
```

e.g To add new properties we can use following code.

```javascript
function Person (first, last, age, eyecolor) {
  this.firstName = first;
  this.lastName = last;
  this.age = age;
  this.eyeColor = eyecolor;
}
Person.prototype.nationality = "English";
```

<br />

# 12. Number <a id="number"></a>

```javascript
var x = 100 / "10"; // x will be 10
var x = 100 / "Apple"; // NaN
isNaN(x); // returns true because x is Not a Number.

typeof NaN; // returns "number"
```

* Hexadecimal :

JavaScript interprets numeric constants as hexadecimal if they are preceded by 0x

```javascript
var x = 0xff // x will be 255
```

* By default, JavaScript displays numbers as base 10 decimals

But you can use the toString() method to output numbers from base 2 to base 36

Hexadecimal is base 16. Decimal is base 10
Octal is base 8, Binary is base 2

```javascript
e.g var myNumber = 32;
myNumber.toString(10); // returns 32
myNumber.toString(16); // return 20
myNumber.toString(2); // return 100000
```

Number() Method :- Convert JS variables to numbers.

```javascript
Number(true); // return 1
Number("10"); // return 10
Number("10,33"); // return NaN
Number("10 33"); // return NaN.

parseInt("10") // returns 10
parseInt("10 20 30") // returns 10
parseInt("10 years") // returns 10
parseInt("years 10"); // return NaN.

parseFloat("10") // returns 10
parseFloat("10.33") // returns 10.33.
-||-
```

<br />

# 13. String Methods and Properties <a id="string_methods_and_properties"></a>

```javascript
var str = "Please locate where 'locate' occurs!";
var pos = str.indexOf("locate");
var pos = str.indexOf("locate", 15);
pos = str.search("locate")
// similar to indexOf but not take second argument.
```

<br />

# 14. Boolean <a id="boolean"></a>

~~You can use~~ JS has a Boolean data type.
It can only take the value true or false.

```javascript
Boolean(10 > 9) // return true
or even easier
(10 > 9) // return true

e.g var x = 0;
Boolean(x) // return false
```

<br />

# 15. For loops <a id="for_loops"></a>

```javascript
1) for (i = 0; i < len; i++) {
     // statement syntax
   }

2) var i = 2.
   for (; i < len; i++) {
     text += cars[i] + "<br>";
   }

3) var i = 2
   for (; i < len;) {
     // statement syntax
   }
```

4) The For/In Loop For object.

```javascript
var person = { fname : "John", lname : "Doe",
  age : 25 };
var text = " ";
var x.
for (x in person) {
  text += person[x];
}
```

5) The For/of Loop.

6) while ()

7) do { }
   while (condition);

<br />

# 16. ES6 syntax <a id="es6_syntax"></a>

ES6 syntax introduce following.

1) let, it allows you to declare a variable with block scope.

2) const, similar to let but allow you to declare a constant.

3) Arrow Function, don't need the function keyword, the return keyword, and the curly brackets.

e.g

```javascript
const x = (x, y) => x * y;
```

4) Array.find()

```javascript
var numbers = [4, 9, 16, 25, 29];
var first = numbers.find(myFunction);

function myFunction (value, index, array) {
  return value > 18;
}
```

instead of find we can also use findIndex()

5) isNaN 6) ** Exponentiation Operator.

<br />

# 17. Callback functions <a id="callback_functions"></a>

- Any function that is passed as an argument is called a callback function
- A callback is a function that is to be executed after another function has finished executing - hence the name 'call back'.

Example.

1)

```javascript
const funA = () => {
  console.log("welcome Fun A");
}
const funB = () => {
  console.log("welcome Fun B");
}
funA();
funB();

// o/p : welcome Fun A
//       welcome Fun B.
```

2) But if we change funA code

```javascript
const funA = () => {
  setTimeout(function () {
    console.log('welcome Fun A');
  }, 3000);
}
const funB = () => {
  console.log('welcome Fun B');
}
funA();
funB();
// o/p welcome Fun B
//     welcome Fun A after 3 sec.
```

So to solve this problem Callback function is use.

why callback function

JavaScript is an event driven language. This means that instead of waiting for a response before moving on, JavaScript will keep executing while listening for other events.

Syntax.

```javascript
const perOne = (friend, callfrnd) => {
  console.log('I am busy right Now. I am talking to ${friend}. I will call you back.');
  callfrnd();
}

const perTwo = () => {
  console.log('Hey what's up. I call back you dekhao.')
}
perOne("Thapa", perTwo);
```

<br />

# 18. AJAX <a id="ajax"></a>

AJAX :- Asynchronous javascript and XML

- It is not a programming language
- It is just uses a combination of
  1) A browser built-in XMLHttpRequest
  2) JavaScript & HTML DOM.

1) XMLHttpRequest object can be used to exchange data with a web server behind the scenes.
- So it is possible to update parts of a web page without reloading the whole page.

```javascript
eg var xhttp = new XMLHttpRequest();
xhttp.open("GET", "ajax_info.txt", true);
xhttp.send();
```

<br />

# 19. JSON <a id="json"></a>

JSON :- JavaScript object notation

- The syntax is similar to a JavaScript object syntax.
- Only difference is the key must be is double quotes.

```javascript
eg { "name" : "John" }
```

- we can create a file.json and of MIME type of application/json

## JSON Datatype :-

1) string `{ "name" : "John" }`
2) Number `{ "age" : 30 }`
3) JSON objects.

```json
{
  "employee" : { "name" : "John", "age" : 30,
    "city" : "New York" }
}
```

4) JSON arrays.

```json
{
  "employees" : [ "John", "Ann", "Peter" ]
}
```

5) JSON Booleans `{ "sale" : true }`
6) JSON null `{ "middlename" : null }`

## JSON Parse

```javascript
'{ "name" : "John", "age" : 30, "city" : "New York" }'

var obj = JSON.parse('{ "name" : "John", "age" : 30,
  "city" : "New York" }');
```

## JSON Stringify

```javascript
var obj = { name : "John", age : 30, city :
  "New York" };
var myJSON = JSON.stringify(obj);
```

## JSON object

- They are surrounded by curly braces

create

```javascript
myObj = { "name" : "John", "age" : 30, "car" : null };
| x = myObj.name; // John |
| x = myObj["name"]; // John | accessing |
```

Loop

```javascript
for (x in myObj) {
  d.console.log(x);
}
```

Modify / update.

```javascript
myObj.name = "Sunil"; // or
myObj["name"] = "Sunil";
```

delete

```javascript
~~delete myObj.car myObj.name.~~
delete myObj.name.
```

## Arrays in JSON Objects.

```javascript
myObj = { "name" : "John", "age" : 30,
  "cars" : [ "Ford", "BMW", "Fiat" ] }

x = myObj.cars[0]; // Ford
```

Loop.

```javascript
for (i in myObj.cars) {
  x += myObj.cars[i];
}
```

delete.

```javascript
delete myObj.cars[i];
```

<br />

# 20. JS Errors <a id="js_errors"></a>

```html
<script>
  try {
    adddlert("welcome guest!");
  }
  catch (err) {
    document.getElementById("demo").innerHTML
      = err.message;
  }
  // adddlert is not define.
</script>
```

## Throw statement :- To create a custom error.

```javascript
throw "Too big"; // throw a text
throw 500 // throw a number
```

e.g

```javascript
try {
  if (isNaN(x)) {
    throw "not a number";
  }
  catch (err) {
    console.log("Input is" + err);
  }
}
```

## Error object Properties.

```javascript
err.name
err.message
```

<br />

# 21. Pure Functions <a id="pure_functions"></a>

Pure Functions :- which

- Give always returns the same output for same argument values.
- Produce no side effects (Example it will not change value of global variable)

<br />

# 22. Higher Order Function <a id="higher_order_function"></a>

- A Higher order Function is a function that takes a function as an argument or return a function.

e.g :- Function as a argument

```javascript
document.getElementById("clicker").addEventListener("click", function () {
  alert("you triggered " + this.id);
});
```

e.g Returning Function as result.

```javascript
var attitude = function (argument1, arg2) {
  return function (arg2) {
    return arg2.length;
  };
};
```

<br />

# 23. Math <a id="math"></a>

```javascript
Math.PI // return 3.1415...
.round(x) (4.5) (5) // rounded to the nearest integer
.abs(x) // return positive value
.ceil(x) // rounded up to its nearest integer
.floor(x) // rounded down to its nearest int
.random()
  // random value betn 0 & 1 (concluded)
  // (included)
  // e.g 0.3126655...
```

<br />

# 24. JavaScript Modules <a id="javascript_modules"></a>

Advanced :

JavaScript Modules :-

1) here we use two keywords export & import.

```javascript
1) Export const name = "square";
   or
   Export function draw () {
     console.log("drawing");
   }

2) import { name, draw } from './path/square.js'
```

types

1) export default randomSquare;
   to provide default fn.

```javascript
import $default as randomSquare
from './path/square.js';
```

2) Avoiding naming conflicts

```javascript
export {
  func1 as newfunct1;
  funct2 as newfunct2;
};
import { newfunct1, newfunct2 }
  from './modules/module.js'
```

<br />

# 25. IIFE (Immediately Invoked Function Expression) <a id="iife_immediately_invoked_function_expression"></a>

"It is pronounced like iify."

- It is use to avoid name conflict in Javascript file which are polluting global variable or function.
- fn & variable declare inside IIFE will not pollute global scope.

what is IIFE ?

**Simply Remember** : IIFE is a function expression that automatically invokes after completion of the definition.

Example without declaration

wrap fn within parenthesis

```javascript
1) ( function () {
     // write your js code here
   })();
```

2) call using () immediately

example

```javascript
var userName = "Bill";
(function (name) {
  function display (name) {
    alert("my Script2.js : " + name);
  }
  display(name);
})(userName);
```

<br />

# 26. call(), apply(), Bind() <a id="call_apply_bind"></a>

## i) call()

call() method, you can write a method that can be used on different objects.

example.

```javascript
var person = {
  fullname : function () {
    return this.firstName + " " +
      this.lastName;
  }
}
var person1 = {
  firstName : "John", lastName : "Doe"
}

| person.fullName.call(person1); |
| // will return "John Doe" |
```

example with argument.

```javascript
| person.fullName.call(person1, "Oslo", "Nor"); |
| // will return ~~"Oslo, Nor"~~ |
| "John Doe, Oslo, Norway" |
```

## ii) apply()

apply() is totally similar to call(), difference is it take argument in array format.

```javascript
| person.fullName.apply(person1, ["Oslo",
  "Norway"]); |
// returns John Doe, Oslo, Norway
```

Another example.

```javascript
Math.max.apply(null, [1, 2, 3]);
```

## iii) bind()

bind() :- method creates a new function ~~that~~, when called. and help to bind this key word value on owners values.

Example.

```javascript
const module = {
  x : 42,
  getx : function () {
    return this.x;
  }
}
const unboundGetX = module.getx;
console.log(unboundGetX());
  // output : undefined
const boundGetX = unboundGetX.bind
  (module);
console.log(boundGetX());
  // output : 42.
```

<br />

# 27. map(), filter(), reduce() <a id="map_filter_reduce"></a>

## map()

map() :- creates a new array by performing a function on each array element

```javascript
var num1 = [45, 4, 9, 16, 25]
var num2 = num1.map(myFunction)

function myFunction (value, index, array) {
  return value * 2;
}
```

## filter()

filter() :- create a new array with by applying condition of every element.

```javascript
var num2 = num1.filter(myFunct);
function myFunct (value, index, array) {
  return value > 18;
}
```

## reduce()

```javascript
var sum = num1.reduce(myFunction);
funct myFunction (total, value, index, array) {
  return total + value;
}
```

<br />

# 28. Promise <a id="promise"></a>

Promise object represents a value that may not be available yet, but will be resolved at some point in the future.

**Simply Remember** : The Promise object represents the eventual completion (or failure) of an asynchronous operation and its resulting value.

Syntax with Example

```javascript
let var = new Promise((resolve, reject) => {
  ...
})

or
function func1 () {
  return new Promise (function (resolve, reject) {
    setTimeout (() => {
      const error = true;
      if (!error) {
        resolve ("Success!")
      }, 3000);
    })
  })
}
// callback fn : So the Promise object will be called once the actual data is available.

func1().then(function () {
  console.log("Hurray! Thanks for resolving")
}).catch(function (error) {
  console.log("Harry! Very bad bro! Reason " + error)
})
```

<br />

# 29. Async/await <a id="async_await"></a>

The word "async" before a function means : a function always returns a promise and other values are wrapped in a resolved promise automatically.

```javascript
e.g async function f() {
  return 1; // as return Promise.resolve(1);
}
f().then(alert); // 1
```

Now, The keyword "await" makes JS wait until that promise settles and return its result.

```javascript
async function f() {
  let promise = new Promise ((resolve, reject) => {
    setTimeout (() => resolve ("done!"), 1000)
  });
  let result = await promise; // wait until resolve
  alert (result); // "done!"
}
f();
```

<br />

# 30. Template Literals <a id="template_literals"></a>

They are string literals allowing embedded Expression

1) You can use multi-line string with \n

i.e

```javascript
` string text line 1
  string text line 2 `
```

or

```javascript
` string text 1 \n string text 2 `
```

2) You can use string interpolation.

i.e

```javascript
let a = 5;
let b = 10;
console.log(` fifteen is ${a+b} and
  not ${2 * a + b}. `);
// "fifteen is 15 and
// not 20."
```

3) Raw string

allow you to access the raw strings as they were entered, without processing escape sequences.

```javascript
function tag (strings) {
  console.log (strings.raw[0]);
}
tag `string text line 1 \n string text
  line 2`;

// output : string text line 1 \n string text
//   line 2

or.
let str = String.raw` Hi:\n${2+3}! `;
// "Hi:\n5!"
```

<br />

# 31. Spread Operator <a id="spread_operator"></a>

- Allows an iterable to expand in places where 0+ arguments are expected.

```javascript
syntax var variablename1 = [...value];
e.g
let arr1 = [1, 2, 3];
let arr2 = [4, 5];
arr1 = [...arr1, ...arr2];
console.log (arr1); // [1, 2, 3, 4, 5]
arr1 = [...arr1, 6, 7, 8];
console.log (arr1); // [1, 2, 3, 4, 5, 6, 7, 8]
```

Spread syntax operation in function

```javascript
function sum (x, y, z) {
  return x + y + z;
}
const number = [1, 2, 3];
console.log (sum (...numbers));
// expected output : 6.

console.log (sum.apply (null, numbers))
// expected output : 6.
```

<br />

# 32. Web Worker <a id="web_worker"></a>

**Simply Remember** : Web Worker :- are a simple means for web content to run script in background threads. The worker thread can perform tasks without interfering with the user interface.

create web worker object.

```javascript
// function start workers
w = new Worker ("demo_worker.js");
w.onmessage = function (event) { doc.getElementById ("result") ... }
// innerHTML = event.data
```

terminations.

```javascript
function stopWorker () {
  w.terminate ();
  w = undefined;
}
```

<br />

# 33. Regular Expression <a id="regular_expression"></a>

Regular Expression : RegExp

They are sequence of characters that forms a search pattern.

syntax

```javascript
/pattern/modifiers;
e.g
var patt = /w3schools/i;
// i case-insensitive.
```

* using string search () or replace ()

```javascript
var str = "visit Microsoft!";
var res = str.replace ("Microsoft", "w3schools");
or
var res = str.replace (/microsoft/i, "w3schools");
```

<br />

# 34. The Proxy Object <a id="the_proxy_object"></a>

**Simply Remember** : The proxy object is used to define custom behaviour for fundamental operations (e.g property lookup, assignment, enumeration, function invocation etc.)

```javascript
syntax const p = new Proxy (target, handler)
```

object which the proxy virtualize

Simple example

```javascript
const handler = {
  get : function (obj, prop) {
    return prop in obj ?
      obj[prop] : 37;
  }
};

const p = new Proxy ({}, handler);
p.a = 1;
p.b = undefined;

console.log (p.a, p.b); // 1, undefined
console.log ('c' in p, p.c); // false, 37
```

<br />

# 35. Map Object <a id="map_object"></a>

**Simply Remember** : The Map object holds key-value pairs and remembers the original insertion order of the keys.

- Here any value (both objects and primitive values) may be used as either a key or a value.

syntax :

```javascript
var map1 = new Map ([[1, 2], [2, 3], [4, 5]]);
console.log ("Map1");
console.log (map1);
// o/p :-
// 1 => 2
// 2 => 3
// 4 => 5
```

Properties :- It returns the number of elements

1) map1.size

```javascript
2) map1.set (k, v); // To set key & its value
3) map2.has (k); // key or element to checked
4) map1.get (k); // It returns the value of the corresponding key
5) map4.delete (k); // k - key which is to be deleted from the map
6) map1.clear ();
// Removes all the elements from the Map object
```

<br />

# 36. Sets in JavaScript <a id="sets_in_javascript"></a>

**Simply Remember** : The set object lets you store unique values of any type, whether primitive values or object references.

```javascript
var set1 = new Set (["sumit", "sumit", "anil", "anil", "anish"]);
// o/p :- [sumit, anil, anish]
```

properties.

```javascript
set1.add (50);
```

<br />

# 37. Fetch API <a id="fetch_api"></a>

- It provides a JavaScript Interface for accessing and manipulating parts of the HTTP pipeline, such as requests and responses.
- It ~~best~~ is best alternative that can be to XMLHttpRequest

```javascript
syntax :- let promise = fetch (url, [options])
```

url - the URL to access
options - optional parameters : method, header etc.

Example Uploading JSON data

```javascript
const data = { username : 'example' };
fetch ('http://example.com/profile', {
  method : 'POST', // or 'PUT'
  headers : {
    'Content-Type' : 'application/json',
  },
  body : JSON.stringify (data),
}).then ((response) => response.json())
.then ((data) => {
  console.log ('Success :', data);
}).catch ((error) => {
  console.error ('Error :', error);
});
```

<br />

# 38. JavaScript Libraries <a id="javascript_libraries"></a>

## 1) Lodash :-

- Lodash makes JavaScript easier by taking the hassle out of working with arrays, numbers, objects, strings, etc.

1) Some function

```javascript
_.intersection ([2, 1], [2, 3]); // => [2]
_.union ([2], [1, 2]); // => [2, 1]

var arr = ['apple', 'banana', 'orange']
_.each (arr, function (fruit, index, fruits) {
  console.log ('fruit :' + fruit);
});
```

## 2) RequireJS

RequireJS is a JavaScript library and file loader which manages the dependencies between JavaScript files and in modular programming

- If we are using lots of script tag over here so instead of doing that we could use RequireJS, it will loads multiple script file using one script tag.

## 3) webpack

webpack is a static module bundler for modern JavaScript applications.

- When webpack processes your application, it internally builds a dependency graph, which maps every module your project needs.

## websocket

websocket : WebSocket is bidirectional, a full duplex protocol that is used in the same scenario of client-server communication, unlike HTTP, it starts from ws:// or wss://. It is a stateful protocol, which means the connection both client & server will keep alive until it is terminated by either party (client or server).

## 4) Socket.io

- It enables real-time bidirectional event-based communication.
- It is not a WebSocket implementation. Although socket.io indeed uses web socket as a transport when possible, it adds some metadata to each packet.

## 5) Axios

Axios is a promise based HTTP client for the browser and Node.js. Axios makes it easy to send asynchronous HTTP requests to REST endpoints and perform CRUD operations. It can be used in plain JavaScript or with a library such as Vue or React.

## 6) JSON Server

JSON Server :- is use to create mock rest (fake) json server in a minute.

- It help you to give demo on restful web service that will get you JSON data to work on.

- Restfull Web Services is a stateless client-server architecture where web services are resources and can be identified by their URLs.

<br />

**Ref** :

- geeksforgeeks / js-promise

---
