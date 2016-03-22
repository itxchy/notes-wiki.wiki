#### HTML enhanced for web apps!

* [AngularJS.org API Reference](https://docs.angularjs.org/api)  
  
### Style Guide  
  
* [@john_papa's opinionated Angular style guide for teams](https://github.com/johnpapa/angular-styleguide)  
* [John Papa's talk at ngConf. Great background and advice about the style guide.](https://www.youtube.com/watch?v=hG-ARy0oqjI)  

### The Basics  
---
##### Modules
[Angular Developer Guide: Module](https://docs.angularjs.org/guide/module)

"Modules declaratively specify how an application should be bootstrapped."

When you have an app that looks like: 
```html
<div ng-app="myApp">
</div>
```
ng-app is bootstrapping your "myApp" module within that `div`.


##### Controllers
[stackoverflow: Controller vs. Service](http://stackoverflow.com/questions/27398741/angularjs-controller-vs-service)
  
Controllers in AngularJS can be thought of as view controllers. They are bound to each view that uses them, and controller the view's life cycle. Each time a new instance of a view is created, a new instance of its controller is created along with it. 
  
In other words, when a controller is added to an element, that controller will manage the behavior of the content within that specific element. 

##### Services
Services are the business logic of the application. They are created once when the application starts, and persist through the entire lifecycle of the application. If a logical function is required by multiple views or components throughout the application, a service will be effective for offering that shared function across the app.

[When to use directives, controllers, or services in Angular JS](http://kirkbushell.me/when-to-use-directives-controllers-or-services-in-angular/)

##### Scope
[Angular Developer Guide: Scopes](https://docs.angularjs.org/guide/scope)  
"Scope is an object that refers to the application model."

"Scope is the glue between application controller and the view."

Controllers are isolated from directives, as well as from the DOM. This allows controllers to be view agnostic, making testing much more expressive. `$scope` makes this possible by allowing controllers and directives to reference the same `$scope`.

From the Official Angular Developer Guide:  
`script.js`
```JavaScript
angular.module('scopeExample', [])
.controller('MyController', ['$scope', function($scope) {
  $scope.username = 'World';

  $scope.sayHello = function() {
    $scope.greeting = 'Hello ' + $scope.username + '!';
  };
}]);
```

`index.html`
```HTML
<div ng-controller="MyController">
  Your name:
    <input type="text" ng-model="username">
    <button ng-click='sayHello()'>greet</button>
  <hr>
  {{greeting}}
</div>
```

Entering any name like "Jon Snow" will print out "Hello Jon Snow!" on the page in this example.

##### Directives
[Angular Developer Guide: Directives](https://docs.angularjs.org/guide/directive)

>At a high level, directives are markers on a DOM element (such as an attribute, element name, comment or CSS class) that tell AngularJS's HTML compiler ($compile) to attach a specified behavior to that DOM element (e.g. via event listeners), or even to transform the DOM element and its children.

Angular provides many useful directives out-of-the-box like `ng-bind`, `ng-model`, and `ng-class`. You can create custom directives as well.

Directives are registered on modules using the `module.directive` API.

One use case is reusing a piece of a template that is used many times in your application. Using a custom directive will allow you to store the common pieces of the template in the custom directive's logic to be used as many times as you need without repeating the same template code every time. See the Developer Guide for many more detailed use cases.




