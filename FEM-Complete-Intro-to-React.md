
<!-- MarkdownTOC depth="3" -->

- [Complete Intro to React](#complete-intro-to-react)
  - [Composing Components without JSX](#composing-components-without-jsx)
  - [Props](#props)
  - [The Render method](#the-render-method)
    - [Anatomy of a component](#anatomy-of-a-component)
  - [Props in action](#props-in-action)
  - [Standard](#standard)
  - [NPM scripts](#npm-scripts)
  - [Webpack](#webpack)
  - [Going Modular With Webpack](#going-modular-with-webpack)
  - [Require Node Modules](#require-node-modules)
  - [Babel](#babel)
    - [caveat alert](#caveat-alert)
  - [Babel & Webpack](#babel--webpack)
  - [Webpack config](#webpack-config)
  - [Config that!](#config-that)
    - [loaders](#loaders)
    - [Done!](#done)
  - [JSX](#jsx)
  - [`const` vs `let`](#const-vs-let)
  - [Stateless Components](#stateless-components)
    - [Self Closing Tags](#self-closing-tags)
  - [Capitalization Convention](#capitalization-convention)
  - [Arrow Functions](#arrow-functions)
  - [Refactoring](#refactoring)
    - [Webpack Watch](#webpack-watch)
  - [Linting With Webpack](#linting-with-webpack)
  - [preLoaders vs Loaders vs PostLoaders](#preloaders-vs-loaders-vs-postloaders)
  - [React Router](#react-router)
    - [Destructuring](#destructuring)
    - [Setting up our Routes](#setting-up-our-routes)
    - [hashHistory](#hashhistory)
  - [Importing JSON](#importing-json)
    - [JSON.stringify\(\)](#jsonstringify)
  - [Router Links](#router-links)
  - [Parsing JSON data in `Search` with `.map\(\)`](#parsing-json-data-in-search-with-map)
  - [More Markup to Dress up Our JSON](#more-markup-to-dress-up-our-json)
  - [Code Smell](#code-smell)
  - [Passing Props From Parent to Child](#passing-props-from-parent-to-child)
  - [Props Down, Actions Up](#props-down-actions-up)
  - [Adding Keys \(deprecated\)](#adding-keys-deprecated)
  - [Adding `propTypes`](#adding-proptypes)
    - [Watch the capitalization!](#watch-the-capitalization)
    - [Make a `propType` Required](#make-a-proptype-required)
  - [JSX Spread Operator `...`](#jsx-spread-operator-)
  - [Destructuring PropTypes](#destructuring-proptypes)
  - [Component Children with {props.children}](#component-children-with-propschildren)
  - [Nested Routes](#nested-routes)
  - [Introducing State](#introducing-state)
    - [`React.createClass`](#reactcreateclass)
    - [An ES6 Class based approach](#an-es6-class-based-approach)
  - [Adding State](#adding-state)
    - [First, some fun](#first-some-fun)
    - [No Black Magic](#no-black-magic)
  - [Auto Binding in `createClass` vs manual binding in `class` syntax](#auto-binding-in-createclass-vs-manual-binding-in-class-syntax)
  - [Filtering our Search Results](#filtering-our-search-results)
  - [On `getInitialState \(\)`, Just Use It](#on-getinitialstate--just-use-it)
  - [Testing React](#testing-react)
    - [Our Testing Toolchain](#our-testing-toolchain)
    - [Configuring Mocha](#configuring-mocha)
  - [Writing Our First Test](#writing-our-first-test)
  - [Running Tests](#running-tests)
    - [Git digression](#git-digression)
    - [Updating NPM scripts](#updating-npm-scripts)
  - [Writing React Tests](#writing-react-tests)
    - [Using enzyme's `shallow` feature](#using-enzymes-shallow-feature)
    - [`.contains\(\)`](#contains)
    - [debugging `.wrapper\(\)`](#debugging-wrapper)
    - [A Second Test, Checking if All ShowCards Rendered](#a-second-test-checking-if-all-showcards-rendered)
    - [testing static methods](#testing-static-methods)
  - [Testing With Events](#testing-with-events)
  - [Test Coverage](#test-coverage)
  - [Brian Holt's Thoughts on Unit Testing React](#brian-holts-thoughts-on-unit-testing-react)
    - [Testing In General \(Op-Ed\)](#testing-in-general-op-ed)
    - [Hot Module Reload](#hot-module-reload)
  - [Marshalling Data in React; Route Parameters](#marshalling-data-in-react-route-parameters)
    - [Ryan Florence debug trick](#ryan-florence-debug-trick)
  - [Sharing Data Between Components & the Data Tunneling Problem](#sharing-data-between-components--the-data-tunneling-problem)
  - [Adding `propTypes` Within a `createClass` Component](#adding-proptypes-within-a-createclass-component)
    - [this.props.route.shows](#thispropsrouteshows)
    - [Adding the `shows` object to `Details`](#adding-the-shows-object-to-details)
  - [Creating a method in parent component `App` to share data with children](#creating-a-method-in-parent-component-app-to-share-data-with-children)
    - [Organizing a stateful component](#organizing-a-stateful-component)
  - [Recieving params in `Details`](#recieving-params-in-details)
  - [Finshing `Details`](#finshing-details)
  - [Creating a Header component](#creating-a-header-component)
  - [Adding a back button](#adding-a-back-button)
  - [Making a reusable component "flexible"](#making-a-reusable-component-flexible)
  - [Conditional JSX in React](#conditional-jsx-in-react)
    - [UI over time, vs UI as snapshots](#ui-over-time-vs-ui-as-snapshots)
    - [Adding propTypes to `Header`](#adding-proptypes-to-header)
  - [Adding `Header` to `Search`](#adding-header-to-search)
  - [Passing data to a parent](#passing-data-to-a-parent)
    - [A little ES6 magic](#a-little-es6-magic)
  - [React Tools and Debugging](#react-tools-and-debugging)
- [Redux](#redux)
  - [From Flux](#from-flux)
    - [On Flux](#on-flux)
  - [To Redux](#to-redux)
    - [Reducers](#reducers)
  - [Redux Explored](#redux-explored)
    - [Actions](#actions)
    - [Our First Reducer](#our-first-reducer)
    - [default case](#default-case)
  - [Initializing Redux State](#initializing-redux-state)
    - [ES6 default parameters](#es6-default-parameters)
  - [Connecting Redux to React with `react-redux`](#connecting-redux-to-react-with-react-redux)
    - [State to Props](#state-to-props)
    - [Dispatch to Props](#dispatch-to-props)
  - [`reactRedux.connect\(\)`](#reactreduxconnect)
  - [How we'll use Redux](#how-well-use-redux)
    - [Bootstrapping our Store in ClientApp.jsx](#bootstrapping-our-store-in-clientappjsx)
  - [Using our `store` in React](#using-our-store-in-react)
  - [Hooking Up `Search` with Redux State](#hooking-up-search-with-redux-state)
    - [PropTypes and Stateless Functional Components](#proptypes-and-stateless-functional-components)
  - [Where to keep state](#where-to-keep-state)
    - [Dan Abromov's view](#dan-abromovs-view)
  - [Searching from the Landing Page](#searching-from-the-landing-page)
    - [The Annoyance of ES6 class syntax for Components](#the-annoyance-of-es6-class-syntax-for-components)
  - [Submitting a Search Query](#submitting-a-search-query)
  - [Linking to the `Details` page from `Search`](#linking-to-the-details-page-from-search)
    - [On Clearing `searchTerm` in Redux](#on-clearing-searchterm-in-redux)
    - [Redux for Routing](#redux-for-routing)
  - [Redux Dev Tools](#redux-dev-tools)
    - [Time-Traveling Debugging](#time-traveling-debugging)
  - [Testing Redux](#testing-redux)
    - [On Testing React VS Testing Redux](#on-testing-react-vs-testing-redux)
    - [](#)
    - [Testing Our `setSearchTerm` Event](#testing-our-setsearchterm-event)
- [Universal Rendering](#universal-rendering)
    - [On terminology](#on-terminology)
  - [A Simple Example of Server Side Rendering](#a-simple-example-of-server-side-rendering)
  - [Refactoring our App; Externalizing State](#refactoring-our-app-externalizing-state)
    - [Refactoring Details for new Redux `shows` State](#refactoring-details-for-new-redux-shows-state)
    - [`using this.props.params.id`](#using-thispropsparamsid)
    - [ES6 classes & binding `this`](#es6-classes--binding-this)
  - [Refactoring Search](#refactoring-search)
  - [Refactoring `ClientApp`](#refactoring-clientapp)
  - [Browser Rendering vs. Server Rendering](#browser-rendering-vs-server-rendering)
    - [Rendering to the DOM](#rendering-to-the-dom)
  - [Switching from `hashHistory`,to `browserHistory`](#switching-from-hashhistoryto-browserhistory)
    - [Externalizing our Routes](#externalizing-our-routes)
  - [Underscore Templating in `index.html`](#underscore-templating-in-indexhtml)
  - [Express](#express)
    - [Require ALL the things](#require-all-the-things)
  - [The Meat of the Server](#the-meat-of-the-server)
    - [Using `match`](#using-match)
    - [Finishing the server](#finishing-the-server)
  - [Server Side Rendering Advantages](#server-side-rendering-advantages)
    - [Make sure you're render the same things on the server and client](#make-sure-youre-render-the-same-things-on-the-server-and-client)
  - [Passing things from Express to React](#passing-things-from-express-to-react)
- [Lifecycle Methods & Chunking](#lifecycle-methods--chunking)
  - [Using `componentDidMount` with AJAX in `Details`](#using-componentdidmount-with-ajax-in-details)
    - [Displaying the rating](#displaying-the-rating)
  - [Lifecycle Methods Explored](#lifecycle-methods-explored)
  - [Webpack Chunking](#webpack-chunking)
  - [Asynchronous Routes](#asynchronous-routes)
    - [Webpack `require` vs. Node `require`](#webpack-require-vs-node-require)
    - [Building `rootRoute`](#building-rootroute)
    - [Fixing `BrowserEntry.jsx`](#fixing-browserentryjsx)
  - [Closing Notes](#closing-notes)

<!-- /MarkdownTOC -->

# Complete Intro to React

## Composing Components without JSX

```jsx
// React DOM elements. Declaring variables here will clean up the render function /
var div = React.DOM.div 
var h1 = React.DOM.h1

// A new component /

var MyTitle = React.createClass({
    // no "function" verboseness needed!
    render () {
        return (
            div(null,
                h1(null,
                    'Check out this other thing.'
                )
            )
        )
    }
})

// turns the component into a function. When the factory (just a function), is called, the component is returned /
var MyTitleFact = React.createFactory(MyTitle)
var ce = React.createElement

var MyFirstComponent = (
    div(null, 
        MyTitleFact(null),
        ce(MyTitle, null),
        React.createElement(MyTitle, null),
        React.createElement(MyTitle, null),
        React.createElement(MyTitle, null)
    )
)

ReactDOM.render(MyFirstComponent, document.getElementById('app'))
```

Notice the three ways to express components in the render function.

Also, look at the ES6 magic in expressing an object literal without the word function!

## Props

```javascript

var MyTitle = React.createClass({
    render () {
        return (
            div(null,
                // this.props.title will be whatever title is passed to the component             
                h1(null, this.props.title)
            )
        )
    }
})

var MyTitleFact = React.createFactory(MyTitle)
var ce = React.createElement

var MyFirstComponent = (
    div(null, 
        // here, we are passing different title props into each instance of MyTitle
        MyTitleFact({title: 'Props are great!'}),
        ce(MyTitle, {title: 'Props are the best!'}),
        React.createElement(MyTitle, {title: 'Use props everywhere!'}),
        React.createElement(MyTitle, {title: 'Use props everywhere!'}),
        React.createElement(MyTitle, {title: 'Use props everywhere!'})
    )
)
```

Now, we are *passing* the title attribute to our MyTitle component.

By passing the `title` prop, now `MyTitle` has access to `title`'s value.

Every instance of the of the MyTitle component will use the value of title that it was given. It doesn't need to know where that value came from.

You can use props to make reusable components that are also flexible.

You can pass in anything as a property to a component. You can pass in functions, objects, booleans, numbers, and on and on. Anything that works in JavaScript can be passed in as a property.

## The Render method

First of all, its best practice for components to remain *pure* functions.

When give the same input, a component function should work the same way.

Here's an example of an *impure* function.

```javascript
var div = React.DOM.div
var h1 = React.DOM.h1

// x is going to change unpredictably /

var x = 1

var MyTitle = React.createClass({
    render () {
        // modifying x which in out of scope makes this component impure. BAD!
        x++
        return (
            div(null,
                h1(null, x)
            )
        )
    }
})
```


### Anatomy of a component

```javascript
var MyTitle = React.createClass({
    render () {
        return (
            div(null,
                h1(null, this.props.title)
            )
        )
    }
})
```

A component must have the following properties:

1. It MUST have a `render()` method
2. That render method MUST *return* a component
3. The component returned MUST be a single element. One `div` containing a bunch of children, one `img`, etc.

Let's look at an element itself:

```javascript
h1({ style: { color:red } }, this.props.title)
```

The first argument to the function is any attributes like `style`, and the second argument will be the element's children. It's children can be more elements, components, props, or plain text.

```javascript
h1(*attributes*, *children*)
```


## Props in action

```javascript
var MyTitle = React.createClass({
    render () {
        return (
            div(null,
                // the color prop is used inside an attribute!
                h1({style: {color: this.props.color }}, this.props.title)
            )
        )
    }
})

var MyTitleFact = React.createFactory(MyTitle)
var ce = React.createElement

var MyFirstComponent = (
    div(null, 
        MyTitleFact({title: 'Props are great!', color: 'burlywood'}),
        ce(MyTitle, {title: 'Props are the best!', color: 'peachpuff'}),
        React.createElement(MyTitle, {title: 'Use props everywhere!', color: 'rebeccapurple'}),
        React.createElement(MyTitle, {title: 'Use props everywhere!', color: 'mediumaquamarine'}),
        React.createElement(MyTitle, {title: 'Use props everywhere!', color: 'peru'})
    )
)
```

Each instance of the MyTitle component (the children) being used inside MyFirstComponent (the parent) is passing a different CSS named color as the color prop.

Notice that when we use the color prop in the MyTitle component, it is changing the color of the `h1` element. The prop is being used *inside* an element attribute. Rememeber, it's all just JavaScript!

## Standard

`npm install standard`

An preconfigured way to lint with ESlint. Simple, estabalished rules to follow, similar to Golang.

One point of controversy is that Standard does not allow semi-colons. It's fine, but if your really, really need semi-colons, `semistandard` exists.

## NPM scripts

To keep the build system simple, we'll use NPM scripts.

`npm test` for now will be just `standard`

```javascript
  "scripts": {
    "test": "standard"
  },
```


## Webpack

Allows modular code on the client-side.

You can import all sorts of different files seperately without polluting the global namespace.

Up to this point in this course, we've been using React from an HTML script tag, which put React into the global namespace. This isn't good. React can be unwittingly overwritten, blowing up our whole app!

Its better to have everything bundled up into local scopes instead of one big global mess.

rollup.js is similar, but it also includes tree shaking! We'll stick to webpack for now.

## Going Modular With Webpack

We'll make a new file for MyTitle called MyTitle.js:

```javascript
var div = React.DOM.div
var h1 = React.DOM.h1

var MyTitle = React.createClass({
  render () {
    return (
      div(null,
        h1({style: { color: this.props.color }}, this.props.title)
      )
    )
  }
})
// Don't forget to export the component! /
module.exports = MyTitle
```

Now, here's how our ClientApp.js looks:

```javascript
/* global React ReactDOM */
var div = React.DOM.div
var MyTitle = require('./MyTitle')

var MyTitleFact = React.createFactory(MyTitle)
var ce = React.createElement

var MyFirstComponent = (
  div(null,
    MyTitleFact({title: 'Props are great!', color: 'burlywood'}),
    ce(MyTitle, {title: 'Props are the best!', color: 'peachpuff'}),
    React.createElement(MyTitle, {title: 'Use props everywhere!', color: 'rebeccapurple'}),
    React.createElement(MyTitle, {title: 'Use props everywhere!', color: 'mediumaquamarine'}),
    React.createElement(MyTitle, {title: 'Use props everywhere!', color: 'peru'})
  )
)

ReactDOM.render(MyFirstComponent, document.getElementById('app'))
```

Sadly for the browser, it doesn't know about `require`, so we'll need to bundle up these two files.

This is where Webpack steps in.

After changing the script tag in the index.html file to `bundle.js`

```html
  <script src="public/bundle.js"></script>
```

We can bundle our files from the commandline config-free:

```BASH
$ webpack js/ClientApp.js public/bundle.js 
```

Entry: js/ClientApp.js
Output: public/bundle.js

Now, everything works!

## Require Node Modules

Now, let's locallize our use of React.

In MyTitle.js:

```javascript
// requiring React! Notice the lack of "./"
var React = require('react')
var div = React.DOM.div
var h1 = React.DOM.h1

var MyTitle = React.createClass({
  render () {
    return (
      div(null,
        h1({style: { color: this.props.color }}, this.props.title)
      )
    )
  }
})

module.exports = MyTitle
```

Since we're importing a node module, we don't need the "./" before "react". Require is smart enough to infer that the string is referencing a node module.

However we `npm install`ed a node module is how we'll refer to it when importing it.

Whenever we require our own file, we need the "./"

Example:

```javascript
var React = require('react')
var MyCoolJs = require('./path/to/MyCoolJs')
```

Now, we'll update ClientApp.js to require React and React DOM:

```javascript
// No more global comment for Standard! /
var React = require('react')
var ReactDOM = require('react-dom')
var MyTitle = require('./MyTitle')

var div = React.DOM.div

var MyTitleFact = React.createFactory(MyTitle)
var ce = React.createElement

var MyFirstComponent = (
  div(null,
    MyTitleFact({title: 'Props are great!', color: 'burlywood'}),
    ce(MyTitle, {title: 'Props are the best!', color: 'peachpuff'}),
    React.createElement(MyTitle, {title: 'Use props everywhere!', color: 'rebeccapurple'}),
    React.createElement(MyTitle, {title: 'Use props everywhere!', color: 'mediumaquamarine'}),
    React.createElement(MyTitle, {title: 'Use props everywhere!', color: 'peru'})
  )
)

ReactDOM.render(MyFirstComponent, document.getElementById('app'))

```

Now, we can also delete our HTML script tags where we included React and React DOM earlier. They're no longer needed since they are both now in the bundle.

## Babel

Transpiles JavaScript ES2015/16/17 to ES5 so you can use the latest features of JavaScript without leaving users with older browsers out to dry.

It used to work out of the box, but as of Babel 6, you need to install babel-core, along with whichever plugins you need for your code.

First we'll do some config by making a `.babelrc` file.

`.babelrc` files are just JSON.

```javascript
{
  "presets": ["react", "es2015"]
}
```

The presets were installed earlier. Here's how the preset names align with the plugin package names in our package.json file:

```json
  "devDependencies": {
    "babel-core": "^6.5.2",
    "babel-loader": "^6.2.2",
    "babel-preset-es2015": "^6.5.0",
    "babel-preset-react": "^6.5.0",
    "babel-register": "^6.5.2",
    ...
  }
```

Notice that the preset names are simply the name after "babel-preset-". 
### caveat alert

the "es2015" plugin is not recommended for production. It includes a LOT of polyfills, most of which you'll never use. The generators library alone is large and you don't want to send that to all of your clients if it won't be used.

The plugin is great for messing around in development, however.

#### JSON syntax

Use only double quotes, single quotes don't work.

## Babel & Webpack

Babel can work using the command line, but since we're using Webpack, we'll allow webpack to perform the Babel transformation as an intermediary step as it bundles our JavaScript.

To do this, we'll use a Webpack `loader`

A loader is basically just an intermediary step that you want Webpack to do for you as it bundles.

By default, all Webpack want to do is just bundle up all of your files.

It can run lintings, test, etc.

To use Babel as a loader with Webpack, we'll need `babel-loader`

```json
  "devDependencies": {
    "babel-core": "^6.5.2",
    "babel-loader": "^6.2.2", // Webpack ready!
    "babel-preset-es2015": "^6.5.0",
    "babel-preset-react": "^6.5.0",
    "babel-register": "^6.5.2",
    ...
  }
```

*packageName*-`loader` seems to be the standard naming convention for Webpack loaders.

Now, we can update our webpack script:

```json
  "scripts": {
    "test": "standard",
    "build": "webpack --module-bind 'js=babel' js/ClientApp.js public/bundle.js"
  },
```

adding `--module-bind 'js=babel` tells Webpack that anytime it runs into a `.js` file, it should run that file through Babel.

## Webpack config

[Webpack Config Docs](https://webpack.github.io/docs/configuration.html)

As our project grows, we'll need Webpack to perform a lot more tasks and transformations, which will make our one-liner script become unweildy very quick.

We'll abstract our Webpack tasks into a config.

`webpack.config.js`

The name of the config file is important because webpack will look for this file by default to get instructions from our config.

This config file must be in the root directory.

## Config that!

first we'll require `path`, a node module which allows specifying relative paths and absolute paths to be a bit easier.

Then we'll use `module.exports` to export an object, our config, to webpack when it calls on the file.

```javascript
const path = require('path')

module.exports = {
  
}

```


Then we'll add config properties:

```javascript
const path = require('path')

module.exports = {
  context: __dirname,
  entry: './js/ClientApp.js',
  output: {
    path: path.join(__dirname, '/public')
    filename: 'bundle.js'
  },
  resolve: {
    extentions: ['', '.js', '.jsx', '.json']
  },
  stats: {
    colors: true,
    reasons: true,
    chunks: false
  },
  module: {
    loaders: [
      test: /\.jsx?$/,
      loader: 'babel-loader'
    ]
  }
}
```

`__dirname` This is a keyword that `node` exposes to us, that lets you know which directory this file is running from.

`context` The base directory for resolving the `entry` option

`entry` tells Webpack which file is the entry point.

`output` an object with a propterty, `path`, which will tell Webpack where to put our finished bundle(s). For this project, we'll use node's `path` module here: `path.join(__dirname, '/public`), which will make sure that the bundle always ends up in the "/public" directory of this project, wherever the project is.

`resolve.extentions` An array of the extentions which you want Webpack to work on. 

`stats.colors`: makes Webpack's CLI output easier to read.
`stats.reasons`: enables verbose error messages so Webpack will tell you why something broke.
`stats.chunks`: We'll get back to this. 

`module.loaders`: essentially our build pipeline. These are all of the external loader modules that we want Webpack to pull in. `loaders` accepts an array of all the loaders you want.

### loaders
[loaders docs](https://webpack.github.io/docs/loaders.html)
The loader property takes in an array of objects, each object being a loader. Each loader-object will have a `test` property which will be a regular expression.

`test`: if the filename passes this regular expression, then run this file through this loader.

#### regex 

`/\.jsx?$/`

Regular expressions are declared between two slashes: `/stuff/`

`\.` esacpes the dot

`js` will always match

`x?` will match .jsx files, but it's optional

`$` means the end of the string

### Done!

Now we just add `loader: 'babel-loader` to `module.loaders` and we're done. Anytime Webpack finds a .js or .jsx file, it will pass it through the babel loader to transform it. 

We can now change our NPM build script to just run "webpack"

```json
  "scripts": {
    "test": "standard",
    "build": "webpack"
  },
```

## JSX

Just do it. It's great, and used very well in React.

Since we configured Webpack to find and transform .jsx files, let's go ahead and use that extention. 

This ensures that any future developer that sees this file knows that it must be transformed with Babel, or else it will not work. It is NOT valid JavaScript.

```javascript
var MyTitle = React.createClass({
  render () {
    return (
      <div>
        <h1 style={{ color: this.props.color }}> // The inner braces mean JavasScript object. The outer braces just signify a JavaScript expression
          {this.props.title}
        </h1>
      </div>
    )
  }
})
```

A few things to note:

The h1 attribute, `style`, gets fed an *object* inside of expression curly braces, and `this.props.title` is expressed as an expression using {}, otherwise it would be displayed as the literal text "this.props.title", instead of the actual title from props.

The curly braces in JSX mean that we're giving a JavaScript expression. It evaluates that expression and gives the returned value.

In the style attribute, we're passing a JavaScript object, so that requires a *second* set of curly braces. The outer braces to signify a JavaScript expression, the inner braces are there because what's being passed in a JavaScript object. 

In these expressions, you can also pass functions. You can even tack on a method to props, like `this.props.title.toUpperCase()` if you want. It's all just JavaScript.

For comments, you can just use a multi-line JavaScript comment inside of an expression: `{/* My Comment */}`

## `const` vs `let`

Beyond const being a constant, and let being mutable, it's good to use const by default if you don't plan on that variable ever changing, and using let if you know that variable will be mutated at some point. 

This serves as a footnote for other developers looking at this code too, since they'll know upon seeing a `const` that it wasn't meant to change when it was written, and that a `let` was intended to change.

Kyle Simpson: 
> "Code is more for a future developer than it is for a computer."

## Stateless Components

`React.createClass` brings some bagage with it that we may not need if we know the componet will be stateless. 

By just using a function to build a component does essentially the same thing as the `render()` method in `createClass`, but without the cruft we don't need in a stateless component.

It's all just functions.

### Self Closing Tags

Closing tags are required in JSX like this:

`<MyComponent />`

This lets React know that their will be no `</MyComponent>` later on.

Same goes for HTML elements like `<input />` or `<img />`.

## Capitalization Convention

Using a lowercase element means that a React DOM element is being used like `<input />`. Using an uppercase element means that it is a custom component that we created, like `<MyTitle />`.

Capitalization is important. It used to be optional, but as of a few React versions prior, capitalization of custom components is now mandatory. This is good because there are a LOT of HTML5 elements that shouldn't be clashed with. Capitalizing your own components ensures that naming clashes with DOM element names won't happen.

So now, here's how `MyFirstComponent` looks after refactoring:

```jsx
var React = require('react')
var ReactDOM = require('react-dom')
var MyTitle = require('./MyTitle')

var MyFirstComponent = function () {
  return (
    <div>
      <MyTitle title='Whatevs' color='rebeccapurple' />
      <MyTitle title='LOL' color='papayawhip' />
      <MyTitle title='OMGLOLWTFBBQ' color='#f06d06' />
    </div>
  )
}

ReactDOM.render(<MyFirstComponent />, document.getElementById('app'))
```

## Arrow Functions

from: 

```jsx
var MyFirstComponent = function () {
  return (
    <div>
      <MyTitle title='Whatevs' color='rebeccapurple' />
      <MyTitle title='LOL' color='papayawhip' />
      <MyTitle title='OMGLOLWTFBBQ' color='#f06d06' />
    </div>
  )
}

```

to:

```jsx
var MyFirstComponent = () => (
    <div>
      <MyTitle title='Whatevs' color='rebeccapurple' />
      <MyTitle title='LOL' color='papayawhip' />
      <MyTitle title='OMGLOLWTFBBQ' color='#f06d06' />
    </div>
)

```

No more return statement! Using the "implicit return" feature of JavaScript, omitting the function's curly braces signals that whatever is after the arrow is what will be returned.


Be careful with "clever code" though. Another issue here is that you can't declare any variables outside of the return statement, since everything after the arrow is implicitly returned. If you want to do anything outside of the return statement, keep the curly braces and return statement.

## Refactoring

In JSX land, `class` doesn't work. It's a reserved word in JavaScript so we need to use `className` instead.

Here's how the svideo app looks so far:

```jsx
const React = require('react')
const ReactDOM = require('react-dom')

const App = () => (
    <div className='app-container'>
      <div className='home-info'>
        <h1 className='title'>svideo</h1>
        <input className='search' type='text' placeholder='Search' />
        <button className='browse-all'> or Browse All </button>
      </div>
    </div>
)

ReactDOM.render(<App />, document.getElementById('app'))

```

At the moment, Webpack is running verrry slow. That's because Babel takes a long time to perform its transformations.

### Webpack Watch

We can make our development a bit easier by running `webpack --watch`. This will build our bundle much faster, and automatically on each save.

We'll make an NPM script for that as well: 

```json
  "scripts": {
    "test": "standard",
    "build": "webpack",
    "watch": "webpack --watch"
  }
```

## Linting With Webpack

Now, to allow Webpack to lint our code before it gets transformed, lets set up eslint for that task.

`.eslint.json`
```json
{
  "extends": ["standard", "standard-react"]
}

```

`webpack.config.js`
```js
  module: {
    preLoaders: [
      {
        test: /\.jsx?$/,
        loader: 'eslint-loader',
        exclude: /node_modules/
      }
    ],
    loaders: [
      {
        test: /\.jsx?$/,
        loader: 'babel-loader'
      }
    ]
  }
```

## preLoaders vs Loaders vs PostLoaders
We added `preLoaders` to our Webpack config. This will run the specified loaders before the normal loaders. In this case, we'll test for the same .js(x) files as the normal loaders, but we'll run `eslint-loader` on the files before `babel-loader`.

preLoaders get run first. They're meant to run before the trasformations and bundling take place. preLoaders are good for linting, style-checking, etc. which don't alter the code.

postLoaders might be useful for uglification and such, after the bundling and transformations took place.

## React Router

First of all, we'll move the Landing UI out of App, and into it's own component called `Landing`

```jsx
const React = require('react')

const Landing = () => (
  <div className='app-container'>
    <div className='home-info'>
      <h1 className='title'>svideo</h1>
      <input className='search' type='text' placeholder='Search' />
      <button className='browse-all'> or Browse All </button>
    </div>
  </div>
)

module.exports = Landing

```

Notice we still required React even though it is not used. This is because React is using `createElement` under the hood here.

Let's bring in the Router

```jsx
const React = require('react')
const ReactDOM = require('react-dom')
const Landing = require('./Landing')
const ReactRouter = require('react-router')

const { Router, Route, hashHistory } = ReactRouter

/* // The following variables are equivilant to the destructuring above
   // Router, Route, and hashHistory are properties of the ReactRouter object,
   // so this ES6 feature lets us pull out those properties as their own names in one step.
const Router = ReactRouter.Router
const Route = ReactRouter.Route
const hashHistory = ReactRouter.hashHistory 
*/


const App = () => (
  <div className='app-container'>
    <div className='home-info'>
      <h1 className='title'>svideo</h1>
      <input className='search' type='text' placeholder='Search' />
      <button className='browse-all'> or Browse All </button>
    </div>
  </div>
)

ReactDOM.render(<App />, document.getElementById('app'))

```

### Destructuring

Destructuring allows us to pull properties out of objects and use them as their default names:

```js
const ReactRouter = require('react-router')
const { Router, Route, hashHistory: hh} = ReactRouter
```

In that line, we now have declared `Router`, `Route`, and `hh` to use in our project. We just renamed `hashHistory` to `hh` in this example, so we're still pulling out hashHistory, but calling it hh.

Now, we'll take this a step furthur and take out all of the properties we need right in the require line:

```js
const { Router, Route, hashHistory } = require('react-router')
```

### Setting up our Routes

```js
const App = () => (
  <Router history={hashHistory}>
    <Route path='/' component={Landing} />
  </Router>
)
```

`App` recieves the `Router` component, which contains `Routes` as its children. The Router component has a history props which can take a number of types of history to ensure the back and forward buttons work in your browser. `hashHistory` is the easiest to use for client-side code, but later, we'll use `browserHistory`, and hopefully get rid of the hashes in our URL. Clean URL's are desirable.

Each `Route` receives a `path` prop as a string, and a `component` prop of the actual component you want that path to display.

In this current example, when a user goes to the home page, `/` , the Landing component will be displayed.

### hashHistory

When you open the home page route, you'll get a URL that looks like this:

`http://localhost:3000/#/?_k=lmavzj`

The `#/` is our actual route. If we set our path as `/landing`, we could navigate to `http://localhost:3000/#/landing` and get back something like:

`http://localhost:3000/#/landing?_k=lmavzj`

The hash is basically our anchor, and the gross charactors after the path name are for the Router's internal state, so if you pass that link with those charactors to anyone else, they'll get the same state.

Later, we'll use `browserHistory`, and that will go away.

## Importing JSON

React Router does not speak JSON natively, but we can bring in a JSON loader that does speak JSON.

First, we'll add a json loader to Webpack:

```js
    loaders: [
      {
        test: /\.jsx?$/,
        loader: 'babel-loader'
      },
      {
        test: /\.json$/,
        loader: 'json-loader'
      }
    ]
```

NOTE: After modifying `webpack.config.js`, make sure you restart `webpack --watch` or the NPM script for it in the terminal. It loads its loader from its config when it's first started up.


Next, we'll build our Search component.

Notice that it is a stateless component.

Just for fun:

```js
const React = require('react')
const shows = require('../public/data.json')

const Search = () => (
  <pre><code>
    {JSON.stringify(shows, null, 4)}
  </code></pre>
)

module.exports = Search

```

`shows` is a large data object in JSON with a bunch of Netflix shows.

`pre` means pre-formatted

`code` means code will be displayed

### JSON.stringify()

`JSON.stringify(object, null, 4)` turns an object into a string, null can take a replacer function for find and replace, and 4 is for indentations in spaces.

Then we just add our new `Search` component to `ClientApp`, as well as a new route for the `Search` component:

```jsx
const React = require('react')
const ReactDOM = require('react-dom')
const Landing = require('./Landing.jsx')
const Search = require('./Search.jsx')
const { Router, Route, hashHistory } = require('react-router')

const App = () => (
  <Router history={hashHistory}>
    <Route path='/' component={Landing} />
    <Route path='/search' component={Search} />
  </Router>
)

ReactDOM.render(<App />, document.getElementById('app'))

```

Now, while there isn't a link to the `/search` path in our displayed components yet, we can navigate to the `/search` page through the URL:

`http://localhost:3000/#/search`

And you'll see some nice formatted JSON:

```
{
    "shows": [
        {
            "title": "House of Cards",
            "year": "2013–",
            "description": "A Congressman works with his equally conniving wife to exact revenge on the people who betrayed him.",
            "poster": "hoc.jpg",
            "imdbID": "tt1856010",
            "trailer": "NTzycsqxYJ0"
        },
        {
            "title": "Daredevil",
            "year": "2015–",
            "description": "A blind lawyer with his other senses superhumanly enhanced fights crime as a costumed superhero.",
            "poster": "dd.jpg",
            "imdbID": "tt3322312",
            "trailer": "m5_A0Wx0jU4"
        },
        {
            "title": "Orange Is the New Black",
            "year": "2013–",
            "description": "The story of Piper Chapman, a woman in her thirties who is sentenced to fifteen months in prison after being convicted of a decade-old crime of transporting money for her drug-dealing girlfriend.",
            "poster": "oitnb.jpg",
            "imdbID": "tt2372162",
            "trailer": "th8WT_pxGqg"
        }
}
```

## Router Links

Now, we'll set up a link to `/search` in our `Landing` component.

before:

```jsx
const React = require('react')

const Landing = () => (
  <div className='app-container'>
    <div className='home-info'>
      <h1 className='title'>svideo</h1>
      <input className='search' type='text' placeholder='Search' />
      <button className='browse-all'> or Browse All </button>
    </div>
  </div>
)

module.exports = Landing

```

after:

```jsx
const React = require('react')
const { Link } = require('react-router') // require Link from react-router /

const Landing = () => (
  <div className='app-container'>
    <div className='home-info'>
      <h1 className='title'>svideo</h1>
      <input className='search' type='text' placeholder='Search' />
      <Link to='/search' className='browse-all'> or Browse All </Link> // use Link here instead of a button
    </div>
  </div>
)

module.exports = Landing

```

React router lets us link to things! After importing the `Link` property from `react-router`, we'll change the button element to a `Link` component. It takes a prop:

`to` is the route that the link will point to. This route should be declared in the main `Router` component in `ClientApp`. 

Now, when we click on the "or Browse All" button on the landing page, it will link to our `Search` component, which is a formatted JSON object for now. 

## Parsing JSON data in `Search` with `.map()`

Now, we'll update our `Search` component to show something more useful than formatted JSON. 

Angular has ng-repeat, and other frameworks and template engines have ways of repeating elements for data. React takes a more functional approach with `.map()`, a very useful ES5 function that works on arrays.

Here's how we'll use it in our stateless component:

```jsx
const React = require('react')
const data = require('../public/data.json')

const Search = () => (
  <div className='container'>
    {data.shows.map(show => {
      return <h3>{show.title}</h3>
    })}
  </div>
)

module.exports = Search

```

if you want to be extra clever, remember implicit returns from arrow functions?

Let's see it:

```js
const React = require('react')
const data = require('../public/data.json')

const Search = () => (
  <div className='container'>
    {data.shows.map(show => (
      <h3>{show.title}</h3> // No more return statement
    ))}
  </div>
)

module.exports = Search
```

Since we're putting normal braces around the JSX, and not curly-braces, the arrow function will just return whatever is in the braces automatically. no `return` required. This is "clever" so use with caution.

## More Markup to Dress up Our JSON

```jsx
const React = require('react')
const data = require('../public/data.json')

const Search = () => (
  <div className='container'>
    <div className='shows'>
      {data.shows.map(show => (
        <div className='show-card'>
          <img src={`public/img/posters/${show.poster}`} className='show-card-img' />
          <div className='show-card-text'>
            <h3 className='show-card-title'>{show.title}</h3>
            <h4 className='show-card-year'>({show.year})</h4>
            <p className='show-card-description'>{show.description}</p>
          </div>
        </div>
      ))}
    </div>
  </div>
)

module.exports = Search
```

Here, we used an ES6 template string for the image source.

The rest of the elements simply display the title, year, and description for each show inside of a "show-card"

## Code Smell

Looking at the `Search` component now, there is some code smells going on. Multiple concerns are being handled here all at once.

We're searching through all of the shows, AND handling the display of each show card all in one Component. We can do better.

## Passing Props From Parent to Child

`ShowCard.jsx`
```js
const React = require('react')

const ShowCard = (props) => (
  <div className='show-card'>
    <img src={`public/img/posters/${props.show.poster}`} className='show-card-img' />
    <div className='show-card-text'>
      <h3 className='show-card-title'>{props.show.title}</h3> // notice how props are used here
      <h4 className='show-card-year'>({props.show.year})</h4>
      <p className='show-card-description'>{props.show.description}</p>
    </div>
  </div>
)

module.exports = ShowCard

```

First, we cut and pasted the "show-card" div into our new `ShowCard` stateless component with `props` passed into the arrow function. We can now access the props being passed in like `props.show.poster` and `props.show.title`. In `Search`, the `show` props is being passed the current `show` object from the JSON file. Each iteration from map will be a different show.

`Search.jsx`
```js
const React = require('react')
const ShowCard = require('./ShowCard.jsx')
const data = require('../public/data.json')

const Search = () => (
  <div className='container'>
    <div className='shows'>
      {data.shows.map(show => (
        <ShowCard show={show} />
      ))}
    </div>
  </div>
)

module.exports = Search
```

Now, we can put a `ShowCard` component into the `Search` component, and `.map` will put the current show for each iteration into the `show` prop, which will be passed into the `ShowCard` component. That way, `show.title`, `show.description` will match the current show being mapped over.

## Props Down, Actions Up

Best practice is for props to be passed down from parents to children. Children shouldn't pass any data to the parents. A child prop should just tell the parent "Hey, something happened." and allow the parent to deal with it. That reduces the surface area for bugs since the child didn't change anything or pass any data, it just informed the parent of what happened so the bug must be in the parent in a lot of situations.

Bottom line, one way data flow is a key practice in React. 

Redux handles actions which the parent can handle, and pass down changes to the children.

We'll dive in to that later with Redux.

## Adding Keys (deprecated)

We've been getting warnings in the dev tools console that we're missing keys. Let's fix that.

in our `Search` component, we need to add a key to our `ShowCard` component element:

`Search.jsx`
```js
<ShowCard show={show} key={show.imdbID} />
```

This allows the virtual DOM's diffing algorithm to reuse elements that haven't changed if we want to rearrange them. They'll just get swapped efficiently without destroying, remaking them completely.

Now that we've added the `key` prop, the keys warning in the console is now gone.

## Adding `propTypes`

"Type-hinting" for React.

`propTypes` help you debug issues with components not recieving the correct type of prop.

If you try to pass a `bool` when the propType calls for an `object`, you'll get a warning in the console that prop that was passed was the wrong propType.

Lets declare a propType for the `show` prop in `ShowCard`:

`ShowCard.jsx`
```js
const React = require('react')

const ShowCard = (props) => (
  <div className='show-card'>
    <img src={`public/img/posters/${props.show.poster}`} className='show-card-img' />
    <div className='show-card-text'>
      <h3 className='show-card-title'>{props.show.title}</h3>
      <h4 className='show-card-year'>({props.show.year})</h4>
      <p className='show-card-description'>{props.show.description}</p>
    </div>
  </div>
)

ShowCard.propTypes = {           // lowercase 'propTypes'
  show: React.PropTypes.object   // UPPERCASE 'PropTypes'
}

module.exports = ShowCard
```

Now, if `show` is not an object, you'll get a warning in the console. This is usefull for debugging and documentation as well. 

### Watch the capitalization!

`Component.propTypes` has a camelCase "propTypes"

`React.PropTypes.type` has an UpperCase "PropTypes"

\#dealwithit

### Make a `propType` Required

In our example with `ShowCard`, it seems that our component simply would not function at all without a `show` prop, which needs to be an object of shows, so we're going make that prop **mandatory**:

`ShowCard.jsx`
```js
ShowCard.propTypes = {
  show: React.PropTypes.object.isRequired
}
```

Adding `isRequired` to the propType will allow React to throw an error if the propType is wrong, since without that object, the component cannot function.

## JSX Spread Operator `...`

If we wanted to pass each part of show like `title`, `poster`, and `description` individually, we can use the spread operator to make that more concise.

This is what we started with:
```js
const Search = () => (
  <div className='container'>
    <div className='shows'>
      {data.shows.map(show => (
        <ShowCard show={show} key={show.imdbID} />
      ))}
    </div>
  </div>
)
```

The `show` prop is revieving an object called `show` with properties like `poster` and `title`.

```jsx
const Search = () => (
  <div className='container'>
    <div className='shows'>
      {data.shows.map(show => (
        <ShowCard {...show} key={show.imdbID} />
      ))}
    </div>
  </div>
)
```

Now, instead of having `description={show.description}` and `poster={show.poster}` and on and on, just adding `{...show}` will *spread* out the `show` object for us to save us some typing. 

Now, our `ShowCard` component can go from:

```jsx
const ShowCard = (props) => (
  <div className='show-card'>
    <img src={`public/img/posters/${props.show.poster}`} className='show-card-img' />
    <div className='show-card-text'>
      <h3 className='show-card-title'>{props.show.title}</h3>
      <h4 className='show-card-year'>({props.show.year})</h4>
      <p className='show-card-description'>{props.show.description}</p>
    </div>
  </div>
)
```

to:

```jsx
const ShowCard = (props) => (
  <div className='show-card'>
    <img src={`public/img/posters/${props.poster}`} className='show-card-img' />
    <div className='show-card-text'>
      <h3 className='show-card-title'>{props.title}</h3>
      <h4 className='show-card-year'>({props.year})</h4>
      <p className='show-card-description'>{props.description}</p>
    </div>
  </div>
)
```

Instead of `props.show.title` and `props.show.poster`, we can shorten that to `props.title` and `props.poster`.

Now, we just have to update our `propTypes`:

## Destructuring PropTypes

```js
const { string } = React.PropTypes
// or 'const string = React.PropTypes.string' /
// same thing /

ShowCard.propTypes = {
  title: string.isRequired,
  description: string.isRequired,
  year: string.isRequired,
  poster: string.isRequired

}
```

To save even more typing, we destructured the `string` property from `React.PropTypes` so we can just type `string` instead of `React.PropTypes.string` over and over again. 

Finally, we'll add the `isRequired` property to each propType to throw an error if any propType is missing or not a string.

## Component Children with {props.children}

It would be nice to have a layout for our app that is shared accross pages. We'll build a Layout component:

Layout.jsx

```jsx
const React = require('react')

const Layout = (props) => (
  <div className='app-container'>
    {props.children}
  </div>
)

const { element } = React.PropTypes

Layout.propTypes = {
  children: element.isRequired
}

module.exports = Layout

```

Notice the use of propTypes here for the children.

Now anytime we have on the page

```js
<Layout>
  <ChildComponentOne />
  <ChildComponentTwo />
</Layout>
```

The ChildComponents are in fact the children.

This allows you to set up your navbar, a footer, widget, or what-have-you so that the children can change while the layout stays constant.

## Nested Routes

In our `ClientApp` component, our routes were set up like this:

```js
const App = () => (
  <Router history={hashHistory}>
    <Route path='/' component={Landing} />
    <Route path='/search' component={Search} />
  </Router>
)
```

Now, our `Layout` component will have a `/` path with children like this:

```js
const App = () => (
  <Router history={hashHistory}>
    <Route path='/' component={Layout}>
      <Route path='/' component={Landing} />
      <Route path='/search' component={Search} />
    </Route>
  </Router>
)
```

But now, the `Landing` component's path conflicts with the `Layout` path, which is its parent.

We can make `Landing` the `IndexRoute` to fix that. 

`ClientApp.jsx`
```js
const React = require('react')
const ReactDOM = require('react-dom')
const Landing = require('./Landing.jsx')
const Search = require('./Search.jsx')
const Layout = require('./Layout.jsx')
const { Router, Route, hashHistory, IndexRoute } = require('react-router')

const App = () => (
  <Router history={hashHistory}>
    <Route path='/' component={Layout}>
      <IndexRoute component={Landing} />
      <Route path='/search' component={Search} />
    </Route>
  </Router>
)

ReactDOM.render(<App />, document.getElementById('app'))
```

Notice that we added `IndexRoute` to the require statement for `react-router`, and we've changed the `Landing` component route from a `Route` to an `IndexRoute`.

You can even have *multiple* nested routes.

`Layout` here is the top level Route, so navigating to the root of the site `/`, `Layout` will be hit first since its path will match `/` no matter what.

After that, the Router will match the child routes to what it's given. Continuing with the `/` example, the parent route will match `/`, followed by the child `IndexRoute`, which is `/`

You can only have one `IndexRoute` per nesting.

No matter what path you navigate to right now, the parent route will always match because it's just `/`.

Everything is nested underneath `/`.

If you navigate to `/search`, that path's parent (`Layout`) will get hit first, followed by `Search`.

Last step is to remove the now duplicate `app-container` div from `Landing`

```js
const React = require('react')
const { Link } = require('react-router')

const Landing = () => (
  // gone
  <div className='home-info'>
    <h1 className='title'>svideo</h1>
    <input className='search' type='text' placeholder='Search' />
    <Link to='/search' className='browse-all'> or Browse All </Link>
  </div>
  // /gone (go back to the React Router section to see the removed div)
)

module.exports = Landing
```

## Introducing State 

`React.createClass` is usually one of the first concepts that people are exposed to with React, and it is very powerful. It gives you the tools to manage state, and mess with the life cycle of the components you're building.

On the other hand, stateless components are also very powerful and can accomplish a whole lot while reducing the surface area for bugs, and leaving out the baggage that may not be necessary for a lot of situation.

Bottom line: "State causes bugs."

State is needed for most UI, so let's do it responsibly.

First, lets make a nav-style header for our search page:

`Search.jsx`
```js
const Search = () => (
  <div className='container'>
    <header className='header'>
      <h1 className='brand'>svideo</h1>
      <input className='search-input' type='text' placeholder='Search' />
    </header>
    <div className='shows'>
      {data.shows.map(show => (
        <ShowCard {...show} key={show.imdbID} />
      ))}
    </div>
  </div>
)
```

We just added a `header` element which has a brand, and a search bar. They don't do anything yet, but the stick to the top of the page nicely. Very WWW.

So far, we've only been using **stateless function components** in this workshop.

Now, since we're about to use state, we can't use stateless components, so we'll have to change a few things.

To make **stateful** components, their are two ways to do it. The first way is using `React.createClass`

### `React.createClass`

Here is our new `Search` component after refactoring to use `React.createClass`

`Search.jsx`

```js
const Search = React.createClass({
  render () {
    return (
      <div className='container'>
        <header className='header'>
          <h1 className='brand'>svideo</h1>
          <input className='search-input' type='text' placeholder='Search' />
        </header>
        <div className='shows'>
          {data.shows.map(show => (
            <ShowCard {...show} key={show.imdbID} />
          ))}
        </div>
      </div>
    )
  }
})
```

We now have a render method that returns a component.

The second way uses ES6 classes:

`Search.jsx`

### An ES6 Class based approach

```js
class Search extends React.Component {
  render () {
    return (
      <div className='container'>
        <header className='header'>
          <h1 className='brand'>svideo</h1>
          <input className='search-input' type='text' placeholder='Search' />
        </header>
        <div className='shows'>
          {data.shows.map(show => (
            <ShowCard {...show} key={show.imdbID} />
          ))}
        </div>
      </div>
    )
  }
}

```

This has familiar syntax for people coming from OOP languages like Java, but this is all a lie. It's still prototypal inheritance in OOP clothing.

One drawback to JS classes is that they do not have autobinding. (we'll get back to that later)

We'll stick to `React.createClass` for now.

## Adding State

To start we'll add a new method to our component: `getInitialState ()`.

getInitialState returns an objects that will initialize our initial state for this component.

### First, some fun

```js
const Search = React.createClass({
  getInitialState () {
    return {
      searchTerm: 'this is my search term'
    }
  },
  render () {
    return (
      <div className='container'>
        <header className='header'>
          <h1 className='brand'>svideo</h1>
          <input value={this.state.searchTerm} className='search-input' type='text' placeholder='Search' />
        </header>
        <div className='shows'>
          {data.shows.map(show => (
            <ShowCard {...show} key={show.imdbID} />
          ))}
        </div>
      </div>
    )
  }
})
```

In this example, we actually **broke** our input form. anything you try to change something, React sees the change and re-renders that element back to its initial state, which right now is 'this is my search term' as quick as you can type in a new character, React changes it right back to the state it is supposed to be in which is its inital state. Pretty wild. 

This is one-way data-binding in action. The component is rendering the UI, so in this case, you *cannot* change the value of input box because the state of the input's value in React is hard-coded to be that initial string in this example. 

You try to change it, React will change it right back before you can even see your change.

React is saying essentially "this is *your* UI, you need to handle your own events"

Let's handle our own events.

```js
const Search = React.createClass({
  getInitialState () {
    return {
      searchTerm: 'this is my search term'
    }
  },
  handleSearchTermEvent (event) {
    this.setState({ searchTerm: event.target.value })
  },
  render () {
    return (
      <div className='container'>
        <header className='header'>
          <h1 className='brand'>svideo</h1>
          <input
            value={this.state.searchTerm} 
            className='search-input'
            type='text'
            placeholder='Search'
            onChange={this.handleSearchTermEvent} />
        </header>
        <div className='shows'>
          {data.shows.map(show => (
            <ShowCard {...show} key={show.imdbID} />
          ))}
        </div>
      </div>
    )
  }
})
```

We just added a new method `handleSearchTermEvent ()` which will change the state of `searchTerm` from its initial state to `event.target.value`. This event is not an actual DOM event, just a synthetic event that React perfectly emulates.

In the input element, we added an `onChange` attribute to call the `handleSearchTermEvent` method anytime their is a change in the input. The current changing event is fired into `handleSearchTermEvent (event)` which changes the state of `searchTerm` using React's `setState` method.

If you change the `h1` brand element from "svideo" to `{this.state.searchTerm}` you'd be able to see it change to match whatever you type into the input in real time as the state changes.

### No Black Magic

This is powerful because their isn't much black magic that can de-rail you if their is a bug in the black box. 

You're handling your own events so if there is a bug in `handleSearchTermEvent`, where is it? Its only a few lines up and you wrote it yourself. You don't have to rely on calling methods from a magical API which just does everything for you out of the box, while leaving you at a loss if the API doesn't work the way you expect, or worse, if the API method has a bug. 

All of our concerns are right here in this component.

## Auto Binding in `createClass` vs manual binding in `class` syntax

We are able to use keyword `this` easily in `React.createClass` because it is auto-binding it for you.

`Search` is our context in this case.

The `class` syntax does not do this for you. You need to explicitly bind it.


## Filtering our Search Results

We added a `.filter()` function to filter the videos based on the state of `searchTerm`.

```js
const Search = React.createClass({
  getInitialState () {
    return {
      searchTerm: '' // searchTerm should still be initiated even though it's blank to start, otherwise it would be 'undefined' which is not what we want.
    }
  },
  handleSearchTermEvent (event) {
    this.setState({ searchTerm: event.target.value })
  },
  render () {
    return (
      <div className='container'>
        <header className='header'>
          <h1 className='brand'>svideo</h1>
          <input
            value={this.state.searchTerm}
            className='search-input'
            type='text'
            placeholder='Search'
            onChange={this.handleSearchTermEvent} />
        </header>
        <div className='shows'>
          {data.shows
            .filter(show => `${show.title} ${show.description}`
              .toUpperCase()
              .indexOf(this.state.searchTerm.toUpperCase()) >= 0) // true? return the show! false? ignore the show.
            .map(show => (
              <ShowCard {...show} key={show.imdbID} />
          ))}
        </div>
      </div>
    )
  }
})
```

In the div where the shows are populated, we've added a `filter` function to compare the show title, along with the show description words, to the search term currently in the component's state at `searchTerm`. `show.title`, `show.description`, and our `searchTerm` state were made upper case to normalize the strings for comparison. `filter` in this case is simply seeing if `indexOf` returns -1 or something higher. If `indexOf` returns a number greater than or equal to zero, that's a match, so `filter` will return the current show since it's current comparison turned out to be true. If the `searchTerm` is not found in either the `title` or `description`, `indexOf` will produce `-1` which means that `filter`'s current comparison is false, so the current show will not be returned.

A bit of "clever" code here, but it's not very complex.

Even more simply, if the searchTerm is found in either the show.title or show.description, the current show will be returned. If the searchTerm isn't found in either, the show won't be returned.

Every time you type a character into the input on the page, the filter function will run as you type.

`render` will be running A LOT.

If you had a much larger library of shows to search through, you'd want to debounce that filter so it would only run once every 500ms or similar.

React's encouragement of functional programming allowed us to create a performant dynamic search feature without much effort.

## On `getInitialState ()`, Just Use It

It's not a hard requirement to use `getInitialState` rather than initializing state variables later in the component, but it is highly recommended. Initializing all of the state that you plan on tracking within your component using `getInitialState` is great documentation for your future self or other developers who will be touching the code in the future. 

## Testing React

### Our Testing Toolchain

Mocha is the test-runner, 

Chai is the assertion library, 

Enzyme is a collection of extra testing utilities for React.

### Configuring Mocha

Right now, we have our code set up to run through Babel in order to run, so we need our code to run through Babel on the Node side of our project as well, or else it won't work for our tests.  NodeJS still doesn't support all of the ES6 features that we're using.

We'll perform a "hack" to get this to work.

First, we'll need to create a `test` folder in the root directory.

**That folder MUST be called exactly `test`.** That folder is what Mocha is going to look for to find the tests.

Inside `test`, we'll create a directory called `helpers`. The name `helpers` isn't mandatory for Mocha, it can be called whatever you'd like.

Inside helpers, we'll create `setup.js` for this "hack":
```js
require('babel-register')
require('babel-polyfill')

global.document = require('jsdom').jsdom('<body><div id="app"></div></body>')
global.window = document.defaultView
global.navigator = window.navigator

```
(Code by Kent Dodd)

`global` is Node's global variable. Use with caution. In fact, just don't use it unless absolutely necessary.

In this case, we're using these globals to "spoof" the browser's globals using `jsdom`. Now, when React reaches for `document` or `window` as it would in a browser, React will find those global variables it's expecting.

This will allow us to run React as if it was in a browser, even though it's in Node land. The ole' switcheroo.

## Writing Our First Test

In the `test` folder, we'll create `app.spec.js`.

The reason we're using the `.js` extention instead of the `.jsx` extention here, is because with `.js`, we won't have to configure Mocha to use `.jsx`.

`spec` is not important as a word to Mocha, but its a nice convention for searching for all tests in your projects.

`App.spec.js` 
```js
/* eslint-env mocha */

const { expect } = require('chai')

describe('<Search />', () => {
  it('should pass', () => {
    expect(1 + 1 === 2).to.be.true
  })
})

```

The comment `/* eslint-env mocha */` at the top tells eslint that we're using Mocha in this file, so ignore all of Mocha's variables that are not declared here. 

We then deconstruct the `expect` property from `chai` since that's all we need from `chai` for the moment.

The actual tests will be in BDD style, using describe/it syntax.

Chai's expect assertions read like english. In this example, we "expect 1 + 1 === 2 to be true". In code, that statement is `expect(1 + 1 === 2).to.be.true` Easy.

## Running Tests

Since we have a `test` directory, Mocha knows to just check that folder, find all `.js` files, and run them. No config needed. All you need to do is run `mocha` in the command line. 

Since we have a setup file for `jsdom`, we'll need to tell `mocha` to run that file first, before running our tests:

```bash
$ mocha --require test/helpers/setup.js
```

Nyan cat mode!
```bash
$ mocha -R nyan --require test/helpers/setup.js
```

Sadly, Nyan mode won't list the names of passing tests, so its not as useful.

A failing test:

```js
describe('<Search />', () => {
  it('should pass', () => {
    expect(1 + 1).to.equal(5)
  })
})
```

will output:

```bash
  1) <Search /> should pass:

      AssertionError: expected 2 to equal 5
      + expected - actual

      -2
      +5
      
      at Context.<anonymous> (test/App.spec.js:7:22)
```

It will tell you the expected output versus the actual output.

Adding an `x` to tests or blocks like `xit()` or `xdescribe()` will tell mocha to skip that test or block. The skipped tests or blocks will still show up in the output as "pending".

### Git digression

`git add -A` adds everything that changed in the repo to the staged commit, including deletions and changes higher up in the directory structure.

`git add .` won't add deletions or changes in parent directories, even if they're in the same repo.

`git commit --amend` lets you edit a commit.

`git log` shows most recent commits.

### Updating NPM scripts

Now that we have mocha set up for testing, we need to move `standard` to a `lint` script since it's currently the test script. We'll make our `mocha` one-liner the `test` script:

```js
  "scripts": {
    "test": "mocha --require test/helpers/setup.js",
    "lint": "standard",
    "build": "webpack",
    "watch": "webpack --watch"
  },
```

## Writing React Tests

Let's write a real test for a React component. We'll start with `Search`.

```js
const { expect } = require('chai')
const React = require('react')
const Search = require('../js/Search.jsx')
const { shallow } = require('enzyme')

describe('<Search />', () => {
  it('should render the brand', () => {
    const wrapper = shallow(<Search />)
  })
})

```

We brought in `React`, `Search`, and `shallow` out of enzyme.

### Using enzyme's `shallow` feature

`shallow` is going to render the `<Search />` component, but *not* its children.

If you look at `Search.jsx`, Search has a number of `ShowCard` components as children, so we don't want enzyme to reach beyond the `Search` component for our test. 

We can test `ShowCard` seperately.

In other words, `shallow` is *only* going to render what is inside of `Search` itself. It won't render other components inside of it.

`shallow` will give us "stubs" for each `ShowCard` instance instead of actually rendering them.

> There are different "depths" of rendering that enzyme can perform depending on what we're testing. Here, we're just testing this specific, individual component, so shallow is all we need. It's faster than rendering all children, and we don't need to worry about a test failing because of a child. The children can be tested seperately.  Later, we'll try out the other depths of rendering to test other functionalities of components interacting with their children.

So now that `shallow` rendered `Search` for us, lets write a test:

```js
describe('<Search />', () => {
  it('should render the brand', () => {
    const wrapper = shallow(<Search />)
    expect(wrapper.contains(<h1 className='brand'>svideo</h1>)).to.be.true
  })
})

```

Here, `wrapper` is essentially a rendered version of `Search`.

### `.contains()`

Using `.contains()` we can say that we expect rendered `Search` to *contain* `<h1 className='brand'>svideo</h1>`, which is our brand. 

It doesn't matter where in the component that brand markup is, it just needs to have been rendered within this component for `.contains()` to return `true`.

### debugging `.wrapper()`

`console.log(wrapper.debug())` will show the html which it rendered. One interesting note is that if you're using shallow, you can see the props that are passed to child components, but those child components are still stubs, and not rendered HTML. Could be useful.

### A Second Test, Checking if All ShowCards Rendered

```js
describe('<Search />', () => {
  it('should render the brand', () => {
    const wrapper = shallow(<Search />)
    expect(wrapper.contains(<h1 className='brand'>svideo</h1>)).to.be.true
  })

  it('should render as many shows as there are data for', () => {
    const wrapper = shallow(<Search />)
    expect(wrapper.find(ShowCard).length).to.equal(shows.length)
  })
})
```

For this second test, we're testing to see if all of the shows in our data end up being rendered as `ShowCard`s. 

`wrapper.find(ShowCard)` will return an array of all the ShowCards rendered. We can use `.length` to count them. 

We expect that the length of that array of ShowCards `.to.equal` the length of the array of shows. 


### testing static methods

If you wanted to test the `.filter` method in `Search`, you could separate that function into a separate module that you could require in anywhere. That way, you wouldn't need to mess with React at all for testing.

You could use a component's `static` method too, which essentailly adds a static method to the component's prototype so that method is shared across every instance of that component, unlike normal component methods which get their own instance of each method instead of sharing.

```js
const Search = React.createClass({
  getInitialState () {
    return {
      searchTerm: ''
    }
  },
  static: {
    myFilter: function () {
      // filter function shared with all Search components
    }
  }
  handleSearchTermEvent (event) {
    this.setState({ searchTerm: event.target.value })
    // This Search instance's handleSearchTermEvent function. Not shared.
  },
  ...
})
```

Static isn't very useful in components, it just adds complexity. You might be better off just using modules for static functions instead.

## Testing With Events

`shallow` is useful for checking that our components are rendering to HTML markup correctly, but it basically just returns a string of markup that we can call methods on to look around. 

If you want to actually interact with the component during testing, you need to do more than use `shallow`. `shallow` doesn't have events.

`enzyme` has some nice jQuery-like syntax to make it easy to work with.

First off, will bring in `mount` from enzyme. You can do essentially the same things with mount that you can with `shallow`, but mount is quite a bit slower, so it's better to use `shallow` for simple markup checking.

```js
  it('should filter correctly given new state', () => {
    const wrapper = mount(<Search />)
    const input = wrapper.find('.search-input')
    input.node.value = 'house'
    input.simulate('change')
    expect(wrapper.state('searchTerm')).to.equal('house')
    expect(wrapper.find('.show-card').length).to.equal(2)
  })
```

We can wrap the rendered `<Search />` with mount just like shallow, and look how `.find` is used.

`.find` is grabbing the `search-input` class just like jQuery! Now we can programmically interact with it.

So in the next line, we're changing the `value` node from `{this.state.searchTerm}` to `'house'` for our test.

React won't sense this change automatically here, so we'll simulate a DOM 'change' event in the input with `input.simulate('change')`.

For the `expect`s, we want the state of `searchTerm` to have been changed to equal 'house', and that only 2 `.show-cards` will be rendered with a search term of 'house.'

## Test Coverage

NYC is a tool that will show us how much of our code is covered by unit testing. 

It's an interesting metric to look at, but it is silly to actively push for 100% coverage all the time. 

to run: 

```bash
 $ nyc --reporter=lcov --reporter=text --reporter=html --require babel-register --extension .jsx npm test
```

This will generate a coverage report in the terminal as well as a nice visual report in HTML in a coverage folder in the root of the project.

## Brian Holt's Thoughts on Unit Testing React

At netflix, he never unit tests React, just because the UI evolves and changes so rapidly that by the time they take the time writing unit tests, they're already out of date.

Any business type logic that deals with data, like "if a user is not logged in, show them this data", they take that logic out of react, put it in a module, and test the hell out of it.

Netflix just doesn't test React logic that generates markup.

They test the things that generate data, that are then put into React.

They try to keep their React components free of any of that type of logic.

Those modules can be able to be used everywhere then.

So in short, he pulls out the logic and tests it. He doesn't test React UI code generating markup.

### Testing In General (Op-Ed)

>Brians controversial opinion is to first, test the "happy path". Make sure everything is working they way it *should* work. 

>Test edge cases you expect to be frequent, or very possible. Like if you expect errors to occur in some situations, test them.

>After that, wait until it breaks. Then, fix it and then add a unit test so that it doesn't happen again, and move on.

>That lets him write the least amount of unit tests possible. It will regress at some point, but regression is prevented from happening again.

### Hot Module Reload

Not fully working at the time of this workshop, it wasn't working with stateless functional components, so it's worth avoiding since only stateful components will work out of the box.

## Marshalling Data in React; Route Parameters

Now, we're going to make a new route as a component called `Details`.

We'll try the ES6 `class` syntax this time.

`Details.jsx`
```js
const React = require('react')

class Details extends React.Component {
  render () {
    return (
      <div className='container'>
        <h1>lololhi</h1>
      </div>
    )
  }
}

module.exports = Details

```

Adding the new route:

`ClientApp.jsx`
```js
const React = require('react')
const ReactDOM = require('react-dom')
const Landing = require('./Landing.jsx')
const Search = require('./Search.jsx')
const Layout = require('./Layout.jsx')
const Details = require('./Details.jsx') // added Details.jsx /
const { Router, Route, hashHistory, IndexRoute } = require('react-router')

const App = () => (
  <Router history={hashHistory}>
    <Route path='/' component={Layout}>
      <IndexRoute component={Landing} />
      <Route path='/search' component={Search} />
      <Route path='/details/:id' component={Details} /> // new route with a param
    </Route>
  </Router>
)

ReactDOM.render(<App />, document.getElementById('app'))
```

This is similar to how Express uses params. The `/:id` shows that the `/details` route is expecting an `id` as a param, which it can use to look up the correct details.

The `:id` is going to be passed into the route, and the route can deal with it.

Each TV show will be getting its own details page, and we want the details page to be flexible enough to handle any one of the shows so we don't have to make an individual route for each show.

This adds some flexibility to the router.

If we navigate to `http://localhost:3000/#/details/2343` right now, we'd get the details page reading `lololhi`, since any `:id` will link to this page. We haven't done anything with the id yet in the `Details` component, so it will just deliver that same message no matter what we pass as an id.

### Ryan Florence debug trick

The `<pre><code>JSON.stringify(this.props, null, 4)</pre></code>`
trick is very useful for debugging react, since it will update with state changes in real time.

Adding Ryan Florence's debugging trick to `Details`:
```js
const React = require('react')

class Details extends React.Component {
  render () {
    return (
      <div className='container'>
        <pre><code>
          {JSON.stringify(this.props, null, 4)}
        </code></pre>
      </div>
    )
  }
}

module.exports = Details
```

This is now what we get back when we navigate to the `/details/alsdf`?_k=uk89rm in the browser:
```json
{
   "history":{

   },
   "location":{
      "pathname":"/details/alsdf",
      "search":"",
      "hash":"",
      "state":null,
      "action":"POP",
      "key":"uk89rm",
      "query":{

      },
      "$searchBase":{
         "search":"",
         "searchBase":""
      }
   },
   "params":{
      "id":"alsdf"
   },
   "route":{
      "path":"/details/:id"
   },
   "routeParams":{
      "id":"alsdf"
   },
   "routes":[
      {
         "path":"/",
         "indexRoute":{

         },
         "childRoutes":[
            {
               "path":"/search"
            },
            {
               "path":"/details/:id"
            }
         ]
      },
      {
         "path":"/details/:id"
      }
   ],
   "children":null
}
```

To make that pretty, we added a style to the container div:
```js
class Details extends React.Component {
  render () {
    return (
      <div style={{textAlign: 'left'}} className='container'> // the textAlign style is in an OBJECT inside of the expression. Very important!
        <pre><code>
          {JSON.stringify(this.props, null, 4)}
        </code></pre>
      </div>
    )
  }
}
```

Notice the `params` property:

```json
  "params":{
    "id":"alsdf"
  },
```

This allows you access to that id passed to `/details`. What ever is passed to that route, you have access to it with the name defined in the router, in this case: `:id`. The param is like a variable which is defined when something is passed in its place to the route.

path: `/details/:id`
passed param: `/details/alsdf`

`params.id = 'alsdf'`

the id is exposed via params.

## Sharing Data Between Components & the Data Tunneling Problem

We have a `data.json` the has all of our data. If we were getting this data from a server, we would have a problem since both the `Search` component, and the `Details` component need to access the same data.

Two components that don't care about each other, care about the same pieces of data.

Making both components make AJAX requests for the same data would be *bad*.

One solution is to push the `shows` data up to the most common ancestor, `ClientApp` in this case, and then via `props`, pass the data down to both components so they don't have to AJAX for it themselves, seperately.

This "data tunning" problem is everywhere in React.

Let's solve it.

`ClientApp.jsx`
```js
const React = require('react')
const ReactDOM = require('react-dom')
const Landing = require('./Landing.jsx')
const Search = require('./Search.jsx')
const Layout = require('./Layout.jsx')
const Details = require('./Details.jsx')
const { Router, Route, hashHistory, IndexRoute } = require('react-router')
const { shows } = require('../public/data') // added our show data to the main app component. All we need here is 'shows' /

const App = () => (
  <Router history={hashHistory}>
    <Route path='/' component={Layout}>
      <IndexRoute component={Landing} />
      <Route path='/search' component={Search} shows={shows} /> // added 'shows' as a prop, and passing the shows object into the shows prop for the Search components. (confused yet? shows (prop) and shows (object) have the same name for convenience) 
      <Route path='/details/:id' component={Details} />
    </Route>
  </Router>
)

ReactDOM.render(<App />, document.getElementById('app'))

```

`<Route path='/search' component={Search} shows={shows} />`

Now, the `shows` object of the data we need is being passed from parent (`ClientApp`) to child (`Search`). `shows` (object) can now be passed to any child component as a `prop`, and they all can share the same object. 

Now that we're passing a `shows` prop with the `shows` object to the `Search` component, let's update it:

We'll remove `const data = require('../public/data.json')`

and we'll change:

`Search.jsx`

```js
        <div className='shows'>
          {data.shows            // from 'data.shows' ... 
            .filter(show => `${show.title} ${show.description}`
              .toUpperCase()
              .indexOf(this.state.searchTerm.toUpperCase()) >= 0)
            .map(show => (
              <ShowCard {...show} key={show.imdbID} />
          ))}
        </div>
```

to:

`Search.jsx`

```js
        <div className='shows'>
          {this.props.shows       // to 'this.props.shows' ...
            .filter(show => `${show.title} ${show.description}`
              .toUpperCase()
              .indexOf(this.state.searchTerm.toUpperCase()) >= 0)
            .map(show => (
              <ShowCard {...show} key={show.imdbID} />
          ))}
        </div>
```

> NOTE: this.props.shows DOESN'T WORK (see **this.props.route.shows** below)

Now, instead of locally requiring the data in the `Search` component file, it's receiving the data from it's parent through `props`

BUT, since we started referencing something in `props` within our component, our standard linter is going to yell at us.

Time to add `propTypes`.

## Adding `propTypes` Within a `createClass` Component

Since this is a `createClass` style component, we can add `propTypes` to the component itself, under `getInitialState`.

Let's see how this looks in context:

```js
const React = require('react')
const ShowCard = require('./ShowCard.jsx')
const { arrayOf, object } = React.PropTypes // destructured arrayOf and object from React.PropTypes /

const Search = React.createClass({
  getInitialState () {
    return {
      searchTerm: ''
    }
  },
  propTypes: {                // propTypes INSIDE our component!
    shows: arrayOf(object)
  },
  handleSearchTermEvent (event) {
    this.setState({ searchTerm: event.target.value })
  },
  render () {
    return (
      <div className='container'>
        <header className='header'>
          <h1 className='brand'>svideo</h1>
          <input
            value={this.state.searchTerm}
            className='search-input'
            type='text'
            placeholder='Search'
            onChange={this.handleSearchTermEvent} />
        </header>
        <div className='shows'>
          {this.props.shows
            .filter(show => `${show.title} ${show.description}`
              .toUpperCase()
              .indexOf(this.state.searchTerm.toUpperCase()) >= 0)
            .map(show => (
              <ShowCard {...show} key={show.imdbID} />
          ))}
        </div>
      </div>
    )
  }
})

module.exports = Search
```

We brought in what we need from `React.PropTypes`, which in our case here is `arrayOf` and `object` to verify we get an array of objects from the `shows` prop. 

Notice that it isn't required right now. If the `shows` props doesn't deliver an array of object, it will throw a warning in the console--not an error.

### this.props.route.shows

EDIT:

`this.props.shows` was undefined. 

`this.props.route.shows` ended up working ¯\_(ツ)_/¯

```js
  <div className='shows'>
    {this.props.route.shows
      .filter(show => `${show.title} ${show.description}`
        .toUpperCase()
        .indexOf(this.state.searchTerm.toUpperCase()) >= 0)
      .map(show => (
        <ShowCard {...show} key={show.imdbID} /> 
    ))}
  </div>
```

May have to investigate this further. Maybe to keep the props passed throuth the Router separate from the props passed in to the component directly?

Lastely, we need to update our `propTypes`:

```js
  propTypes: {
    route: object
  },
```

We can now get rid of `arrayOf` in the React.PropTypes destructuring since route is an object.

`const { object } = React.PropTypes`

Now, everything works!

If you open the react dev tools on the `/search` page, you'll notice that there is no `shows` prop listed. If you open the `route` prop however, you'll find the `shows` prop within, and it will have the array of show objects we're looking for. 

### Adding the `shows` object to `Details` 

We have a dilema here. 

```js
const { shows } = require('../public/data')

const App = () => (
  <Router history={hashHistory}>
    <Route path='/' component={Layout}>
      <IndexRoute component={Landing} />
      <Route path='/search' component={Search} shows={shows} />
      <Route path='/details/:id' component={Details} />
    </Route>
  </Router>
)
```

`Details` only cares about ONE show, based on the show id. There are multiple ways we can pass that show in which would work.

#### Passing the whole object down

We could pass all of the shows in the `shows` object into `Details`, and let `Details` worry about picking out the one show it needs based on the id. This could be acceptable for certain use cases, like if you wanted to pass in a bunch of other shows to for reccomendations based on the single show displayed. Totally valid.

#### Using a method in the Parent to do the work

Another way would be to create a method inside `App` to fetch the correct show based on an id presented by `Details`. After someone navigates to `/details/someID`, `Details` can tell the parent `App` "Hey, here's an `id` I just received, please give me the correct show!" and the parent can look up the correct show based on that `id` and and say to the child `Details` "OK, here's the show you're looking for", or "Sorry, that `id` doesn't represent anything I know about".

That way, the child only needs to worry about calling a function, and it doesn't have to worry about matching an id to a show.

Also a valid decision.

## Creating a method in parent component `App` to share data with children

App is going to have a method, so we'll need to refactor it to be a stateful component. We'll use the `createClass` style.

```js
const React = require('react')
const ReactDOM = require('react-dom')
const Landing = require('./Landing.jsx')
const Search = require('./Search.jsx')
const Layout = require('./Layout.jsx')
const Details = require('./Details.jsx')
const { Router, Route, hashHistory, IndexRoute } = require('react-router')
const { shows } = require('../public/data')

const App = React.createClass({
  render () {
    return (
    <Router history={hashHistory}>
      <Route path='/' component={Layout}>
        <IndexRoute component={Landing} />
        <Route path='/search' component={Search} shows={shows} />
        <Route path='/details/:id' component={Details} />
      </Route>
    </Router>
    )
  }
})

ReactDOM.render(<App />, document.getElementById('app'))

```

Next, we'll add an `assignShow` method, and call it in an `onEnter` event in the `/details/:id` route.

```js
const App = React.createClass({
  assignShow (nextState, replace) {
    const showArray = shows.filter( (show) => show.imdbID === nextState.params.id )

    if (showArray.length < 1) {
      return replace('/')
    }

    Object.assign(nextState.params, showArray[0])
    return nextState

  },
  render () {
    return (
    <Router history={hashHistory}>
      <Route path='/' component={Layout}>
        <IndexRoute component={Landing} />
        <Route path='/search' component={Search} shows={shows} />
        <Route path='/details/:id' component={Details} onEnter={this.assignShow} />
      </Route>
    </Router>
    )
  }
})
```

This way, any time the details route is *entered*, `this.assignShow` will get run. 

`nextState` can be manipulated before the route is entered, which is useful for performing logic before the new route loads. This will let us set a show to tag along into the route during the transition.

In the `assignShow` method, we're filtering the `shows` object by comparing the current `show`'s imdbID value with `nextState.params.id`, which comes from the id passed to `/details/:id` in the router. The show's id that matches the `/details/:id` gets returned. Ideally, the returned `showArray` will be an array of 1.

Then, we'll check to see if the passed `:id` matches any of our shows. If the length of `showArray` is less than 1, no show was found, so we'll simply redirect the route to the homepage using `replace(/)`, which we also passed into the `assignShow` method. `replace()` is a method from React Router that lets you redirect to a different route than what was requested. Normally, we'd redirect to a 404 show not found type page in this use case, but we'll redirect to the home page to keep things simple.

If a show is found, then again, `showArray` should have the found show at `showArray[0]` 

We'll use `Object.assign` to assign all of the properties of the second argument to the first, meaning that the show that was matched will have all of its properties added to `nextState.params`.

So now, `nextState.params` will contain the first show that was matched.

Object.assign is very useful.

One caveat is that Object.assign is mutating `nextState` which isn't very functional, but works here since nothing else is touching it. If we wanted to return a new `nextState`, we'd need to essentially copy it and return the new mutated copy in a performant way.

No need to worry about that right now, since there's no reason to think that mutating here right now will cause any bugs.

### Organizing a stateful component

Brian Holt organizes his stateful components in the following order:

1. getInitialState
2. all lifecycle methods (like componentDidMount, or componentWillMount, etc.)
3. personal methods
4. render

## Recieving params in `Details`

```js
class Details extends React.Component {
  getInitialState () {

  }
  render () {
    return (
      <div style={{textAlign: 'left'}} className='container'>
        <pre><code>
          {JSON.stringify(this.props.params, null, 4)}
        </code></pre>
      </div>
    )
  }
}

const { object } = React.PropTypes

Details.propTypes = {
  params: object.isRequired
}


```
Now, when we navigate to `/details/tt1856010`, that matches House of Cards, so thats the object we can access through `this.props.params` in `Details`. The single show is the only param that was assigned and returned in `nextState` as `nextState.params`, so that's all we see. The Router gave this to us through the `params` prop. 

```js
{
    "id": "tt1856010",
    "title": "House of Cards",
    "year": "2013–",
    "description": "A Congressman works with his equally conniving wife to exact revenge on the people who betrayed him.",
    "poster": "hoc.jpg",
    "imdbID": "tt1856010",
    "trailer": "NTzycsqxYJ0"
}
```

Notice too that we added the propType for `params` so that standard won't yell at us.

Since this is an ES6 class style component, we added propTypes underneath the component.

We added `isRequired` to show other developers that without a param, this component will be essentially useless.

## Finshing `Details`

```js
class Details extends React.Component {
  getInitialState () {

  }
  render () {
    const params = this.props.params || {}
    const { title, description, year, poster, trailer } = params
    return (
      <div className='container'>
        <header className='header'>
          <h1 className='brand'>svideo</h1>
        </header>
        <div className='video-info'>
          <h1 className='video-title'>{title}</h1>
          <h2 className='video-year'>({year})</h2>
          <img className='video-poster' src={`public/img/posters/${poster}`} />
          <p className='video-description'>{description}</p>
        </div>
        <div className='video-container'>
          <iframe src={`https://www.youtube-nocookie.com/embed/${trailer}?rel=0&amp;controls=0&amp;showinfo=0`}
            frameBorder='0'
            allowFullScreen>
          </iframe>
        </div>
      </div>
    )
  }
}
```

Note the const `params` declaration. This is so if `this.props.params` ends up undefined, an empty UI will be shown to our users instead of a blank page, since an undefined `this.props.params` would cause React to crash.

Also note the deconstruction used for `params`. This lets us use {title} instead of {params.title}. It all comes down to personal taste. 

an object spread like { ...params } will not work here since spreads in ES6 are only for arrays, though object spreads may land in ES2017.

For the trailer, we'll make an iframe for youtube using that annoying URI.

## Creating a Header component

Looking at `Details` and `Search`, each component has the same `<header>` elements. That signals that we should create a new `Header` component that can be reused.

That way, no matter how many pages we have, we can change the header in one place, instead of having to change it all over the app. This will also make `Header` more testable and extendable.

We'll break this out into a separate component:

```js
  <header className='header'>
    <h1 className='brand'>svideo</h1>
  </header>
```

Here's what the new `Header` component looks like:

```js
const React = require('react')
const { Link } = require('react-router')

const Header = React.createClass({
  render () {
    return (
      <header className='header'>
        <h1 className='brand'>
          <Link to='/' className='brand-link'>
           svideo
          </Link>
        </h1>
      </header>
    )
  }
})

module.exports = Header
```

We also make `svideo` into a link to the homepage, since that is an expected behavior in modern UI's.

Now, we can replace the header element in `Details` to our new `Header`:

```js
const React = require('react')
const Header = require('./Header.jsx')

class Details extends React.Component {
  getInitialState () {

  }
  render () {
    const params = this.props.params || {}
    const { title, description, year, poster, trailer } = params
    return (
      <div className='container'>
        <Header />
        <div className='video-info'>
          <h1 className='video-title'>{title}</h1>
          <h2 className='video-year'>({year})</h2>
          <img className='video-poster' src={`public/img/posters/${poster}`} />
          <p className='video-description'>{description}</p>
        </div>
        <div className='video-container'>
          <iframe src={`https://www.youtube-nocookie.com/embed/${trailer}?rel=0&amp;controls=0&amp;showinfo=0`}
            frameBorder='0'
            allowFullScreen>
          </iframe>
        </div>
      </div>
    )
  }
}

const { object } = React.PropTypes

Details.propTypes = {
  params: object.isRequired
}

module.exports = Details

```

Now, when we navigate to `http://localhost:3000/#/details/tt1856010`, it still works, and we can click on the `svideo` brand to take us home.

You could have put the `Header` into the `Layout` component to put it on every page, but the landing page doesn't have a header, so we'll leave the `Header` out of the `Layout` component.

## Adding a back button

```js
const Header = React.createClass({
  render () {
    return (
      <header className='header'>
        <h1 className='brand'>
          <Link to='/' className='brand-link'>
           svideo
          </Link>
        </h1>
        <h2 className='header-back'>
          <Link to='/search'>
            Back
          </Link>
        </h2>
      </header>
    )
  }
})
```

The new `Link` inside the new h2 will allow the user to navigate back to the `/search` page after viewing a `Details` page.

## Making a reusable component "flexible"

`Search`'s header had some different code than in `header` (the element, not component) than `Details` 

`Search.jsx`
```js
  <header className='header'>
    <h1 className='brand'>svideo</h1>
    <input
      value={this.state.searchTerm}
      className='search-input'
      type='text'
      placeholder='Search'
      onChange={this.handleSearchTermEvent} />
  </header>
```

`Search` has an input element that is not in `Details`.

Both share some similar code which we'll reuse, but we'll need to add some props to make our `Header` component a bit more flexible.

We want to either show the "back" button, or the "search" input depending on where `Header` is.

`Search` and `Details` can each pass in some props to tell `Header` what to display.

```js
const Header = React.createClass({
  render () {
    let utilSpace
    if (this.props.showSearch) {
      utilSpace = <input
        type='text'
        className='search-input'
        placeholder='search'
        value={this.props.searchTerm} 
        onChange={this.props.handleSearchTerm} />
    } else {
      utilSpace = (
        <h2 className='header-back'>
          <Link to='/search'>
            Back
          </Link>
        </h2>
      )
    }
    return (
      <header className='header'>
        <h1 className='brand'>
          <Link to='/' className='brand-link'>
           svideo
          </Link>
        </h1>
        {utilSpace}
      </header>
    )
  }
})
```

Notice we referenced props (`this.props.searchTerm`, `this.props.showSearch`) that we don't have yet. 

Just expect it to be there, and then figure out bring it in.

This way, you can write the code now, and then fix it later.

In React, it helps to assume that something is going to happen, and then making it happen.

## Conditional JSX in React

Notice how `utilSpace` will show different UI based on whether `this.props.showSearch` is true or not. It will eventually be passed a boolean.

This will let `Header` display the search form if `this.props.showSearch` is true, or show the back button is `this.props.showSearch` is false. Pretty flexible.

This is essentially how you manage conditionals in JSX.

Ternary operators can get messy with componets, so only use for the simplest situations.

### UI over time, vs UI as snapshots

People tend to think of UI's over time, changing as state changes over time.

Don't think of React that way.

> React: Given this set of properties, this is how it will look.

Think about how the different values of `this.props.showSearch` will affect what is displayed in this component. Its a very sychronous, declaritive way of thinking about UI.

This is a very "functional" mentality. Just a series of transforamtions based on the given input.

### Adding propTypes to `Header`

Since `Header` was written with `createClass` syntax, we can add our propTypes within the component.

```js
const React = require('react')
const { Link } = require('react-router')
const { func, bool, string } = React.PropTypes // watch for the shortened vs non-shortened types /

const Header = React.createClass({
  propTypes: {
    handleSearchTerm: func,
    showSearch: bool,
    searchTerm: string
  },
  render () {
    let utilSpace
    if (this.props.showSearch) {
      utilSpace = <input
        type='text'
        className='search-input'
        placeholder='search'
        value={this.props.searchTerm} 
        onChange={this.props.handleSearchTerm} />
    } else {
      utilSpace = (
        <h2 className='header-back'>
          <Link to='/search'>
            Back
          </Link>
        </h2>
      )
    }
    return (
      <header className='header'>
        <h1 className='brand'>
          <Link to='/' className='brand-link'>
           svideo
          </Link>
        </h1>
        {utilSpace}
      </header>
    )
  }
})

module.exports = Header

```

We're not making `showSearch` required, because be not passing anything to it, it will end up being `false`, which is one of the conditions we've planned for with our conditional JSX UI.

Since `showSearch` is not a required prop, we don't have to change `Details` at all. We can leave `<Header />` in `Details` the way it is, without passing any props, since that will end up making `showSearch` "false" be default, so our "Back" button will display like we want.

## Adding `Header` to `Search`

We'll first require `Header.jsx` and remove the hardcoded header element from `Search`:

```js
/* DELETED */
  <header className='header'>
    <h1 className='brand'>svideo</h1>
    <input
      value={this.state.searchTerm}
      className='search-input'
      type='text'
      placeholder='Search'
      onChange={this.handleSearchTermEvent} />
  </header>
```

Now we can add our `<Header />` comoponent in the place of the hardcoded stuff, this time passing props to it to show the search input.

```js
const React = require('react')
const ShowCard = require('./ShowCard.jsx')
const Header = require('./Header.jsx')
const { object } = React.PropTypes

const Search = React.createClass({
  getInitialState () {
    return {
      searchTerm: ''
    }
  },
  propTypes: {
    route: object
  },
  handleSearchTermChange (searchTerm) {
    this.setState({ searchTerm: searchTerm })
  },
  render () {
    console.log('props: ', this.props)
    return (
      <div className='container'>
        <Header 
          handleSearchTermChange={this.handleSearchTermChange}
          searchTerm={this.state.searchTerm}
          showSearch />
        <div className='shows'>
          {this.props.route.shows
            .filter(show => `${show.title} ${show.description}`
              .toUpperCase()
              .indexOf(this.state.searchTerm.toUpperCase()) >= 0)
            .map(show => (
              <ShowCard {...show} key={show.imdbID} />
          ))}
        </div>
      </div>
    )
  }
})

module.exports = Search
```

## Passing data to a parent
Take a look at the new `Header` we added:

```js
  <Header 
    handleSearchTermChange={this.handleSearchTermChange}
    searchTerm={this.state.searchTerm}
    showSearch />
```

`showSearch` isn't passed anything, but just passing it alone will make it `true`. That means `Header` will display the search input, not the 'Back' button. Passing it alone is equivilent `showSearch={true}`. The just passing a props alone like `showSearch` is just a shorthand for making it true for conditional block waiting for it. Standard actually requires conditionals to be passed this way.

`searchTerm` will be passed based on the state of `this.state.searchTerm` in the `Search` component.

for `handleSearchTermChange`, we'll actually change the name of the `handleSearchTermEvent` method to `handleSearchTermChange`. Instead of taking in an event, we'll have it take in a `searchTerm`, and we'll set the staate of `searchTerm` in this component to match.

We could get this to work with events, calling it from the child to the parent to deal with the given event, but that would make this function far less reusable since it would only work with events. We don't want to mess with synthetic events.

Instead, we'll unwrap that event in the child, and pass up that raw string to the parent.

Here's how that will look:

```js
const Header = React.createClass({
  propTypes: {
    handleSearchTermChange: func,
    showSearch: bool,
    searchTerm: string
  },
  handleSearchTermEvent (event) { // new method that triggers on input change
    this.props.handleSearchTermChange(event.target.value)
  },
  render () {
    let utilSpace
    if (this.props.showSearch) {
      utilSpace = <input
        type='text'
        className='search-input'
        placeholder='search'
        value={this.props.searchTerm}
        onChange={this.handleSearchTermEvent} // no props since this method is right here in this component
      />
    } else {
      utilSpace = (
        <h2 className='header-back'>
          <Link to='/search'>
            Back
          </Link>
        </h2>
      )
    }
    return (
      <header className='header'>
        <h1 className='brand'>
          <Link to='/' className='brand-link'>
           svideo
          </Link>
        </h1>
        {utilSpace}
      </header>
    )
  }
})
```

Focus on the {utilSpace} condition if `this.props.showSearch` is true. 

Now, anytime the input changes, our new method `this.handleSearchTermEvent` will be executed. It accepts an event, so we can call the `this.props.handleSearchTermChange` function, we got as a prop from the parent. 

Inside Search:
```js
const Search = React.createClass({
  getInitialState () {
    return {
      searchTerm: ''
    }
  },
  propTypes: {
    route: object
  },
  handleSearchTermChange (searchTerm) {
    this.setState({ searchTerm: searchTerm })
  }
  //...
})
```

Since `handleSearchTermChange` is executed within `Search`, and not `Header`, `Search`'s `searchTerm` state gets set to the new `searchTerm` passed up from the child by calling the `handleSearchTermChange` function from the props it was passed (confused yet?)

This of it this way, `Search` passed down access to its `handleSearchTermChange` method to `Header`. Since `Header` is now able to call the `handleSearchTermChange` method, it can pass the value of any event it sees locally to `this.props.handleSearchTermChange(event.target.value)`. `event.target.value` is a string. This allows `handleSearchTermChange` within `Search` to execute using a string from a different component's event, which will then set the state of the `searchTerm` within `Search` 

This goes back to the idea that child is saying "Hey, I've just had something happen. Take care of it for me parent!" The parent component (`Search` in this case) will actually run the function that the child is calling with it's event change. The child is just passing up the data it's received to the parent's function to handle the state changes within the parent. The child doesn't care about that parent's state. The parent's function is a black box to the child. The parent can do whatever it wants with the data it's receiving from the child. It can ignore it altogether if it wants, and the child won't know or care.

In the parent, once it changes its state, the entire UI will re-render, and the diffing algorithm will determine what to actually change in the DOM itself.

### A little ES6 magic

Last thing is we'll change:

```js
  handleSearchTermChange (searchTerm) {
    this.setState({ searchTerm: searchTerm })
  }
```

to: 

```js
  handleSearchTermChange (searchTerm) {
    this.setState({ searchTerm })
  }
```

The two styles are equivilent.

If an object property has a key and value with identical names, you only have to type that name once, ommiting the value. ES6 will infer that the value is the same as the key.

## React Tools and Debugging

So far, we've used console.logs and just displaying JSON to the page itself to debug, but now we'll use a Chrome extention called React Toos.

React Dev Tools will let us inspect what is going on.

You can select Elements like you'd expect, and select components the same way you select elements, only you'll get useful information about that component's props, and they will update in real time as your use the app.

Using `$r` in the console lets you interact with React programmatically like `$r.props`

Also, just a Chrome Dev Tools thing, you can use `$0` to print and interact with the selected element programmatically.

# Redux

## From Flux

We're about to use a sledgehammer for a thumbtack here.

Redux is a huge tool that isn't necessary for an app this small.

Once your state starts to get messy and out of hand, Redux helps application state become much more managable.

### On Flux

First, there was Flux. 

Elm took Flux and made it much easier to interact with.

Then Dan Abramov ported the Elm solution and created Redux.

The jist of Flux:

React uses One-Way data flow. A parent has data that it passes down to a child as props which the children can pass down as well, deeper and deeper.

Data flows down, but it never flows up.

The child never hands any data up to the parents, only events through callback functions that the children can call saying "Hey, something happened. Deal with it." The parent then changes something, and re-hands that state to the child through props.

The parent level is the one source of truth.

With Flux, you have a data store.

[helpful diagram](https://facebook.github.io/flux/docs/overview.html#structure-and-data-flow)

You have a **store** where we keep all of our state. It sends all of the data needed to the **view**, which displays that data.

Whenever the user changes something, the view fires off an **action**, that goes to a **dispatcher**, which is a fancy name for a function that dispatches to other functions, which eventually update the store.

In our case, the user types a search term, which triggers an action, which is recieved by the dispatcher, which triggers the correct function to update the state in the store, which then sends that new state to the view. The view just waits for more input to set off actions.

This is a tight loop that runs over and over again. 

The nice thing about this set-up is that if there's ever a breakdown, it becomes clear very quickly where and how the application is breaking.

That's not the case with MVC frameworks like Angular and Backbone. There are so many things that modify other things that when something breaks, its hard to tell where something broke.

## To Redux

One of the big differences between Flux and Redux, is that with Flux, you'll have many stores which get modified in different places.

With Redux, it's simplified so you have just one store in a tree. React has a similar tree, but with components

Instead of adding a new store, you just a new property, which can have its own tree of properties.

With both Flux and Redux, you cannot modify the data directly. This is very much intentional.

You can only read the data and fire off events that can do things to modify it.

[Redux Diagram](https://camo.githubusercontent.com/af8803571294fe373a54d039be8f9709f15a2ad4/687474703a2f2f6d616b6569746f70656e2e636f6d2f7374617469632f696d616765732f72656475785f666c6f7763686172742e706e67)

With Redux, you emit an action from the view, which gets called to the **root reducer**, which will dispatch to smaller **reducers**. It's just reducers all the way down.

### Reducers

Similar to the JavaScript function `.reduce()`. 

A reducer takes one state, creates a new object and reduces it to a new state, without modifying the old state. This allows for some great debugging since every state change produces a brand new object, not just mutating the same object.

## Redux Explored

First, we'll create a new file, `Store.jsx`. There won't be any JSX in this file, but naming it .jsx will remind us that it needs to be transpiled. Others have called it `.es6` or similar. Point being, it needs to be transpiled, so it's technically not valid JavaScript from a browser's perspective (yet, though it will be soon).

```js
const redux = require('redux')
const reactRedux = require('react-redux')

const SET_SEARCH_TERM = 'setSearchTerm'
const initialState = {
  searchTerm: ''
}
```

We'll bring in `redux`, and `react-redux`. 

`react-redux` is just a collection of helper functions to allow it to integrate with React easily. Redux is not exclusive to React. People in the Angular community have been using it with great success.

### Actions

Make all of your actions contants, which should be all caps and use underscores instead of camelCase. 

```js
const SET_SEARCH_TERM = 'setSearchTerm'
```

### Our First Reducer

```js
const redux = require('redux')
const reactRedux = require('react-redux')

const SET_SEARCH_TERM = 'setSearchTerm'

const reducer = (state, action) => {
  switch (action.type) {
    case SET_SEARCH_TERM: 
      const newState = {}
      Object.assign(newState, state, {searchTerm: action.value})
      return newState
    default:
  }
}

```

The reducer will be a function containing a `switch` statement that takes in the `state` and an `action` object.

Depending on the type in `action.type`, that will determine which case gets triggered. 

In our example, when our action `SET_SEARCH_TERM` is the action.type being fed to the reducer, it'll trigger the `SET_SEARCH_TERM` case in our reducer, which will first, create a new empty state object as `newState`, then use `Object.assign(newState, state, {searchTerm: action.value})` to assign the old state, plus the proper value from `action.value` to our `newState`, and finally, we'll return our `newState`.

Looking at `Object.assign(newState, state, {searchTerm: action.value})`

Notice that the first argument is the object everything else will merge into. The second, third, and Nth objects will all merge into that object specified as the first arguement. In our case, the old state (essential!!), and any new parameters or parameter updates will be passed in to the `newState` object. Doing this to the original state object directly would be bad. You don't want a bunch of actions mutating the state directly very quickly. That would make debugging a nightmare.

By passing the old state into the new object, along with the new or changed properties, we keep our state immutable and pure.

In this instance, whatever `searchTerm` was in the old state will be overwritten in the new state and the entire `newState` will be returned.

Returning the `newState` is key in Redux.

The `reducer` is a **pure function** that will take in the old state, apply a transformation to a new version of the state and return that. It won't touch anything global or in the scope surrounding it, it's simply input in, output out. Nothing else gets modified.

It won't be modifying any variables in the parent scope or anything like that.

We can even take it a step further by having the `SET_SEARCH_TERM` case in the root reducer return another reducer like `reduceSearchTerm()`, which would handle the logic we just defined.

```js
const redux = require('redux')
const reactRedux = require('react-redux')

const SET_SEARCH_TERM = 'setSearchTerm'

const rootReducer = (state, action) => {
  switch (action.type) {
    case SET_SEARCH_TERM: 
      return reduceSearchTerm(state, action)
    default:
      return state
  }
}

const reduceSearchTerm = (state, action) => {
  const newState = {}
  Object.assign(newState, state, {searchTerm: action.value})
  return newState  
}


```

To clarify the root reducer, we renamed `reducer` to `rootReducer` to be more explicit.

### default case

The `default` case must return the old `state` in the event that none of the `action.type`s match any cases. This prevents the reducer from returning `undefined`, which would be tragic.

## Initializing Redux State

Where we stand right now, the `rootReducer` will be called once to initialize the state.

We want to have an initial state if nothing else happens.

```js
const redux = require('redux')
const reactRedux = require('react-redux')

const SET_SEARCH_TERM = 'setSearchTerm'
const initialState = { // setting up our initialState
  searchTerm: ''
}

const rootReducer = (state=initialState, action) => {
  switch (action.type) {
    case SET_SEARCH_TERM: 
      return reduceSearchTerm(state, action)
    default:
      return state
  }
}

const reduceSearchTerm = (state, action) => {
  const newState = {}
  Object.assign(newState, state, {searchTerm: action.value})
  return newState  
}

const store = redux.createStore(rootReducer)

```

We just created an object containing our initial state and...

### ES6 default parameters

Let's look at this line:

```js
const rootReducer = (state = initialState, action) => { ... }
```

This is a new ES6/2015 feature that allows you to set a default parameter on an argument if no argument is given. That way, if there is no `state` fed to the `rootReducer`, the `initialState` object will be given.

That's equivilent to declaring these conditionals within the `rootReducer` function

```js
const rootReducer (state, action) => {
  if (!state) {
    state = initialState
  }
  // OR

  state = state || initialState

  // ...
}
```

One next step we added was to declare our store:

```js
const store = redux.createStore(rootReducer)
```

One thing to note is that defining the store variable was our ONLY call to redux, everthing else was just JavaScript.

We still have more to do to get this to work, but that's essentially the heavy lifting with Redux.

Redux in a nutshell.

## Connecting Redux to React with `react-redux`

### State to Props

First, we'll create a function called `mapStateToProps` at the bottom.

```js
const redux = require('redux')
const reactRedux = require('react-redux')

const SET_SEARCH_TERM = 'setSearchTerm'
const initialState = {
  searchTerm: ''
}

const rootReducer = (state=initialState, action) => {
  switch (action.type) {
    case SET_SEARCH_TERM: 
      return reduceSearchTerm(state, action)
    default:
      return state
  }
}

const reduceSearchTerm = (state, action) => {
  const newState = {}
  Object.assign(newState, state, {searchTerm: action.value})
  return newState  
}

const store = redux.createStore(rootReducer)

const mapStateToProps = (state) => ({ searchTerm: state.searchTerm })
```

> Rememeber that with arrow functions, we can "implicitly return" values as long as they are not in {}. In this case like earlier, everything in the () is being implicitly returned automatically. Right now, it's an object being returned.

`react-redux` allows us to plug components into the React `store`, allowing us to pass Redux's state to React `props`

So far, we have `searchTerm` in our Redux store as `state.searchTerm`. We'll pass that into React as `searchTerm` so we can access it anywhere in React as `this.props.searchTerm`.

### Dispatch to Props

Now, we want to dispatch the actions easily.
```js
// ... /
const store = redux.createStore(rootReducer)

const mapStateToProps = (state) => ({ searchTerm: state.searchTerm })

const mapDispatchToProps = (dispatch) => {
  return {
    setSearchTerm (searchTerm) {
      dispatch({type: SET_SEARCH_TERM, value: searchTerm})
    }
  }
}

// this.props.setSearchTerm('house') /

```

`mapDispatchToProps` will be a function that returns another object of functions.

We'll pass these functions into React components.

`dispatch()` will call our `rootReducer`. You can think of `dispatch()` as the root reducer.

Like `rootReducer()`, `dispatch()` expects a `state` and an `action`.

When a prop calls `setSearchTerm` using props, as a function, the value it passes (like 'house'), will dispatch the `SET_SEARCH_TERM` action in this case as well as the value ('house') to the `rootReducer`. The case `SET_SEARCH_TERM` will match, so the `reduceSearchTerm` reducer will be triggered, along with the current state and action (the action containing the 'house' value as a property). `reduceSearchTerm` will then update `searchTerm` with `action.value`, which is 'house' in this case, and assign that new value and the old state, into a new state object, which gets returned.

## `reactRedux.connect()`

Now, we'll connect our new functions like so:

```js
const connector = reactRedux.connect(mapStateToProps, mapDispatchToProps)
```

With a small app like this, we can get away with one connector, but larger apps will have many connectors.

Not all components care about the entire state tree.

Usually, we'll create different connectors for different components. You can then customize those connectors for whatever those components need.

Here, we're only concerned with one action and one piece of state.

You might do this sort of thing inside your components as well.

lastly, we'll export `connector` and `store`:

```js
module.exports = { connector, store }
```

> Keep in mind that { connector, store } is equivilent to { connector: connector, store: store } 

That it! We touched on almost every part of Redux except for middleware, which we don't need for now.

## How we'll use Redux

We want both the search bar on the landing page, and the search bar in the heading to both work, and modify the same state. To do this, we'll abstract away that state to Redux.

Both search inputs will just emit actions saying "Hey! My searchTerm changed. Deal with it." Redux will handle all of the state changes after that.

First, some bootstrapping in React to get the store to actually do something.

### Bootstrapping our Store in ClientApp.jsx

`ClientApp.jsx`
```js
const React = require('react')
const ReactDOM = require('react-dom')
const Landing = require('./Landing.jsx')
const Search = require('./Search.jsx')
const Layout = require('./Layout.jsx')
const Details = require('./Details.jsx')
const { Router, Route, hashHistory, IndexRoute } = require('react-router')
const { shows } = require('../public/data')
const { store } = require('./Store.jsx')
const { Provider } = require('react-redux') // Adding our Provider /

const App = React.createClass({
  assignShow (nextState, replace) {
    const showArray = shows.filter((show) => show.imdbID === nextState.params.id)

    if (showArray.length < 1) {
      return replace('/')
    }

    Object.assign(nextState.params, showArray[0])
    return nextState
  },
  render () {
    return (
      <Provider store={store}>
        <Router history={hashHistory}>
          <Route path='/' component={Layout}>
            <IndexRoute component={Landing} />
            <Route path='/search' component={Search} shows={shows} />
            <Route path='/details/:id' component={Details} onEnter={this.assignShow} />
          </Route>
        </Router>
      </Provider>
    )
  }
})

ReactDOM.render(<App />, document.getElementById('app'))
```

To bootstap our new Redux store in React, first we need to require in two things: `store` from `Store.jsx`, and `Provider` from `react-redux`.

`store`: the store we just created using `redux.createStore(rootReducer)` which initiallizes from our root reducer.

`Provider`: Anytime you use the connector, it will automatically connect to our Redux store (which is this case is `store`) and pull in data for us. `Producer` must be at the **top level** of our main app so that it can manipulate whatever is happening.

Notice that `Provider` takes in our redux `store` as a prop called store. This allows our store to be available anywhere we request it in our app.

Any place we use `connector` in our app, Provider will find our redux store and plug it in.

You can also plug in your store only where you need it so that anything outside of the `Provider` won't get to see it. That's a good thing because you won't get bugs where you don't expect them. This is explicit.

Now that our store is available, let's go use it.

## Using our `store` in React

First, we'll bring in `connector` into `Header.jsx`

We defined `connector` in `Store.jsx`:

```js
//... /

const mapStateToProps = (state) => ({ searchTerm: state.searchTerm })

const mapDispatchToProps = (dispatch) => {
  return {
    setSearchTerm (searchTerm) {
      dispatch({type: SET_SEARCH_TERM, value: searchTerm})
    }
  }
}

const connector = reactRedux.connect(mapStateToProps, mapDispatchToProps) // connector initiallized /

module.exports = { connector, store }
```

Inside `Header.jsx`, we'll bring in our connector the easy way:

```js
const React = require('react')
const { Link } = require('react-router')
const { func, bool, string } = React.PropTypes
const { connector } = require('./Store.jsx') // first require in `connector` from `Store.jsx` /

const Header = React.createClass({
  propTypes: {
    handleSearchTermChange: func,
    showSearch: bool,
    searchTerm: string
  },
  handleSearchTermEvent (event) {
    this.props.handleSearchTermChange(event.target.value)
  },
  render () {
    let utilSpace
    if (this.props.showSearch) {
      utilSpace = <input
        type='text'
        className='search-input'
        placeholder='search'
        value={this.props.searchTerm}
        onChange={this.handleSearchTermEvent}
      />
    } else {
      utilSpace = (
        <h2 className='header-back'>
          <Link to='/search'>
            Back
          </Link>
        </h2>
      )
    }
    return (
      <header className='header'>
        <h1 className='brand'>
          <Link to='/' className='brand-link'>
           svideo
          </Link>
        </h1>
        {utilSpace}
      </header>
    )
  }
})

module.exports = connector(Header) // This is how we'll use `connector` /
```

First, we required in our connector from `Store.jsx` and then used it in the `module.exports` line. Look what it's doing. Instead of just exporting the `Header` component, we're wrapping that whole component in the `connector()` function. This allows us to communicate with our store from within `Header`.

This is also how our `mapStateToProps` and `mapDispatchToProps` come into play.

So now, if we make the following `console.log` within the render function of `Header`, it will work:

```js
console.log(this.props.searchTerm)
```

This gets `searchTerm` from our Redux store.

A lot of magic, but it works.

Now, we can use our `setSearchTerm` function that we declared in our Redux `store` instead of `this.props.handleSearchTermChange(event.target.value)` within `Header`'s `handleSearchTermEvent` method.

This:
```js
  handleSearchTermEvent (event) {
    this.props.handleSearchTermChange(event.target.value)
  },
```

Becomes this:
```js
  handleSearchTermEvent (event) {
    this.props.setSearchTerm(event.target.value)
  },
```

Which communicates with Redux here:
`Store.jsx`
```js
const mapDispatchToProps = (dispatch) => {
  return {
    setSearchTerm (searchTerm) {
      dispatch({type: SET_SEARCH_TERM, value: searchTerm})
    }
  }
}
```

Since we're using `connector()` in this `Header` component, these Redux methods and state are injected using `properties` or `props`.

Now, we just need to rename our proptype from `handleSearchTermChange` to `setSearchTerm`.

## Hooking Up `Search` with Redux State

In `Search`, we're going to delete some things. 

Here's how it looked before for reference:

```js
const React = require('react')
const ShowCard = require('./ShowCard.jsx')
const Header = require('./Header.jsx')
const { object } = React.PropTypes

const Search = React.createClass({
  getInitialState () {
    return {
      searchTerm: ''
    }
  },
  propTypes: {
    route: object
  },
  handleSearchTermChange (searchTerm) {
    this.setState({ searchTerm })
  },
  render () {
    console.log('props: ', this.props)
    return (
      <div className='container'>
        <Header
          handleSearchTermChange={this.handleSearchTermChange}
          searchTerm={this.state.searchTerm}
          showSearch />
        <div className='shows'>
          {this.props.route.shows
            .filter(show => `${show.title} ${show.description}`
              .toUpperCase()
              .indexOf(this.state.searchTerm.toUpperCase()) >= 0)
            .map(show => (
              <ShowCard {...show} key={show.imdbID} />
          ))}
        </div>
      </div>
    )
  }
})

module.exports = Search
```

And after:

```js
const React = require('react')
const ShowCard = require('./ShowCard.jsx')
const Header = require('./Header.jsx')
const { object, string } = React.PropTypes
const { connector } = require('./Store.jsx')

const Search = React.createClass({
  propTypes: {
    route: object,
    searchTerm: string
  },
  render () {
    console.log('props: ', this.props)
    return (
      <div className='container'>
        <Header showSearch />
        <div className='shows'>
          {this.props.route.shows
            .filter(show => `${show.title} ${show.description}`
              .toUpperCase()
              .indexOf(this.props.searchTerm.toUpperCase()) >= 0)
            .map(show => (
              <ShowCard {...show} key={show.imdbID} />
          ))}
        </div>
      </div>
    )
  }
})

module.exports = connector(Search)

```

First, we'll add `connector` from `Store.jsx`,

Then, we'll delete `getInitialState`, since Redux will handle our state now,

Then, we'll delete the `handleSearchTermChange` method, since this component won't be modifying its own state, and we'll get rid of that prop in the nested `<Header>` component,

Then, we'll also get rid of the `searchTerm` prop in the `<header>` component, and keep `showSearch`.

Then we'll change `filter` to only look for `searchTerm` in Redux.

we'll change `this.state.searchTerm` in the `.indexOf` method to `this.props.searchTerm` to connect to Redux. We'll now need to add `searchTerm` to our `propTypes`, and deconstruct `string` from `React.PropTypes` so we can use it:

```js
const { object, string } = React.PropTypes
const { connector } = require('./Store.jsx')

const Search = React.createClass({
  propTypes: {
    route: object,
    searchTerm: string
  }

  ...

  })
```

Then, we'll wrap `Search` in `module.exports` with `connector(Search)`.

Now, you can even refactor this component to be a stateless functional component since it doesn't have its own state anymore. We won't do this at the moment, but you should. Using stateless functional components wherever possible reduces your surface area for bugs.

Now that've externallized the concerns of marshelling data, which is why were able to delete so much code and turn this into a stateless functional component.

If you're willing to keep ALL of your view state in redux, you can turn all of your components into stateless functional components. One exception is when you need lifecycle methods.

### PropTypes and Stateless Functional Components

If you changed this into a stateless component, you'd have to define your propTypes OUTSIDE of the component.

```js
Search.propTypes = {
  route: object,
  searchTerm: string
}
```

## Where to keep state

Brian likes to keep his view state inside React.

App state, like data, should be managed by Redux.

Some put ALL state inside Redux, but it's a personal decision.

### Dan Abromov's view

[from GitHub: Question: How to choose between Redux's store and React's state? #1287](https://github.com/reactjs/redux/issues/1287)

Dan Abramov's answer:

> Use React for ephemeral state that doesn't matter to the app globally and doesn't mutate in complex ways. For example, a toggle in some UI element, a form input state. Use Redux for state that matters globally or is mutated in complex ways. For example, cached users, or a post draft.

> Sometimes you'll want to move from Redux state to React state (when storing something in Redux gets awkward) or the other way around (when more components need to have access to some state that used to be local).

> The rule of thumb is: do whatever is less awkward.

## Searching from the Landing Page

First, `Landing` can't be a stateless component anymore since we need to make some methods.

We'll make an ES6 class to see what the binding looks like. Normally, you wouldn't want to mix and match class syntax with `createClass` syntax.

We're going to see one of the annoying parts of the ES6 class style, and why most people elect not to use it.

`Landing.jsx` as an ES6 class:

```js
const React = require('react')
const { Link } = require('react-router')

class Landing extends React.Component {
  render () {
    return (
      <div className='home-info'>
        <h1 className='title'>svideo</h1>
        <input className='search' type='text' placeholder='Search' />
        <Link to='/search' className='browse-all'> or Browse All </Link>
      </div>
    )
  }
}

module.exports = Landing

```

Now, we need the input to accept events.

First, we'll add `connector` for Redux.

Then, we'll add to the input a `value` which will be `this.props.searchTerm` from Redux, and `onChange`, which will be `this.handleSearchTermEvent`, a method. This method will call `this.props.setSearchTerm` from Redux, and the event's value, `event.target.value`, will be passed in. It will be a string.

```js
const React = require('react')
const { Link } = require('react-router')
const { connector } = require('./Store.jsx')

class Landing extends React.Component {
  handleSearchTermEvent (event) {
    this.props.setSearchTerm(event.target.value)
  }
  render () {
    return (
      <div className='home-info'>
        <h1 className='title'>svideo</h1>
        <input value={this.props.searchTerm} className='search' type='text' placeholder='Search' />
        <Link to='/search' className='browse-all'> or Browse All </Link>
      </div>
    )
  }
}

module.exports = connector(Landing)

```

In a `createClass`, this alone would be enough to work with our `handleSearchTermEvent`, but ES6 doesn't do auto-binding for us, so the `this` keyword inside our method, `handleSearchTermEvent`, as `this.props.setSearchTermEvent` would be incorrect. `this` would refer to `window` in this case, not our component as we would like. This is a problem since we're calling our `setSearchTerm` off of properties, and the incorrect `this` would cause an error right now.

### The Annoyance of ES6 class syntax for Components

In `React.createClass`, this is fixed for you. Not so in ES6 classe components.

The messy workaround for this requires a `constructor` which takes in `props`, followed by `super(props)`, which is necessary since `super` explicitly passes `props` up to `React.Component`. Again, `React.createClass` takes care of that for you.

This is boilerplate is required, otherwise React will error saying that you need to pass in props.

And, we'll also need to pass in any method we create to the `constructor`, and bind it to `this` like so:

```js
class Landing extends React.Component {
  constructor (props) {
    super(props)

    this.handleSearchTermEvent = this.handleSearchTermEvent.bind(this)
  }
  handleSearchTermEvent (event) {
    this.props.setSearchTerm(event.target.value)
  }
  ...
}
```

That's why most people elect not to build components this way.

## Submitting a Search Query

`onChange` is now updating our state in Redux with our `handleSearchTermEvent` method, but we don't have a way to actually submit this to take us to the search page showing the results we want.

We don't want to instantly go to the search page with an `onChange` event. You can if you want, and have the search bar just flip to the header, and show the current results below as you continue to type, but we won't do that.

We want to go to the search page when you hit the "Enter" key.

The easiest way, and most WWW friendly way is to use a form. 

```js
  render () {
    return (
      <div className='home-info'>
        <h1 className='title'>svideo</h1>
        <form onSubmit={this.gotoSearch}>
          <input
            value={this.props.searchTerm}
            onChange={this.handleSearchTermEvent}
            className='search'
            type='text'
            placeholder='Search'
          />
        </form>
        <Link to='/search' className='browse-all'> or Browse All </Link>
      </div>
    )
  }
```

Just using an old-school html form. Any action you take like hitting the enter button or clicking a `submit` button works as we would expect, just like the actual HTML element.

That's why, in this case, Brian recommends "drawing within the lines".

Notice that we used `this.gotoSearch` for our `onSubmit` event. Let's make it.

```js
class Landing extends React.Component {
  constructor (props) {
    super(props)

    this.handleSearchTermEvent = this.handleSearchTermEvent.bind(this)
    this.gotoSearch = this.gotoSearch.bind(this)
  }
  handleSearchTermEvent (event) {
    this.props.setSearchTerm(event.target.value)
  }
  gotoSearch (event) {
    hashHistory.push('search')
    event.preventDefault()
  }

...

}
```

Again, we need to add this method to the constructor as well, and bind it to `this`. Not fun.

We'll also need to add `hashHistory`, which will let us manipulate our history here. `.push` comes fromt the HTML history API which means it "pushes" you to a new place, and that gets added to the history in `hashHistory` within `react-router` so your browser's history will behave the way you expect it to. You can use the back and forward buttons. 

You can think of `hashHistory.push('search)` as "redirect me to the search page."

Also, since this is an actual HTML form submit, we need to `preventDefault` otherwise it will try to submit a form to itself. Preventing this will keep the submit event from trying to move you to another page. Forms want to do that by default.

So now, when you hit submit, you'll be whisked away to the search page, where your search results will be displayed, since `Search` will be loading the state of `searchTerm` from Redux through `props`. Reduxs is handling the state for both components here. For both pages.

Let's add our `propTypes` for `Landing` as well.

```js
const { func, string } = React.PropTypes

Landing.propTypes = {
  searchTerm: string,
  setSearchTerm: func
}
```

Since this is an ES6 class component, propTypes need to go below the component itself. 

We'll deconstruct `func` for function and `string` for string from `React.PropTypes`. Don't forget that `PropTypes` is CAPITALIZED here.

For setting the proptypes, we'll define an object to `Landing.propTypes`. Don't forget that `propTypes` is camelCased here when we actually set the propTypes.

`SearchTerm` is a string, and `setSearchTerm` is a function. Both are from Redux.

Now, we don't get any errors from Standard.

And, our search bar on the landing page works!

Typing in a search phrase and hitting enter takes us to the search page already showing the search results we expect, and the search bar has the text of our search phrase, reflecting the `searchTerm` state in Redux.

## Linking to the `Details` page from `Search`

Let's look at `Showcard` to allow us to navigate to the `Details` page of the result we want to see.

```js
const React = require('react')
const { Link } = require('react-router')

const ShowCard = (props) => (
  <Link to={`/details/${props.imdbID}`}>
    <div className='show-card'>
      <img src={`public/img/posters/${props.poster}`} className='show-card-img' />
      <div className='show-card-text'>
        <h3 className='show-card-title'>{props.title}</h3>
        <h4 className='show-card-year'>({props.year})</h4>
        <p className='show-card-description'>{props.description}</p>
      </div>
    </div>
  </Link>
)

const { string } = React.PropTypes

ShowCard.propTypes = {
  title: string.isRequired,
  description: string.isRequired,
  year: string.isRequired,
  poster: string.isRequired,
  imdbID: string.isRequired
}

module.exports = ShowCard

```

First, we'll pull in `Link` from `react-router`.

Then, we'll wrap our component's main div with `Link` and link it `to` '/details/${props.imdbID}'. Notice the leading slash. Without it, this wouldn't work.

We'll also add that to `propTypes` as a required string.

### On Clearing `searchTerm` in Redux

If you wanted to clear the `searchTerm` in Redux's state when navigating away from the page, you could use `componentWillUnmount`, a lifecycle method, which can update Redux's `searchTerm` to be an empty string when the component "unmounts", or you can set up a new action to clear the searchTerm. Either way is viable.

`componentWillUnmount` basically means "I'm about to leave the page, fire this (or these) events."'

With React Router, we used `onEnter`. `onExit` is okay to use for this feature as well.

In this case, Brian would opt for React Router's `onExit`, since this action has more to do with routing than the component un-mounting, though he believes it's a judgement call. There isn't really a "right" answer for that.

### Redux for Routing

You can use Redux to handle your routing, which Brian thinks makes sense when using Redux.

It's called something like Redux-React Router, maintained by the same team that maintains both libraries. The difference is that you fire Redux actions to change routes, though this is a thin layer on top of React Router, which still handles all of the routing. Theres just a pass-through using Redux. It might make more sense. Either way is fine.

## Redux Dev Tools

In order to use Redux Dev Tools, we'll need to add some middleware to allow Redux Dev Tools to hook into our store. You don't want to do this for production.

`Store.jsx`
```js
const store = redux.createStore(rootReducer)
```

will get changed to:

```js
const store = redux.createStore(rootReducer, initialState, redux.compose(
  typeof window === 'object' && typeof window.devToolsExtention !== 'undefined'
    ? window.devToolsExtention() 
    : (f) => f
))
```

> NOTE: the above code is deprecated!

Use this instead:

```js
const store = redux.createStore(rootReducer, window.__REDUX_DEVTOOLS_EXTENSION__ && window.__REDUX_DEVTOOLS_EXTENSION__())
```

This just comes from the docs.

Now, when you open the inspector, refresh your app. 

You can now type in the search input, and see each `setSearchTerm` event fire in real time!

### Time-Traveling Debugging

One cool feature here is that you can skip certain events and the state will change to reflect that. This is powerful for debugging.

You can go backwards and forwards in time to see what happened as state changes.

You can see the **action** which is the event and value, the **diff** between the current state and the previous state, and the current state. A new feature is **test**, which came out after this workshop.

The **Slider** feature lets you move backwards and fowards THROUGH TIME using a slider!

You can move backwards and forwards though the state changes! Clicking the play-button will move the state changes forward in slow motion.

There's a lot more to Redux Dev Tools than that, but we'll move on.

## Testing Redux

We just changed a lot of code, so our tests our broken. We're going to skip fixing the React tests we made earlier, and focus on testing Redux.

On of the great things about Redux is it's very easy to test. It's functional, so it's simply input in, output out. 

We'll test `Store`:
`App.spec.js`
```js
const { store, rootReducer } = require('./Store')

describe('Store', () => {
  it('should bootstrap', () => {
    const state = rootReducer(undefined, { type: '@@redux/INIT'})
  })
})
```

We'll ignore the other tests in `App.spec.js` for now.

After including `store` and `rootReducer` from `Store`, we'll need to first add `rootReducer` to our `module.exports` object in `Store`.

`module.exports = { connector, store, rootReducer }`

The crux of what we want to test in Redux are the Reducers. We want to take "State A" and turn it into "State B" which is the trasformation most prone to breaking.

```js
describe('Store', () => {
  it('should bootstrap', () => {
    const state = rootReducer(undefined, { type: '@@redux/INIT'})
    expect(state).to.deep.equal({ searchTerm: '' })
  })
})
```

Our first test will make sure our `rootReducer` bootstraps correctly. 

Its first argument is `state`, which in this case we'll pass `undefined` to ensure it takes in `initialState` when not given a state

Its second arguement is an `action`, which in this case will be a special action `type: '@@redux/INIT'` which Redux uses to bootstrap. It's named that way to avoid naming collisions.

Now, our new const `state` will receive the return value our our `rootReducer`, which will be the new `state`.

We're expecting `rootReducer` to return our `initialState` that we defined:

`Store`:
```js
const initialState = {
  searchTerm: ''
}

const rootReducer = (state = initialState, action) => {
  switch (action.type) {
    case SET_SEARCH_TERM:
      return reduceSearchTerm(state, action)
    default:
      return state
  }
}
```

When given no state, `rootReducer` defaults that `state` argument to `initialState` instead of just `undefined`. At least an initial state will always be returned this way. That's what we just tested for indirectly.

We made sure that our Redux Store not only bootstrapped correctly, but also returned our `initialState` when no other state was passed to `rootReducer`.

Now, when we run our tests, the `should bootstrap` test will pass. The others are currently failing as expected, since we haven't updated them to reflect our changes.

### On Testing React VS Testing Redux

Brian's view is that you don't need to test React that much since components change frequently, but **test the hell out of redux**.

Redux is where all of the application business logic, and state transformations are happening.

Also, Redux is very easy to test.

This is the part of your app you NEED to test since Redux may stay the same from UI to UI, but the logic has to work as expected, and new logic is add much less frequently than UI changes.

### 

For now, will change our React test suite's `describe` to `xdescribe`, so we can ignore those less essential tests for now. We only need our Redux Store test suite for the moment

```js
/* eslint-env mocha */

const { expect } = require('chai')
const React = require('react')
const Search = require('../js/Search')
const ShowCard = require('../js/ShowCard')
const { shallow, mount } = require('enzyme')
const { shows } = require('../public/data.json')
const { store, rootReducer } = require('../js/Store')

xdescribe('<Search />', () => {
  it('should render the brand', () => {
    const wrapper = shallow(<Search />)
    expect(wrapper.contains(<h1 className='brand'>svideo</h1>)).to.be.true
  })

  it('should render as many shows as there are data for', () => {
    const wrapper = shallow(<Search />)
    expect(wrapper.find(ShowCard).length).to.equal(shows.length)
  })

  it('should filter correctly given new state', () => {
    const wrapper = mount(<Search />)
    const input = wrapper.find('.search-input')
    input.node.value = 'house'
    input.simulate('change')
    expect(wrapper.state('searchTerm')).to.equal('house')
    expect(wrapper.find('.show-card').length).to.equal(2)
  })
})

describe('Store', () => {
  it('should bootstrap', () => {
    const state = rootReducer(undefined, { type: '@@redux/INIT'})
    expect(state).to.deep.equal({ searchTerm: '' })
  })
})

```

### Testing Our `setSearchTerm` Event

For our final Redux test, we'll make sure that `setSearchTerm` correctly updates our state.

He're's our test case:
```js
describe('Store', () => {
  ...
  it('should handle setSearchTerm actions', () => {
    const state = rootReducer({ searchTerm: 'some random string' }, 
      { type: 'setSearchTerm', value: 'correct string' })
    expect(state).to.deep.equal({ searchTerm: 'correct string' })
  })
})

```

Again, we create a const called `state`, which will take in the returned new state of rootReducer. 

rootReducer will get an old state, which is our `searchTerm` with a random value that will be blown away by the new state. 

The reducer's second argument will be an object with an action type, `setSearchTerm` in this case, and a value for that action, `correct string` in this case.

We expect the new value `correct string` to become the value of our state's `searchTerm` in the new returned state.

Now, our tests pass!

# Universal Rendering

The holy grail. 

One of the most compelling reasons to use Node and React together.

If you look at the source HTML we set up earlier, it's very sparce:

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>svideo</title>
  <link rel="stylesheet" href="/public/normalize.css">
  <link rel="stylesheet" href="/public/style.css">
</head>
<body>
  <div id="app"></div>
  <script src="public/bundle.js"></script>
</body>
</html>

```

That's it. Our entire application gets injected into that one `div` inside the `body` only after the entire application in our single bundle.js file is completely downloaded from the server, and loaded on the browser clientside.

This becomes a big problem for slow connections.

Try loading this application in Chrome with network throttling turned on. 

At 2G, this application doesn't show anything for THIRTY SECONDS. Holy cow.

That is terrible.

With server-side rendering, we'll be sending down our pre-rendered app in the initial payload, and then sending down the javascript after that to make the page interactive.

Setting up universal rendering is fairly simple, but since we're using React Router and Redux, that will add a few extra steps to allow everything to work together nicely on our server.

### On terminology

"Server-Side Rendering" is literally what we're doing. We're rendering our app on the server. 

"Universal Rendering" is another term meaning that this app can render on either the client or the server thanks to Node.js and React's server support.

"Isomorphic Rendering" is a click-baity term that's falling out of favor since the word "isomorphic" doesn't mean anything relating to what its supposed to describe in this concept, though it sounds futuristic and clever. 

Let's just stick with "Universal Rendering" and "Server-Side Rendering" for clarity and accuracy.

## A Simple Example of Server Side Rendering

Here's an example of server-side rendering without React Router from Brian Holt's ES6 React workshop:

[app.js on GitHub](https://github.com/btholt/es6-react-pres/blob/master/completed/app.js)

```js

import koa from 'koa';
import route from 'koa-route';
import serve from 'koa-static';
import mount from 'koa-mount';
import React from 'react';
import ReactDOMServer from 'react-dom/server';
import _ from 'lodash';
import fs from 'fs';
import ClientApp from './jsx/index.jsx';

const baseTemplate = fs.readFileSync('./baseTemplate.html');
const templateFn = _.template(baseTemplate);
const PORT = 3000;

const app = koa();

app.use(mount('/fa', serve('../node_modules/font-awesome')));
app.use(mount('/public', serve('./public')));
app.use(mount('/statics', serve('../statics')));

app.use(route.get('/', function *() {
  const rendered = ReactDOMServer.renderToString(React.createElement(ClientApp));
  this.body = templateFn({body:rendered});
}));

console.log('listening on port', PORT)
app.listen(PORT);
```

Essentially, the bulk of server side rendering with React is just that one line in the `.get('/', function*() {...})` callback. 

You can use `ReactDOMServer.rederToString()` to render your entire react application, and send down the HTML in the payload.

This is very simple, until you want to share Routing between the client and server. Then, it gets a bit hairy...

In order to get this to work properly, we'll need to refactor a number of places in our current app.

## Refactoring our App; Externalizing State

First thing, we'll move all of our shows data to Redux. We don't have to do that, but putting them all in Redux will make them much easier to work with as state that is available to whole app without have to pass the data around. through props.

```js
const redux = require('redux')
const reactRedux = require('react-redux')

const { shows } = require('../public/data') // requiring the shows data /
const SET_SEARCH_TERM = 'setSearchTerm'
const initialState = {
  searchTerm: '', 
  shows // adding shows to our initial state
}

const rootReducer = (state = initialState, action) => {
  switch (action.type) {
    case SET_SEARCH_TERM:
      return reduceSearchTerm(state, action)
    default:
      return state
  }
}

const reduceSearchTerm = (state, action) => {
  const newState = {}
  Object.assign(newState, state, {searchTerm: action.value})
  return newState
}

const store = redux.createStore(rootReducer, window.__REDUX_DEVTOOLS_EXTENSION__ && window.__REDUX_DEVTOOLS_EXTENSION__())

const mapStateToProps = (state) => {
  return { 
    searchTerm: state.searchTerm,
    shows: state.shows // making the shows available in props
  }
}

const mapDispatchToProps = (dispatch) => {
  return {
    setSearchTerm (searchTerm) {
      dispatch({type: SET_SEARCH_TERM, value: searchTerm})
    }
  }
}

const connector = reactRedux.connect(mapStateToProps, mapDispatchToProps)

module.exports = { connector, store, rootReducer }

```

First, we'll require our `shows` data.

Then we'll add the `shows` data to our app's `initialState`. 

To use this data in our connected props, we'll need to update `mapStateToProps`, adding `state.shows` as a value to `shows`. This way, in any component in this app, you can use `this.props.shows`, and it will work.

This means, we can get rid off all of the boilerplate around the app that handles the `shows` data.

Let's start with `Details`.

### Refactoring Details for new Redux `shows` State

```js
class Details extends React.Component {
  assignShow(id) {
    const showArray = this.props.shows.filter((show) => show.imdbID === id)
    return showArray[0]
  }
  render () {
    const { title, description, year, poster, trailer } = this.assignShow(this.props.params.id)
    return (
      <div className='container'>
        <Header />
        <div className='video-info'>
          <h1 className='video-title'>{title}</h1>
          <h2 className='video-year'>({year})</h2>
          <img className='video-poster' src={`public/img/posters/${poster}`} />
          <p className='video-description'>{description}</p>
        </div>
        <div className='video-container'>
          <iframe src={`https://www.youtube-nocookie.com/embed/${trailer}?rel=0&amp;controls=0&amp;showinfo=0`}
            frameBorder='0'
            allowFullScreen>
          </iframe>
        </div>
      </div>
    )
  }
}
```

We'll need our `connector` to connect this component with Redux.

Then, we'll do away with the `params` variable.

before, we were using the Router's `onEnter` event, but now we'll just use Redux.

Let's also change the `PropTypes` from `params` to `shows`. In the deconstruction of `React.PropTypes`, we'll add `arrayOf`.

The propType of `shows` will be `arrayOf(object).isRequired`

###  `using this.props.params.id`

The meat of this refactor is that we added the `assignShow` method, which was in `ClientApp` with different logic.

Now, the method receives an id, from `this.props.params.id` which comes from React Router. Remember that this page's route is `/details/:id`. That param can be accessed with `this.props.params.id` like we're doing here.

With the id, `assignShow` filters through all the show objects, comparing `show.imdbID` with `id` which was passed into the method. If a match is found, it gets returned as the the first index of `showArray[0]`. We only care about the first index because there should only be one match, unless there's a bug.

Now in our render function, we can use destructuring to extract the relevent properties as they're own names from `showArray`, which we're expecting to be the object of our matched show.

Then, we just need to add a propType for `params`. We're expecting an object.
 
```js
const { object } = React.PropTypes

Details.propTypes = {
  params: object,
  shows: arrayOf(object).isRequired
}
```

Don't forget to add the `connector` to `module.exports`!

```js
module.exports = connector(Details)
```

That's it, those steps should fix all of `Details` to use Redux, instead of depending on `shows` from `onEnter`

### ES6 classes & binding `this`

Since we're just referencing a sibling method, `assignShow`, we don't need to bind this for `this.assignShow` as it's being used in the render function.

Higher level methods like `onChange` and `onSubmit` do need to be bound to this, so that they'll reference React.

## Refactoring Search

old:
```js
const Search = React.createClass({
  propTypes: {
    route: object,
    searchTerm: string
  },
  render () {
    console.log('props: ', this.props)
    return (
      <div className='container'>
        <Header showSearch />
        <div className='shows'>
          {this.props.route.shows
            .filter(show => `${show.title} ${show.description}`
              .toUpperCase()
              .indexOf(this.props.searchTerm.toUpperCase()) >= 0)
            .map(show => (
              <ShowCard {...show} key={show.imdbID} />
          ))}
        </div>
      </div>
    )
  }
})
```

new:

```js
const React = require('react')
const ShowCard = require('./ShowCard')
const Header = require('./Header')
const { object, string, arrayOf } = React.PropTypes // added `arrayOf` /
const { connector } = require('./Store')

const Search = React.createClass({
  propTypes: {
    shows: arrayOf(object), // changed `route` to `shows` from Redux
    searchTerm: string
  },
  render () {
    console.log('props: ', this.props)
    return (
      <div className='container'>
        <Header showSearch />
        <div className='shows'>
          {this.props.shows {/* removed route */}
            .filter(show => `${show.title} ${show.description}`
              .toUpperCase()
              .indexOf(this.props.searchTerm.toUpperCase()) >= 0)
            .map(show => (
              <ShowCard {...show} key={show.imdbID} />
          ))}
        </div>
      </div>
    )
  }
})

module.exports = connector(Search)
```

That's all for `Search`. It was already connected to Redux, so we don't need to worry about that.

## Refactoring `ClientApp`

This will be easy. We'll just delete stuff.

```js
const React = require('react')
const ReactDOM = require('react-dom')
const Landing = require('./Landing')
const Search = require('./Search')
const Layout = require('./Layout')
const Details = require('./Details')
const { Router, Route, hashHistory, IndexRoute } = require('react-router')
//const { shows } = require('../public/data') deleted /
const { store } = require('./Store')
const { Provider } = require('react-redux')

const App = React.createClass({
  /* assignShow (nextState, replace) {
    const showArray = shows.filter((show) => show.imdbID === nextState.params.id)

    if (showArray.length < 1) {
      return replace('/')
    }

    Object.assign(nextState.params, showArray[0])
    return nextState
  }, assignShow is no longer needed */
  render () {
    return (
      <Provider store={store}>
        <Router history={hashHistory}>
          <Route path='/' component={Layout}>
            <IndexRoute component={Landing} />
            <Route path='/search' component={Search} /*shows={shows} */ deleted shows />
            <Route path='/details/:id' component={Details} /* onEnter={this.assignShow} */ deleted the onEnter event />
          </Route>
        </Router>
      </Provider>
    )
  }
})

ReactDOM.render(<App />, document.getElementById('app'))

```

Thanks to Redux, our `ClientApp` just got 10x more simple. We don't need to worry about passing `shows` data between components anymore, since Redux is handling that state, and passing it around for us. Our components can just use it, as long as they're connected.

By externalizing our state, **our React components get to be more dumb**. 

That is always a good thing.

You want your UI to usually be pretty dumb.

## Browser Rendering vs. Server Rendering

One last change we need to address is `document` in `ClientApp`.

```js
ReactDOM.render(<App />, document.getElementById('app'))
```

`document` doesn't exist on the server so it would error out if we tried to use it server side.

To fix this, we'll have to separate our actual app from what renders the app. Right now, those two concerns are meshed together.

For the app, we'll need the app itself, the router, and the provider.

Then, we'll need something else to render it all to the DOM. The renderer for the DOM will only be for the browser.

### Rendering to the DOM

We'll first need a new file called `BrowserEntry.jsx`.

```js
const React = require('react')
const ReactDOM = require('react-dom')
const App = require('./ClientApp')

ReactDOM.render(<app/>, document.getElementById('app'))

```

That's all we need to do to separate that concern.

Let's get that out of `ClientApp`.

```js
const React = require('react')
const Landing = require('./Landing')
const Search = require('./Search')
const Layout = require('./Layout')
const Details = require('./Details')
const { Router, Route, hashHistory, IndexRoute } = require('react-router')
const { store } = require('./Store')
const { Provider } = require('react-redux')

const App = React.createClass({

  render () {
    return (
      <Provider store={store}>
        <Router history={hashHistory}>
          <Route path='/' component={Layout}>
            <IndexRoute component={Landing} />
            <Route path='/search' component={Search} />
            <Route path='/details/:id' component={Details} />
          </Route>
        </Router>
      </Provider>
    )
  }
})

module.exports = App
```

Now, `ClientApp` is no longer the entry point for our app. It is just another export.

Because of that, we'll need to change our Webpack config.

```js
module.exports = {
  context: __dirname,
  entry: './js/BrowserEntry.jsx',
  output: {
    path: path.join(__dirname, '/public'),
    filename: 'bundle.js'
  }
...
}
```

After changing our Webpack config, be sure to restart `webpack --watch`, to reload Webpack so it can bootstrap its new config.

## Switching from `hashHistory`,to `browserHistory`

Now that we'll be using React for our Router, it's time to switch to `browserHistory`. Otherwise, the routing won't work as expected.

```js
const React = require('react')
const Landing = require('./Landing')
const Search = require('./Search')
const Layout = require('./Layout')
const Details = require('./Details')
const { Router, Route, browserHistory, IndexRoute } = require('react-router') /* changed `hashHistory` to `browserHistory` */
const { store } = require('./Store')
const { Provider } = require('react-redux')

const App = React.createClass({

  render () {
    return (
      <Provider store={store}>
        <Router history={browserHistory}> // changed from `hashHistory` to `browserHistory`
          <Route path='/' component={Layout}>
            <IndexRoute component={Landing} />
            <Route path='/search' component={Search} />
            <Route path='/details/:id' component={Details} />
          </Route>
        </Router>
      </Provider>
    )
  }
})

module.exports = App

```

Now after we reload the app, the urls look much cleaner without that hash grossness. 

But if you navigate around and reload the page, things will break.

This broke because the `http` server hosting this development preview of this app at localhost doesn't know how to handle the routing.

We'll need to write our own Node server that can take care of the routing.

### Externalizing our Routes

We need to move our routes out of `ClientApp` and into their own file so that we can pass the routes individually to the Router, so that it can do routing on the server.

`ClientApp.js` before:

```js
const React = require('react')
const Landing = require('./Landing')
const Search = require('./Search')
const Layout = require('./Layout')
const Details = require('./Details')
const { Router, Route, browserHistory, IndexRoute } = require('react-router')
const { store } = require('./Store')
const { Provider } = require('react-redux')

const App = React.createClass({

  render () {
    return (
      <Provider store={store}>
        <Router history={browserHistory}>
          <Route path='/' component={Layout}>
            <IndexRoute component={Landing} />
            <Route path='/search' component={Search} />
            <Route path='/details/:id' component={Details} />
          </Route>
        </Router>
      </Provider>
    )
  }
})

module.exports = App

```

after: 
```js
const React = require('react')
const Landing = require('./Landing')
const Search = require('./Search')
const Layout = require('./Layout')
const Details = require('./Details')
const { Router, Route, browserHistory, IndexRoute } = require('react-router')
const { store } = require('./Store')
const { Provider } = require('react-redux')

const myRoutes = () => (
  <Route path='/' component={Layout}>
    <IndexRoute component={Landing} />
    <Route path='/search' component={Search} />
    <Route path='/details/:id' component={Details} />
  </Route>
)

const App = React.createClass({

  render () {
    return (
      <Provider store={store}>
        <Router history={browserHistory}>
          {myRoutes()}
        </Router>
      </Provider>
    )
  }
})

App.routes = myRoutes

module.exports = App

```

We made a new stateless functional "component" called `myRoutes`, which contains our routes. This isn't a "real" React component, it's just a function which returns our routes. We're not using any props here, so we didn't need to pass `props` into the component function. The Router remains in the `App` component as a child of `Provider`.

Inside our `Router` instance, we'll load up `myRoutes` as a function, using a React expression. By instansiating `myRoutes()` in an expression, the JSX will get returned.

Now, we just need to export our routes. This will allow us to import our routes into Node.

`App.routes = myRoutes`

## Underscore Templating in `index.html`

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>svideo</title>
  <link rel="stylesheet" href="/public/normalize.css">
  <link rel="stylesheet" href="/public/style.css">
</head>
<body>
  <div id="app"><%= body %></div>
  <script src="public/bundle.js"></script>
</body>
</html>

```


We'll use Underscore templating since it is fast and easy.

Eventually, we're going to render a string of our app and dumbly template it into the `div#app`. We've essentially turned index.html into a template.

## Express

We'll make a new file called `app.js` in the root directory. This is our server.

The first thing we'll do is require `babel-register`.

This will ensure that every file that gets required will get transpiled.

The `app.js` server in Node itself will NOT get transpiled. In `app.js` we can't use ES6, we can't use JSX.

We can only use what Node will understand.

Anything that we require, however, will get transpiled.

Babel-node is another option, but you cannot use it in production because it is too slow.

Let's build our server.

### Require ALL the things

First, the requires--we'll need quite a few. 

```js
require('babel-register')

const express = require('express')
const React = require('react')
const ReactDOMServer = react('react-dom/server')
const ReactRouter = require('react-router')
const match = ReactRouter.match
const RouterContext = ReactRouter.router
const ReactRedux = require('react-redux')
const Provider = ReactRedux.Provider
const Store = require('./js/Store.jsx')
const store = Store.store
const _ = require('lodash')
const fs = require('fs')
const port = 5050
const baseTemplate = fs.readFileSync('./index.html')
const template = _.template(baseTemplate)
const ClientApp = require('./js/ClientApp.jsx')
const routes = ClientApp.routes

```

We'll be using Express, a lightweight server for Node. You could also use Koa or Hapi, or others.

Then, React and `ReactDOMServer`.

`ReactDOMServer` is specifically for rendering React to a string.

Then, `match` and `routerContext` from React Router.

> NOTE: We can't use destructuring here, since we're tied to the features that node comes with out of the box. Not all ES6 features, like destructuring, are included with earlier versions of node. Node 6 DOES support destructuring, but we'll stick to the workshop's instruction. 
> [http://node.green/](http://node.green/)

Then, `Provider` from React Redux.

Then, our own `store` from `./js/Store.jsx`. Note that we can't use Webpack's "resolve" feature here, so we need to include the extension ".jsx" for this to work.

Also, since we can't use destructuring for now, we need to require the `Store.jsx` module in it's entirety, and THEN require the property `store` from `Store`. `store` is a variable inside `Store.jsx` which we attached to `module.exports` as property so we can use it elsewhere:
```js
/*Store.jsx*/
...

const store = redux.createStore(rootReducer, window.__REDUX_DEVTOOLS_EXTENSION__ && window.__REDUX_DEVTOOLS_EXTENSION__())
// the store is created from our rootReducer, and the widow.barf is meant for Redux Dev Tools for development. That extra cruft should not be used in production. /
...

module.exports = { connector, store, rootReducer }
```

`lodash` will be use for our templating.

`fs` stands for "file system", which is a node feature. this will let us write the `index.html` file to memory.

Our `port` will be 5050. You can make it whatever you'd like.

`baseTemplate` will be our `index.html` file. We can't "require" html, so we'll use `fs`.

`fs.readFileSync('./index.html)` will read whatever is in `index.html` and put it into memory.

`template` will be a lodash template, which will create a new string based on the template passed to it. `.template()` is a function which returns a function.

Then, we'll pull `routes` out of `ClientApp.jsx`:


If we'd used destructuring, we could have done this:
```js
const { routes } = require('./js/ClientApp.jsx')
```

Remember, we declared `routes` as a property of `ClientApp`:

```js
/* ClientApp.jsx */

const myRoutes = (props) => (
  <Route path='/' component={Layout}>
    <IndexRoute component={Landing} />
    <Route path='/search' component={Search} />
    <Route path='/details/:id' component={Details} />
  </Route>
)

...

App.routes = myRoutes

```

## The Meat of the Server

```js
app.use('/public', express.static('./public'))

```

Whenever someone requests `/public` on our app, we want to just serve them whatever is in the `/public` directory in our app. That's essentially a static file server, so if a client requests `style.css` from that `/public` request, express will serve it up.

`.static` also sets up the proper headers for us and does some work behind the scenes for us.

Everything else not going through public will be going through React Router.

Since we're not including a route as the first argument, any request that doesn't match `/public` for the above `.use` function, will fall into this `.use` function. This is what we want.

Inside the React Router `.use` function, we'll use `match`, which uses the same matching algorithm that React Router uses. It will run on the server for us.

### Using `match`

```js
const app = express()

app.use('/public', express.static('./public'))

app.use((req, res) => {
  match({ routes: Routes(), location: req.url }, (error, redirectLocation, renderProps) => {
    
  })
})
```

`match`'s first argumet is an object containing the properties `routes`, and `location`.

`routes` gets our routes that we want to match with the incoming requests. In our case, this is our `Routes()` function from `ClientApp.jsx` that returns all of our routes.

`location` gets `req.url`, which is the url as a string, brought to us by Express's request object. We're calling it `req` for brevity and convention.


The second argument for `match` is a callback function that gets called anytime matches gets a request, and finds (or doesn't find) what its looking for. This callback has a few arguments:

`error` handles error events like a 500 status.

`redirectLocation` means React Router is instructing to redirect somewhere, so this offers where to redirect.

`renderProps` - If `error` and `redirectLocation` are undefined, and `renderProps` is not, that means a correct route was found. All the correct properties, `props` that should be given to the route will be available in `renderProps`.

If EVERYTHING was undefined in this callback (`error`, `redirectLocation`, and `renderProps`), that means no route was found and a 404 status should be returned.

```js
app.use((req, res) => {
  match({ routes: Routes(), location: req.url }, (error, redirectLocation, renderProps) => {
    if (error) {
      res.status(500).send(error.message)
    } else if (redirectLocation) {
      res.redirect(302, redirectLocation.pathname + redirectLocation.search)
    } else if (renderProps) {
      const body = ReactDOMServer.renderToString(
          React.createElement(Provider, {store}, 
            React.createElement(RouterContext, renderProps)
          )
        )
      res.status(200).send(template(body))
    } else {
      res.status(404).send('Not found')
    }

  })
})
```

Inside our callback, we'll use an `if else if` statement to handle the requests.

#### error

If the request turns up an `error`, we'll set the response to be `500` and send the error's message in the response.

#### redirectLocation

If `redirectLocation` is defined, that means the request has a redirect. We'll set the response to be `302`, which means temporary redirect, and use Express's `req.redirect` to redirect the response to `redirectLocation.pathname`, which is the path of the redirect, and add to that `redirectLocation.search` which will keep all of the parameters on the URL.

#### renderProps

If `error` and `redirectLocation` are both undefined, and `renderProps` is defined, that means we have a route that matches! We'll create a const called `body` which we'll receive our server-side rendered React app as a string.

Notice that we're putting in `RouterContext` along with our `renderProps` instead of just `Router`. This is necessary because while React Router works very well for the client out of the box, we need to manipulate Router Context directly to allow it to work well with the server. `Router` is just a wrapper for `RouterContext`.

Finally, we can send a response of `200` for "OK". We'll send our `body`, that was just created, by including it in our lodash template as an object literal. It could be `{ body: body }`, but Node has the ES6 feature that lets us just use `{ body }` to save some typing. If the variable containing the rendered HTML string had a different name from the template element name, we'd have to be more explicit like: `{ customTemplateExp: body }`.

This `{ body }` will dump all of the react elements, which all were just rendered as a string, into the `<%= body =>` expression in the index.html page.

Remember that we initiallized `template` with `_.template(baseTemplate)`, which contains our head and meta tags. By calling `template()` and passing in `{ body }`, the string of elements in our `body` variable on the server will get passed into the `<%= body %>` template element on index.html, without affecting the baseTemplate.

#### if all fails, 404

Lastly, if everything returns undefined, we'll sent a `404` status, and send a message like "Not found", or a `404` page.

### Finishing the server

Finally, we just add a console.log to display the port the server is listening to, and then the `app.listen` function. All done!

Here's what the completed server looks like:

```js
require('babel-register')

const express = require('express')
const React = require('react')
const ReactDOMServer = react('react-dom/server')
const ReactRouter = require('react-router')
const match = ReactRouter.match
const RouterContext = ReactRouter.router
const ReactRedux = require('react-redux')
const Provider = ReactRedux.Provider
const Store = require('./js/Store.jsx')
const store = Store.store
const _ = require('lodash')
const fs = require('fs')
const port = 5050
const baseTemplate = fs.readFileSync('./index.html')
const template = _.template(baseTemplate)
const ClientApp = require('./js/ClientApp.jsx')
const Routes = ClientApp.Routes

const app = express()

app.use('/public', express.static('./public'))

app.use((req, res) => {
  match({ routes: Routes(), location: req.url }, (error, redirectLocation, renderProps) => {
    if (error) {
      res.status(500).send(error.message)
    } else if (redirectLocation) {
      res.redirect(302, redirectLocation.pathname + redirectLocation.search)
    } else if (renderProps) {
      const body = ReactDOMServer.renderToString(
          React.createElement(Provider, {store}, 
            React.createElement(RouterContext, renderProps)
          )
        )
      res.status(200).send(template({ body }))
    } else {
      res.status(404).send('Not found')
    }
  })
})

console.log('listening on port ' + port)
app.listen(port)

```

#### Fixing Images in Details

We need to add a `/` to the `img` tag in the `Details` component, otherwise the browser will look for `details/public` instead of the `public` folder on our server.

```html
<img className='video-poster' src={`/public/img/posters/${poster}`} />
```

#### Fixing relative paths

In `index.html`, we need to change the asset paths from relative paths to more explicit paths for this to work. Just add a `/` preceding each asset in `public` like we did for the images in `Details`. Earlier, this worked with relative paths immediately since the assets were still cached, but with server rendering, we need to change them.



## Server Side Rendering Advantages

Before, we had to download the entire JavaScript bundle, almost 1MB, before anything could be displayed in the browser since the browser needs to render the React app. That makes the experience for users with slow connections pretty terrible as they'd need to wait over 30 seconds before seeing anything on screen.

Rendering the app on the server, and sending a document is MUCH faster for the user. The server-rendered document itself is only 20kb, which is all the user needs to download to see the basic elements of the app. The images, and interactivity from the JS bundle, will take the same amount of time to download, but at least the user perceives a faster experience from seeing the app itself much sooner. The user can still navigate around, even if the JS hasn't loaded yet.

This is a psychology game.

### Make sure you're render the same things on the server and client

If we changed our app's title in `Landing` from "svideo" to `{Math.random()}`, React would get very pissed at us, since what we rendered on the server is differnent from what React renders clientside. The random function returns a different float each time its called.

This eliminates a lot of optimizations if the checksums from client vs. server don't match. If the checksums don't match, React has to blow away the whole DOM and re-render everything, instead of using just quietly taking over client-side and using what was already rendered.

One example of this coming into play is data. Think about our shows data file we've been passing around. We've been using `require`s instead of AJAX for this. 

## Passing things from Express to React

You can add properties to `renderProps` inside the `match` function if you want to pass anything from Express to React.

That will allow the server-rendered React app to match the client-side React app.

# Lifecycle Methods & Chunking

## Using `componentDidMount` with AJAX in `Details`

Let's add an IMDB rating to `Details`.

We're going to make an API request to OMDB's API, which is a reflection of IMDB's API. That's how we'll retrieve the ratings we need.

First, we'll bring in a library called `axios`.

`axios` is an AJAX library that uses promises. It's lightweight and simple.

Now that we'll need `Details` to maintain some state, we'll add a constructor to our component.

```js
  constructor (props) {
    super(props)

    this.state = {
      omdbData: {}
    }
  }
```

We'll initialize `omdbData` as an empty object. This is our state.

Then, we'll add a `componentDidMount()` method:

```js
  componentDidMount () {
    axios.get(`http://www.omdbapi.com/?i=${this.assignShow(this.props.params.id).imdbID}`)
      .then((response) => {
        this.setState({omdbData: response.data})
      })
      .catch((error) => {
        console.error('axios error', error)
      })
  }
  assignShow (id) {
    const showArray = this.props.shows.filter((show) => show.imdbID === id)
    return showArray[0]
  }
```

This is a specific lifecycle method for React.

We'll use axios to make a get request. We'll get the `imdbID` for the requested show from our `assignShow` method, which will return the correct show from Redux, based on the id that was passed in. We're passing in an id from `params` here. With the correct show, we'll just grab the `imdbID` property from it, and the entire expression will simply return the imdbID we want to pass to the URI.

This `.get` request returns a promise, so you can use `.then` without any fluff.

We'll set the state of `omdbData` to be `response.data`. `response` is just the name we decided to use to represent the `data` object returned from axios. 

Then, it's good practice to use `.catch` to catch any errors. In the event of an error, we'll use `console.error` to report the error.

Overall, we'll just be requesting data for whatever show we want, and the response will update our component state.

Notice that when you load the page, it takes a moment for the rating to pop in. The rating is not available the first time the page renders, but React slips it in once the state updates. This is done without throwing out the DOM. 

### Displaying the rating

One note, `omdbData` will be empty on the server, and on the initial render, so we need to plan for that.

Let's update our `render` funtion in `Details` to diplay our rating if it's available.

```js
render () {
    const { title, description, year, poster, trailer } = this.assignShow(this.props.params.id)
    let rating
    if (this.state.omdbData.imdbRating) {
      rating = <h3 className='video-rating'>{this.state.omdbData.imdbRating}</h3>
    }
    return (
      <div className='container'>
        <Header />
        <div className='video-info'>
          <h1 className='video-title'>{title}</h1>
          <h2 className='video-year'>({year})</h2>
          {rating}
          <img className='video-poster' src={`/public/img/posters/${poster}`} />
          <p className='video-description'>{description}</p>
        </div>
        <div className='video-container'>
          <iframe src={`https://www.youtube-nocookie.com/embed/${trailer}?rel=0&amp;controls=0&amp;showinfo=0`}
            frameBorder='0'
            allowFullScreen>
          </iframe>
        </div>
      </div>
    )
  }
```

First, we created a mutable variable called `rating` using `let`, then we added an `if` statement saying if `this.state.omdbData.imdbRating` is available, make it an `h3` element. Then we added `rating` as an expression between the video year and poster. If `rating` is defined, the `h3` will appear there. If it is undefined, nothing will show.

## Lifecycle Methods Explored

As components go through certain parts of their lives, they call these methods.

1. One lifecycle method we've been using all along is `getInitialState` (or `constructor` in classes). That always gets called when a React component gets created.
2. `componentWillMount` gets called right before the component gets put into the DOM. You won't use this too much, but it **will run the the browser as well as Node**. So if there's anything that needs to happen in Node as well as in the browser, call it here.
3. `componentDidMount` gets called after the component has been put into the DOM. This does NOT get called in Node. This is the perfect place to do **AJAX** calls. This is great because you don't want your server making calls to other servers. You want AJAX calls to happen from the browser in most cases. `componentDidMount` will get used quite a bit since AJAX is pretty common.
4. `componentWillUnmount` runs right before a component exits the DOM. This doesn't get called in Node either, since that wouldn't make any sense. `componentWillUnmount` is for any sort of **cleanup**. This is mainly used to ensure you don't leak any memory. 

## Webpack Chunking

Right now, we have a problem. Our bundle is HUGE. Almost 1MB.

We're forcing our users to download all of the JavaScript at once for all of our pages just from loading the `landing` page.

If our app had 50 pages, you guessed it, our users would need to download the JavaScript for ALL 50 pages at the `landing` page, even though they only need the JavaScript for that one page. There must be a better way!

It would be nice to only download the correct modules for each each page based on what they actually use.

Webpack natively builds a dependency graph of all of the different dependencies being used.

If you tell Webpack "Hey we're loading this page!", Webpack is smart enough to figure out what specific dependencies this page actually needs, and only shares the relevant modules.

For example, we only use `axios` in `Details` so Webpack will know to load `axios` in `Details`, but it won't load axios anywhere else in the app.

It's magical.

First, let's tell Webpack that we want to use chunking.

We'll tell Webpack where to put all the chunks, for starters:

```js
  output: {
    path: path.join(__dirname, '/public'),
    filename: 'bundle.js'
    publicPath: '/public/'
  }
```

We added `publicPath`, which tells Webpack where we are serving our static files from on our server.

Webpack needs to know `publicPath` because it needs to know where to ask for its bundles.

Then, under `stats`, we'll change `chunks` from false to true.

```js
  stats: {
    colors: true,
    reasons: true,
    chunks: true
  },
```

That's it!

After that, Webpack is smart enough to know what to do.

## Asynchronous Routes

Right now, in `myRoutes` in `ClientApp`, our routes are synchronous.

If we use chunking, the route we're specifying (like `component={Landing}`) won't be available unless we ask for it.

We need our Router to be asynchronous.

We'll use `node-ensure` to say "whenever I ask for this route, run this function that requests my route, and then wait for it."

### Webpack `require` vs. Node `require`

So, we have `require` that Webpack uses, and `require` that Node uses. While we can mostly use them the same way, they aren't actually the same.

In `ClientApp.jsx` we'll add this below the requires:

```js
if (typeof module !== 'undefined' && module.require) {
  if (typeof require.ensure === 'undefined') {
    require.ensure = require('node-ensure') // shim for node.js
  }
}
```

This is a shim for node.js

Webpack has the idea of `require.ensure`, but Node doesn't, since asynchronous require makes no sense for Node since all the modules it needs are available right there on the same server. The client does need asynchronous require.

node-ensure makes the ensure calls synchronous for Node.

Now, we need to swap out our `myRoutes` things with some crazy stuff.

### Building `rootRoute`

We can configure React Router two different ways. One way uses components, which is what we did before.

You can also use a config object. 

The only way you can do asynchronous routing is with the config object approach.

We'll emulate what we had before using a config object.

before:
```js
const myRoutes = () => (
  <Route path='/' component={Layout}>
    <IndexRoute component={Landing} />
    <Route path='/search' component={Search} />
    <Route path='/details/:id' component={Details} />
  </Route>
)
```

after:
```js
const rootRoute = {
  component: Layout,
  path: '/',
  indexRoute: {
    getComponent (location, cb) {
      require.ensure([], (error) => {
        cd(null, require('./Landing'))
      })
    }
  },
  childRoutes:
}
```

This is similar to what we did before, except we're expressing our routes through code instead of components, and we're using `getComponent` to bring in `Landing` asynchronously.

`require.ensure` says "don't grab this now, but give me the ability to grab this later"

That's not all that `require.ensure` does, but we don't need to dive deep into that.

We're getting a callback (`cb`) from `getComponent` which gets called with `null`, and `require('./Landing')`.

This signals Webpack that it's time to grab our `Landing` component's bundle.

That bundle won't get grabbed until you call that `require('./Landing')`.

Now, we can get rid of `Landing` in the requires at the top, otherwise it will get pulled in right away, defeating the purpose of what we're doing.

We'll also get rid of `Search` and `Details` so they can load asynchronously as needed.

We'll leave `Layout`. 

Now, we'll finish out children routes.

```js
const rootRoute = {
  component: Layout,
  path: '/',
  indexRoute: {
    getComponent (location, cb) {
      require.ensure([], (error) => {
        cd(null, require('./Landing'))
      })
    }
  },
  childRoutes: [
    {
      path: 'search',
      getComponent (location, cb) {
        require.ensure([], (error) => {
          cb(null, require('./Search'))
        })
      }
    },
    {
      path: 'details/:id',
      getComponent (location, cb) {
        require.ensure([], (error) => {
          cb(null, require('./Details'))
        })
      }
    }
  ]
}
```

Now, we've made all of our routes asynchronous, and set the routes up so we're not just giving them a component, but the ability to call for the component as needed. That way, we can just download the bundles we need at the given moment.

Down in the Router, instead of putting in `{myRoutes()}` as a child to `<Router>` we'll make `<Router>` a self closing component, and pass `rootRoutes` to the `routes` attribute/prop. 

```js
const App = React.createClass({

  render () {
    return (
      <Provider store={store}>
        <Router history={browserHistory} routes={rootRoute} />
      </Provider>
    )
  }
})

App.Routes = rootRoute
App.History = browserHistory
```

Notice we changed `App.Routes` from `myRoutes` to `rootRoute`.

We also need to share history with `BrowserEntry`. We'll add `App.History = browserHistory`

We'll fix `BrowserEntry.jsx` as well.

### Fixing `BrowserEntry.jsx`

`BrowserEntry.jsx` needs to become a bit more complicated, because it needs to be able to wait.

Otherwise, it will try things synchronously which will mess up our server-side rendering. The code on the client and server needs to be the same to pass React's checksums, otherwise we'll lose all of the optimizations.

Now, we'll bring in React Router.

```js
const React = require('react')
const ReactDOM = require('react-dom')
const App = require('./ClientApp')
const { match } = require('react-router')

match({ history: App.History, routes: App.Routes }, (error, redirectLocation, renderProps) => {
  if (error) {
    return console.error('BrowserEntry error', error)
  }
  ReactDOM.render(<App {...renderProps} />, document.getElementById('app'))
})

```

We'll use the same `match` API that we used on the server.

We'll also bring our `ReactDOM.render` function inside of `match`, and pass all of `renderProps` into `App` using the spread operator.

Lastly, in `app.js`, we'll change the `routes` key's value inside the `match` function from a function to an object (from `Routes()` to `Routes`. Easy.

We'll also fix our linting errors in `ClientApp`, and get rid of the things we're not using anymore.

Now, we're chunking!

Right now, we're only shaving off about 100kb from our main bundle, but you can imagine how important this would be for a large app.
