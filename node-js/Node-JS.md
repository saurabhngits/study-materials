<br /> **Table of Contents** :

> *[1. API](#api)* <br />
> *[2. Node.js Introduction](#nodejs_introduction)* <br />
> *[3. Hello world in Node.js](#hello_world_in_nodejs)* <br />
> *[4. Create package](#create_package)* <br />
> *[5. Node JS Modules](#node_js_modules)* <br />
> *[6. Creation of server in Node.js](#creation_of_server_in_nodejs)* <br />
> *[7. Node.js interview question](#nodejs_interview_question)* <br />
> *[8. Express.js](#expressjs)* <br />
> *[9. Event Loop](#event_loop)* <br />
> *[10. Test automation](#test_automation)* <br />
> *[11. Puppeteer](#puppeteer)* <br />
> *[12. Node stream](#node_stream)* <br />
> *[13. ES6](#es6)* <br />
> *[14. Node.js Fundamentals](#nodejs_fundamentals)* <br />
> *[15. Node libraries](#node_libraries)* <br />
> *[16. Axios Tutorial](#axios_tutorial)* <br />
> *[17. Nginx](#nginx)* <br />
> *[18. Restful Web services](#restful_web_services)* <br />
> *[19. Express.js Example and Middleware](#expressjs_example_and_middleware)* <br />
> *[20. Socket.io tutorial](#socketio_tutorial)* <br />
> *[21. oracledb](#oracledb)* <br />
> *[22. Node JS cluster](#node_js_cluster)* <br />
> *[23. Logging](#logging)* <br />
> *[24. OpenSSL](#openssl)* <br />
> *[25. SQL Injection](#sql_injection)* <br />
> *[26. JMeter](#jmeter)* <br />
> *[27. Rabbitmq](#rabbitmq)* <br />
>
> <br />

# 1. API <a id="api"></a>

**Simply Remember** : API's is a software intermediary that allows two applications to talk to each other.

<br />

# 2. Node.js Introduction <a id="nodejs_introduction"></a>

**Simply Remember** : Node.js is a JavaScript runtime built on Chrome's V8 JavaScript engine for executing JavaScript code.

- Node.js is not a language or a framework.
- Written in C++
- Now we can run JavaScript code on the server side.
- Node.js eliminates the waiting, and simply continues with the next request.
- Node.js runs single-threaded, non-blocking, asynchronously programming, which is very memory efficient.
- It create its own server (no need to use WAMP, XAMPP)

![JS engine diagram](./images/js-engine-diagram.png)

# Why Node.js to choose?

* Server-side Development.
- webserver, business logic, database access etc

* Node.js aims to create API's API's

<br />

# 3. Hello world in Node.js <a id="hello_world_in_nodejs"></a>

1. install
2. open cmd and check
   - node -v to get version of Node.js
   - npm -v to get version of node package manager

3. Node REPL (Read-Eval-Print-Loop)

```bash
cmd > node
> 1+1
2
```

Node REPL — where we can test our node's code like console from normal js.

4. press ctrl c two time.

5. How to print Hello-world.

```bash
cmd > node
> "Hello" + "world"
"HelloWorld"
```

<br />

# 4. Create package <a id="create_package"></a>

**Simply Remember** : Create package (A simple folder for storing node.js files)

```bash
cmd > mkdir node basic
cmd > cd node basic
cmd > node basic > npm init   (node package manager initialisation)
ok -> enter
```

- Now this whole process add an package.json file into your file folder.
- This file contain all information inside this package which very much important for exporting your folder.

# creating Node.js file or index.js file for node

1. `cmd > node basic > type NUL > index.js`
   (This create an empty file in package)

2. Open index.js file and write

```javascript
console.log("hello world")
```

3. Execute this file

```bash
cmd > nodebasic > node index
hello world
```

<br />

# 5. Node JS Modules <a id="node_js_modules"></a>

- Consider modules to be the same as JavaScript libraries.
- Node.js has a set of built-in modules which you can use without any further installation.
- So module basically useful to create API's
- This module contain code which we require repeatedly, repeatedly.

**Node Modules & its Types**

1. File-based Modules
2. Core-Modules
3. External Node module

1. File-based Modules.
- Here require() function is use to import module.

2. Core-Modules (built-in Modules)
- Part of core Node.
- Example: path, fs, os, util, http.

3. External Node module.
- Third party module
- Installed using NPM

# How to use file-based module?

Node basic ->

1. square.js

code

```javascript
module.exports.area = (a) => (a*a);
module.exports.perimeter = (a) => (4*a);
```

2. index.js

code

```javascript
const square = require('./square.js');
const calcsquare = (a) => {
  console.log(`the value of a is ${a} & the area is ` + square.area(a));

  console.log(`the value of a is ${a} & the perimeter is ` + square.perimeter(a));
}
calcsquare(5);
```

# How to use core module

Node basic ->

1. coremodule.js

code

```javascript
const path = require('path');
const filename = path.join(__filename);
const basename = path.basename(filename);
const extname = path.extname(basename);
```

(all path related internal)

```javascript
console.log(filename);
console.log(basename);
console.log(extname);
```

2. coremodule.js — filesystem

```javascript
const fs = require('fs');
fs.copyFileSync("fileone.txt", "filetwo.txt");
```

```bash
>> node fsmodule.js
```

# How to use External Node modules?

Node basic ->

1. Before using External Node module we need to install it in package.

```bash
cmd > nodebasic > npm install superheroes
```

— external module

2. Inside Node basic ->
externalmodule.js

code

```javascript
const superheroes = require('superheroes');
console.log(superheroes.random());
```

<br />

# 6. Creation of server in Node.js <a id="creation_of_server_in_nodejs"></a>

```bash
cmd > mkdir nodeserver
```

1. `cmd > type NUL > index.js`

2. code:

```javascript
const http = require('http');
const hostname = "localhost";
const port = 3000;

const server = http.createServer((req, res) => {
  console.log(req.headers);
  res.statusCode = 200;
  res.setHeader('Content-Type', 'text/html');
  req.end('<html><body><h1>Server connection success :)</h1></body></html>');
});

server.listen(port, hostname, () => {
  console.log(`Server running at http://${hostname}:${port}`);
});
```

3. `cmd > npm start.`

4. Then goto browser and type localhost:3000

<br />

# 7. Node.js interview question <a id="nodejs_interview_question"></a>

1. what is Node.js.
- Node.js is a JavaScript runtime built on Chrome's V8 JavaScript engine.
- It uses an event-driven, non-blocking I/O model that makes it lightweight & efficient.

2. Node.js, npm
- Node package manager, is a largest ecosystem of open source libraries in the world.
- NPM is works as an online repository for node.js packages/modules, which are present at nodejs.org.

3. What are the two types of API functions in Node.js?
- Non-blocking functions: Asynchronous
- Blocking function: Synchronous.

4. What is stream & types of streams?
- Streams are a collection of data that might not be available all at once.
- stream provide chunks of data in a continuous manner.
- It is useful to read a large set of data process it.
- There are 4 type of streams:
  1. Readable
  2. Writeable
  3. Transform: Modification
  4. Duplex: Both readable & writable.

5. What is event loop?
- Node.js is single threaded but it supports concurrency using events and callbacks.
- The event loop is a component which check event queue on a periodic basis and pushes the result in execution stack if stack is empty.

6. What is callback hell?
- The asynchronous function requires callbacks as a return parameter.
- When multiple asynchronous fn are chained together then callback hell situation comes up.

7. What is Chaining Process in Node.js?
- It's an approach to connect the output of one stream to the input of another stream, thus creating a chain of multiple stream operations.

8. What are the two arguments that async queue takes?

1. Task &
2. Concurrency value

9. What is Package.json
- It contain all metadata information about Node.js project or application.
- This file should be present in the root directory of every Node.js
- It looks every feature as a separate component.

10. What are Globals in Node.js
- Three keywords in Node.js constitute as globals.
  1. Global: Act as a container for all other objects.
  2. Process
  3. Callbacks
  4. Buffer

<br />

# 8. Express.js <a id="expressjs"></a>

**Simply Remember** : Express.js is a Node.js web application server framework, designed for building single-page, multi & hybrid web applications.

- Several popular Node.js frameworks are built on Ex. Nest.js, Feathers etc.

# How to install

```bash
npm install express
```

# Creating our own server (express.js)

```javascript
const express = require('express');
const app = express();
app.listen(3000, function(req, res) {
  console.log("server is running at port no. 3000");
});
```

(creating routing)

# installing nodemon

1. install -g nodemon
2. cmd > node express.js

# routing a file

```javascript
app.get("/calculator", function(req, res) {
  res.sendFile(__dirname + "/index.html");
});
```

# How to use body parser

```javascript
const bodyParser = require("body-parser");
app.use(bodyParser.urlencoded({
  extended: true
}));
app.use(bodyParser.urlencoded({
  extended: true
}));
```

# Post

```javascript
app.post("/calculator", function(req, res) {
  res.sendFile(__dirname + "[unclear]");
  let sum = n1 + n2;
  let n1 = Number(req.body.n1);
  let n2 = Number(req.body.n2);
  let sum = n1 + n2;
});
```

# Express.js

1. Express.js is a web application framework for Node.js.
- It provides various features that make web application development fast and easy.

2. Features of Express.js
- It is a light-weight framework.
- It is server side web & mobile application framework.
- It is written in JavaScript language.
- It support MVC pattern.
- It's cross platform so it's not limited to one os.

3. Express Generator?
- It is used to quick start and develops Express.js applications very easily.
- We need to install it manually.
- It is also a Node.js module.

4. Explain Middleware in Express JS?
- A function that is invoked by the Express routing layer before the final request handler.
- An Express application can use the following types of middleware:

1. Application-level middleware: app.use()
2. Router-level middleware: express.Router()
3. Error-handling

5. Explain Database Integration in Express.js?
- Adding the capability to connect databases to Express apps is just a matter of loading an appropriate Node.js driver for the database in your app.
- Express.js supports many RDBMS & NoSQL Database like.

<br />

# 9. Event Loop <a id="event_loop"></a>

# How JavaScript works?

![How JavaScript works](./images/how-javascript-works.png)

# The Chrome v8 engine

- It is written in C++ for multi-threaded programs.
- It works on two threads into
  1. Full-codegen: which convert Machine code also known as Just-in-time compiler.
  2. Crankshaft: It work simultaneously with full-codegen for the compilation of hot-segment such as for loops and create highly optimized machine code.

# Event loop:

As we know that as it is a single-threaded language, so, it support concurrency operations.

Let us take look at Memory Organization in JS.

- JS has heap & call stack.

heap: here random memory allocation happen.
call stack: region to allocate memory in the form of stacks to manage the functions.

![Memory organization heap and stack](./images/memory-organization-heap-stack.png)

How JS call stack is working.

![JS call stack](./images/js-call-stack.png)

# Understanding web API's

- Browser can perform multiple thread using web API's

# Then How Event loop work.

![Event loop diagram](./images/event-loop-diagram.png)

Keep continuously check the eve callstack if callstack is empty then it check event queue for any function fn, executes and put into callstack.

<br />

# 10. Test automation <a id="test_automation"></a>

# REST code for node

# Test automation (work of)

1. What mocha?
- Mocha is simple and easy to use test framework. It runs on Node.js and allows you to develop test cases for your program and execute them in serial with proper reporting.

```bash
npm install -g mocha --save-dev
```

2. What is supertest?
- Supertest is library written to test HTTP calls in node.js (Get, post, put, etc).

```bash
npm install supertest --save-dev
```

here there is no need to install mocha, it comes with supertest.

# Understanding program

```javascript
describe() -> Here 1st argument specify the endpoint name and 2nd to write the test case.
describe() is for grouping the test cases while it() is used to write the real test cases.

it() -> Here 1st argument specify / give description of what we are going to test.
```

~~const request = require('supertest');~~

request(app) or supertest(app)

- request() / supertest() : request needs the HTTP server so we pass our express app reference.
- Then in get() we specify the route endpoint.

Here we are in the app so can omit http://localhost:3000/post

* set() we set the HTTP header attributes.
* expect() we check for the return values including header values and body values.

```javascript
expect('Content-Type', 'json')
```

header, value

end

* done(): end the test by calling done our callback function.

Mocha will throw an error if done() is called multiple times. e.g. if ('function(done)')

```javascript
setImmediate(done)
setImmediate(done);
```

two ways for done:

```javascript
describe('...', function() {  // callback fn.
  it('...', function(done) {

    expect(200, done);
  });
});
```

```javascript
describe('...', function() {
  it('...', function(done) {

    expect(200)
    .end(function(err, res) {
      if (err)
        done err;
      done();
    });
  });
});
```

# Chai: is the library with many assertions. It allows to use a lot of different assertion: assert, should, expect
-> node.js built in assert.

# Assertion

- Assertion is an expression which helps system (mocha) to know code under test failed.
- Assert's job is to just throw an error when things are not correct or right.
- Assert tests the expression and it does nothing, expression passes but throws an exception in case of failure to tell the test framework about !!
- we can just throw an exception to fail the test as well.

![Mocha test directory](./images/mocha-test-directory.png)

- Mocha automatically looks for tests inside the test directory of your project. So, we should create this directory in our project root.
- Mocha does not discriminate whatever assertion library we choose to use.
- If we are using Mocha in Node.js only we can use built-in assert module as assertion library.
- However, we can use other assertion libraries like chai, expect.js and should.js

Why Chai?

-> Actually mocha provide the environment for making our test, But we need to test our API and our API using http calls like GET, PUT, DELETE, POST, etc, So, we need a assertion library to fix this challenge.
Chai helps us to determine the output of this test case.
-> Chai provide the various interface: "should", "expect", "assert".

<br />

# 11. Puppeteer <a id="puppeteer"></a>

# What is a puppeteer?

- A puppeteer is a person who manipulates an inanimate object the might be physical like a human, animal or mythical creature, an another object to create the illusion that the puppet is "alive".
- Similarly Google Puppeteer, the same concept, Google Chrome is the puppet that we will manipulate to do some tasks on web.

- Google puppeteer is useful for:

1. Scraping content from website and web applications.
2. Automate tasks on web pages or form submits.
3. Web & UI testing: automated tests, browser features tests.
4. Taking screenshots & exporting web pages as PDF.
5. Rendering website with a look-like Googlebot-URLs for SEO.
   web rendering service: It is use crawl & render website and then quality index and suggest them as results for users.
6. Auditing web performance stuff with Headless Chrome and debugging issues.
   without GUI
   That executed only through command line or network commands.

![Puppeteer API architecture](./images/puppeteer-api-architecture.png)

# Installation

```bash
npm i puppeteer

npm i puppeteer-core // it doesn't download Chromium by default
```

- lightweight version of Puppeteer for launching an existing browser installation or for connecting to a remote one.
- It is a library that interacts with any browser that's based on DevTools protocol, without actually installing Chromium.

<br />

# 12. Node stream <a id="node_stream"></a>

# Node-stream

# What are streams?

- Streams are way to handle reading/writing files, n/w communications, or any kind of end-to-end information exchange in an efficient way.
- Instead of a program reading a file into memory all at once like in the traditional way, streams read chunks of data piece by piece, processing its content without keeping it all in memory.

# There are 4 types of streams in Node.js

1. Writable: streams to which we can write data. For example, fs.createWriteStream().

2. Readable: streams from which data can be read. For example, fs.createReadStream().

3. Duplex: streams that are both Readable & Writable. For example, net.Socket.

4. Transform: streams that can modify or transform the data, such as write compressed data and read decompressed data to and from a file.

Piping the streams: Piping is a mechanism where we provide the output of one stream as the input to stream.

# Reading Readable stream:-

```javascript
var fs = require('fs');
var readableStream = fs.createReadStream('file.txt');

readableStream.setEncoding('utf8');
// By default, the data you read from a stream is a Buffer object.
// So here the data is interpreted as 'utf8' and passed to your callback as String.

readableStream.on('end', function() {
  console.log(data);
});
```

Chaining: You should also note that pipe() returns the destination stream, so, you can easily utilize this to chain multiple streams together.

- To archive and to decompress any file, the easiest and cleanest way is to use piping.

# To zip:

```javascript
const { pipeline } = require('stream');
const fs = require('fs');
const zlib = require('zlib');

pipeline(
  fs.createReadStream('data.txt'),
  zlib.createGzip(),
  fs.createWriteStream('data.txt.gz'),
  (err) => {

  }
);
```

# To Unzip:

```javascript
var fs = require('fs');
var zlib = require('zlib');
fs.createReadStream('data [unclear].txt.gz')
  .pipe(zlib.createGunzip())
  .pipe(fs.createWriteStream('output.txt'));
```

<br />

# 13. ES6 <a id="es6"></a>

# Basic

# ES6 in Remaining

* Object destruction (simply means unpacking)

```javascript
const college = {
  name: 'DIU',
  established: '1961',
  isPrivate: false
};

let { name, established, isPrivate } = college

college.name; // DIU
console.log(established); // 1961
log(isPrivate); // false.
```

* Array Destruction

```javascript
const arr = ['lion', 'mess', 'barcelona'];

let [value1, value2, value3] = arr
console.log(value1)
```

* Default Parameter

```javascript
function func(a, b=1) {
  return a+b;
}

console.log(func(2,1)); // 3
console.log(func(2)); // 3
```

* Rest parameters : The rest parameter syntax allows us to represent an indefinite number of arguments as an array

eg // Normal

```javascript
function func(a,b) {
  return a+b;
}

console.log(func(1,2)); // 3
console.log(func(1,2,3,4,5)); // 3
```

eg // ES6

```javascript
function func(...input) {
  let sum = 0;
  for (let i of input) {
    sum += i;
  }
  return sum;
}
console.log(func(1,2)); // 3
console.log(func(1,2,3)); // 6
console.log(func(1,2,3,4,5)); // 15
```

~~printString("A", "func")~~
~~console.log()~~

```javascript
printString(string, func) {

  console.log(string)
  func();
}

func() {
  console.log("factorial");
}
```

As printString("A", fact)

async / await

```javascript
var data = async function func() {
  let promise;
  console.log(promise) // undefined.

  promise = new Promise((resolve, reject) => {
    setTimeout(() => resolve("done"), 5000);
  });

  console.log(await promise) // "done"

  let msg = await promise;
  console.log(msg) // "done"

  promise
    .then(function(msg) { console.log(msg) })
    .catch(function(err) { console.log(err) })
}
data();
```

Async => means that a promise will be returned, and if a promise is not returned, it automatically wraps it in a resolved promise with its value.

e.g Promise { "done" }?
or
Promise { <pending> }?

Await :-

=> await "k" is used to wait for the promise
=> It could be used within the async block only.
=> It makes the code wait until the promise returns a result.
=> It only makes the async block wait.

ES6 Introduction

① Template literals

eg: let wt = "Apple";
    let co = "ball";

```javascript
const words = `${wt}, ${co}`; , z: ${wt}
```

or 2 perform operation

```javascript
let num1 = "7";
let num2 = 8;

const total = `${num1 + num2}`;
```

or 3 multiline string

```javascript
let example = `
  1
  2
  3
  4
`
console.log(example)
1
2
3
4
```

② Destructuring object

```javascript
const object_info = {
  name: 'Saurabh',
  phone: 9545632500,
  city: 'MSP',
  code: 401209
};
```

```javascript
const { name, city } = object_info;
or
const { name: n, city: c } = object_info;
```

③ Destructuring Array :-

```javascript
let [firstName, middle, last] = ['Saurabh', 'Sunil', 'Khaire']
```

Overriding value

```javascript
first = "sumit"
console.log(first) // sumit
```

④ Object Literal :-

```javascript
function addMaker(city, state) {
  const newAdd = { city, state }
  console.log(newAdd)
}
addMaker('Jay', 'Santosh Bhavan');
```

o/p

```javascript
{ city: 'Jay', 'state': 'Santosh Bhavan' }
```

5.2 //

```javascript
function addMaker(address) {
  const { city, state } = address;

  const newAddress = {
    city,
    state,
    country: 'United States'
  };
  console.log(newAddress)
}
addMaker({ city: 'Jay', state: 'MSP' })
```

o/p

```javascript
{ city: 'Jay', state: 'MSP', country: 'United States' }
```

6) For of loop

```javascript
for (const arr_element of array) {
  console.log(arr_element)
}
```

6) Spread operator :-

```javascript
let example = [1, 2, 3, 4, 5, 6];
let example2 = [...example]

console.log(example2) // [1, 2, 3, 4, 5, 6]
```

<br />

# 14. Node.js Fundamentals <a id="nodejs_fundamentals"></a>

① V8 is the JavaScript engine inside of node.js that parses and runs your JavaScript. The same V8 engine is used inside of Chrome to run javascript in the Chrome browser.

- Google open-sourced the V8 engine and the builders of node.js used it to run JavaScript in node.js.

Can Node.js work without V8?

No. The current node.js binary cannot work without V8. It would have no JavaScript engine and thus no ability to run code which would obviously render it non-functional.

② NPM CLI : npm is the world's largest software library (Registry)

- npm is also a software Package Manager and Installer.

```bash
> npm install <package>
```

All npm packages are defined in files called package.json.

④ Software Package Manager

- The name npm
- All npm packages are defined in files called package.json.
- Using package.json you can manage dependencies and write scripts. It has all the meta data about the project.

Creating package.json :-

```bash
npm init.
```

or

```bash
npm init -y
```

For quick creation of package.json file

⑤ Module in Node.js :-

⑥ Advanced.

- MomentJS. it allows your Node.js application to utilize dates and times in different formats and use cases.

<br />

# 15. Node libraries <a id="node_libraries"></a>

① Underscore lodash : It is a utility module that defines a set of methods that perform common, often re-used functions.

Some important methods

```javascript
var arr = ['apple', 'banana', 'strawberry', 'banana', 'orange']
```

①

```javascript
var arr = _.concat(arr, 2, [3], [[4]]);
console.log(arr);
// op: ["apple", "banana", "strawberry", "banana", "orange", 2, 3, Array(1)]
```

②

```javascript
_.uniq([2, 1, 2]);
// => [2, 1]
```

③

```javascript
var arr = ['apple', 'banana', 'strawberry', 'banana', 'orange']
_.each(arr, function(fruit, index, fruits) {
  console.log('fruit' + fruit);
});
```

<br />

# 16. Axios Tutorial <a id="axios_tutorial"></a>

⑦ Axios Tutorial

- Axios is a promise-based HTTP client that is works both in the browser and in a Node.js environment.
- It provides a single API for dealing with XMLHttpRequests and node's http interface
- similar Technologies are libraries are (request.js and axios) but not they not work on Browser

How to use :-

```javascript
const axios = require("axios")
axios.get("https://jsonplaceholder.typicode.com/todos")
  .then(function(response) {
    // handle success
    // console.log(response)
  })
  .catch(function(error) {
    console.log(error);
  })
  .then(function() {
    // always executed
  });
```

```javascript
axios.post("url", {
  someData: '1',
  otherData: "random_string",
  completed: true
})
```

<br />

# 17. Nginx <a id="nginx"></a>

**Simply Remember** : Nginx is a open source server software

- It provides HTTP server capabilities, It is a web server for reverse proxying, caching and load balancing.

① Reverse proxying : A proxy server is a intermediary server that forwards for content from multiple clients to different servers across the internet.

- A reverse proxy server is a type of proxy server that typically sits behind the firewall in a private network and directs client requests to the appropriate backend server.

② Load balancing refers to when a server efficiently distributing incoming net work traffic across a group of backend servers, also known as a server farm or server pool.

③ Fault tolerance: is the property that enables a system to continue operating properly

① start nginx.

in the event of the failure of some of its components.

- As we know that in nginx all is inside configuration file so following is Starting, Stopping and Reloading Configuration.

-> To start nginx, run the executable file or use cmd:

```bash
nginx.exe or start nginx.
```

-> Syntax : nginx -s signal.

  signals i) stop - fast shutdown
          ii) quit - graceful shutdown
          iii) reload - reloading the conf file
          iv) reopen repo
          iv) reopen - reopening the log file

* Configuration files structure

-> nginx consists of modules which are controlled by directives specified in the configuration file.

![Nginx directives](./images/nginx-directives.png)

-> If block directive can have directives inside it then it is called context. (Eg : events, http server and location.

-> Directive placed in the configuration file outside of any context are content are considered to be in the main context. The event & http directive are more main context, server in http context one location in served

<br />

# 18. Restful Web services <a id="restful_web_services"></a>

# Restful

# Restful Web services

- Rest stands for Representational State Transfer.
- Rest is web stds based architecture and uses HTTP protocol.
- Following four HTTP method.
  ① GET - Read only access.
  ② PUT - Create a new resource.
  ③ DELETE - to remove
  ④ POST - Update a existing sen resource

Express.js :- For documentation Refer
expressjs.com/en/4x/api.html

<br />

# 19. Express.js Example and Middleware <a id="expressjs_example_and_middleware"></a>

Example of Express.js

```javascript
const express = require('express');
const app = express();
app.get('/', (req, res) => {
  res.send("Hello World");
});
app.get('/api/courses', (req, res) => {
  res.send([1, 2, 3]);
});
const port = process.env.PORT || 3000;
app.listen(port, () => console.log(`Listening on port ${port}...`));

app.get('/api/posts/:year', (req, res) => {
  res.send(req.params.id)
});
or
app.get('/api/posts/:year/:month', (req, res) => {
});
```

middleware :- There are different types of functions that are invoked before the final request handler.

- As the name specified, Middleware appears in the middle betn an initial request and final intended route.
- Middleware in Express.js usually have 3 std params req, res and next.
- Here next function if there is one middleware call next middleware function if there is one.
- You must call next() or the request will just hang and eventually timeout.

Body Parser :- It is used to parse the data differently depending on the type

① bodyParser.json(options)

- Returns middleware that only parses json and only looks at requests where the content-type header matches the type option.

② bodyParser.raw(options)

- Returns middleware that parses all bodies as a Buffer and only looks at requests where the content-type header matches the type option.

- bodyParser.text([options])
  - Returns middleware that parses all bodies as a string

- bodyParser.urlencoded([options])
  - Returns middleware that only parses urlencoded body (e.g HTML)
  - This parses accepts only UTF-8 encoding.
  - This object will contain key-value pairs where the value can be a string or array (when extended is false), or any type (when extended is true).

<br />

# 20. Socket.io tutorial <a id="socketio_tutorial"></a>

# Socket.io tutorial.

- It enables real-time bidirectional event-based communication.
- Socket.io is built on top of the WebSockets API and Node.js

importing socket.io

```javascript
var http = require('http').Server(app);
var       or
var http = require('http');
var server = http.server(app);
```

```javascript
var io = require('socket.io')(http);
        or
var socketIo = require('socket.io');
var io = socketIo(http);
```

// socket.emit.

- Socket.io provides us the ability to create custom event. You can create and fire custom events using the socket.emit function

- Socket.io allows you to "namespace" your socket, which essentially means assigning different endpoints or path.
- It provide separation betn communication channels.
- Have multiple namespace actually share the same WebSockets connection
- Types
  ① Default Namespaces :
  - The root namespace '/' is the default namespace. All connections to the server using native socket-object client side are made to the default namespace. For example:

```javascript
var socket = io();
```

code:

```javascript
io.on('connection', function(socket) {
  console.log('A user connected')
  socket.on('disconnect', function() {
    console.log('A user disconnected');
  });
});
```

② Custom Namespaces

- we can call the 'of' function on the server side.

e.g.

```javascript
var nsp = io.of('/my-namespace');
nsp.on('connection', function(socket) {
  console.log('someone connected');
  nsp.emit('hi', 'Hello everyone!');
});
```

* Rooms :-

- within each namespace, you can also define arbitrary channels or random that sockets can join and leave.
- Rooms are subchannels of the namespaces.
- Rooms are purely a server-side construct & the client knows nothing about them.

Joining : You can call join to subscribe the socket to a given channel.

```javascript
io.on('connection', function(socket) {
  socket.join('some room');
});
```

And then simply use to or in when broadcasting or emitting.

```javascript
io.to('some room').emit('some event');
```

<br />

# 21. oracledb <a id="oracledb"></a>

# oracledb :-

- The node-oracledb add-on for Node.js powers high performance Oracle Database applications.
- Node-oracledb runs in Node.js typically as a mid-tier application server or service.
- Node-oracledb applications will not run directly in a browser.

Starting with oracledb

① install oracledb

```bash
> npm install oracledb
```

② Locate your oracle Database username & password

i) open Oracle's SQL Developer
ii) click on new connection button & enter following info.

| Field | Value |
| --- | --- |
| user | kv_oracle |
| password | kv_oracle |
| connection name | demo1 |
| Hostname | 142.168.1.84 |
| Port | 1521 |
| SID | Oracle. |

iii) opened "demo1" tree -> right click on other user -> click on create user and enter following data

| Field | Value |
| --- | --- |
| username | developer. |
| new pass | dev123 |
| re pass | dev123 |
| default tablespace | USERS |
| temp tablespace | TEMP |

③ Oracledb class

- The Oracledb object is the factory class for Pool and connection objects
- The Oracledb object is instantiated by loading node-oracledb

```javascript
const oracledb = require("oracledb");
```

3.1 Oracledb constants

① outFormat

i.e
oracledb.OUT_FORMAT_ARRAY : To fetch each row as array of column values

oracledb.OUT_FORMAT_OBJECT : To Fetch row as an object

e.g

```javascript
oracledb.outFormat = oracledb.OUT_FORMAT_OBJECT;
```

3.2 Oracledb properties

① autoCommit

i.e

```javascript
oracledb.autoCommit = false; (default value)
```

If this property is true, then the transaction in current connection is automatically committed at the end of statement execution.

3.2 Oracledb poolMax.

Understanding connection pooling in Oracle.

- To avoid heavy sessions i.e login & logout operation to the database, we use connection pool.
- connection pool contain 'n' number of connection between application and database.
- It has following property. i.e oracle Min, Max, Timeout

- 3.3.1. oracledb.createPool()
- This method creates a pool of connections with the specified username, password and connection string.
- A pool is typically created once during application initialization.

3.2. oracledb.poolMax.

- The maximum number of connections to which a connection pool can grow.
- The default value is 4.

3.2.11 oracledb.maxRows

- The maximum number of rows that are fetched by a query with connection.execute().
- Rows beyond this limit are not fetch from the database. A value of 0 means there is no limit.
- The default value is 0, meaning unlimited.

```javascript
const oracledb = require('oracledb');
oracledb.maxRows = 0;
```

3.2.7 oracledb.fetchArraySize

- This property sets the size of an internal buffer used for fetching query rows from Oracle Database.
- Changing it may affect query performance but does not affect how many rows are returned to the application

```javascript
oracledb.fetchArraySize = 100;
```

3.2.9 oracledb.fetchAsString

process fetchAsString

- The fetchAsString property helps avoid situations where using JavaScript types can lead to numeric precision loss, or where date conversion is unwanted.

```javascript
e.g oracledb.fetchAsString = [oracledb.DATE, oracledb.NUMBER];
```

<br />

# 22. Node JS cluster <a id="node_js_cluster"></a>

* Node JS cluster

- Node.js programs, by default run in single thread mode. This means that by default, your Node.js code is running on a single core of your processor.
- I believe every computing machine nowadays comes up with multi-core processor. If you should take advantage of them.
- So to utilize all the cores of your machine we use cluster Module.

What is clustering?

- Clustering in Node.js allows you to create separate processes which can share same server port. For example, if we run one HTTP server on port 3000, it is one server running on a single thread or a single core of the processor.
- But I want to take advantage of all core available on my machine. So I will cluster my application & run them on all core.

cluster Properties and methods

| Property / method | Description |
| --- | --- |
| ① disconnect() | Disconnects all workers |
| ② emitted After Disconnect | Returns true if a worker was emitted after disconnect, or the kill mtd. |
| ③ fork() | Creates a new worker, from a master. |
| id | A unique id for a worker. |
| isConnected | Returns true if the worker is connected to its master, otherwise false. |
| isDead | Returns true if the worker's process is dead, otherwise false. |
| isMaster | Return true if the current process is master, otherwise false |
| isWorker | Return true if the current process is worker, otherwise false |
| kill() | kills the current worker |

<br />

# 23. Logging <a id="logging"></a>

# Logging :- log are simple way of persisting data about your application. So you can view this data for analysis later.

- Reasons for logging include debugging, keeping track of users and resource usage, and reporting application state.
- Simplest form of logging involves simply using console.log

- Custom logging + Creating our own logger using libraries like Winston or log4js

code

```javascript
const winston = require('winston');
const logger = winston.createLogger({
});
```

# Winston :-

- It is designed to be a simple and universal logging library with support for multiple transports.
- A transport is essentially a storage device for your logs. Each winston logger can have multiple transports configured at different levels.

- There are several core transport include in winston

① Built-in Transport

. console,

```javascript
logger.add(new winston.transports.Console(options));
```

. File Transport.

```javascript
logger.add(new winston.transports.File(options));
```

. Http Transport : The http transport is a generic way to log, query, and stream logs from an arbitrary HTTP endpoint, preferably winston. It takes options that are passed to the node.js http or https request.

- Logging levels
- Logging levels in winston conform to the severity ordering specified by RFC5424.

Each level is given a specific integer priority

| according to RFC5424 | according to npm |
| --- | --- |
| emerg: 0 | error: 0 |
| alert: 1 | warn: 1 |
| crit: 2 | info: 2 |
| error: 3 | http: 3 |
| warning: 4 | verbose: 4 |
| notice: 5 | debug: 5 |
| info: 6 | silly: 6 |
| debug: 7 | ? |

<br />

# 24. OpenSSL <a id="openssl"></a>

# OpenSSL

- download and install openssl tool (Binary file) from internet.
- extract to your 'c:' folder.

① create folder openssl.
② Extract openssl zip file.
③ Copy cert.pem, openssl.cnf, openssl and move inside openssl from bin.
④ set env path in system environmental variable.

to run our project we have use

https://localhost/upstream_name/

to create a certificate

```bash
> openssl req -x509 -nodes -newkey rsa:2048 -keyout srk.key -out srk.crt -days 365.
```

Open your Then copy yourname.crt & yourname.key file to your nginx conf folder.

and edit nginx.conf file as follow.

① create a upstream

and inside http -> server. edit.

```nginx
listen 443 ssl; # listen 80;
ssl_certificate yourname.crt
c:\nginx\un_name.crt
ssl_certificate_key
c:\nginx\un_name.key
```

- add location

Openssl :- The term HTTPS which validates that a website is safe and secure.

- terminology

① SSL : Secure Socket Layer, a cryptographic protocol that enables secure communications over the Internet.

for HTTP we use port 80.
& HTTPS we use port 443.

TLS : Transport Layer Security, actually is the successor to SSL protocol

HTTPS : combination of the Hypertext Transfer Protocol (HTTP) with the SSL/TLS.

The TLS/SSL is a public/private key infrastructure (PKI). Certificates are public keys that correspond to a private key, and that are digitally signed either by a Certificate Authority or by the owner of the private key (such certificates are referred to as "self-signed").

① Generating self signed certificate.

```bash
openssl req -x509 -nodes -newkey rsa:2048 -keyout srk.key -out srk.crt -days 365.
```

req : certificate request & certificate generating utility.

-x509 : This is typically used to generate a text certificate or a self signed root CA.

* Generate rsa public & private key

Does ~~[unclear]~~ GitLab.com/frameworks & tools / antencrypt

-newkey arg

+ The argument takes one of several form: rsa:nbits, where nbits is the no. of bits generate an RSA key nbits in size.

-keyout filename : Gives the filename to write the newly created private key to.
e.g -keyout srk.key

-out filename : This specifies the output filename to write to or std output by default.

-days n

+ n by default = 30
+ specifying the number of days to certify the certificate.

-nodes if this option is specified then if a private key is created it will not be encrypted

<br />

# 25. SQL Injection <a id="sql_injection"></a>

# SQL Injection

- SQL injection is a code injection technique that might destroy your database.
- SQL injection is the placement of malicious code in SQL stmt, via web page input
- SQL injection usually occurs when you ask a user for input, like their username/userid, and instead of a name/id, the user gives you an SQL statement that you will unknowingly run on your database.

e.g.

①

```sql
select * from user where UserId = UserId;
```

variable

② userId = 105; Drop table Supplier

so it will execute like

```sql
select * from user where UserId = 105; Drop table Supplier;
```

* How do I fix SQL injection?

using Placeholders : you can map values in the array to placeholders (the question marks) in the same order as they are passed.

```javascript
connection.query("select * from bank_account where dob = ? And bank_account = ?", [
  req.body.dob,
  req.body.account_number
], function(error, result) {});
```

Named Placeholder.

```javascript
connection.execute("select * from bank_account where dob = :dob and bank_account = :account_number", {
  account_number: req.body.account_number
}, function(error, result) {});
```

<br />

# 26. JMeter <a id="jmeter"></a>

# JMeter

- The Apache JMeter is pure Java open source software. ~~which~~
- You can use JMeter to analyze and measure the performance of web application or a variety of services.
- Performance Testing means testing a web application against heavy load, multiple and concurrent user traffic.
- JMeter that will simulate real user behaviours and performance/load test your site.

How does JMeter works

![How JMeter works](./images/jmeter-how-it-works.png)

- Install Java -> set Environment variable -> install Apache JMeter -> bin -> jmeter.bat (click) -> After few second Jmeter GUI appear

steps to use Jmeter

1) Add Thread Group.

- start JMeter
- select Test Plan on the tree
- Add Thread Group
  -> Add -> Thread (Users) -> Thread Group.

* In the thread group control panel, enter following thread properties

```text
No. of thread (users) : 100
Ramp-up Period (in sec) : 100
Loop Count : 10
```

* Here No. of threads : simulates 100 concurrent users connecting to the target website.
No. of Loop count : simulates one user connecting to target website 10 times.
Ramp-up Period : tells JMeter how long to delay before starting the next users.

2) Adding Jmeter elements.

- HTTP request Default
  ① Add config Element -> HTTP Request Defaults
  ② Edit.

```text
server name : www.google.com
port no : 80
```

- HTTP Cookie Manager
Thread -> Add -> config Element -> HTTP Cookie Manager.

- HTTP request.
Thread Group -> Add -> sampler -> Http request.

edit [path : /] "path that you want to browse"
table test.

3) Adding graph result or test result (Listener)

- Add -> Listener -> Graph Results.
- and save.

4) Run test and get the test result.
Press the Run Ctrl+R

<br />

# 27. Rabbitmq <a id="rabbitmq"></a>

# Rabbitmq : To install refer website:
codeHotfound.com

to start rabbitmq-server
stop rabbitmq stop.

* Generate rsa public & pri

**Ref** :

- guru99
- hacknoon.com
- codeburst.io
- medium.com / test case in node app using mocha
- nodesource.com
- guru99
- codeforgeek.com/cluster-node-js-performance/
- expressjs.com/en/4x/api.html
- guru99.com
- codeHotfound.com
- GitLab.com/frameworks & tools / antencrypt

---
