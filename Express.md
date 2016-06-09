> [**Understanding Express**](http://evanhahn.com/understanding-express/)  
A great introduction to Express.  

Express is a framework on top of Node.js's web server, abstracting away from common lower-level Node tasks. 

```javascript
const express = require('express');
const http = require('http');

const app = express();

// middleware
app.use(function(request, response) {
  response.writeHead(200, { 'Content-Type': 'text/plain' });
  response.end('The world is yours!');
});

app.listen(3000);
```

## Middleware

Middleware are functions that handle requests. These functions get passed to `app.use`. 

`app` is an  express function that runs through all middleware to the end. It handles requests just like Node. 

Each middleware function is just another request handler. 

Middleware can be used for things like serving static files, logging, authentication, gzipping, and much more!

example from Evan Hahn's [Understanding Express](http://evanhahn.com/understanding-express/):  

```javascript
var express = require("express");
var http = require("http");
var app = express();

// Logging middleware
app.use(function(request, response, next) {
  console.log("In comes a " + request.method + " to " + request.url);
  next();
});

// Send "hello world"
app.use(function(request, response) {
  response.writeHead(200, { "Content-Type": "text/plain" });
  response.end("Hello world!\n");
});

http.createServer(app).listen(1337);
```

## Routing

Routing allows specific requests to go to specific handlers.

Here's an example from Evan Hahn's [Understanding Express](http://evanhahn.com/understanding-express/):  

```javascript
var express = require("express");
var http = require("http");
var app = express();

app.all("*", function(request, response, next) {
  response.writeHead(200, { "Content-Type": "text/plain" });
  next();
});

app.get("/", function(request, response) {
  response.end("Welcome to the homepage!");
});

app.get("/about", function(request, response) {
  response.end("Welcome to the about page!");
});

app.get("*", function(request, response) {
  response.end("404!");
});

http.createServer(app).listen(1337);
```