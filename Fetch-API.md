### Fetch API
> [**MDN: Fetch API**](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API#Browser_compatibility)  
The Fetch API provides an interface for fetching resources (including across the network).
  
> [**Fetch Polyfill from GitHub**](https://github.com/github/fetch)  
A polyfill for cross-browser support of the experimental Fetch API

> [**Fetch API used in production at Code School**](https://www.codeschool.com/blog/2015/12/02/how-we-built-code-schools-video-player-with-es2015/)  
Some examples of using the Fetch API from Code School's blog.


**CAUTION**: Fetch is NOT supported by any version of Internet Explorer.  


Fetch takes one mandatory argument which is the path to the resource you want, and then returns a promise that resolves to response. That response could be the data you were requesting, or an error. 

From MDN:
```javascript
function fetch_current_data() {
  // The fetch() API returns a Promise.  This function
  // exposes a similar API, except the fulfillment
  // value of this function's Promise has had more
  // work done on it.
  return fetch("current-data.json").then((response) => {
    if (response.headers.get("content-type") != "application/json") {
      throw new TypeError();
    }
    var j = response.json();
    // maybe do something with j
    return j; // fulfillment value given to user of
              // fetch_current_data().then()
  });
}
```

Since `.then()` returns a promise, `.then()` calls can be chained together. This is an operation called *composition*.

#### Using Fetch

> ##### [MDN: Using Fetch](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch)  
Setting request parameters, and checking on the response.

`Fetch()` can optionally take a second argument--An `init` object.

This object allows you to set a number of different settings.

From MDN:
```javascript
var myHeaders = new Headers();

var myInit = { method: 'GET',
               headers: myHeaders,
               mode: 'cors',
               cache: 'default' };

fetch('flowers.jpg',myInit)
.then(function(response) {
  return response.blob();
})
.then(function(myBlob) {
  var objectURL = URL.createObjectURL(myBlob);
  myImage.src = objectURL;
});
```

It's wise to check the response of the `fetch()` call to handle any errors that occur.

A `fetch()` promise will reject with a `TypeError` if a network error occurs. a `404` code is not a network error, so a `404` will not result in a rejected promise.

To check if a `fetch()` was truly successful, you need to check that the promise resolves, and that the `response.ok` property is true.

From MDN:
```javascript
fetch('flowers.jpg').then(function(response) {
  if(response.ok) {
    response.blob().then(function(myBlob) {
      var objectURL = URL.createObjectURL(myBlob);
      myImage.src = objectURL;
    });
  } else {
    console.log('Network response was not ok.');
  }
})
.catch(function(error) {
  console.log('There has been a problem with your fetch operation: ' + error.message);
});
```