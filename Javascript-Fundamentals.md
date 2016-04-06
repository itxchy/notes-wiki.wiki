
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

> bar() still has a reference to that scope, and that reference is called closure.

### `this`
[You Don't Know JS: *this* & Object Prototypes](https://github.com/getify/You-Dont-Know-JS/blob/master/this%20&%20object%20prototypes/ch1.md)  
Keyword `this` is a runtime binding, based on the conditions of its invocation. The binding of `this` has nothing to do with where a function is declared, but is completely dependent on the manner in which the function is called.

When a function is called, an execution context is created. This is a record with information about where the function was called from, how it was invoked, what parameters were passed, and also, the `this` reference that will be used for the duration the function's execution.

`this` is entirely dependent on the call-site.

[YDKJS: `this` All Makes Sense Now!](https://github.com/getify/You-Dont-Know-JS/blob/master/this%20&%20object%20prototypes/ch2.md)

> The call-site we care about is in the invocation before the currently executing function.

1. Called with new? Use the newly constructed object.

2. Called with call or apply (or bind)? Use the specified object.

3. Called with a context object owning the call? Use that context object.

4. Default: undefined in strict mode, global object otherwise.

> Instead of the four standard binding rules, ES6 arrow-functions use lexical scoping for this binding, which means they adopt the this binding (whatever it is) from its enclosing function call. They are essentially a syntactic replacement of self = this in pre-ES6 coding.