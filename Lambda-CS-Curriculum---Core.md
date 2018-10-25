[Full Stack Web Development Curriculum](https://learn.lambdaschool.com/syllabus/cs-fsw)

# Core
* [Introduction to User Interface and Git](#introduction-to-user-interface-and-git)
* [Advanced CSS](#advanced-css)
* [JavaScript Fundamentals](#javascript-fundamentals)
* [Applied JavaScript](#applied-javascript)
* [User Interface Project](#project-week-user-interface)
* [React](#react)
* [Intermediate React](#intermediate-react)
* [Single Page Applications](#single-page-applications)
* [Redux](#redux)
* [Project Week: Front End](#project-week-front-end)
* [Building RESTful Web APIs with Express and Node.js](#building-restful-web-apis-with-express-and-nodejs)
* [Adding Data Persistence to Web APIs](#adding-data-persistence-to-web-apis)
* [Authentication](#authentication)
* [Testing](#testing)
* [Project Week - Back End](#project-week-back-end)

# Computer Science

* [Intro to Python/OOP](#intro-to-pythonoop)
* [Algorithms and Data Structures](#algorithms-and-data-structures)
* [Graphs](#graphs)
* [Intro to Django](#intro-to-django)
* [Project Week: LambdaMUD](#project-week-lambdamud)
* [Intro to C](#intro-to-c)
* [Hash Tables/Theory of Computation](#hash-tablestheory-of-computation)
* [Computer Architecture](#computer-architecture)
* [Web Server](#web-server)

***


## Introduction to User Interface and Git

### User Interface I

* describe and use semantic HTML tags to markup content
* demonstrate the use of CSS selectors to style markup
* demonstrate CSS specificity and inheritance to create and update styles

Projects:

* [UI I: Project I - Sweet Eats Bakery Markup](https://codepen.io/lambdaschool/pen/vaKejB)
* [UI I: Project 2 - Sweet Eats Bakery Style](https://codepen.io/lambdaschool/pen/vaXWWG/?editors=0100)

### User Interface II

* identify and use all properties in the box model
* use CSS display properties to build user interface
* implement a CSS reset and understand why it’s important for cross browser development

Projects:

* [User Interface Project: Great Idea Web Page](https://github.com/LambdaSchool/User-Interface)

### User Interface III

* describe and understand that flexbox is a module
* demonstrate understanding of flex container properties in flex box
* demonstrate understanding of flex item properties in flexbox

Project:

* [User Interface Project: Services Page](https://github.com/LambdaSchool/UI-II-Flexbox)

### Git for Web Development

* explain why we use the command line interface (CLI), and demonstrate use of basic CLI commands.
* sufficiently explain what version control and Git are, and why as software engineers we use them.
* demonstrate an ability to fork and clone a repo.
* understand branching, and be able to create a branch locally.
* explain and properly utilize the git commands: status, add, commit, and push
* submit a Pull Request.

Project:
* [Lambda Hello](https://github.com/LambdaSchool/Lambda-Hello)

### Sprint Challenge: User Interface and Responsive Web Sprint Challenge

This challenge will cover all of the objectives from the sprint. You will be creating a fully responsive website from several design files. Each design file comes with a set width. Those widths will be used by you to compare your work against the design.

[Sprint Challenge: User-Interface](https://github.com/paulghaddad/Sprint-Challenge--User-Interface)

***

## Advanced CSS

### Responsive Design I

* describe the differences in fixed, fluid, adaptive, and responsive layouts.
* demonstrate knowledge of media queries by correctly implementing them in a project.
* craft pixel perfect designs that are also fully responsive

Project: [Responsive Web Design Project 1](https://github.com/paulghaddad/responsive-web-design-I)

### Responsive Design II

* describe why responsive design impacts accessibility
* describe and use responsive units to create a fully responsive website
* build a percent based layout

Project: [Responsive Web Design Project 2](https://github.com/paulghaddad/Responsive-Web-Design-II)

### Preprocessing I

* install Node, Yarn, LESS, and less-watch-compiler
* implement variables, mixins, nesting, nested at-rules, and operations in LESS.

Project: [Preprocessing I: Digital Resume](https://github.com/paulghaddad/Preprocessing-I)

### Preprocessing II

* create mixins, functions, escaping, namespaces as well as understand scope.
* create a master LESS file and use importing to create a project.

### Sprint Challenge

Advanced CSS Sprint Challenge


***


## JavaScript Fundamentals

### JavaScript I

* use let, const, var and demonstrate their differences.
* create and use object literals as well as describe object properties and methods
* create and use arrays as well as array properties and array methods
* describe and demonstrate the differences between function scope and block scope

Project: [JavaScript-I](https://github.com/paulghaddad/JavaScript-I-1)

### JavaScript II

* describe what closure is, how closure is created in a program and why it is important to have different types of scope
* demonstrate the proper use a of a callback function by passing a function to another function as a parameter
* demonstrate ability to use .map .reduce .filter and describe their use cases

Project: [JavaScript-II](https://github.com/paulghaddad/JavaScript-II-1)

### JavaScript III

* explain the four principles of the ‘this’ keyword and demonstrate each explanation with an example of their uses
* describe, and use prototypes, constructor functions the new keyword, and pseudo-classical inheritance to build a small object based video game

Project: [JavaScript-III](https://github.com/paulghaddad/JavaScript-III)

### JavaScript IV

* describe and demonstrate how class syntax works.
* convert a pseudo classically instantiated program into class syntax

Project: [JavaScript IV](https://github.com/paulghaddad/JavaScript-IV)

### Sprint Challenge

JavaScript Foundations Sprint Challenge

There are four short answer questions. And a challenge including some of the problems the students worked on throughout the week.

[Project](https://github.com/paulghaddad/Sprint-Challenge--JavaScript)

***

## Applied JavaScript

### DOM I

* Explain what the DOM is, and how it relates to an html page
* Use DOM selectors to select elements on a page, and describe the differences in the behavior of each.
* Use different properties and methods to manipulate a selected element.

Project: [DOM I](https://github.com/paulghaddad/DOM-I)

### DOM II

* Explain what events are in the browser window, and how event listeners can listen for those events.
* add event listeners and event handlers to elements.
* recognize event propagation and the method used to prevent it.

Project: [DOM-II](https://github.com/paulghaddad/DOM-II)

### Components I

* describe what a component is and identify the three parts of a component
* build a class that creates multiple elements
* use a component to update a styled HTML element on the DOM

Project: [Newsfeed](https://github.com/paulghaddad/Newsfeed-Components)

### Components II

* create custom data attributes with HTML and utilize them in CSS and JavaScript
* utilize multiple Classes to build a component
* use arrow function syntax in classes as well as explain the `this` keyword in class syntax

Project: [Components - Tab Creation](https://github.com/paulghaddad/Tabs-Components)

### Sprint Challenge

[Applied JavaScript Challenge](https://github.com/paulghaddad/Sprint-Challenge-Applied-Javascript)

This challenge covers DOM I, DOM II, Components I, Components II.


***


## Project Week: User Interface

* Build a website from scratch using assets, content, and instructions.

### Sprint Challenge

UI Project Week

* Time to put the last 4 weeks of training to task. This week students will build a multi page website using skills from User Interface and Responsive Design, Web Tools and Frameworks, JavaScript, and Applied Javascript sprints.

[Project](https://github.com/paulghaddad/User-Interface-Project-Week)


***

## React

### Functional Components I

* describe ReactJS and the problems that it tries to solve
* use an html file set up a react environment and mount an application to a target DOM element using React and ReactDOM.render
* use JSX to mount a DOM element and display that element in a web browser
* explain how components work, and implement a functional component to render a piece of UI to the screen

Project: [React-UI-Components](https://github.com/paulghaddad/React-UI-Components)

### Functional Components II

* describe props and state and how data flows in a react application
* use props to dynamically pass data to a React Component making it reusable in different contexts
* demonstrate the ability to implement nested functional components

### Class Components I

* explain class components, and use a class component to render some state data to the DOM
* iterate over a list of of data and generate an array of React Components
* share data between components using state and props
* respond to events triggered by user interaction and handle user input via forms in React

Projects:
* [React Todo](https://github.com/paulghaddad/React-Todo)
* [React-Sorting-Hat](https://github.com/paulghaddad/React-Sorting-Hat)

### Class Components II

* create, read and update a component’s state object
* describe the rules of the setState function and demonstrate two ways to properly use it
* implement reusable and nested class components

Projects:

* [Todo-React](https://github.com/paulghaddad/React-Todo)
* [React-Sorting-Hat](https://github.com/LambdaSchool/React-Sorting-Hat)

### Sprint Challenge

React Wars

This project will have you consuming a list of data from a server that we’re pulling in. The idea is to build out the proper components in order to get this list of data rendered to the screen using ReactJS and styling your app to be presentable.

[Project](https://github.com/LambdaSchool/Sprint-Challenge-React-Wars)


***

## Intermediate React

### React Tooling

* demonstrate the the ability to use create-react-app to boilerplate a react application
* describe and be able to use PropTypes to ‘type check’ specific data being passed down to a child component

Project: [React Insta Clone](https://github.com/paulghaddad/React-Insta-Clone)

### The React Lifecycle

* describe the three phases of the React Component Lifecycle
* properly explain what the `constructor` and `render` methods do and what their place is in the React Component Lifecycle
* use the `componentDidMount` function to set a component’s state post render

### React Composition Patterns

* be able to explain and implement a React Higher Order Component to conditionally render protected content to the screen
* explain why state driven views and components are useful patterns for scalability and reuse and how React enables those patterns

### CSS in JS

* understand how to style React components using CSS as well as Reactstrap
* use styled-components to add functional styles to their React Components


***

## Single Page Applications

### React Router I

* explain the difference between client-side routing and server-side routing
* add React Router to an application and set up basic routing
* describe the `Route` component and set up routes within a React Application
* create dynamic routes using URL parameters and the `match` object
* use the `Link component to navigate between routes

Projects:

* [React Router Basic Nav](https://github.com/paulghaddad/React-Router-Basic-Nav)
* [React-Router-Movies](https://github.com/paulghaddad/React-Router-Movies)
* [React-Router-Apple-Nav STRETCH ASSIGNMENT](https://github.com/paulghaddad/React-Router-Apple-Nav)

### React Router II

* pass data to components rendered by React Router via the render prop
* add nested routes to an application and display sub-nav views
* use the built in `history` object to programmatically navigate to other routes
* explain the difference between `Link` and `NavLink` and when to use which to navigate declaratively between routes

Projects:

* [React-Router-Movies](https://github.com/paulghaddad/React-Router-Movies)
* [React-Router-Apple-Nav STRETCH ASSIGNMENT](https://github.com/paulghaddad/React-Router-Apple-Nav)

### HTTP / AJAX I

* describe promises and demonstrate the use of the `.then` and `.catch` methods
* explain what AJAX stands for, it’s benefits and how to make AJAX requests from a React Application
* explain what HTTP is and the methods used to perform CRUD operations
* make GET requests to an external API using axios

Projects:

* [HTTP-AJAX](https://github.com/paulghaddad/HTTP-AJAX)
* [HTTP Movies - Stretch Assignment](https://github.com/paulghaddad/HTTP-Movies-Stretch-Assignment)

### HTTP / AJAX II

* make POST requests to an external API using axios
* make DELETE requests to an external API using axios
* make PUT requests to an external API using axios

Projects:

* [HTTP-AJAX](https://github.com/paulghaddad/HTTP-AJAX)
* [HTTP Movies - Stretch Assignment](https://github.com/paulghaddad/HTTP-Movies-Stretch-Assignment)

### Sprint Challenge

React (SPA) Smurfs
Students will build out a CRUD application consuming an API that Creates Reads Updates and Deletes Smurfs

[Project](https://github.com/paulghaddad/Sprint-Challenge-React-Smurfs)

***

## Redux

### Redux Fundamentals I

* create a Redux Store and connect it to a React application
* write Actions and Action Creators to describe state changes
* write Reducers to respond to actions and update state

Projects:

* [Redux Counter - Starter Assignment](https://github.com/paulghaddad/Redux-Counter)
* [Redux Todo](https://github.com/paulghaddad/Redux-Todo)

### Redux Fundamentals II

* demonstrate the proper use of `Object.assign()`, `Array.concat()`, `Array.map()` & `Array.filter()`
* explain what Redux is and the problem it solves

### Async Redux - Redux Thunk

add Redux Middleware to a Redux Store
effectively use `redux-thunk applyMiddleware` and asynchronous action creators to consume data from external API’s
describe the Finite State Machine pattern and it’s relationship to building Redux applications

Projects:

* [Redux-Swapi](https://github.com/paulghaddad/Redux-Swapi)
* [Redux-Friends](https://github.com/paulghaddad/Redux-Friends)

### Sprint Challenge

Redux Smurfs
This challenge will have you interfacing with a list of Smurf Data. Your challenge is to build a CRUD application that consumes this Smurf Village using ReactJS and Redux.

[Project](https://github.com/paulghaddad/Sprint-Challenge-Redux-Smurfs)

***

## Project Week: Front End

[Front End Project Week: Lambda Notes](https://github.com/paulghaddad/front-end-project-week)

This is a week long sprint challenge where students will take a design document and some mock-ups to create a Note taking app using ReactJS

***

## Building RESTful Web APIs with Express and Node.js

### Introduction to Node.js and Express

* explain what Node.js is and it’s core features.
* explain what Express is and it’s core features.
* explain the basics of the REST architectural style.
* create an API that can respond to GET requests.

Project: [Node I and II Lab](https://github.com/paulghaddad/Node-Express-Lab)

### Server-side Routing

explain how routing works in an express application.
use postman to manually test Web APIs.
read data from the query string, request body and route parameters.

Project: [Node I and II Lab](https://github.com/paulghaddad/Node-Express-Lab)

### Express Middleware

* explain what middleware is and the different types.
* write custom middleware.

Project: [Node Blog](https://github.com/paulghaddad/Node-Blog)

### Deployment and Good Practices

* write error handling middleware
* use Express Routers to organize Web API code.

Project: [Node Blog](https://github.com/paulghaddad/Node-Blog)

### Sprint Challenge

Building Web APIs Sprint Challenge
In this project you will use the acquired knowledge about REST, Express and Node.js to design and build an API to performs CRUD operations on projects and actions.

The data access layer is provided so you can concentrate on building the endpoints.

[Project](https://github.com/paulghaddad/Sprint-Challenge-Node-Express)

***

## Adding Data Persistence to Web APIs

### Introduction to Relational Databases and SQL

* explain what a Relational Database is and it’s core components.
* create databases and tables to store relational data.
* explain what SQL is and it’s advantages
* query data from a single table

Project: [SQL Lab](https://github.com/paulghaddad/sql-lab)

### Inserting and Modifying Data

* insert data into a relational database
* modify existing data inside a relational database.
* delete data from a relational database

Project: [DB-Zoos](https://github.com/paulghaddad/db-zoos)

### Querying Data, Migrations and Seeding

* add relationships between tables
* explain data normalization and normal forms

Project: [DB Recipe Book Lab](https://github.com/paulghaddad/db-recipe-book)

### Sprint Challenge

[Adding Data Persistence to Web APIs Sprint Challenge](https://github.com/paulghaddad/Sprint-Challenge-RDBMS)

***

## Authentication

### Introduction to Authentication

* explain what is authentication and provide guidelines for password security.
* hash passwords before saving them to the database.

Project: [Adding Authentication to an API using Sessions and Cookies](https://github.com/paulghaddad/auth-i)

### Using Sessions and Cookies

* use in-memory sessions to persist authentication information across requests
* implement logout using a sessions based API
* restrict access to resources, allowing access only for authenticated users

Project: [Adding Authentication to an API using Sessions and Cookies](https://github.com/paulghaddad/auth-i)

### Using JSON Web Tokens (JWT)

* explain the three different parts of a JSON web token.
* add authentication to an API using JSON Web Tokens (JWTs)

Project: [Authentication II](https://github.com/paulghaddad/auth-ii)

### Client Side Authentication

* handle a JSON web token produced by a web server within a client side application

### Sprint Challenge

[Project](https://github.com/paulghaddad/Sprint-Challenge-Authentication)

***

## Testing

### Introduction to Automated Testing

* explain what automated testing is and why it’s important.
* use Jest to test the expected behavior of a variety of JavaScript functions.
* test asynchronous code.

Project: [Testing Assignment](https://github.com/paulghaddad/Testing)

### Testing React Applications

* use Snapshot Testing to detect regressions.
* test React components.

Project: [React Testing](https://github.com/paulghaddad/React-Testing)

### Testing Web APIs

* test a simple Web API.

Project: [Server Testing](https://github.com/paulghaddad/Server-Testing)

***

## Project Week: Back End

### Backend Project - [Lambda Notes Backend](https://github.com/paulghaddad/back-end-project-week)


***


## Intro to Python/OOP

### Introduction to Python

* write code that demonstrates Python basics
* apply basic Python knowledge to a more complex project

Project: [Intro to Python](https://github.com/paulghaddad/Intro-Python)

### Python OOP

* understand and apply the concepts of object-oriented design using Python
* demonstrate an understanding of inheritance through appropriate method overriding and use of super()

Project: [Python OOP](https://github.com/paulghaddad/Python-OOP-Toy)

### Sprint Challenge

Intro to Python and Object-Oriented Programming

In this sprint challenge you will:

Implement the classic game of Breakout using the pygame library
Though some basic block and ball classes are provided, you will subclass these to add the necessary functionality for the game

[Project](https://github.com/paulghaddad/Sprint-Challenge--Intro-Python)

***

## Algorithms and Data Structures

### Algorithms

* define what runtime complexity is and enumerate the main big O runtime classifications
* identify when a problem is amenable to a recursive solution and utilize recursion in order to solve it
* approach a novel problem and come up with a workable first-pass solution.
* take an existing first-pass solution to a problem and improve upon it

Project: [Algorithms](https://github.com/paulghaddad/Algorithms)

### Data Structures

* enumerate how linked lists work as well as what some of their pros and cons are.
* enumerate how queues work as well as what some of their pros and cons are.
* enumerate how binary search trees work as well as what some of their pros and cons are.
* enumerate how heaps work as well as what some of their pros and cons are.

Project: [Data Structures](https://github.com/paulghaddad/Data-Structures)

### Sprint Challenge

Binary Search Tree Algorithms, Heapsort, and Complexity Analysis

In this sprint challenge, you will:

* Implement depth-first search on a binary search tree
* Implement breadth-first search on a binary search tree
* Implement heapsort
* Perform complexity analysis of the above operations
* Analyze the time complexity of a number of other algorithms

[Project](https://github.com/paulghaddad/Sprint-Challenge--Data-Structures-Algorithms)

***

## Graphs

### Graphs I

* describe what graphs are, describe their components, what they’re useful for, and can draw graphs of different types
* describe what breadth-first search (BFS) is and its uses, and can manually run a sample BFS

Project: [Graphs](https://github.com/paulghaddad/Graphs)

### Graphs II

* describe what connected components are on a graph and their uses, and can implement an algorithm for finding connected components
* describe a depth-first search and its uses, and can manually run a DFS on a graph

### Sprint Challenge

Route Packets over a Simulated Network

In this sprint challenge, you will:
* Write code to perform a breadth-first search over a graph
* Using the BFS, determine the shortest path between two “computers” on a “network” a s defined by a graph
* Allow the user to specify the source and destination hosts on the command line
* Display the shortest path between the hosts

[Project](https://github.com/paulghaddad/Sprint-Challenge--Graphs)


***


## Intro to Django

### Django basics and setup

* setup and use basic Python/Django development environment
* describe and use the Django migration system
* add a data model to Django
* add data to the database using a Python shell
* use a .env file to track SECRET_KEY and other variables
* set up and use the Django admin interface
* migrate models with new fields added
* subclass and specialize a model
* run SQL and ORM commands to investigate Django’s SQL database

Project: [Django back end](https://github.com/paulghaddad/Intro-Django)

### Building APIs

* set up the Django REST Framework and connect a model to an endpoint
* control which information is exposed based on the currently-logged-in user
* use token authorization to assign correct permissions to various users

### Sprint Challenge

Deploy Django App to Heroku
In this sprint challenge, you will:

Set up an account at Heroku, if you don’t already have one
Deploy your project app for the week to Heroku

[Project](https://github.com/paulghaddad/Sprint-Challenge--Django-I)


***


## Project Week: LambdaMUD

Project: [LambdaMUD](https://github.com/paulghaddad/LambdaMUD-Project)


***


## Intro to C

### Introduction To C

* describe and use header files, basic types, arrays, strings, flow control, and functions in C
* describe how a computer’s memory model works and how pointers relate to this memory model in C.
* utilize pointers appropriately in order to work with dynamic memory.
* use structs to create more complex composite types in C.

Project: [Intro to C](https://github.com/paulghaddad/Intro-to-C)

### Processes and System Calls

* describe how computers execute programs using the process abstraction
* describe what system calls are and why they are useful

Project: [Processes and System Calls](https://github.com/paulghaddad/Processes)

### Sprint Challenge

Write a Unix Program to Display a Directory Listing
In this sprint challenge, you will:

* Answer basic questions about operating systems.
* Write a C program that makes Unix system calls to read directory listings, then displays the results on the console.

[Project](https://github.com/paulghaddad/Sprint-Challenge--Intro-C-OS)


***

## Hash Tables/Theory of Computation

### Hash Tables

* implement a basic hash table.
* handle collisions and resizing in a hash table.

Project: [Hash Tables](https://github.com/paulghaddad/Hash-Tables)

### Theory of Computation

* describe Turing Machines, Lambda Calculus, and Boolean Algebra and how they apply to programming
* draw state machines and describe their notation, and be able to describe the function of any simple machine with a state machine.
* describe the uses of a regular expression is, construct them, and describe the difference between “greedy” and “non-greedy”/”lazy”

Project: [Theory of Computation](https://github.com/paulghaddad/Theory-Of-Computation)

### Sprint Challenge

Sprint Challenge: Hash Tables and Theory of Computation

Solve problems using hash tables, regular expressions and state machines.

[Project](https://github.com/paulghaddad/Sprint-Challenge--Hash-Theory)

***

## Computer Architecture

### Computer Architecture I

* describe the functional components of a CPU
* convert between and understand decimal, binary, and hexadecimal
* perform basic bitwise operations

Project: [LS-8 Emulator Multiply](https://github.com/paulghaddad/Computer-Architecture)

### Computer Architecture II

* describe the CPU stack and how it’s useful
* describe how interrupts work and why they’re useful
* describe how the CPU handles subroutines

Project: [LS-8 Stack, Subroutines, Interrupts](https://github.com/paulghaddad/Computer-Architecture)

### Sprint Challenge

Binary, Decimal, and Hex conversion, and Implementation of Conditional Jumps
For this sprint challenge, you will

* Convert a variety of number between binary, decimal, and hex
* Answer basic questions about computer architecture
* Extend the LS-8 Emulator to support conditional branching

[Project](https://github.com/paulghaddad/Sprint-Challenge--Computer-Architecture)


***


## Web Server

### Web Server I

* describe the purpose of networking protocols as well as describe some of the main protocols such as TCP and UDP
* describe what Unix sockets are and how to use them.
* properly format HTTP packets.

### Web Server II

* understand MIME types and determine them from file names
* describe and utilize a doubly-linked list
* implement an LRU cache

### Sprint Challenge

C Web Server Sprint Challenge

Since we’ve been working with web servers all week, naturally the sprint challenge for this week will be to implement a client! This client will be executable from the command line and will be able to make GET requests to an arbitrary URL. In other words, it will be a poor man’s cURL.

[Project](https://github.com/paulghaddad/Sprint-Challenge--C-Web-Server)