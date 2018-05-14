* [Properties of React](#properties-of-react)
* [Overview](#overview)
* [Dataflow with props](#dataflow-with-props)
* [Rendering Pure Functions](#rendering-pure-functions)
* [Stateless Functional Components](#stateless-functional-components)
* [PropTypes](#proptypes)
* [React API](#react-api)
* [JSX](#jsx)
* [State](#state)
* [Lifecycle Events](#lifecycle-events)
* [Events](#events)
* [Forms](#forms)
* [Styles of writing components](#styles-of-writing-components)
* [Component Composition](#component-composition)
* [Design and Patterns for Scaling React Components](#design-and-patterns-for-scaling-react-components)
* [Learning Resources](#learning-resources)
* [References](#references)

***

# Properties of React

## Composition
* Everything in the react DOM is a component
* Components are analogous to a container that wrap a bunch of functionality within themselves, much like functions do
* Components can be used to compose other components much like functional composition
* Well defined components can be used between different projects (hence the advent of component libraries)

## Declarative
* A declarative solution/program abstracts the implementation/control flow handled by an imperative program with the help of functions.
* Hence while writing a declarative solution one focusses on the WHAT rather than the HOW of the problem and uses the api that abstracts the how to do so.
* React is declarative with everything except with changing the state of a component which anyways results in it being re-rendered

## Unidirectional Dataflow
* In react the state is stored in a component as opposed to the DOM (which is how it is with JQuery)
* Hence the state is explicitly changed and that causes the DOM to re-render
* The data flows from the state to the DOM and not the other way around
* Also parent components pass data to children components with the help of props (not sure if this should come here but this is true)

## Explicit Mutations
* Changing the state has to be done explicitly in React
* Since changing the state of a component with this.setState renders it to the DOM
there is no need of adding event listeners or dirty checking

## Just JavaScript
* React takes advantage of the JavaScript programming language’s functionality, api and capabilities (also functional style)

## Overview

React relies on a component based architecture in which the app is a component made up of components. Each component can be thought of as a collection of HTML, CSS, JS and some internal data specific to that component.

The way parent/child component relationship works is that the state of a component lives in its parent and has to be passed to the child with an attribute (called props/properties). This makes managing data simple because we know exactly where our data lives and we shouldn’t manipulate it elsewhere.

A React Component may be composed of the following:

* Internal data
* UI
* Lifecycle event

Every component is supposed to have a render method. The reason is that the render method returns the template for that component and it is necessary for a component to have a ui.

We need to tell ReactDOM to which element the components should be rendered to. You usually have to use ReactDOM.render only once in your applications because rendering the most parent element will render all the children as well.

JSX is converted to React.createElement methods which describes what you see on the screen (notice only describes, doesn’t mean that it is what we see). React.createElement returns an object representation of the DOM node. It is also called virtual DOM node.

React interprets JSX and transforms it into lightweight javascript objects which are used to create a virtual DOM. Changes in the virtual dom are tracked on only the necessary updates are rendered to the DOM.

`React.createElement` takes 3 arguments:

* element type: `div`, `span`, `component`
* properties object
* children (multiple) When React encounters a component in any of the above arguments, it replaces that with what the components React.createElement returns. Hence when rendering the most parent component using ReactDOM, the entire virtual DOM is created.

This invocation of React.createElement to create a virtual DOM node only happens while using ReactDOM.render and while changing state using setState.

The process looks something like this,

Signal to notify our app some data has changed -> re-render virtual dom -> diff previous virtual dom with new virtual dom -> only update real dom with necessary changes. This gives react performance ups.

## Dataflow with props

We already know that props are the primary way to pass data into a component (when it is created a.k.a. invoked within a parent component or the ReactDOM.render method). In this lesson we got hands on practice with passing props like username, name and img url to a component from its creation in the ReactDOM.render method and its invocation in a parent component. We also replaced multiple props in a parent component with a single property which takes a javascript object.

In JSX a javascript expression can be written within single curly braces {javascript goes here}. The primary way to build list uis in React is to simply pass in an array or other iterator and use javascript’s functionality of map and filter, et cetera.

When rendering list items in jsx (`<li> {something} </li>`), React gives us a warning saying that we should add a unique key prop value pair to each list item. This allows React to keep track of changes in the list and reflect them on the ui in an efficient manner. Particularly for items that have been added or removed from the list. The value of the key prop should be a unique identifier for that item in the list (be careful using the index argument in filter and maps callback function, since the index for each item keep changing depending on the number of items in the iterative).

## Rendering Pure Functions

### Nested components and props

Props are to components what arguments are to functions. Props are the way in which a parent components passes data to its child component. When specifying a component in JSX (invoking a component), a property value can be passed in the component in a way that looks similar to an `attribute=“value”` pair in HTML tags.

### Building UIs with pure functions and function compositions in React

In react, components can be thought of as pure functions, often composed with other pure functions. In a pure function, we pass arguments and get a value in return.

In react, components are like pure functions that take arguments and return a UI view. A neat expression to summarise this would be `f(d) = V`. (where d is data and V is the view).

Composing function with helper functions is good practice to modularise code and similarly the same goes for react components. So much so, that React recently introduced stateless functional components which allow us to define components as normal JS functions that return JSX dom, these functions take the props as their argument (unlike the traditional component class with a render method).

Tyler goes on to say that learning React the right way is like an introduction to the world of functional programming where composing pure functions is the go to way to do something. Hence we should treat the props passed to a component as immutable.

React components can easily be composed of other components. What this means is that the JSX that is rendered by a component could be invoking other components while passing the prop types it need as property attributes.

## Stateless Functional Components

While using React, we’re gonna have a lot of components that only have a render method and optionally take in some props (they have no other method or state). These components can be defined as pure functions instead, removing the unnecessary component class abstraction.

**It is a great idea to separate container components from presentational components in React.**

Stateless functional components will aid us in doing so. It is a good idea to use these because this is a good way to separate container and presentational components. The functional component takes `props` as its first argument.

Create a stateless functional component whenever we feel that the components `render` method is getting long enough to not understand at a glance.

Stateless functional components should not be called functional components because in future, React will have functional components to which we can add state.

Private Components: If a components render method is getting long, we can compose it out of multiple stateless functional components. If such a component is composing a container component and is present in the same module from which only the container component is being exported, it is called a private component (like private functions).

Another advantage of using stateless functional components is that the chances of calling the container component’s methods in a wrong context reduce heavily, because of the absence of references to `this`.

## PropTypes

PropTypes is a way to do type checking on props in React. It has recently been separated from React to its own library.

PropTypes allow us to declare the type of each prop being passed to a component. Then, if the prop passed isn’t of the declared type, we get a warning in the console.

PropTypes can be string, func, bool, object (of a particular shape with each properties type specified), et cetera.

# React API

## Top-Level API

* [Reference](https://reactjs.org/docs/react-api.html)
  * Components (`React.Component`, `React.PureComponent`)
  * Creating React Elements (`createElement()`, `createFactory()`)
  * Transforming Elements
  * Fragments

## [Refs](https://reactjs.org/docs/refs-and-the-dom.html)
  * Provide a way to access DOM nodes or React elements created in the `render()` method.
  * Their use is generally discouraged except in a few situations. Avoid using refs for anything that can be done declaratively.

# JSX

## Reference

* [JSX in depth](https://reactjs.org/docs/jsx-in-depth.html)

# State

* Properties are immutable in the current component; only the parent can pass down new properties.
* State is a mutable data store of components that is self-contained within the component. States are defined in the component itself, whereas properties as passed down from parent components. You can only change the value of a property from the parent, not the component. Properties determine the view upon creation, and then they remain static. The state, on the other hand, is set and updated by the object/component.
* Think of properties and states as inputs for a function that produces different outputs: views. 
* Only set state (`this.state = ...` inside the class constructor). To set update it, use `setState`.
* `setState` triggers a re-render of the component.

![Props vs. State](https://github.com/paulghaddad/dotfiles/blob/master/images/react-props-and-state.png)

## Reference
* [React.Component.state](https://reactjs.org/docs/react-component.html#state)
* [React.Component.setState](https://reactjs.org/docs/react-component.html#setstate)

# Lifecycle Events
* Types: Mounting events; updating events; unmounting events; error conditions
  * Mounting events: often used to integrate React with the outside world: other frameworks, libraries or data stores.
  * Updating events: Associated with updating components.
  * Unmounting events: Associated with detaching or removing an element from the DOM.
  * Error events: Associated with handling errors.
* Common use cases:
  * `componentDidMount`: fetching data from an API, is to set initial state in the constructor (like an empty array) and then to fetch the data in `componentDidMount`.
  * `componentDidMount`: Setting default props using `Component.defaultProps object.`
  * `componentDidMount`:  Set up or remove any listeners or web-sockets (like a firebase ref listener) - start listener within `componentDidMount` and stop listener in `componentWillUnmount`
* Use `shouldComponentUpdate()` to optimize rendering.
* Use `componentWillReceiveProps()` to perform a state change with new properties. Allows us to add another condition which should return true for react to re-render that component (and obviously its children).

![React Lifecycle](https://github.com/paulghaddad/dotfiles/blob/master/images/react_lifecycle.png)

## Reference
* [The Component Lifecycle](https://reactjs.org/docs/react-component.html#the-component-lifecycle)
* [constructor](https://reactjs.org/docs/react-component.html#constructor)
* [componentWillMount()](https://reactjs.org/docs/react-component.html#componentwillmount)
* [componentDidMount()](https://reactjs.org/docs/react-component.html#componentdidmount)
* [componentWillReceiveProps()](https://reactjs.org/docs/react-component.html#componentwillreceiveprops)
* [shouldComponentUpdate](https://reactjs.org/docs/react-component.html#shouldcomponentupdate)
* [componentWillUpdate](https://reactjs.org/docs/react-component.html#componentwillupdate)
* [componentDidUpdate](https://reactjs.org/docs/react-component.html#componentdidupdate)
* [componentWillUnmount](https://reactjs.org/docs/react-component.html#componentwillunmount)
* [componentDidCatch](https://reactjs.org/docs/react-component.html#componentdidcatch)

# Events
* There are three phases when an event occurs in the browser:
  * Capture phase: from the window down to the target element.
  * Target phase: on the target element.
  * Bubble phase: from the target to the window.
* By default, events in React are registered on the bubble phase. To register an event on the capture phase append `Capture` to an event name, such as `OnMouseOverCapture`.

![Event Phases in React](https://github.com/paulghaddad/dotfiles/blob/master/images/event_phases.png)

* React keeps track of events attached to higher elements and target elements in a mapping, allowing React to trace the target from the parent. All events are captured at the root (document). So if you have multiple elements with the same type of event, they are attached to one event and handled by React's internal mapping to the correct child (target element). If you need to get information about which target node the event originated, you can get that information from the event object: `event.target`.

![Event Capturing in React](https://github.com/paulghaddad/dotfiles/blob/master/images/event_capturing_in_react.png)

* Synthetic events have the same properties as most native browser events, such as `stopPropogation()`, `preventDefault()`, `target` and `currentTarget`. If you can't find a native property, use `event.nativeEvent`.
* See the [SyntheticEvent reference](https://reactjs.org/docs/events.html#overview) for a list of attributes and methods of `SyntheticEvent`. They include:
  * `currentTarget`
  * `target`
  * `nativeEvent`
  * `preventDefault()`
  * `isDefaultPrevented()`
  * `stopPropagation`
  * `isPropagationStopped`
  * `type`
  * `persist()`
  * `isPersistent`
* If you need to use events that React doesn't support natively, simply add an event listener to window in `componentDidMount` and remove it in `componentWillUnmount`. See [this example](https://github.com/azat-co/react-quickly/blob/master/ch06/radio/jsx/radio.jsx).



## Reference
* [Handling Event](https://reactjs.org/docs/handling-events.html) - Also discusses properly binding `this`.
* [SyntheticEvent](https://reactjs.org/docs/events.html)

# Forms

* The recommended way to implement forms is through controlled components.
  * The controlled way is when we bind the value of the input field to the state of that component
  * So when the user types in the value, the state updates and then changes the value of the input field (counterintuitive but it is like that and not the other way around)
  * We can see the state change in real time as the user types in the React developer tool
  * This is the way we’re going to be following in this course and is how the React docs typically recommend that we deal with forms
  * This is called a controlled component because React is controlling the value of the specific input field
* React `<form>` elements support three events: `onChange`, `onInput` and `onSubmit`. It is preferred to use `onChange` instead of `onInput`.
* You can have events on the form element as well as individual elements within the form.
* There are four special elements in React that have mutable properties, known as `interactive properties`.
  * `<input>`
  * `<textarea>`
  * `<select>`
  * `<option>`
* Each of these four special elements have the following mutable properties: `value`, `checked` and `selected`. You can read these properties from events and update the state.
* An alternative to controlled components is uncontrolled components. But their use is discouraged.
  * The uncontrolled way is a little more traditional, where the user fills the input field
  * and the state doesn’t change till he presses submit (or a similar event)
* Idea of Encapsulation: This idea is such that the form we’re working with is a component which has child components for individual input fields.
  * **From -> component, Input -> child controlled components**
  * The input field components have their values bound to a specific property on their state
  * As the value of this state updates, the state of the parent form component remains the same (sees no change)
  * The parent component passes a function (like onSubmit handler) to these controlled components and the value of the parent's state updates only when this function is invoked
    * and the parent's state has values which are the result of passing the child components state through that function
    * this is a little hard to understand without context, but I’m on the right page So we can encapsulate the complexity of a specific state in a child component and pass in a function which helps its parent grab the value at a certain event invocation.


## Reference
* [Forms](https://reactjs.org/docs/forms.html)
* [Uncontrolled Components](https://reactjs.org/docs/uncontrolled-components.html)

# Styles of writing components

* Basic functional/stateless component
  * Has no states or components or any other React lifecycle events/methods. The purpose is just to render the view.
  * [React documentation](https://reactjs.org/docs/components-and-props.html#functional-and-class-components)
  * [Example](https://github.com/paulghaddad/React-I-Demo/tree/master/src/ex1)
* [Basic class component](https://github.com/paulghaddad/React-I-Demo/tree/master/src/ex2)
* [Class component with state](https://github.com/paulghaddad/React-I-Demo/tree/master/src/ex3)
* [Class component updating state](https://github.com/paulghaddad/React-I-Demo/tree/master/src/ex4)
* [Class component iterating over state](https://github.com/paulghaddad/React-I-Demo/tree/master/src/ex5)
* [Parent and child components](https://github.com/paulghaddad/React-I-Demo/tree/master/src/ex6)

# Design and Patterns for Scaling React Components


## Communication between two components

* If two child components need to communicate with each other, use the parent as a smart component, storing state and handling events. See [this example](https://github.com/azat-co/react-quickly/blob/master/ch06/onclick-parent/jsx/content.jsx) from _React Quickly_.
* Rule of thumb for event-handling logic. If you need interaction between two child components, put it in the parent or wrapper component. If the event concerns only the child components, there's no need to pollute the components higher up the parent chain with event-handling methods.

## defaultProps

* Defined as a property on the component class itself, to set the default props for the class.
* The key benefit is that if a property is missing, a default value is rendered.
* If you use a single property value most of the time for a component, but still want to provide a way to modify this value, `defaultProps` is a good design option.
* [API Reference](https://reactjs.org/docs/react-component.html#defaultprops)

## propTypes

* `propTypes` type checks prop values.
* [API Reference](https://reactjs.org/docs/typechecking-with-proptypes.html#proptypes)

## Children

* Allows you to create pass-through components.
* Can be an array if there's more than one child.
* React has helpers for working with children: `React.Children.count`; `React.Children.map()`; `React.Children.forEach()`; `React.Children.toArray()`.
* [React.Children API Reference](https://reactjs.org/docs/react-api.html#reactchildren)
* [API reference for rendering children in JSX](https://reactjs.org/docs/jsx-in-depth.html#children-in-jsx)

## Higher-Order Components

* A higher-order component lets you enhance a component with additional logic. You can think of this pattern as components inheriting functionality when used with HOCs.
* HOCs are React component classes that render the original classes while adding extra functionality along the way.
* Use the `displayName` property to distinguish child components from their parent: [reference](https://reactjs.org/docs/higher-order-components.html#convention-wrap-the-display-name-for-easy-debugging)
* [Reference](https://reactjs.org/docs/higher-order-components.html)

![Higher Order Components](https://github.com/paulghaddad/dotfiles/blob/master/images/react_hoc.png)

## Presentational vs. Container Components

* Generally speaking, it is easier to work with code when you split your components into two types: presentational and container components.
* Presentational components typically only add structure to DOM and styling. They take properties but often don't have their own states. Most of the time they can be functional components. They often use `this.props.children` when they act as wrappers to style child components.
* Container components are often generated by HOCs to inject data sources and they have states.
* In general, use presentational components containing only other presentational components. Container components contain either other container components or presentational ones.
* The best practice is to start with components that solve your needs. If you begin to see repeating patterns or properties that you're passing over multiple layers of nested components but aren't using in the interim components, introduce a container component or two.

## Component Composition

* Use containment, a form of composition, to dynamically render children elements, even if you don't know them ahead of time. [Reference](https://reactjs.org/docs/composition-vs-inheritance.html#containment)

# Learning Resources

* [Lambda School React Intro Video](https://www.youtube.com/watch?v=Ty9DTVIaATY)

# References

* [Glossary of terms](https://reactjs.org/docs/glossary.html)
* [React Tutorial](https://reactjs.org/docs/hello-world.html)
* [Reconciliation](https://reactjs.org/docs/reconciliation.html)
* [Component-Based Architecture](https://en.wikipedia.org/wiki/Component-based_software_engineering)
* [Dive into the React Reconciliation Algorithm](https://reactjs.org/docs/reconciliation.html)
* [React Quickly Project Repo](https://github.com/azat-co/react-quickly)
* [React Elements vs. React Components](https://tylermcginnis.com/react-elements-vs-react-components/)
* [Create React App Notes](https://github.com/facebook/create-react-app/blob/master/packages/react-scripts/template/README.md)
* [React Components, Elements and Instances](https://reactjs.org/blog/2015/12/18/react-components-elements-and-instances.html)

