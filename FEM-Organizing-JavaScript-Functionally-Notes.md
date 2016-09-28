My notes from Kyle Simpson's Organizing JavaScript Functionally course on Front End Masters. Errors and omissions are my own. All insights are from Kyle Simpson.

<!-- MarkdownTOC depth="5" -->

- [Organizing JavaScript Functionally](#organizing-javascript-functionally)
    - [Closure](#closure)
    - [Module Design](#module-design)
  - [Returning Objects FTW](#returning-objects-ftw)
      - [Aside: Unit Testing](#aside-unit-testing)
  - [Public Vs. Private](#public-vs-private)
  - [Callbacks](#callbacks)
    - [Task 1](#task-1)
      - [`rel`](#rel)
      - [Let's attach the click handlers](#lets-attach-the-click-handlers)
      - [AJAX](#ajax)
  - [Task 2](#task-2)
  - [Task 3](#task-3)
      - [Q&A](#qa)
      - [Step 3 of Task 3](#step-3-of-task-3)
      - [Way more important than the syntax of this, is the concept.](#way-more-important-than-the-syntax-of-this-is-the-concept)
    - ["Does it make sense for this piece of code to go here?"](#does-it-make-sense-for-this-piece-of-code-to-go-here)
    - [app.js](#appjs)
- [Task 4 -- Event Emmiters](#task-4----event-emmiters)
      - [Now, these two modules are testable](#now-these-two-modules-are-testable)
  - [Initializing Modules](#initializing-modules)
    - [Another example with event emitters](#another-example-with-event-emitters)
  - [Q&A](#qa-1)

<!-- /MarkdownTOC -->


# Organizing JavaScript Functionally

> No amount of learning the theory of JavaScript will substitute for actually practicing the implementation of it. Even before you adopt a framework, learning how to organize the different bits of JavaScript (modularizing, decoupling, etc) will make a huge positive impact on the quality of your code.

> Once you’ve mastered those techniques, turn your attention to building code that you can share between the client (browser) and the server (Node). That’s where the most exciting exercises of your new-found JS knowledge will shine!


```javascript
function foo() {
    var a = 1;

    function bar() {
        var b = 2;

        function baz() {
            var c = 3;

            console.log( a, b, c ); // 1 2 3
        }

        baz();
        console.log( a, b );        // 1 2
    }

    bar();
    console.log( a );               // 1
}

foo();
```

Functions can be declared inside other functions, and nest as deep as you'd like.

Inside the `baz` function,  you can access all the variables *above* the function's scope, `a` and `b` in this case. Outside the `baz` function, you can't access `c` because it was declared inside the scope of `baz`. You can access scope above, not below.

Think of the brackets of a function declaration as deliniaters of scope. Other brackets don't behave that way (like when used with `if` statements), but they do "block" off scope when declaring functions.

### Closure
```javascript
function makeAdder(x) {
    // parameter `x` is an inner variable

    // inner function `add()` uses `x`, so
    // it has a "closure" over it
    function add(y) {
        return y + x;
    };

    return add;
}
```

Here, function `add` has access to parameter `y` because it's passed in directly, and also parameter `x` because `x` is in the parent scope of `makeAdder(x)`

Here, we're `return`ing `add`, so when we run `makeAdder(x)`, it will return the `add` function declared within it.

Here's how it works:

```javascript
var fn = makeAdder(5);

fn(10)

// :> 15
```
Remember, `makeAdder(5)` *returns* a function, `add` which is stored in the `fn` variable here.

When we run `fn(10)`, `x` is now 5 in the `makeAdder` function, and `y` is 10 because `fn` is actually the `add` function from within `makeAdder`. Passing 10 into `fn`, returns `x` plus `y`.

By `return`ing an inner function, you can call that inner function from anywhere and it will have access to it's parent's scope even though nothing else outside that scope can touch it. Only the returned function has access to that scope. The inner function has a `closure` over its parent's scope.

That is the essence of closure.

`fn` already has a value, because it *remembers* the conditions in which it was created. It remembers the scope it was declared within. That's why it already knows `x = 5` when you call `fn(10)`

```javascript
fn(25); // 30
fn(18); // 23
fn(100); // 105
```

### Module Design

> Module is perhaps the most important design pattern in all of JavaScript

```javascript
function Hello(name) {

  function speak() {
    console.log( name ); // name is accessible since speak() is in scope of Hello(name)
  }
  
  return speak;
}

var fn = Hello("Kyle");

fn(); // Kyle
```

Above is another example of a closure. Keep in mind that you cannot call `speak()` from outside the `Hello()` function. With `scope` you can go upwards, but not downwards. 

The only way to trigger `speak()` outside of `Hello()` is to call `fn()`. The return value of `Hello("Kyle")` gets stored in `fn`, meaning `speak` gets stored in `fn` along with the context that `speak` was declared within. That means that "Kyle" comes with speak as well.

Because `speak` was `return`ed from `Hello()` into variable `fn`, becoming a function expression, we can now call `fn` which now executes `speak` within `speak`'s original scope.

what if instead of returning just a function, we return an `object`?

```javascript
function Hello(name) {

  function speak() {
    console.log( name ); // name is accessible since speak() is in scope of Hello(name)
  }
  
  return {
    speak
  };
}

var fn = Hello("Kyle");

fn(); // Kyle
```
When a pair of curly braces are used **in place of a value**, they become an object.

Objects have properties and values on them.

```javascript
var o = {
  awesome: "cool"
};

o.awesome; // cool
```


## Returning Objects FTW

```javascript
function Hello(name) {

  function speak(lastName) {
    console.log( name, lastName ); // name is accessible since speak() is in scope of Hello(name)
  }

  return {
    say: speak
  };
}

var o = Hello("Kyle");

o.say("Simpson"); // Kyle Simpson
```

Here, instead of returning the `speak` function itself, we're returning an object we'll pass into variable `o`.

`o.say` now contains `speak`, though `say` can have any name you want.

`return`ing a function call is what programmers would call an **API**.

The functions and variables within the parent function are completely private.

Whatever we put into the returned object *is* accessible to the outside world.

Returning an object allows you to put multiple methods on your API.


```javascript
function Hello(name) {

  function speak(lastName) {
    console.log( name, lastName ); // name is accessible since speak() is in scope of Hello(name)
  }

  function firstName() {
    return name;
  }

  return {
    say: speak,
    firstName: firstName
  };
}

var o = Hello("Kyle");

o.say("Simpson"); // Kyle Simpson
o.firstName(); // Kyle (not console logged, but this will return "Kyle")
```

Here, we're exposing `firstName` to the public API by declaring a function that receives nothing, but simply returns the `name` that was passed into `Hello(name)`

#### Aside: Unit Testing

Not *every* function needs to be tested. Using twister-like contortions such as dependency injection to forcibly test code is nonsense. There's no point to that.

A unit is not just any function that you want to test.

A unit is the smallest indivisible piece of code that is used the way we'd use it in the real application. 

If you have a module that has 100 inner function and just one publically accessible API method, only the single public function will be tested, while the private functions will be intentionally untested implementation details.

**Blackbox testing** -- only testing from the outside, having no knowledge of the inside

**Whitebox testing** -- testing having full knowledge of the inside

Kyle's preference is the Blackbox methodology, testing from the outside-in, rather than the inside-out.

## Public Vs. Private

```javascript
function Hello(name) {

  var id = Math.random(); // private variable

  function upper(str) {   // private function
    return str.toUpperCase();
  }

  function speak(lastName) {
    console.log( upper(name), lastName );
  }

  function firstName() {
    return name;
  }

  return {
    say: speak,
    firstName: firstName
  };
}

var o = Hello("Kyle");

o.say("Simpson"); // KYLE Simpson

```

Now, we have a function called upper() which is a *private* function.

It can be used by `speak`, but it's not available to the public. It's an implementation detail.

Modules likely have many private methods and variables.

```javascript
  return {
    say: speak,
    firstName: firstName
  };
```
Instead of returning the API methods directly, Kyle reccomends putting them in a variable called `public_api` and returning that instead of the methods object.

```javascript
  var public_api = {
    say: speak,
    firstName: firstName
  };

  return public_api;
```

Another variation:

```javascript
function Hello(name) {

  var id = Math.random(); // private variable

  function upperFirstName() {   // private function
    return name.toUpperCase();
  }

  function speak(lastName) { // public function
    console.log( upperFirstName(), lastName );
  }

  function firstName() {
    return name;
  }

  return {
    say: speak,
    firstName: firstName
  };
}

var o = Hello("Kyle");

o.say("Simpson"); // KYLE Simpson

```

Here, instead of calling `str.toUpperCase()`, we'll call `name.toUpperCase()`. This private function has access to `name`, and is called within speak. `upper` has a closure over its parent scope and does its work even when speak is called far outside scope.

## Callbacks

```javascript
function bar() {
    console.log("Hello World");
}

setTimeout( bar , 1000); // calls bar after 1000ms
```

Passing a function as a value, like we just did with bar `bar` is called a callback.

We're passing in a function that at some point in the future, will be called.

```javascript
function resp(content) {
    console.log( content )
}

ajax( "http://www.url.foo", resp );
```

### Task 1

First, we need a jQuery document ready function.

```javascript
$(document).ready(function(){



});
```

So first, we need a click handler for the login/register links in the header.

```javascript
<div class="controls" rel="js-controls">
    <a href="register.html" rel="nofollow js-register">register</a> |
    <a href="login.html" rel="nofollow js-login">login</a>
</div>
```

Notice the `rel` attributes `js-register` and `js-login`. Those are what we will attach our event handlers to.

#### `rel`

There are many ways to link your JavaScript to DOM elements. One common practice is to link JavaScript to ID's. This is a powerful, useful way to do, but Kyle doesn't recommend using ID's because they're commonly used with .CSS stylesheets.

If a page is refactored, and all the ID's get swapped out or changed, guess what happens to your JavaScript links? They're gone.

Kyle Simpson perfers using the `rel` attribute since it is valid on almost every element on your page, and it has no meaning in itself. That makes it a great hook for JavaScript.

`rel` is short for "relationship". It's commonly used in SEO, like `nofollow`, which tells search engines not to follow the links you specify, like the login and register modals here. We're not endorsing those specific pages in anyway. Here in these `a` elements, `rel` means the relationship between my page and some other page.

```javascript
<link rel="stylesheet" href="css/styles.css">
```

`rel` is also used on the `link` tag. Here, the relationship is pointing to another file. It's saying that the relationship between that file and this file is that we want to use the file we're linking to as a stylesheet.

> In both places, relationship means relationship between myself and some other entity

Kyle's use of `rel` is meant to push the envelope a bit furthur to define the relationship between my DOM element, and this JavaScript code.

`rel` provides an identifier that we can hook to, and the relationship says that it is only going to be used with JavaScript.

#### Let's attach the click handlers

```javascript
// index.html
<div class="controls" rel="js-controls">
    <a href="register.html" rel="nofollow js-register">register</a> |
    <a href="login.html" rel="nofollow js-login">login</a>
</div>
```

```javascript
$(document).ready(function(){

  $("[rel='js-controls']")

});
```

```javascript
$("[rel='js-controls']") // find any rel element on the page that has 'js-controls'

$("[rel='js-controls'] > [rel*='js-register']") // find the child element 'js-register'

// if js-register is completely unique, we don't need js-controls

$("[rel*='js-register'], [rel*='js-login]") // notice the star. Star means find this anywhere in the value. If a rel has multiple entries, use a star. If we want both links to use the same handler, use a comma to seperate them.
```

Kyle's prefered method for this task involves "event bubbling"

```javascript

<header rel="js-header"> 
  <div class="logo">My Cool Page</div>
/* we'll attach to the js-controls rel inside the header tag */
  <div class="controls" rel="js-controls">
    <a href="register.html" rel="nofollow js-register">register</a> |
    <a href="login.html" rel="nofollow js-login">login</a>
  </div>
</header>
```

```javascript
$(document).ready(function(){

  $("[rel='js-controls']").on("click","[rel*='js-']", function(evt){
    evt.preventDefault();
    evt.stopPropagation();
    evt.stopImmediatePropagation();
  })

});
```

We want to limit this handler to just `js-register` and `js-login`. The easist way is to give the `.on()` function a string that says `[rel*='js-']`.

Finally, will add a click handler function. If this function fires, then we know one of our two links was clicked.

Now, we want to manage this event so that we handle it and it does not bubble anywhere or do anything else.

```javascript
    evt.preventDefault();
    evt.stopPropagation();
    evt.stopImmediatePropagation();
```

#### AJAX

The element that was clicked on was a `a` tag with an `href` in it. That `href` is the URL that we want to load, so we're going to make an AJAX request for that file, get its contents, and stuff it into a modal.

```javascript
$(document).ready(function(){

    var $modal = $("[rel='js-modal']")

  $("[rel='js-controls']").on("click","[rel*='js-']", function(evt){
    evt.preventDefault();
    evt.stopPropagation();
    evt.stopImmediatePropagation();

    var url = $(evt.target).attr("href"); // gets the target element's href link.

    $.ajax(url, { dataType: "text" })
        .then(function(contents) {
        $modal.html(contents).show();
      });

  })

});
```

We can get the URL by looking at the element that was clicked on, which is going to be `evt.target`. That's the link that we clicked on. By jQuerying the element (`$(evt.target)`, we can use jQuery's helpers for it. 

We want the element's `href` attribute, which we can get using jQuery's `.attr()` function, and passing in `"href"`. 

Now we have the url. 

jQuery has a nice simple syntax for AJAX requests.

Here's how we do an AJAX call: 

```javascript
$.ajax(url, { dataType: "text" }) // we're giving .ajax the url, and telling it that we're expecting to get back text so it doesn't do any parsing.

.then(function(contents) { // .then is how we specify our callback
        $modal.html(contents).show();
      });


```

Once `contents` has loaded from the AJAX request, we need to add that to our modal. First we need to declare the modal variable.

```javascript
// index.html
<div id="modal" rel="js-modal"></div>
```

```javascript
    var $modal = $([rel='js-modal']")
```

We reference the modal in `index.html` the same way as earlier with `rel`. One stylistic convention that Kyle uses with jQuery is that any variable declared referencing a jQuery object is prefixed with a `$` to make it clear that the variable contains a jQuery object.

You do NOT want to use `$(this)` because it is not as reliable as you would expect. Event propagation might not point to what you want.

`.then()` is not a native promise, just part of the jQuery API that acts like a promise.

The point of this is that we are already using what we've learned earlier in the course. We're using a callback function.

```javascript
$("[rel='js-controls']").on("click","[rel*='js-']", function(evt){ /* ... */ });
```

We are asking for this callback function to be invoked and run anytime someone clicks on the link it's attached to.

Now, we have a working modal for the register and the login page.

The solutions folder has all of the final code.

Believe it or not, this is about as complex as jQuery gets. This snippet represents basically like 80% of what programmers do with jQuery.

```javascript
$(document).ready(function(){

    var $modal = $("[rel='js-modal']")

  $("[rel='js-controls']").on("click","[rel*='js-']", function(evt){
    evt.preventDefault();
    evt.stopPropagation();
    evt.stopImmediatePropagation();

    var url = $(evt.target).attr("href"); // gets the target element's href link.

    $.ajax(url, { dataType: "text" })
        .then(function(contents) {
        $modal.html(contents).show();
      });

  })

});
```

* We pulled in an element from the DOM by its `rel` attribute.
* We called a method on that chain, calling `.on()` and passing in several parameters
* We made an AJAX call, setting the inner HTML of those contents into the modal and `show()`ing it

We didn't do anything complicated with JavaScript itself. This is all jQuery related.

If you take the time to learn jQuery, you can sling about the jQuery stuff and it'll just work.

If you take the time to learn the JavaScript fundamentals, you can sling JavaScript around and not get confused.

Kyle tries to avoid tag names like `a` or `ID`'s when selecting DOM elements with jQuery. He avoids DOM specific things.

## Task 2

A lot of the work was done for `carousel.js`. We just need to attach event handlers for the left and the right carousel control buttons that call the `scrollLeft()` and `scrollRight()` functions.

To do that, we attack a `on("click", ...)` and give it a callback.

```javascript
    $left.on("click", scrollLeft);
    $right.on("click", scrollRight);
```

For `detail.js`, we're going to create an event handler to listen for clicks on the items in the carousel. Whenever a carousel item is clicked, we'll need to pull out the item number in its `rel`. 

```javascript
                <div class="item person1" rel="js-item-0"></div>
                <div class="item person2" rel="js-item-1"></div>
                <div class="item person3" rel="js-item-2"></div>
                <div class="item person4" rel="js-item-3"></div>
                <div class="item person5" rel="js-item-4"></div>
                <div class="item person6" rel="js-item-5"></div>
```

Each item number will point to an `.html` file in the details folder that we will AJAX the contents to the details area of the page. So when we click on the div with the `rel="js-item-0`, we will AJAX the contents of `0.html`. `item-1` will load `1.html`, `item-2` loads `2.html` and etc.

```javascript
$(document).ready(function(){

    function personClicked(evt) {
        evt.preventDefault();
        evt.preventPropagation();
        evt.stopImmediatePropagation();

        var ID = $(evt.target).attr("rel").replace(/^.*(\d+)$/,"$1");

        $.ajax("details/" + ID + ".html", {dataType: "text"})
        .then(function(contents){
            $content.html(contents);
        });
    }

    var $items = $("[rel=js-carousel] > [rel=js-content] > [rel=js-items]");
    var $content = $("[rel=js-details]");

    $items.on("click","[rel*=js-item-", personClicked);

    // on click of a carousel item, do an Ajax request for
    // the "details/2.html" (or whatever) file for the person
    // clicked, and load those contents into the `$content` div.

    // hint: you will probably want to use "event propagation"
    // (aka "event delegation"), by attaching a single event
    // handler the `$content` element rather than individual
    // event handlers to each item in the carousel.

});
```

`^=` is "starts with..", and `*=` is "exists in". Either works here.

For the callback function, it's a good stylistic choice to take the callback function declaration out of the `.on()` click handler. Inline functions get hard to read. We'll name our function `personClicked`.

```javascript
$items.on("click","[rel*=js-item-]", personClicked);
```

So, when an item in the carousel is clicked, the `personClicked` function will fire on that item.

We need to get the ID of our clicked item, which is the number after `js-item-#`.

Let's start with this:

```javascript
 var ID = $(evt.target).attr("rel")
```

This will get our `evt.target`, which is the `div` that was clicked on, and then `.attr` will get the `rel` attribute, though the entire `rel` attribute will be returned. We only want the ID number at the end.

We'll use a regular expression to get the number only.

```javascript
 var ID = $(evt.target).attr("rel").replace(/^.*(\d+)$/,"$1");
```

Let's break that apart.

`^` -- Start at the begining of my string value
`.` -- Match any character
`*` -- Keep going until I match something else
`()`-- I want to capture what's inside, to keep it
`\d`-- Match a decimal character
`+` -- I can have more than one them (the preceding decimal)

We're replacing only what's in the parentheses and ditching the rest.

More details
`^` -- start of the string
`$` -- end of the string
`.*` -- matches everything until we get to
`(\d+)` -- keeps what's inside of the parentheses, our decimal digits.

`$1` -- pull in whatever is in the set of parentheses

To debug to see whether or not we got the right ID, `console.log()` is the old school way to debug, but with Chrome, there's a better way.

We can set a breakpoint by typing `debugger;` right in our code.

```javascript
debugger;
```

We'll place this keyword temporarily inside our `personClicked` function to verify that we get the correct ID value.

Once Chrome comes across the `debugger;` keyword, its interactive debugging tool will pop up, and it will show the values of each local variable, including our `ID` variable.

Now that we verified that our ID is correct, we can make our AJAX call.

```javascript
$.ajax("details/" + ID + ".html" // the file we want to load
```

After building our URL for finding the right `#.html` file in the details folder, we'll need to tell jQuery not to parse the response, so we'll say `{dataType: text}`. We'll chain on a `.then` function with a callback.

```javascript
$.ajax("details/" + ID + ".html", {dataType: "text"})
.then(function(contents){
            
});
```

At this point, we have a `contents` variable that has the contents of our `.html` file.

Now, we'll insert the contents into the details pane on the page.

```javascript
$.ajax("details/" + ID + ".html", {dataType: "text"})
.then(function(contents){
    $content.html(contents);
});
```

Remember, `$content` points to the `rel="js-details"` which is in a div inside of the `id="details"` div in `index.html`.

Now, anytime you click on a person in the carousel, the proper details page appears in the details pane without refreshing the page.

CSS note: `>` means **direct decendent**.

## Task 3

Now, we're going to take the `header.js`, `carousel.js`, and `details.js` and refactor them into a modular pattern.

Let's start with `header.js`.

Here is the original version we completed earlier:

```javascript
$(document).ready(function(){

    var $modal = $("[rel='js-modal']")

  $("[rel='js-controls']").on("click","[rel*='js-']", function(evt){
    evt.preventDefault();
    evt.stopPropagation();
    evt.stopImmediatePropagation();

    var url = $(evt.target).attr("href"); // gets the target element's href link.

    $.ajax(url, { dataType: "text" })
        .then(function(contents) {
        $modal.html(contents).show();
      });

  })

});
```

We're not going to add any new functionality, we're just going to reorganize the functionality.

What we can observe from the original version, all of this functionality is happening in the global scope.

We don't want global variables, or any colisions or side effects to happen out in the global scope. We want a nice interface.

```javascript
// now wrapped in an IIFE

var header = (function() {

  $(document).ready(function(){

    var $modal = $("[rel='js-modal']")

      $("[rel='js-controls']").on("click","[rel*='js-']", function(evt){
        evt.preventDefault();
        evt.stopPropagation();
        evt.stopImmediatePropagation();

        var url = $(evt.target).attr("href"); // gets the target element's href link.

        $.ajax(url, { dataType: "text" })
            .then(function(contents) {
            $modal.html(contents).show();
        });

    })
  });

})();
```

```javascript
// Final Modular refactored version

var Header = (function() {
 
    function  headerLinkClicks(evt) {   
        evt.preventDefault();
        evt.stopPropagation();
        evt.stopImmediatePropagation();
 
        var url = $(evt.target).attr("href");
 
        $.ajax(url, { dataType: "text" })
        .then(function(contents) {
            $modal.html(contents).show(); 
        }); 
    }
 
    function init() {
        $modal = $("[rel='js-modal']");
 
        $("[rel='js-controls']").on("click", "[rel*='js-']", headerLinkClicks);
    }
 
    var $modal;
 
    return {
        init: init
    };
 
})();
 
$(document).ready(Header.init);
```

First, we create a new global variable called `header` which will contain everything. Notice we use an IIFE (Immediately Invoked Function Expression).

Then, we'll take the `$(document).ready` function out of the module.

The remaining code is essentially the initialization code for our header module, so we'll wrap it in a new function declaration called `init()`.

We'll also move the inline callback function out of the `init()` and `.on()` functions and call it `headerLinkClicks()`.

We'll pass `headerLinkClicks` into the callback of `.on()`.

But now, we previously declared `$modal` and its inside `init()`, but that variable is used in `headerLinkClicks`. All we need to do is remove the `var` from `$modal` in the `init` function, and declare the `$modal` variable in the same scope that the other functions were declared in. We just made it a module-level variable declaration. It's now available to every inner function.

Now, we just need to make a public API. We'll `return` an object of whatever we want to expose to the outside. Here we'll include a reference to the `init` function.

The `Header` variable can now reference the `init` function through `Header.init`. We'll pass `Header.init` to our `$(document).ready` function. 

REMEMBER: we're not calling the function like `Header.init()`, we're simply passing a reference to that function to allow jQuery to run it later.

With this new modular style, only the `init` function is made public. The `headerLinkClicks` function and its child functions as well as the `$modal` variable are private.

The `carousel.js` and `details.js` files get refactored the same way. 

```javascript
// carousel.js

var Carousel = (function() {
 
    function scrollLeft(evt) {
        evt.preventDefault();
        evt.stopPropagation();
        evt.stopImmediatePropagation();
 
        if (position > 0) {
            position = Math.max(0,position - 250);
        }
 
        $items.css({ left: (-position) + "px" });
    }
 
    function scrollRight(evt){
        evt.preventDefault();
        evt.stopPropagation();
        evt.stopImmediatePropagation();
 
        if (position < maxPosition) {
            position = Math.min(maxPosition,position + 250);
        }
 
        $items.css({ left: (-position) + "px" });
    }
 
 
 
    // attach click handlers for the `$left` and `$right` buttons,
    // that call the `scrollLeft(..)` and `scrollRight(..)` functions,
    // respectively
 
    function init() {
        $content = $("[rel=js-carousel] > [rel=js-content]");
        $items = $content.children("[rel=js-items]");
        $left = $("[rel=js-carousel] > [rel=js-controls] > [rel=js-left]");
        $right = $("[rel=js-carousel] > [rel=js-controls] > [rel=js-right]");
 
 
        contentWidth = $content.width();
        itemsWidth = $items.width();
        position = 0;
        maxPosition = (itemsWidth - contentWidth);
 
        $left.on("click", scrollLeft);
        $right.on("click", scrollRight);
    }
 
    var $content, $items, $left, $right, contentWidth, itemsWidth, posiion, maxPosition;
 
    return {
        init: init
    }
 
})();
 
 
$(document).ready(Carousel.init);
```

Notice all of the private functions and variables that are safely within the scope of `Carousel`. No need to pollute the global scope.

```javascript
// details.js

var Details = (function() {
 
    function personClicked(evt) {
        evt.preventDefault();
        //evt.preventPropagation();
        evt.stopImmediatePropagation();
 
        var ID = $(evt.target).attr("rel").replace(/^.*(\d+)$/, "$1");
         
        $.ajax("details/" + ID + ".html", { dataType: "text" })
        .then(function(contents) {
            $content.html(contents);
        });
    }
 
    var $items, $content;
 
    function init() {
        $items = $("[rel=js-carousel] > [rel=js-content] > [rel=js-items]");
        $content = $("[rel=js-details]");
        
        $items.on("click", "[rel*=js-item-]", personClicked);
    }
 
    return {
        init: init
    }
 
    // on click of a carousel item, do an Ajax request for
    // the "details/2.html" (or whatever) file for the person
    // clicked, and load those contents into the `$content` div.
 
    // hint: you will probably want to use "event propagation"
    // (aka "event delegation"), by attaching a single event
    // handler the `$content` element rather than individual
    // event handlers to each item in the carousel.
 
})();
 
$(document).ready(Details.init);
```

Notice that the variables `$items` and `$content` were declared outside of the `init` function so they're accessible outside of the `init` function, but the values are initialized *inside* of the `init` function. This is because we don't want this code to run until the `document` is ready. 

You are going to use modules all the time. It should be your first instinct when organizing code.

#### Q&A

Modules are very beneficial because they allow us to declare private implementation details. Variables and functions shouldn't be declared globally because there's a high chance of name collisions, and variables being accidentally overwritten. Modulues prevent that. The details are private, so they're much safer.

This is **encapsulation**. A big word meaning "keeping things private".

Here's an example of an IIFE encapsulating a bunch of code:

```javascript
(function(global, $) {
  // 98 private things
  
  global.foo = foo;
  global.bar = bar;
  
})(window, jQuery);
```

The brower's `window` object is passed in, which is the global scope. Kyle likes to rename that `global` as it's passed into the IIFE but it's only a stylistic choice so that you can attach whatever you want to `global`, which is actually `window`. This makes it clear in your code what is being exposed to the global scope. Now, any other code outside of the IIFE can access `foo` and `bar`, but none of the other 98 private things.

When using a number of different frameworks, one issue is that `$` is used as a shorthand by many of them, not just jQuery. That's annoying, but one way to get around that is to pass in `jQuery` typed out, but pass `$` as an alias into the IIFE function itself so you can reference the full typed out `jQuery` as `$` inside of the IIFE, without worrying about colliding with any other library functions that use `$` outside of the IIFE.

Using `document.ready` is important since even if you load your scripts at the bottom of `body`, there's no guaruntee that the DOM is actually finished loading. 

You can pass objects into functions and reference them:

```javascript
function foo(o) {
    console.log(o.name) // "Kyle"
}

foo({ name: "Kyle" });
```


#### Step 3 of Task 3

Our code is now functional and modular, but it isn't organized very well. The details pane module should only deal with the details code, but right now, it has code related to the carousel. Let's fix that.
```javascript
// details.js
    function init() {
        //$items = $("[rel=js-carousel] > [rel=js-content] > [rel=js-items]");
        $content = $("[rel=js-details]");
        
        //$items.on("click", "[rel*=js-item-]", personClicked);
    }
```
First off, we can just get rid of the $items variable since it's already in the carousel module and it's referencing the *same* items.

```javascript
// carousel.js
    function init() {
        $content = $("[rel=js-carousel] > [rel=js-content]");
        $items = $content.children("[rel=js-items]"); // The only items we need
        $left = $("[rel=js-carousel] > [rel=js-controls] > [rel=js-left]");
        $right = $("[rel=js-carousel] > [rel=js-controls] > [rel=js-right]");
 
 
        contentWidth = $content.width();
        itemsWidth = $items.width();
        position = 0;
        maxPosition = (itemsWidth - contentWidth);
 
        $left.on("click", scrollLeft);
        $right.on("click", scrollRight);
        
        $items.on("click", "[rel*=js-item-]", personClicked); // from details.js
    }
```

Here though, `personClicked` doesn't exist in this module. `personClicked` is in `details.js`.

Does `personClicked` have anything to do with the carousel?

```javascript
// details.js
    function personClicked(evt) {
        evt.preventDefault();
        evt.preventPropagation();
        evt.stopImmediatePropagation();
 
        var ID = $(evt.target).attr("rel").replace(/^.*(\d+)$/, "$1"); // doesn't belong here
         
        $.ajax("details/" + ID + ".html", { dataType: "text" })
        .then(function(contents) {
            $content.html(contents);
        });
    }
```

The `ID` initialization has everything to do with the carousel. It's getting the ID number from the carousel divs that are clicked. We'll put that in the carousel module as well.

```javascript
// carousel.js

function clickPerson(evt) {
    var ID = $(evt.target).attr("rel").replace(/^.*(\d+)$/, "$1");
}

function init() {
        $content = $("[rel=js-carousel] > [rel=js-content]");
        $items = $content.children("[rel=js-items]");
        $left = $("[rel=js-carousel] > [rel=js-controls] > [rel=js-left]");
        $right = $("[rel=js-carousel] > [rel=js-controls] > [rel=js-right]");
 
 
        contentWidth = $content.width();
        itemsWidth = $items.width();
        position = 0;
        maxPosition = (itemsWidth - contentWidth);
 
        $left.on("click", scrollLeft);
        $right.on("click", scrollRight);
        
        $items.on("click", "[rel*=js-item-]", clickPerson); // used to be personClicked
    }


```

We'll rename personClicked to clickPerson since we don't care what happens after the person is clicked anymore. That's not this module's responsibility. The details module will handle the click event.

Now we'll create a `clickPerson` click event handler above init in `carousel.js`.

If we left the code like this, nothing would happen. The `clickPerson` handler would just pull out the ID, and nothing would happen in the details module.

Let's take a look at `details.js`

```javascript
// details.js
function loadPerson(ID) { // no evt needed, but we need an ID
        evt.preventDefault();
        evt.preventPropagation();
        evt.stopImmediatePropagation();
       
        $.ajax("details/" + ID + ".html", { dataType: "text" })
        .then(function(contents) {
            $content.html(contents);
        });
```
We renamed `personClicked` to `loadPerson` since we're not handling the click anymore.

Before, we had two different concerns packed into the same function, but now we've seperated those concerns into separate functions, and separated them into two entirely different modules. This process is called **abstraction**

Now with this function, it can be called with *any* ID, it doesn't matter where it came from. It doesn't care

From the Carousel's perspective, it doesn't care at all what happens after a person is clicked.

We can now add `loadPerson` to our public API

```javascript
var Details = (function() {
 
    function loadPerson(ID) {
        $.ajax("details/" + ID + ".html", { dataType: "text" })
        .then(function(contents) {
            $content.html(contents);
        });
    }
 
    var $content;
 
    function init() {
        $content = $("[rel=js-details]");   
    }
 
    return {
        init: init,
        loadPerson: loadPerson // it's public!
    }
 
})();
 
//$(document).ready(Details.init);
```

Now, `loadPerson` can be called from anywhere. `details.js` doesn't care where the call comes from. 

From the `carousel.js` perspective, we only care that we should load a person, but we don't care how it happens.

```javascript
var Carousel = (function() {
 
    function scrollLeft(evt) {
        evt.preventDefault();
        evt.stopPropagation();
        evt.stopImmediatePropagation();
 
        if (position > 0) {
            position = Math.max(0,position - 250);
        }
 
        $items.css({ left: (-position) + "px" });
    }
 
    function scrollRight(evt){
        evt.preventDefault();
        evt.stopPropagation();
        evt.stopImmediatePropagation();
 
        if (position < maxPosition) {
            position = Math.min(maxPosition,position + 250);
        }
 
        $items.css({ left: (-position) + "px" });
    }
 
    function clickPerson(evt) {
        var ID = $(evt.target).attr("rel").replace(/^.*(\d+)$/, "$1");
 
        Details.loadPerson(ID); // Passes the ID to Details.loadPerson!
    }
 
    function init() {
        $content = $("[rel=js-carousel] > [rel=js-content]");
        $items = $content.children("[rel=js-items]");
        $left = $("[rel=js-carousel] > [rel=js-controls] > [rel=js-left]");
        $right = $("[rel=js-carousel] > [rel=js-controls] > [rel=js-right]");
 
 
        contentWidth = $content.width();
        itemsWidth = $items.width();
        position = 0;
        maxPosition = (itemsWidth - contentWidth);
 
        $left.on("click", scrollLeft);
        $right.on("click", scrollRight);
 
        $items.on("click", "[rel*=js-item-]", clickPerson);
    }
 
    var $content, $items, $left, $right, contentWidth, itemsWidth, posiion, maxPosition;
 
    return {
        init: init
    }
 
})();
 
 
//$(document).ready(Carousel.init);
```

####Way more important than the syntax of this, is the concept.

Looking at a piece of code, you need to analyze whether this piece of code is **in the right location**. That's one of the most important skills you can have as a developer.

Being able to look at a piece of code and think "is this properly organized?"

###"Does it make sense for this piece of code to go here?"

It might be *easier* for that code to be there, but it might be conceptually **wrong** for it to be there.

Far more often than it aught to be, the *easy* spot is the *wrong* spot.

The skill is to ask this -- Does it make sense conceptually for this code to be here?

Pay attention to how and where we *declared* a function, *called* a function, and *exposed* a function. Look at how we used `loadPerson(ID)` in each way.

### app.js

Lastly, we're going to refactor so that we only have one `document.ready` call which will be inside of its own file. It will call all three of the `init()` methods for our modules.

Then, we just remove the rest of the superflous `document.ready` calls in the other files.

```javascript
// app.js
$(document).ready(function(){
    Header.init();
    Carousel.init();
    Details.init();
});
```

After deleting the other `document.ready` calls in the rest of the modules, the final step is load our `app.js` file in a `script` tag in `index.html` **after** the rest of the modules have loaded, so we can use them. `app.js` will be the very last script tag that we'll load.

```javascript
<script src="js/jquery.js"></script>
<script src="js/header.js"></script>
<script src="js/carousel.js"></script>
<script src="js/details.js"></script>
<script src="js/app.js"></script> // loads last
```

# Task 4 -- Event Emmiters

> Event-based programming, event driven architecture, or event oriented architecture



We just refactored `details.js` to add the `loadPerson` method to it's API, and we called it inside `carousel.js`.

```javascript
// details.js

    function loadPerson(ID) {
        $.ajax("details/" + ID + ".html", { dataType: "text" })
        .then(function(contents) {
            $content.html(contents);
        });
    }

    return {
        init: init,
        loadPerson: loadPerson // it's public!
    }
```

```javascript
// carousel.js

    function clickPerson(evt) {
        var ID = $(evt.target).attr("rel").replace(/^.*(\d+)$/, "$1");
 
        Details.loadPerson(ID); // Passes the ID to Details.loadPerson!
    }
```

There are a few problems with this pattern when thinking about higher levels of abstraction.

**This is not the best possible design.**

Even though we now have the two pieces of logic separate, we've created a very strong tie between these two modules.

If both modules called each other's methods multiple times, there would be a lot of speghetti mixture between the two.

The `cauousel.js` module, to the extent possible should be completely independent from the `details.js` module. 

We want each module to be separate, not knowing about one another, but still be able to communicate.

The most natural way to do this is with **events**.

We want an indirection between our modules with an event system, so when a module sends an event to that event system, that module doesn't care what happens with that event or who captures it, and the target module listening for the event from the event system doesn't care where the event came from.

**Publishing** an event -- sending out an event

**Subscribing** to an event -- listening for an event

All we need is an object to listen for events, and send events.

```javascript
<script src="js/jquery.js"></script>
<script src="js/eventemitter2.js"></script> // eventemitter2.js loads after jQuery
<script src="js/header.js"></script>
<script src="js/carousel.js"></script>
<script src="js/details.js"></script>
<script src="js/app.js"></script> // loads last
```

`eventemitters2.js` is a tiny library that will let us make event emitters.

This is the exact same API as how events work in the Node world. They took the event emitter API from Node, and ported it to work in the browser.

For now, `eventemitter2.js` will simply let us use "pub-sub" (publishing and subscribing to events). It's an object that will send events, and listen to events.

Later, this API will let us use the same code that will run the same no matter what environment its run in. That's the holy grail.

First, in app.js, we'll make an event object.

```javascript
$(document).ready(function(){

    window.EVT = new EventEmitter2(); // global

    Header.init();
    Carousel.init();
    Details.init();
});
```

The event object will be put on `window` to make it a global variable. All modules will have access to it. We'll call it `EVT` by convention.

We'll initialize it with a `new EventEmitter2();`

Now, back to the code in `carousel.js` calling `loadPerson`

```javascript
// carousel.js

    function clickPerson(evt) {
        var ID = $(evt.target).attr("rel").replace(/^.*(\d+)$/, "$1");
 
        Details.loadPerson(ID); // Passes the ID to Details.loadPerson!
    }
```

Instead of naming the click handler function "loadPerson" which is exactly what we want to eventually do with the person, we should give it a name that will describe what the **event** means. Here, we should call it "person-selected". We don't care here what happens with the person after it's clicked. That's not this module's problem.

We just want to let the event emitter API know that a person was clicked on. 


```javascript
// carousel.js

    function clickPerson(evt) {
        var ID = $(evt.target).attr("rel").replace(/^.*(\d+)$/, "$1");

        EVT.emit("person-selected", ID); // takes an event name we'll make up, and some data

        // Details.loadPerson(ID); Not needed anymore
    }
```

`emit()` takes two arguments: an event name, and some data. 

Here's we'll name the emitted event "person-selected" and pass ID as the event's data.

That what will be emitted when any person in the carousel is clicked on.

In this module, we don't care who (if anyone) listens to this event.

It doesn't matter if 2, 0, or 15 modules in the application are listening to this event to do different things with it. That's not our concern here. 

Now, what do we do on the `details.js` side?

```javascript
// details.js

var Details = (function() {

    function loadPerson(ID) {
        
        $.ajax("details/" + ID + ".html", { dataType: "text" })
        .then(function(contents) {
            $content.html(contents);
        });
    }

    var $items, $content;

    function init() {
        $content = $("[rel=js-details]");   ]\

        EVT.on("person-selected", loadPerson); // takes loadPerson as a callback
    }

    return {
        init: init,
        loadPerson: loadPerson
    }

})();


```

In `details.js`, we'll listen for events with `EVT.on()`. The first argument of that function is the name of the event we'll listen for, in this case "person-selected". The second argument is a callback that will take in the data it recieves.

Wouldn'tcha know it? we already have a callback function that takes in an ID. `loadPerson`. It conveniently takes in an `ID` as well, exactly what the `person-selected` emitter is sending out in `carousel.js`.  

Everytime a person is clicked in `carousel.js`, a "person-clicked" event is emitted with the `ID`.  

`details.js` just happens to have an event listener listening for "person-clicked" events, and knows just what to do with an `ID` it's expecting from those events.

####Now, these two modules are testable

Neither modules knows or cares about the other, so our code is now much more flexible--and independently testable.

We can create a test mock which will fire a fake test event called "person-selected". We don't have to click on anything, we can just make an event called "person-selected" with a piece of data, and test whether or not `details.js` recieves that event and does what it needs to do with that event and its data.

We can also test `carousel.js` by setting up a mock listener to test whether the correct events get fired. 

This allows code to be very flexible versus calling one module from inside another.

If an action is a "throw over the fence" sort of action that doesn't need a response back, just use an event.

## Initializing Modules

We can use events in our main init function in `app.js` instead of initializing modules manually within our app.

```javascript
// app.js

window.EVT = new EventEmitter2();

$(document).ready(function(){

    Header.init();
    Carousel.init();
    Details.init();
});
```

First, we can move `window.EVT` out of the `document.ready` function since it isn't related to the DOM at all. It's a global object attached to `window`.

Instead of calling `Header.init(); Carousel.init();` etc, what if we just emit one event that many others can listen for?

```javascript
// app.js

window.EVT = new EventEmitter2();

$(document).ready(function(){

    EVT.emit("init")

});
```

We can emit an event simply called "init". We don't need to pass any data at all. `app.js` doesn't care how many modules are listening for the "init" event. It could be 2, it could be 36.

Now, inside of each module, we don't need to make our `init()` functions public on each API anymore.

Inside of each module along side each `init()` function, we just need to listen for the "init" event.

```javascript
// header.js 

    function init() {
        $modal = $("[rel='js-modal']");

        $("[rel='js-controls']").on("click", "[rel*='js-']", headerLinkClicks);
    }

    EVT.on("init", init)
    
    return {
        init: init // no longer needed
    };
```

The same is done with the rest of the modules. Each one simply listens to the "init" event not caring where it came from. When it hears an "init" event, it will fire the `init` function.

In this case, `app.js` emits an "init" event when the document is ready. `app.js` doesn't care who's out there listening.

This means that you can create as many new modules as you want, and all of them can simply listen to an "init" event, and fire their own `init` function as a callback. You don't have to update `app.js` at all when adding and removing modules since it's simply firing a public event that any module in the app can listen for.

Now that we're initiallizing `window.EVT` in `app.js`, we need to load the `app.js` file before our module files so they can have access to `window.EVT`. 

We'll move it above the rest of the modules, and below `eventemitter2.js` so that everything loads in order.

### Another example with event emitters

Let's make a link in one of our details pages. `2.html`.

```javascript
<p>
    <a href="#" rel="js-select-person" data-person="4">Select Another Person</a>
</p>
```

This is details related. 

Inside `details.js`'s init function, we're going to listen to any click from the content that bubbles up to us from js-select-person.

```javascript
var Details = (function() {

    function loadPerson(ID) {
        
        $.ajax("details/" + ID + ".html", { dataType: "text" })
        .then(function(contents) {
            $content.html(contents);
        });
    }

    var $items, $content;

    function selectPerson(evt) { // new callback
        evt.preventDefault();
        var ID = $(evt.target).attr("data-person");

        EVT.emit("person-selected",ID);
    }

    function init() {
        $content = $("[rel=js-details]");

        $content.on("click", "[rel=js-select-person}", selectPerson);

        EVT.on("person-selected", loadPerson); // we'll emit an event instead of calling loadPerson here.
    }

    EVT.on("init", init)

    return {
        init: init, // not needed anymore; call EVT.emit("init");
        loadPerson: loadPerson // not needed either; EVT.emit("person-selected", ID);
    }

})();

```

We have a new click handler `selectPerson` which will fire when the link in `2.html` is clicked. The link has the `[rel=js-select-person]` attribute.

`selectPerson` then gets an ID from the `a` link's `data-person` attribute we set up. Now that we have an ID, we could just call `loadPerson` here manually, but we won't.

Instead, we'll use an event emitter. `EVT.emit("person-selected", ID);`

Now, `details.js`'s init function will receive that event through its event listener. It doesn't matter that the event is originating in the same module. We still want to abstract away these events to keep everything flexible, testible, and scaleable. It doesn't matter how many functions with event emitters you have in this module. `init`'s event listener will hear them all. You can change the callback name, and that won't affect the events system. 

We've now created a layer of abstraction. If we wanted to highlight each person that was clicked, we can do that by calling an event like "highlight-person" or "person-active", and any relevant function can listen for that event to do things. 

Sometimes, adding abstractions can make things more confusing. 

This events-based approach is harder to think about and less obvious, but it's much better organized. It's testable, more flexible, and less brittle.

If the `carousel.js` module is taken away, there is no reason why `details.js` shouldn't still work the way it should. 

## Q&A

```javascript
//window.EVT = new EventEmitter2();

var EVT = new EventEmitter2();

$(document).ready(function(){

    EVT.emit("init")

});
```

`window.EVT` can just be `var = EVT` since both will be global variables on the `window` object.

This material up to this point is essentailly the knowlege that a JavaScript programmer should have after one to two years experience. Kyle would expect a candidate he was hiring to be comfortable with these concepts. It takes time. Go over the exercises again fresh in a few months and see how close you can get to the final solutions folder.

Go back over your notes and exercises. That will solidify this stuff.
