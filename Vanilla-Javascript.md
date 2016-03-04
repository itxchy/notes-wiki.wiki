
* [Random Number Formula](https://gist.github.com/kerimdzhanov/7529623)

### Closure

[You Don't Know JS: Scope & Closures](https://github.com/getify/You-Dont-Know-JS/blob/master/scope%20&%20closures/ch5.md)

Closures are everywhere in JavaScript. They're a result of writing code that relies on lexical scope.

> Closure is when a function is able to remember and access its lexical scope even when that function is executing outside its lexical scope.

You can see examples of this happening all over the place in your code. Ever use jQuery? Every jQuery method you use is a closure. Each of those methods accesses the lexical scope of their piece of the jQuery library, even though you're calling those functions way outside of the lexical scope that those methods were declared within. 

From YDKJS:
```JavaScript
function foo() {
    var a = 2;

    function bar() {
        console.log( a );
    }

    return bar;
}

var baz = foo();

baz(); // 2 -- Whoa, closure was just observed, man.
```

> The function bar() has lexical scope access to the inner scope of foo(). But then, we take bar(), the function itself, and pass it as a value. In this case, we return the function object itself that bar references.

> After we execute foo(), we assign the value it returned (our inner bar() function) to a variable called baz, and then we actually invoke baz(), which of course is invoking our inner function bar(), just by a different identifier reference.

> bar() is executed, for sure. But in this case, it's executed outside of its declared lexical scope.

Because of *where* `bar()` is declared (within the scope of `foo()`), `bar()` has a lexical scope closure over `foo()`'s inner scope. Because of this, `foo()`'s contents are not garbage collected after it already executed. `foo()`'s scope is kept around for `bar()` to reference whenever it needs it. 