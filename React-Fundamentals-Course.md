* [Setting up your first React component with NPM, Babel, and Webpack](#setting-up-your-first-react-component-with-npm-babel-and-webpack)
  * [NPM](#npm)
  * [Webpack 4 for React](#webpack-4-for-react)
  * [First React Component](#first-react-component)
  * [React Elements vs React Components](#react-elements-vs-react-components)
* [Dataflow with Props in React](#dataflow-with-props-in-react)
  * [Creating lists in React with .map and .filter](#creating-lists-in-react-with-map-and-filter)
* [Pure Functions. f(d)=v. Props and Nesting React Components](#pure-functions-fdv-props-and-nesting-react-components)
  * [Building UIs with Pure Functions and Function Composition in React](#building-uis-with-pure-functions-and-function-composition-in-react)
  * [Introduction to PropTypes](#introduction-to-proptypes)
* [The `this` Keyword](#the-this-keyword)
* [Managing and Updating State](#managing-and-updating-state)
* [Stateless Functional Components in React](#stateless-functional-components-in-react)
* [Life Cycle Events + Ajax](#life-cycle-events--ajax)
* [React Router V4](#react-router-v4)
* [Forms and Encapsulation in React](#forms-and-encapsulation-in-react)
* [Dynamic Rendering & Query Parameters](#dynamic-rendering--query-parameters)
* [Axios, Promises and the Github Api](#axios-promises-and-the-github-api)
* [Composition vs props.children](#composition-vs-propschildren)
* [Building a Highly Reusable React Component](#building-a-highly-reusable-react-component)

***

# Setting up your first React component with NPM, Babel, and Webpack

## NPM 


Let's kick things off by talking about NPM.

If you think about the underlying architecture of writing software, your application is usually made up of a bunch of different modules (a module being just some code that you've decided to group together). We can see this idea of modules in just about every framework or library that you're using. Want to use Underscore or Lodash (two JavaScript utility libraries)? You'll need to install their specific modules. Want to use moment.js to better format dates? Install its module. Even if you want to use React. you'll need to install the React module. Don't be fooled into thinking that modules are just for library/framework code. Your programs should also be composed of different modules (with each file usually containing its own module). We've collectively decided that grouping different pieces of code into modules is a great idea for writing software - whether it's in your own codebase or someone else's. The problem we now face isn't the idea that modularity is a good idea in software, but the problem is how do we collaborate and efficiently share all of our different modules?

The traditional way is to just link to some CDN inside of your <body> tag like this

```
<script src="http://cdnjs.cloudflare.com/ajax/libs/jquery/2.1.4/jquery.min.js"></script>
```

or in your local directory if you've installed it locally

```
<script src="libs/jquery.js"></script>
```

The problem with this (among others) is one of versioning. If jQuery releases a new version, you either need to swap out the CDN (assuming there is an updated one) or you'll need to re-download the new version to have locally. Now for just one module this doesn't seem bad but what if you're working on a large app with 50-100? Then managing each of those versions is going to be a huge pain.

So let's try to conjure up a solution. Our goals are

1) We want to make it easier to download different modules (since going to each module's specific website or github repo is a pain)

2) Make upgrading to newer versions of our modules simpler as well.

What if we made a tool called TPM. Tyler's package manager. Among many other things, we can solve problems 1 and 2 above by making a command line tool (CLI) which allows anyone to download packages easily into their application. Simply run "npm install jquery" or whatever package you would like and it will automatically save it into your project and keep track of which packages (and which versions of those packages) you've installed. Then you can just simply reference the specific folder that the package was saved to in your HTML file, like so

```
<script src="tylersmodules/jquery.js"></script>
```

Well as you probably guessed by now, this is exactly what NPM does. It allows you to easily manage different packages (modules) and keep track of which version you've installed. Let's take a deeper dive into NPM and how we'll leverage it in this course.

The first thing you'll want to do is install NPM. NPM comes with node so I'd recommend just downloading node. You can use this website or if you're using a tool like homebrew you can "brew install node".

## Webpack 4 for React

Let me preface this section by saying that webpack is hard and will be confusing if this is your first experience with a code bundler. If you have experience with other tools like Gulp or Grunt it's a bit easier, but if you don't, just hold on and it will get easier. We're going to hyper-focus on the real meat of webpack for this course and jump into more advanced features in other courses.

The first questions you should ask yourself whenever you're using a new tool are "Why does this thing exist?" and "What problem is this thing solving?". If you can't eventually answer those two questions, you probably don't need it. So let's answer those questions in terms of webpack.

Why does webpack exist? webpack, at its core, is a code bundler. It takes your code, transforms and bundles it, then returns a brand new version of your code.

What problem is this thing solving? Think about how many times we have to take our code and change it so it's compliant with what the browser is used to (vanilla HTML, CSS, and JavaScript). If you've ever used a CSS Preprocessor like SASS or LESS you know you need to transform your SASS/LESS code into normal CSS. If you've ever used CoffeeScript or any compile to JavaScript language you know there's also a conversion step there. So where webpack really shines is you're able to tell it every transformation your code needs to make, and it will do them and output a bundle file for you full of those changes (and some other helpful things as well like minification if you desire).

In this specific course we're going to keep our webpack configurations pretty light, but in future courses we'll jump into some more advanced topics.

If you think about the process we talked about above, that idea of taking your code and transforming it in someway then spitting it out - there are really three main steps and three main things webpack needs to know.

1) webpack needs to know the starting point of your application, or your root JavaScript file.

2) webpack needs to know which transformations to make on your code.

3) webpack needs to know to which location it should save the new transformed code.

The code for this might look a little scary at first, but know that all we're doing is coding out those three steps above so webpack can understand them.

The first thing we need to do is create a file which is going to contain our webpack configurations. Conveniently, this file should be named webpack.config.js and be located in the root directory of our project.

Now that we have our file made we need to make sure that this file exports an object which is going to represent our configurations for webpack. 

```
// In webpack.config.js
module.exports = {}
```

Now let's go ahead and walk down our list of those three items and convert them into code. First up, telling webpack where the entry point of our application is located. This one is pretty straight forward and looks like this,

```
// In webpack.config.js
module.exports = {
  entry: './app/index.js',
}
```

All we do is give our object a property of _**entry**_ and a value which is a string which points to our root JavaScript file in our app.

Now that we've told webpack where to start, we need to tell it which transformations to actually make. This is where _**loaders**_ will come in handy.

Let's say that for some reason we're still writing CoffeeScript in 2017 (ZING!). We would need a way to transform our CoffeeScript into regular JS. Sounds like the perfect place for a CoffeeScript loader. First step, we need to install the loader we want. We'll use npm to do this. In your terminal you would run `npm install --save-dev coffee-loader` which would then save coffee-loader as a dev dependency in your package.json file. Next, we need to configure our webpack.config.js file to be aware of this specific transform. To do that we'll first need to add a _**module**_ property to the object we're exporting in webpack.config.js and then that _**module**_ property will have a property of rules property which is an array.

```
// In webpack.config.js
module.exports = {
  entry: [
    './app/index.js'
  ],
  module: {
    rules: []
  },
}
```

Inside of that rules array is where we're going to put all of our different loaders or transformations we want to take place.

Each loader needs to be composed of two things. The first is which file type to run the specific transformation on. For example, we don't want to run CSS transformations on a JavaScript file and vice versa. The second thing is the specific loader we want to run. Let's take a look at what this looks like.

```
// In webpack.config.js
module.exports = {
  entry: './app/index.js',
  module: {
    rules: [
      { test: /\.coffee$/, use: "coffee-loader" }
    ]
  },
}
```

The first thing you'll probably notice is the `test:/\.coffee$/` section. It looks scary if you're not used to regular expressions but all it's doing is it tells webpack to run the coffee-loader on all extensions that end in .coffee.

Next step, `use` tells webpack which transformation to run on all paths that match the `test` RegEx.

As you can see, the steps for including more loaders is pretty basic. NPM install the specific loader then add a new object to the rules array.

Now that we've done steps 1 and 2, we just have one more step. This last step is specifying where webpack should output the new transformed code.

```
// In webpack.config.js
module.exports = {
  entry: './app/index.js',
  module: {
    rules: [
      { test: /\.coffee$/, use: "coffee-loader" }
    ]
  },
  output: {
    path: path.resolve(__dirname, 'dist'),
    filename: 'index_bundle.js'
  }
}
```

Again the code here is pretty self explanatory. `filename` is the name of the file that webpack is going to create which contains our new transformed code. `path` is the specific directory where the new filename (`index_bundle.js`) is going to be placed. If you've never seen `__dirname` before that's just referencing the name of the directory that the currently executing script resides in.

So now when webpack runs, our code will be transformed and then can be referenced at our `App/dist/index_bundle.js`. Well that's great, but now we need to come up with a plan to get our HTML to reference this specific file. There are a few options, but most are crappy. If we look at how normal apps are usually structured it's usually something like this.

```
/app
  - components
  - utils
  index.js
  index.html
/dist
  index.html
  index_bundle.js
package.json
webpack.config.js
.gitignore
```

So as you can see, our code we're developing with is found in the `app` folder and our transformed code is in the `dist` folder. Now you can visually see the issue. We want to change the `index.html` located in the `app` folder but the `index.html` file that the browser is actually going to be using is located in the `dist` folder (because that's where we've also told webpack to spit out the transformed JS file).

The first option to solve this is to just manage two index.html files and whenever you change the one located in /app, copy/paste that to the one located in /dist. Though this will work, I won't be able to look my Wife in the eyes again if we do this.

Second option, we could figure out a way so that whenever webpack runs, our `/app/index.html` gets copied over to `/dist/index.html`. This sounds a lot better and the final solution will look close to this.

As you can probably guess, there's already a Webpack tool that allows us to do something similar. Instead of actually copying our index.html file, it's just going to use that file as a template and create a brand new index.html file. This plugin is the html-webpack-plugin. As always, you'll need to run `npm install --save-dev html-webpack-plugin` before you can use it. Now we just need to tell webpack what we want to do with it.

First thing, we'll need to create a new instance of HTMLWebpackPlugin and specify one thing, the `template` of what we want the newly created file to look like.

Let's see what all the code looks like.

```
// In webpack.config.js
module.exports = {
  entry: './app/index.js',
  module: {
    rules: [
      { test: /\.coffee$/, use: "coffee-loader" }
    ]
  },
  output: {
    path: path.resolve(__dirname, 'dist'),
    filename: 'index_bundle.js'
  },
  plugins: [
    new HtmlWebpackPlugin({
      template: 'app/index.html'
    })
  ]
}
```

You'll notice we've added a plugins property on our object and the first item in the array is a new instance of HtmlWebpackPlugin with `template` pointing to our regular index.html file located in our app directory.

Now if we run `webpack` from our command line, inside of our `dist` folder we'll have two files. `index_bundle.js` and `index.html`. `index_bundle.js` is the result of taking our `entry` code and running it through our loaders. While `index.html` was created on the fly with `HTMLWebpackPluginConfig` and is a copy of our original `index.html ` file located in our `app` folder with a `script` tag referencing the newly created `index_bundle.js` file

Let's take a look at what our index.html file inside of our `app` folder looks like then what our newly created `index.html` file inside of `dist` looks like.

`app/index.html`
```
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>My App</title>
  <link rel="stylesheet" href="styles.css">
</head>
<body>
  <div id="app"></div>
</body>
</html>
```

`dist/index.html`
```
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>My App</title>
  <link rel="stylesheet" href="styles.css">
</head>
<body>
  <div id="app"></div>
  <script src="index_bundle.js"></script>
</body>
</html>
```

You'll notice that the only difference between the two files is that the one in `dist` (which was created with HTMLWebpackPlugin) now has a script tag pointing to `index_bundle.js`. Again, the only real magic going on here is that HTMLWebpackConfig is smart enough to detect the `output filename` of your newly created file from Webpack and it will automatically add that as a script in your newly created index.html file. So in our example we used `index_bundle.js` as the `output filename` so as you can see in the created index.html file above, we have now have `<script src="index_bundle.js"></script>` inside the body. If we were to change the output of our webpack config to be `OUR-AWESOME-JS-FILE.js`, then inside the body of our newly create index.html file we would have `<script src="OUR-AWESOME-JS-FILE.js"></script>`

Finally, as of Webpack 4, back in our webpack.config.js file we need to tell it which "mode" we want it to run in - "production" or "development". For now, we'll just set the mode to "development". This will enable things like tooling for debugging and faster builds.

```
// In webpack.config.js
module.exports = {
  entry: './app/index.js',
  module: {
    rules: [
      { test: /\.coffee$/, use: "coffee-loader" }
    ]
  },
  output: {
    path: path.resolve(__dirname, 'dist'),
    filename: 'index_bundle.js'
  },
  plugins: [
    new HtmlWebpackPlugin({
      template: 'app/index.html'
    })
  ],
  mode: "development"
}
```

Now the only other crucial piece of information is how to actually tell webpack to run.

In order to do that, you'll need to install two things. _**"webpack**_" and _**"webpack-cli"**_. Once installed, you'll be able to add a new script to your `package.json` which runs webpack.

package.json
```
"scripts": {
  "build": "webpack"
},
```

Now in your terminal you can run `npm run build` which will do a one time run through of your settings then compile your code and output into a `dist` folder. However, this can be kind of a pain to keep having to run the command over and over whenever you change anything. To fix this, change `webpack` in your NPM script to run `webpack -w` and that will watch your files and re-execute webpack whenever any of the files Webpack is concerned about changes. Lastly, if you're wanting to ship to production, you can run `webpack -p` and that will run through the normal transformations as well as minify your code (we'll do this in the last video of the course).

So now you're probably thinking, "Hey Tyler. That's cool and all, but I came here for React and I still haven't seen any of it." First off, calm down. Second, that's fair. The good news is you already have all the webpack knowledge you need to get going with React. Now we just need to look at a tool called babel and add it as a loader.

Babel.js is a wonderful tool for compiling your JavaScript. With Webpack you tell it which transformations to make on your code, while Babel is the specific transformation itself. In terms of React, Babel is going to allow us to transform our JSX (which you'll see soon) into actual JavaScript. What's nice about Babel though is it can be used for much more than just JSX -> JS transformations. You can also opt into "future" versions of JavaScript (ES2015, 2016, etc) and use Babel to transform your future JavaScript to modern day JavaScript so the browser can understand it. The overview of implementing Babel is that we're going to npm install a bunch of tools specific to Babel, then we'll add babel as a loader in our webpack settings. Then whenever webpack bundles our code, it'll transform our code with whatever we specified with Babel. You'll see the specific details of this in the next video.

That's it! I realize that's a lot of steps but you've probably realized that the code for these steps isn't actually difficult, it's just piecing everything together that is.

## First React Component

Components are the building blocks of React. If you’re coming from an Angular background, components are very similar to Directives. If you’re coming from a different background, they’re essentially widgets or modules. You can think of a component as a collection of HTML, CSS, JS, and some internal data specific to that component. I like to think of React components as the Kolaches of the web. They have everything you need, wrapped in a delicious composable bundle. These components are defined either in pure JavaScript or they can be defined in what the React team calls “JSX”. If you decide to use JSX (which you most likely will, it’s pretty standard – and it’s what we’ll use for this tutorial), you’ll need some compile stage to convert your JSX to JavaScript, we’ll get to this later.

What makes React so convenient for building user interfaces is that data is either received from a component’s parent component, or it’s contained in the component itself. Before we jump into code, let’s make sure we have a high level understanding of components.

![Components](https://github.com/paulghaddad/dotfiles/blob/master/images/react_fundamentals_profile.png)

Above we have a picture of my Twitter profile. If we were going to re-create this page in React, we would break different sections up into different components (highlighted). Notice that components can have nested components inside of them. We might name the left component (pink) the “UserInfo” component. Inside the UserInfo component we have another component (orange), that we could call the “UserImages” component. The way this parent/child relationship works is our UserInfo component, or the parent component, is where the ‘state’ of the data for both itself and the UserImage component (child component) lives. If we wanted to use any part of the parent component’s data in the child component, which we do, we would pass that data to the child component as an attribute. In this example, we pass the UserImage component all of the images that the user has (which currently live in the UserInfo component). We’ll get more into the details of the code in a bit, but I want you to understand the bigger picture of what’s happening here. This parent/child hierarchy makes managing our data relatively simple because we know exactly where our data lives and we shouldn’t manipulate that data anywhere else.
Let's go ahead and build our very first React component.

To create a React component, you'll use an ES6 class.

```
var React = require('react');
var ReactDOM = require('react-dom');
class HelloWorld extends React.Component {
  render() {
    return (
      <div>Hello World!</div>
    )
  }
}
ReactDOM.render(<HelloWorld />, document.getElementById('app'));
```

Notice that the only method on our class is the `render`. Every component is required to have a render method. The reason for that is render is describing the UI (user interface) for our component. So in this example the text that will show on the screen where this component is rendered is `Hello World!` Now let's look at what ReactDOM is doing. `ReactDOM.render` takes in two arguments. The first argument is the component you want to render, the second argument is the DOM node where you want to render the component. (Notice we’re using ReactDOM.render and not React.render. This was a change made in React .14 to make React more modular. It makes sense when you think that React can render to more things than just a DOM element). In the example above we’re telling React to take our HelloWorld component and render it to the element with an ID of app. Because of the parent/child child relations of React we talked about earlier, you usually only have to use ReactDOM.render once in your application because by rendering the most parent component, all child components will be rendered as well.

Now at this point you might feel a little weird throwing “HTML” into your JavaScript. Since you started learning web development, you’ve been told that you should keep your logic out of the view, AKA keep your JavaScript uncoupled from your HTML. This paradigm is strong, but it does have some weaknesses. I don’t want to make this tutorial longer trying to convince you that this idea is a step in the right direction, so if this idea still bothers you you can check out this link. As you learn more about React, this uneasiness should quickly subside. The “HTML” that you’re writing in the render method isn’t actually HTML but it’s what React is calling “JSX”. JSX simply allows us to write HTML like syntax which (eventually) gets transformed to lightweight JavaScript objects. React is then able to take these JavaScript objects and from them form a “virtual DOM” or a JavaScript representation of the actual DOM. This creates a win/win situation where you get the accessibility of templates with the power of JavaScript.

Looking at the example below, this is what your JSX is transformed to once webpack runs its transformation process.

```
class HelloWorld extends React.Component {
  render() {
    return React.createElement("div", null, "Hello World");
  }
}
```

Now, you can forgo the JSX -> JS transform phase and write your React components like the code above, but as you can imagine, that would be rather tricky. I’m unaware of anyone who is not using JSX.

Up until this point we haven’t really emphasized the importance of this new "virtual DOM" paradigm we’re jumping into. The reason the React team went with this approach is because, since the virtual DOM is a JavaScript representation of the actual DOM, React can keep track of the difference between the current virtual DOM (computed after some data changes), with the previous virtual DOM (computed before some data changes). React then isolates the changes between the old and new virtual DOM and then only updates the real DOM with the necessary changes. ([More advanced info here](https://tylermcginnis.com/react-elements-vs-react-components/)) In more layman’s terms, because manipulating the actual DOM can be complex, React is able to minimize manipulations to the actual DOM by keeping track of a virtual DOM and only updating the real DOM when necessary and with only the necessary changes. Typically UI’s have lots of state which makes managing state difficult. By re-rendering the virtual DOM every time any state change occurs, React makes it easier to think about what state your application is in.

The process looks something like this,

Signal to notify our app some data has changed→ Re-render virtual DOM -> Diff previous virtual DOM with new virtual DOM -> Only update real DOM with necessary changes.

Combine this knowledge of creating React components with the last section of setting up Webpack and Babel and you're all set!

## React Elements vs React Components

The primary reason for the confusion is that there’s an often un-talked about abstraction layer between JSX and what’s actually going on in React land. In order to answer this question, we need to take a deep dive into that abstraction.

Let’s start by looking at the absolute fundamentals of React. What is React? It’s a library for building user interfaces. No matter how complex React or the React ecosystem seem to be, this is React at its core — building UIs. With this in mind, we arrive at our first definition, an **Element**. Simply put, _a React element describes what you want to see on the screen_. Not so simply put, _a React element is an object representation of a DOM node_. Notice I used the word **describe**. It’s important to note that a React element isn’t actually the thing you’ll see on your screen, instead, it’s just an object representation of it. There’s a few reasons for this. The first is that JavaScript objects are lightweight — React can create and destroy these elements without too much overhead. The second reason is React is able to analyze the object, diff it with the previous object representation to see what changed, and then update the actual DOM only where those changes occurred. This has some performance upsides to it.

In order to create our object representation of a DOM node (aka React element), we can use React’s createElement method.

```
const element = React.createElement(
  'div',
  {id: 'login-btn'},
  'Login'
)
```

`createElement` takes in three arguments. The first is a tag name string (div, span, etc), the second is any attributes you want the element to have, the third is contents or the children of the element, in this case the text “Login”. The `createElement` invocation above is going to return an object with this shape,

```
{
  type: 'div',
  props: {
    children: 'Login',
    id: 'login-btn'
  }
}
```

and when it’s rendered to the DOM (using ReactDOM.render), we’ll have a new DOM node that looks like this,

```
<div id='login-btn'>Login</div>
```

So far, so good. What’s interesting about learning React is that typically the first thing you’re taught is components. “Components are the building blocks of React”. Notice, however, that we started this post with elements. The reason for this is because once you understand elements, understanding components is a smooth transition. _A component is a function or a Class which optionally accepts input and returns a React element._

```
function Button ({ onLogin }) {
  return React.createElement(
    'div',
    {id: 'login-btn', onClick: onLogin},
    'Login'
  )
}
```

By definition, we have a Button component which accepts an onLogin input and returns a React element. One thing to note is that our Button component receives an `onLogin` method as its prop. To pass that along to our object representation of the DOM, we pass it along as the second argument to `createElement`, just as we did our id attribute.

Let’s go deeper.

Up until this point we’ve only covered creating React elements with the “type” property of native HTML elements (“span”, “div”, etc), but you can also pass in other React components to the first argument of createElement.

```
const element = React.createElement(
  User,
  {name: 'Tyler McGinnis'},
  null
)
```

However, unlike with an HTML tag name, if React sees a class *or a function* as the first argument, it will then check to see what element it renders, given the corresponding props. React will continue to do this until there are no more createElement invocations which have a class or a function as their first argument. Let’s take a look at this in action.

```
function Button ({ addFriend }) {
  return React.createElement(
    "button",
    { onClick: addFriend },
    "Add Friend"
  )
}

function User({ name, addFriend }) {
  return React.createElement(
    "div",
    null,
    React.createElement(
      "p",
      null,
      name
    ),
    React.createElement(Button, { addFriend })
  )
}
```

Above we have two components. A Button and a User. User’s object representation of the DOM will be a “div” with two children, a “p” which wraps the user’s name and a Button component. Now let’s swap out the createElement invocations with what they return,

```
function Button ({ addFriend }) {
  return {
    type: 'button',
    props: {
      onClick: addFriend,
      children: 'Add Friend'
    }
  }
}

function User ({ name, addFriend }) {
  return {
    type: 'div',
    props: {
      children: [
        {
          type: 'p',
          props: {
            children: name
          }
        },
        {
          type: Button,
          props: {
            addFriend
          }
        }
      ]
    }
  }
}
```

You’ll notice in the above code we have four different type properties, “button”, “div”, “p”, and Button. When React sees an element with a function or class type (like our “type: Button” above), it will then consult with that component to know which element it returns, given the corresponding props. With that in mind, at the end of this process, React has a full object representation of the DOM tree. In our example, that will look like this,

```
{
  type: 'div',
  props: {
    children: [
      {
        type: 'p',
        props: {
          children: 'Tyler McGinnis'
        }
      },
      {
        type: 'button',
        props: {
          onClick: addFriend,
          children: 'Add Friend'
        }
      }
    ]
  }
}
```

This whole process is called **reconciliation** in React and it’s triggered every time setState or ReactDOM.render is called.

So now let’s again take a look at our initial question that sparked this blog post,

At this point we have all the knowledge we need to answer this question except for one important piece. Odds are if you’ve been using React for any amount of time, you don’t use React.createElement to create your object representations of the DOM. Instead, you’re probably using JSX. Earlier I wrote “The primary reason for the confusion is that there’s an often un-talked about abstraction layer between JSX and what’s actually going on in React land.”. This abstraction layer is that _JSX is always going to get transpiled to React.createElement invocations (typically) via Babel_.

Looking at our earlier example, this code

```
function Button ({ addFriend }) {
  return React.createElement(
    "button",
    { onClick: addFriend },
    "Add Friend"
  )
}

function User({ name, addFriend }) {
  return React.createElement(
    "div",
    null,
    React.createElement(
      "p",
      null,
      name
    ),
    React.createElement(Button, { addFriend })
  )
}
```

is the result of this JSX being transpiled.

```
function Button ({ addFriend }) {
  return (
    <button onClick={addFriend}>Add Friend</button>
  )
}

function User ({ name, addFriend }) {
  return (
    <div>
      <p>{name}</p>
      <Button addFriend={addFriend}/>
    </div>
  )
}
```

So finally, what do we call it when we write out our component like this, `<Icon/>`?

We can call it “creating an element” because after the JSX is transpiled, that’s exactly what’s happening.

```
React.createElement(Icon, null)
```

All of these examples, are “creating a React element”

```
React.createElement(
  'div',
  { className: 'container' },
  'Hello!'
)

<div className='container'>Hello!</div>

<Hello />
```

Reference: [React Components, Instances and Elements](https://facebook.github.io/react/blog/2015/12/18/react-components-elements-and-instances.html)

# Dataflow with Props in React

In the last section we saw how to create a React component. In this section we're going to discuss how we can pass information to our components, just as we'd pass information to a function via arguments.

Remember React is really good at managing state. Part of that is because there's a simple system for passing data from one component to another child component and that system is through props. **props are to components what arguments are to functions**.

Here’s a very basic example of using props.

```
class HelloUser extends React.Component {
  render() {
    return (
      <div> Hello, {this.props.name}</div>
    )
  }
}
ReactDOM.render(<HelloUser name="Tyler"/>, document.getElementById('app'));
```

Notice when we use the component, we're passing in a name attribute. This attribute can then be accessed inside the component as `this.props.name`.

## Creating lists in React with .map and .filter

If you're coming from an Angular background, you're familiar with the idea of `ng-repeat`. Most every framework has some syntax specific to the framework for creating a list in your UI. With React, it's "Just JavaScript", so to create an unordered list, you can just use JavaScript's native `.map` property. `.map` is a property on every Array in JavaScript and allows you to "map" over an array, modify each item in that array, and returns you a new array after each item in the array has been modified.

```
var numbers = [1,2,3];
var numbersPlusTen = numbers.map(function (num) {
  return num + 10
});
console.log(numbersPlusTen) // [11, 12, 13]
```

In the code above what we're doing is we're "mapping over" numbers and we're adding 10 to each item in the array.

Let's take a look at how we'd use .map to build a list for our UI in React. We’re going to have two components now. One parent, one child. The parent is going to pass down data to the child as props. Let’s first take a look at that parent component.

```
class FriendsContainer extends React.Component {
  render() {
    var name = 'Tyler McGinnis';
    var friends = ['Ean Platter', 'Murphy Randall', 'Merrick Christensen'];
    return (
      <div>
        <h3> Name: {name} </h3>
        <ShowList names={friends} />
      </div>
    )
  }
}
```

Now let's look at the child component.

```
class ShowList extends React.Component {
  render() {
    return (
      <div>
        <h3> Friends </h3>
        <ul>
          {this.props.names.map(function(friend){
            return <li> {friend} </li>;
          })}
        </ul>
      </div>
    )
  }
}
```

Remember that the code that gets returned from our render method is a representation of what the real DOM should look like. If you’re not familiar with `Array.prototype.map`, this code might look a little wonky. All map does is it creates a new array, calls our callback function on each item in the array, and fills the new array with the result of calling the callback function on each item. For example,

```
var friends = ['Ean Platter', 'Murphy Randall', 'Merrick Christensen'];
var listItems = friends.map(function(friend){
  return "<li> " + friend + "</li>";
});
console.log(listItems); // ["<li> Ean Platter </li>", "<li> Murphy Randall</li>", "<li> Merrick Christensen </li>"];
```

Notice all that happened was we made a new array and added <li> </li> to each item in the original array. What’s great about map is it fits perfectly into React (and it’s built into JavaScript). So in our child component above, we’re mapping over names, wrapping each name in a pair of <li> tags, and saving that to our listItems variable. Then, our render method returns an unordered list with all of our friends.

`.filter` is similar to `.map` but instead of returning a new array after you've modified each item in the array, `.filter` allows you to filter out certain items in an array. For example, let's say one day we decided that we only wanted to have friends whose name started with 'E'. With filter, that would look like this,

```
var friends = ['Ean', 'Tyler', 'Mikenzi', 'Eric', 'Jessica'];
var newFriends = friends.filter(function (friend) {
  return friend[0] === 'E'
});
console.log(newFriends) // ['Ean', 'Eric']
```

# Pure Functions. f(d)=v. Props and Nesting React Components.

## Building UIs with Pure Functions and Function Composition in React

If you're reading this you're probably familiar with the idea of functions. When to use and when to not use a function probably comes pretty natural to you. In this post we're going to learn how to leverage that knowledge to build better user interfaces.

One of the best parts of React.js is that you can use the same intuition that you have about functions for when to create new React components. However, instead of your function taking in some arguments and returning a value, your function is going to take in some arguments and return some UI. This idea can be summed up in the following formula, f(d)=V. A Function takes in some Data and returns a View. This is a beautiful way to think about developing user interfaces because now your UI is just composed of different function invocations, which is how you're already used to building applications and every benefit that you get from functions is now transferred over to your UI.

Let's look at some actual code now.

```
var getProfilePic = function (username) {
  return 'https://photo.fb.com/' + username
}
var getProfileLink = function (username) {
  return 'https://www.fb.com/' + username
}
var getProfileData = function (username) {
  return {
    pic: getProfilePic(username),
    link: getProfileLink(username)
  }
}
getProfileData('tylermcginnis')
```

Looking at the code above, we have three functions and one function invocation. You'll notice our code is very clean and organized because we've separated everything out into different functions. Each function has a specific purpose and we're composing our functions by having one function (getProfileData) which leverages the other two functions (getProfilePic and getProfileLink). Now when we invoke getProfileData we'll get an object back which represents our user. You should be very comfortable with the code above. But now what I want to do is instead of having those functions return some value, let's modify them a bit to return some UI (in the form of JSX). Here you'll really see the beauty of React's `render` method.

```
class ProfilePic extends React.Component {
   render() {
     return (
       <img src={'https://photo.fb.com/' + this.props.username} />
     )
   }
 })
 class ProfileLink extends React.Component {
   render() {
     return (
       <a href={'https://www.fb.com/' + this.props.username}>
         {this.props.username}
       </a>
     )
   }
 })
 class Avatar extends React.Component {
   render() {
     return (
       <div>
         <ProfilePic username={this.props.username} />
         <ProfileLink username={this.props.username} />
       </div>
     )
   }
 })
 <Avatar username="tylermcginnis" />
```

Now, instead of composing functions to get some value, we're composing functions to get some UI. This idea is so important in React that React 0.14 introduced Stateless Functional Components which allows the code above to be written as normal functions (and which we'll cover more in depth later in the course).

```
var ProfilePic = function (props) {
   return <img src={'https://photo.fb.com/' + props.username} />
 }
 var ProfileLink = function (props) {
   return (
     <a href={'https://www.fb.com/' + props.username}>
       {props.username}
     </a>
   )
 }
 var Avatar = function (props) {
   return (
     <div>
       <ProfilePic username={props.username} />
       <ProfileLink username={props.username} />
     </div>
   )
 }
 <Avatar username="tylermcginnis" />
```

One thing each of the functions and components above has in common is they're all "pure functions".

Perhaps one of my favorite things about React is it's given me a light introduction to functional programming (FP) and a fundamental piece of FP are pure functions.

The whole concept of a pure function is consistency and predictability (which IMO are keys to writing great software).

The reason for the consistency and predictability is because pure functions have the following characteristics.

- Pure functions always return the same result given the same arguments. 
- Pure function's execution doesn't depend on the state of the application.
- Pure functions don't modify the variables outside of their scope.

When you call a function that is "pure", you can predict exactly what's going to happen based on its input. This makes functions that are pure easy to reason about and testable.

Let's look at some examples.

```
function add (x,y) {
  return x + y
}
```

Though simple, `add` is a pure function. There are no side effects. It will always give us the same result given the same arguments.

Let's now look at two native JavaScript methods. .slice and .splice

```
var friends = ['Ryan', 'Michael', 'Dan']
friends.slice(0, 1) // 'Ryan'
friends.slice(0, 1) // 'Ryan'
friends.slice(0, 1) // 'Ryan'
```

Notice `.slice` is also a pure function. Given the same arguments, it will always return the same value. It's predictable.

Let's compare this to .slice's friend, `.splice`

```
var friends = ['Ryan', 'Michael', 'Dan']
friends.splice(0, 1) // ["Ryan"]
friends.splice(0, 1) // ["Michael"]
friends.splice(0, 1) // ["Dan"]
```

`.splice` is not a pure function since each time we invoke it passing in the same arguments, we get a different result. It's also modifying state.

Why is this important for React? Well the main reason is React's `render` method needs to be a pure function and because it's a pure function, all of the benefits of pure functions now apply to your UI as well. Another reason is that it's a good idea to get used to making your functions pure and pushing "side effects" to the boundaries of your program. I'll say this throughout the course, React will make you a better developer if you learn React the right way. Learning to write pure functions is the first step on that journey.

## Introduction to PropTypes

If you're coming from a strictly typed language, you know the importance of types.

Below we have our Users component from the codepen in a previous section

```
class Users extends React.Component {
  render() {
    return (
      <ul>
        {this.props.list.map(function (friend) {
          return <li>{friend}</li>
        })}
      </ul>
    )
  }
}
```

Looking at the component above, what would happen if when we rendered the component, instead of passing in list as an array, what if we accidentally passed in a string?

```
<Users list="Tyler, Jake, Mikenzi" />
```

What would happen? Well, everything would break. Because we're calling `list.map` inside of our component and obviously strings don't have a `.map` method. This is where `PropTypes` come into play. `PropTypes` allow you to declare the "type" (string, number, function, etc) of each prop being passed to a component. Then, if a prop passed in isn't of the declared type, you'll get a warning in the console.

```
var React = require('react');
var PropTypes = require('prop-types')
class Users extends React.Component {
  render() {
    return (
      <ul>
        {this.props.list.map(function (friend) {
          return <li>{friend}</li>
        })}
      </ul>
    )
  }
}
Users.propTypes = {
  list: PropTypes.array.isRequired
}
```

In order to use PropTypes, you'll need to install them. Note: They used to be included with React, but as of React 15.5 they were made they're own package which can be downloaded from npm as `prop-types`.

PropTypes are great for finding bugs in your components but what I like most about them is their ability to add documentation to a component. When I look at a well written component, I can look at the render method to figure out what it's going to look like and I can look at its propTypes to figure out what it needs to accept to render properly.

A few things to note that you won't be expecting with the API.

To use PropTypes with functions the API is `PropTypes.func` rather than `PropTypes.function`. Also to use booleans, the API is `PropTypes.bool` not `PropTypes.boolean`. I'm not 100% sure why but I assume it's because with ES6 you can use named imports to do

```
var { array, object, number, function, boolean } = React.PropTypes
```

and both function and boolean are reserved words so that would break. Instead use `func` and `bool` and you'd be good.


The PropTypes api is very in depth and you can do even more things than just type checking (like making a property required or type checking specific properties of an object). To see the more in depth API, check [here](https://reactjs.org/docs/typechecking-with-proptypes.html).

# The this keyword + Managing and Updating State The this keyword

When invoking a method, the keyword this within its body refers to the object the method is a property of (the method will be invoked on an instance of that object, which will be on the left of the method invocation before the dot notation). In different situations the value of the this keyword is not very obvious and requires a thorough understanding of the different ways JavaScript binds the this keyword (which acts as context in functions/methods).

## The `this` keyword

Four Rules:

1. Implicit Binding: object has a property which equals to a function and within that functions body one can refer to other properties of that object with `this.dotNotation`.

2. Explicit Binding: binding using functions’ in-built functionality `.call`, `.apply`, `.bind`. `call` and `apply` immediately invoke the function and differ in how you pass in arguments. `bind` differs from the previous two in that it returns a function that has bound the object you passed in to the `this` keyword. This function can later be invoked.

3. New Binding: when we use `new` to create an instance of an object, it binds the `this` keyword to itself within any of its methods/properties.

4. Default binding: if we simply call a function without dot notation, `this` is the window object in non-strict mode. In strict-mode, you'll get an error.

## Managing and Updating State

The reliance on particular state is a very large contributor to a system’s complexity. What this means is that when using a function with side effects, the system has to worry about and keep track of the state that it depends on and modifies, whereas with pure functions the need to keep track of particular state disappears. Hence simplifying the system.

Hence components are easy to think about, they’re easy to test (because we don’t have to asses the state before testing components), they’re easy to reuse and they’re easy to reproduce the same results. So we can conclude that: react components do not change any state outside they’re scope and cause any mutations/ async requests, et cetera.

Important thing to note: The JSX dom representation that a react component returns should be wrapped in a single DOM container element (which can be any html element objects or a react component). In short, don’t return multiple DOM or react components without wrapping them in a single container.

Any react component we want to make, should be:
* Focused
* Independent
* Reusable
* Small
* Testable

We specify the state of a component within its constructor (which first calls super with the props as argument). The state has to be explicitly changed using the component’s setState method which takes in a function as an argument; the function having to return the new state object.

We go on to create the popular tabs on the github-battle project and set its state. We defined a method that changes the components state when a particular item in the component was clicked. We link the component's method to that list item using the onClick attribute.

React advocates love how React needs users to explicitly change the state. When the state is changed the necessary changes reflect on the DOM immediately.

# Stateless Functional Components in React

We were first introduced to Stateless Functional Components during the "Building UIs with Pure Functions and Function Composition" section. If you're using React correctly, you're going to notice you have a lot of components that simply take in some data via props and output some UI - that is, components with just a render method. The reason for this is because a really great paradigm to get used to is separating your components into container components and presentational components, with presentational components optionally taking in some data and rendering a view. Because this is such a common pattern in React, as of React 0.14 you can now have components that are just normal functions if those components only have a render method and optional props.

Let's take a look at an example.

```
class HelloWorld extends React.Component {
  render () {
    return (
      <div>Hello {this.props.name}</div>
    )
  }
}
ReactDOM.render(<HelloWorld name='Tyler' />, document.getElementById('app'))
```

Here's an example you've seen before and you should be very comfortable with at this point. We've created a new React component that returns us a div that says "Hello " + whatever name you passed in when you invoked the component.

You'll notice that this component just has a render method, that means we can remove the React.Component abstraction and just use a plain function. Refactored to use a stateless functional component, the example above would look like this

```
function HelloWorld (props) {
  return (
    <div>Hello {props.name}</div>
  )
}
ReactDOM.render(<HelloWorld name='Tyler' />, document.getElementById('app'))
```

Notice React passes props to your function as the first argument to the function. This is a lot cleaner and makes creating React components more natural since you're literally just making a function. It's a good idea to try to use as many Stateless Functional Components as possible because then you have a good separation of presentational components vs other components.

Now you'll notice I'm being very explicit with saying "Stateless Functional Components" rather than just "Functional Components". That's because future Functional Components may be able to contain state, here's a [blog post](https://tylermcginnis.com/functional-components-vs-stateless-functional-components-vs-stateless-components/) I wrote that goes into more detail if you're interested in the naming convention.

## Private Components in React

By now you've heard over and over about the benefits of stateless functional components and functions that just return some UI. We can take our enamoration even one step further.

Let's say we have the code below.

```
var React = require('react');
function FriendsList (props) {
  return (
    <h1>Friends:</h1>
    <ul>
      {props.friends.map((friend, index) => {
        return (
          <li key={friend}>{friend}</li>
        )
      })}
    </ul>
  )
}
module.exports = FriendsList
```

So we have a FriendList component which is just returning us a header and an unordered list of friends.

This looks great, but remember, React is all about modularity. As your render method grows, it's a good habit to take pieces and abstract them to new components. Why not create another stateless functional component that's in charge of handling each friend?

```
var React = require('react');
function FriendItem (props) {
  return <li>{props.friend}</li>
}
function FriendsList (props) {
  return (
    <h1>Friends:</h1>
    <ul>
      {props.friends.map((friend, index) => <FriendItem friend={friend} key={friend} />)}
    </ul>
  )
}
module.exports = FriendsList
```

Notice that all we've done is essentially create a "private component" just as we would a private function.

One thing I really like about stateless functional components that I haven't mentioned up until this point is that they have no "this" keyword associated with them. If you're familiar with the "this" keyword you know that it allows you to call a function in a different context. What that means is that if you're using the "this" keyword, you're not 100% sure what the implementation of said function will look like. By removing the option to have a "this" keyword, we've removed the one way in which our function can be called in a way we're not expecting.

# Life Cycle Events + Ajax

We've talked about how the Render method in a React component needs to be a pure function. That means it needs to be stateless, it needs to not make any Ajax requests, etc. It should just receive state and props and then render a UI.

Though we can't do those things in the render method, they're still pretty critical for building a React app. So now the question, where should those things go? To answer this question, we'll dive into React Life Cycle methods. Lifecycle methods are special methods each component can have that allow us to hook into the views when specific conditions happen (i.e. when the component first renders or when the component gets updated with new data, etc).

There are many different life cycle methods, but in this post we're going to explore the ones that are used most often (which will cover ~95% of use cases).

You can really break React's Life Cycle Methods down into two categories.

1. When a component gets mounted and unmounted to the DOM.
2. When a component receives new data.

## Mounting / Unmounting

In this section we're going to focus on those life cycle methods which are called when the component is initialized and added to the DOM (mounting), and when the component is removed from the DOM (unmounting). By definition then, these methods will be invoked only once during the life of the component.

For a moment I want you to step back and think about some items that may be important to do when a component mounts or unmounts.

Here are some things that we may need to do:

* Establish some default props in our component
* Set some initial state in our component
* Make an Ajax request to fetch some data needed for this component
* Set up any listeners (ie Websockets or Firebase listeners)
* Remove any listeners you initially set up (when unmounted)

_What I want you to do is really think about the problem we're trying to solve._ If you're good and you understand it, continue on. If not, re-read the section above. Looking at code won't help you too much if you don't understand the underlying issues we're trying to solve.

Let's walk through each one of our needs from above and correlate that with a Life Cycle Method.

**Establish some default props in our component:**

We're going to cover this more in depth in a later section but say we want to make it so that even if the consumer of our component doesn't pass in a certain prop, that prop still has a default value. We can do that with the defaultProps property.

```
class Loading extends React.Component {
  render () {
    ...
  }
}
Loading.defaultProps = {
  text: 'Loading'
}
```

So if we had a Loading component that took in a loading text, we could make sure that if a text attribute isn't provided to the component, `this.props.text` will by default be 'Loading'.

**Set some initial state in our component**

You saw a glimpse of this in the previous video. Sometimes you'll want your component to manage some piece of state. In order to do that you'll first need to set some initial state of your component when your component is first added to the DOM. To do this you can use ES6 constructor property.

```
class Login extends React.Component {
  constructor (props) {
    super(props)
    this.state =  {
      email: '',
      password: ''
    }
  }
  render () {
    ...
  }
}
```

Above we've used a constructor to set an email and password property on our state object in our Login component. To update the state, you can call `this.setState` passing in a function which returns an object which overwrites one or both of the email and password properties.

**Make an Ajax request to fetch some data needed for this component**

This is a very common use case. The component needs some data that it's going to get from an Ajax request. You can do this utilizing `componentDidMount`. This will get called right after the component is mounted to the DOM.

```
class FriendsList extends React.Component {
  componentDidMount () {
    return axios.get(this.props.url).then(this.props.callback)
  }
  render () {
    ...
  }
}
```

Here we're using Axios to fetch some data then call a callback we received from props once that data is resolved.

**Set up any listeners (ie Websockets or Firebase listeners)**

As you might have guessed, this is a perfect opportunity to use componentDidMount as well.

```
class FriendsList extends React.Component {
  componentDidMount () {
    ref.on('value', function (snapshot) {
      this.setState(function () {
        return {
          friends: snapshot.val()
        }
      })
    }.bind(this)
  }
  render () {
    ...
  }
}
```

Now that we've set up that listener, we want to be sure to remove it when the component is removed from the DOM so we don't have memory leaks.

**Remove any listeners you initially set up (when unmounted)**

That's where `componentWillUnmount` comes into play.

```
class FriendsList extends React.Component {
  componentWillUnmount () {
    ref.off()
  }
  render () {
    ...
  }
}
```

Now let's look at the Life Cycle Event that is going to be called whenever the component receives new data from its parent component.

`getDerivedStateFromProps`: Sometimes you’ll need to update the state of your component based on the props that are being passed in. This is the lifecycle method in which you’d do that. It’ll be passed the props and the state, and the object you return will be merged with the current state.

Here's a component which demonstrates the use of the life cycle hooks we've talked about

```
class App extends React.Component {
  constructor(props) {
    super(props)
    this.state = {
      name: 'Tyler McGinnis'
    }
  }
  componentDidMount(){
    // Invoked once the component is mounted to the DOM
    // Good for making AJAX requests
  }
  static getDerivedStateFromProps(nextProps, prevState) {
    // The object you return from this function will
    // be merged with the current state.
  }
  componentWillUnmount(){
    // Called IMMEDIATELY before a component is unmounted
    // Good for cleaning up listeners
  }
  render() {
    return ...
  }
}
```

# React Router V4

Components are the heart of React's powerful, declarative programming model. React Router is a collection of navigational components that compose declaratively with your application. Instead of spending lots of time on this section, we spent it on making the actual documentation top notch. Before continuing, I highly recommend spending some time playing around with our [examples](https://reacttraining.com/react-router/web/example/basic) on React Router as they're the best and quickest way to learn it. Once you feel at least somewhat comfortable with what's going on, come back and we'll tie the router into our application in the video.

# Forms and Encapsulation in React

In this lesson we start-off using the React developer tools where we can see the tree like structure of our app, we can see the props passed to each component and the state living in each component.

_Input fields_

In a typical web application, what we’re used to doing is to grab the value in the input field when a user fills it in and clicks submit. However, in React, we have two ways in which we could handle input fields in forms:

* Controlled Component
  * The controlled way is when we bind the value of the input field to the state of that component
  * So when the user types in the value, the state updates and then changes the value of the input field (counterintuitive but it is like that and not the other way around)
  * We can see the state change in real time as the user types in the React developer tool
  * This is the way we’re going to be following in this course and is how the React docs typically recommend that we deal with forms
  * This is called a controlled component because React is controlling the value of the specific input field

* Uncontrolled Component
  * The uncontrolled way is a little more traditional, where the user fills the input field
  * and the state doesn’t change till he presses submit (or a similar event)

_Idea of Encapsulation_

This idea is such that the form we’re working with is a component which has child components for individual input fields.

* **From -> component, Input -> child controlled components**
* The input field components have their values bound to a specific property on their state
* As the value of this state updates, the state of the parent form component remains the same (sees no change)
* The parent component passes a function (like onSubmit handler) to these controlled components and the value of the parent's state updates only when this function is invoked
  * and the parent's state has values which are the result of passing the child components state through that function
  * this is a little hard to understand without context, but I’m on the right page So we can encapsulate the complexity of a specific state in a child component and pass in a function which helps its parent grab the value at a certain event invocation.

# Dynamic Rendering & Query Parameters

_Dynamic Rendering_

This seems to be very natural in React. We know that state changes are reflected in the view immediately (obviously when there is a change). So in the render method of a component—if we return certain a component/html element conditionally, based on the value of a property of the state, the element/component will be rendered dynamically based on whether that property of the state has a value or not. The same conditional rendering can be used to make elements/components disappear, replace each other, show up dynamically.

In our example project, we use this for the following:

* make the PlayerInput disappear
* Get the PlayerPreview to show up
* Get the Battle results link to show up

_Query Params_

The `to` prop of the `Link` component of React Router accepts url path strings or an object with props:

* pathname: which takes a string for the link’s path
* search: takes a string beginning with ‘?’ for query params followed by the query param name value string

React Router’s Route component passes a few props to the component it’s linked with. One of the prop is match which is an object with a property `url` which contains the current url’s path. The `to` value of a `Link` that routes to a sub-path of the current url should be composed of the `this.props.match.url` property, so that the path can be changed later without affecting the link.

# Axios, Promises and the Github Api


Promises, is a helpful JS library (not a part of js) that helps us write easy to digest async code.

If a certain function returns a `promise` instead of a value, the function invocation needs to be chained with a method `.then` which takes a function as its argument; this function is given the `data` that the promise ultimately returns as an argument and returns desired values that can be derived from that `data`.

The axios library is a promise based http client. We use its method `.get` to request the GitHub api for data and chain it with `.then` to return the data in the format desired. Axios also has a useful method .all that returns a promise which is an aggregation of an array of promises which it takes as an argument.

Any function that returns an invocation of `axios.get` (chained with a `.then` method) is returning a promise and when that function is invoked it needs to be chained with a `.then` invocation to be able to receive the value axios intended to return.

The function composition used to interact with the GitHub api and finally expose a single simple method in api object is a great way to compose functions. Get inspired for your own api objects you compose in the future.

# Composition vs props.children

## props.children in React

A very common practice when you're dealing with elements (whether React or HTML) is to need access to the specific data between the opening and closing elements. For example, let's look at a simple paragraph element.

```
<p>What even is a jQuery?</p>
```

If we were implementing the <p> tag ourself, we would need to somehow gain access to "What even is a jQuery?" or whatever is between the opening and closing paragraph tags. Let's look at a React component which is similar.

```
<Clock>
  12:49 AM
</Clock>
```

Now with the implementation of our Clock component, we'll need somehow to access 12:49 AM or whatever is between the opening and closing element in order to update it. React gives us an easy way to do this and that is via this.props.children. In this case this.props.children will evaluate to 12:49 AM.

That's great, but what if our component is a little more complex?

```
<Clock>
  <Time />
  <Period />
</Clock>
```

Now admittedly this is a bit of a weird implementation but it'll work. Now, as you might have guessed, `this.props.children` is an array of components rather than just a single component, since there are multiple components nested.

So again, `props.children` in a component is just whatever is between the <Opening> and closing </Opening> blocks of a component.

This picture simply explains how this is useful to us while creating our components in JSX. So components that have an opening and closing tag—include props.children in the ui they return to keep a section of their ui dynamic. So while creating the component, we can pass in any relevant ui as its child.

```
function FancyBorder(props) {
  return (
    <div className={'FancyBorder FancyBorder-' + props.color}>
      {props.children}
    </div>
  );
}
```

# Building a Highly Reusable React Component

A large benefit of React is creating and consuming highly reusable components. If you think about strategies for creating reusable components, a very important aspect is through props. You want a component to be able to work for more than just your very specific use case. For example, if we were creating a reusable <Loading /> component, we would want the user to be able to specify certain properties that are specific to their application. For example, you'd want the user to be able to specify their own styles or specify what the actual loading text will be. But what if some users don't want to specify their own specific style or loading text but instead want to use some default text? This is where `defaultProps` comes into play. `defaultProps` allows you to, as you guessed, specify what the default props will be in a component if those specific props aren't specified when the component is invoked.

```
class Loading extends React.Component {
  render () {
    ...
  }
}
Loading.defaultProps = {
  text: 'loading',
  styles: {color: 'red'}
}
```

Now if someone uses our Loading component like this

```
<Loading />
```

without specifying a text or styles property, `this.props.text` will default to 'loading' and `this.props.styles` will default to {color: 'red'}.

but if our component is used like this

```
<Loading text='One second' styles={{color: 'green'}} />
```

Then `this.props.text` will be 'One second' and `this.props.color` will be 'green'.