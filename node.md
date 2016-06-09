# Node.js

> [**Awesome Node.JS**](https://github.com/sindresorhus/awesome-nodejs)  
A curated list of delightful Node.js packages and resources.

## Streams

> [**stream-handbook**](https://github.com/substack/stream-handbook)  
How to write Node.js programs with streams

> [**The Basics of Node.js Streams**](http://www.sitepoint.com/basics-node-js-streams/)  
A Sitepoint guide to streams.


## Fixing NPM Permissions

https://docs.npmjs.com/getting-started/fixing-npm-permissions

# Usage

## Process Object

The global `process` object lets you access command-line arguments using the `argv` property.

`process.argv` is an array containing the entire command entered.

`node app.js 42` would be `['node', '/app.js', 42]` in `process.argv`.


## HTTP module
> [**Understanding Express**](http://evanhahn.com/understanding-express/)  
Intro to Node.js and Express

The HTTP module is Node's low-level interface with the HTTP protocol.

> It parses a message into headers and body but it does not parse the actual headers or the body.  



```javascript
var http = require('http');

var server = http.createServer(function(req, res) {

  if (req.url === '/') {
    res.writeHead(200, { 'Content-Type': 'text/html' });
    res.end('<h1>Home Page!</h1>');
  } 
  
  else {
    res.writeHead(404, { 'Content-Type': 'text/plain' });
    res.end('<h1>404! Go home.</h1>')
  }

}
```
