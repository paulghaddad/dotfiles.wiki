# JavaScript
* [Grammar and Types](#grammar-and-types)
* [Functions](#functions)
* [Loops](#loops)
* [Generators and Promises](#generators-and-promises)
* [Objects](#objects)
  * [Prototypes](#prototypes)
  * [Object Construction](#object-construction)
  * [Classes](#classes)
  * [Proxies](#proxies)
  * [Arrays](#arrays)
  * [Maps](#maps)
  * [Sets](#sets)
* [Code Modularization](#code-modularization)
* [Destructuring](#destructuring) 
* [Lambda School JavaScript Notes](https://github.com/paulghaddad/dotfiles/wiki/JavaScript#lambdacs-javascript-notes)

## Grammar and Types

* [Basic Syntax and Comments](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Grammar_and_types#Basics)

***

## Functions

* Callback functions (3.1.2)
* Functions as objects (3.2)
* Defining functions (3.3)
  * Function declarations (3.3.1)
  * Function expressions (3.3.1)
    * IIFEs
  * Function constructors (rarely used)
  * Generator functions
* Arguments and function parameters (3.4)
  * Supplying fewer or more arguments than the number of function arguments
  * Rest parameters (3.4.1)
  * Default parameters (3.4.2)
* Implicit function parameters (4.1)
  * The `arguments` parameter (4.1.1)
  * The `this` parameter (associated with function invocation / function context)
* Four rules for `this`:
  * Rule 1: New binding - invocation as a constructor
    * What happens when a constructor function is called:
      1. A new empty object is created.
      2. The object is passed to the constructor as the `this` parameter, and becomes the constructor function's function context.
      3. The newly constructed object is returned as the invocation's return value.
  * Rule 2: Explicit binding - Invocation with `apply` and `call`.
  * Rule 3: Implicit binding - Invocation as a method
    * `obj.foo()` -> `this` is the object the method is called on.
  * Rule 4: Default binding - Invocation as a function.
    * `foo()` -> `this` is `window` is non-strict mode, `undefined` in strict mode.
* Dealing with function context.
  * Arrow functions: They use the value of the `this` parameter at the time of their definition (they are lexically bound).
  * The `bind` method.

### Reference
  * [Defining Functions](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Functions#Defining_functions)
  * [Calling Functions](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Functions#Calling_functions)
  * [The Arguments Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Functions#Using_the_arguments_object)
  * [Function Parameters](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Functions#Function_parameters)
  * [Arrow functions](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Functions#Arrow_functions)
  * [this](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/this)
  * [#bind](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function/bind)
  * [#call](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function/call)
  * [#apply](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function/apply)
  * [Why parentheses are needed after return statements](http://jamesknelson.com/javascript-return-parenthesis/)

## Loops

* `for-in` loops iterate over an object.
* The `for-of` loop iterates through an array.

## Generators and Promises

### Generators

* Calling a generator function returns an Iterator object. It encapsulates the value returned by the generator and whether it is done.
* The `for-of` loop in syntactic sugar for iterating over an iterator.
* `yield*` delegates from one generator to another.
* Generators can be used in place of recursion.
* We can also send data to a generator when it's execution is suspended.
* `yield` is used to return data from a generator; the iterator's `next()` method passes data back to the generator.
* Iterators also have a `throw()` method.

### Promises

* Promises have three states: Pending; Fulfilled; Rejected.
* The `then()` method takes a success callback and optionally a failure callback.
* Instead of passing the failure callback to the `then()` method, the `catch()` method can be chained to the `then()` method.
* Promises can be chained.
* Promises deal with:
** Sequences of interdependent, asynchronous steps.
** Waiting for multiple independent, asynchronous takes (in parallel).
* The `Promise.all()` method allows us to process multiple asynchronous tasks.
* The `Promise.race()` method runs parallel asynchronous tasks and resolves/rejects after the first parallel task resolves/rejects.

### Async/Await

* `async` and `await` allow us to combine generators and promises to write asynchronous code in a synchronous fashion.

### MDN Reference

* [Iterators and Generators](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Iterators_and_Generators)
* [Promises](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)
* [async](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/async_function)
* [await](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/await)

## Objects

### Prototypes

* The prototype chain
* `Object.setPrototypeOf`
* Delegation

### MDN Reference:
* [Object Prototypes](https://developer.mozilla.org/en-US/docs/Learn/JavaScript/Objects/Object_prototypes)
* [Object.Prototype](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/prototype)
* [Inheritance](https://developer.mozilla.org/en-US/docs/Learn/JavaScript/Objects/Inheritance)
* [Inheritance and the Prototype Chain](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Inheritance_and_the_prototype_chain)
* [Object.setPrototypeOf](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/setPrototypeOf)

### Object Construction

* The `new` keyword creates a new object based on a constructor function.
* Relationship between functions and prototype.

![Functions and Prototypes](https://github.com/paulghaddad/dotfiles/blob/master/images/functions_and_prototypes.png)
* The `constructor` property.
* Achieving a prototype chain:

```
function Person() {}
Person.prototype.dance = function() {}

function Ninja() {}
Ninja.prototype = new Person()

// Reset constructor property of subclass constructor:
Object.defineProperty(Ninja.prototype, "constructor", {
  enumerable: false,
  value: Ninja,
  writable: true
});
```

* Object properties:
** configurable
** enumerable
** value
** writable
** get
** set
* `Object.defineProperty`
* `instanceof`

### MDN Reference

* [Constructors](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Classes/constructor)
* [Constructor property](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/constructor)
* [Details of the Object Model](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Details_of_the_Object_Model)
* [Object.defineProperty](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/defineProperty)
* [instanceof](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/instanceof)

### Classes

* Syntactic sugar over prototype lookup.
* Static methods
* Inheritance

### Getters and Setters

* Object getters and setters
* Use `Object.defineProperty` to create getters and setters.
* Computed properties

### Proxies

* Traps: functions that are called when certain actions are performed on the Proxy object.
* There are numerous traps, such as get, set, construct, apply, enumerate.
* Proxies have performance issues.

### Arrays

* Creating: `[]` and `Array()`.
* Adding and removing: `push()`; `unshift()`; `pop()`; `shift()`.
* Deleting and inserting in the middle:
** Don't use `delete my_arr[2]` as this creates a hold in the array with `undefined`.
** Use `splice()`
* Operations:
** Iterate: `forEach()`
** Mapping: `map()`
** Testing array items: `every()`; `some()`
** Searching: `find()`; `filter()`
** Finding array indexes: `indexOf()`; `lastIndexOf()`; `findIndex()`
** Sorting: `sort()`
** Aggregating: `reduce()`

### Maps

* Don't use objects as maps.
* Methods: `set()`; `get()`; `has()`; delete()`; `clear()`
* Iterating: `for...of` loops; `keys()`; `values()`

### Sets

* Methods: `has()`; `add()`; `size`; `for...of`
* Union of sets: Just create a new set consisting of two sets or arrays: `new Set([...arr1, ...arr2])`
* Intersection: Use `filter()` combined with `has()`.
* Difference: Use `filter()` combined with `!has()`.

### Regular Expressions
* Basics
  * Regular Expression literals vs. `RegExp` objects.
  * Flags: `i; g; m; y; u`
* Terms and operators
  * Exact matching: `/test/`
  * Matching from a set of characters: `[abc][^abc`
  * Repeated occurrences: `?; +; *; {}`
  * Greedy vs. Non-greedy: Greedy by default; use `?` to make non-greedy.
  * Grouping: `/(ab)+/`
  * Alteration (or): `/a|b/`
  * Backreferences: `/^([atn])a\1/` (the `\1` evaluates to the first capture group)
* Regex compilation and execution
* Capturing matches
  * The `match` method
  * Referencing captures
  * Non-capturing groups: `?:`
* The `replace` method

## Code Modularization
* The module pattern
  * Extending modules
  * Shortcomings of the module pattern: can't share state within module extensions and dependency management
* ES6 Modules
  * Exporting and importing modules
  * Default exports
  * Renaming exports and imports
### MDN Reference
* [import](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/import)
* [export](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/export)

## Destructuring

* [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Destructuring_assignment)

We can destructure both arrays and objects.

```
// Examples

// Basic
const [a, b] = [10, 20]; // a -> 10; b -> 20

const o = {p: 42, q: true};
const {p, q} = o; // p -> 42; q -> true

// Omit certain values
const [a, ,c] = [1, 2, 3] // a -> 1; c -> 3

// Spread operator
const [a, ...b] = [1, 2, 3] // a -> 1; b -> [2, 3]

// Swap variables without a temporary variable
let g = 1, h = 2
[h, g] = [g, h] // h -> 1; g -> 2
```

## LambdaCS JavaScript Notes

[JS I](https://github.com/paulghaddad/Precourse/tree/master/Lesson4-JS-I)
* Introduction to Javascript
* Variables
* Strings, Numbers, and Booleans
* Math
* Introduction to Functions
* Control Flow and Comparison Operators
* Introduction to Node and NPM

[JS II](https://github.com/paulghaddad/Precourse/tree/master/Lesson5-JS-II)
* Undefined and Null
* Comparison Operators (continued)
* Control Flow (continued)
* Logical Operators
* `for` Loops
* `arguments`

[JS III](https://github.com/paulghaddad/Precourse/tree/master/Lesson6-JS-III)
* Introduction to arrays
* for Loops with arrays

[JS IV](https://github.com/paulghaddad/Precourse/tree/master/Lesson7-JS-IV)
* Introduction to Objects
* Methods
* for...in Loops
* The `this` Keyword
* Objects in Javascript

[JS V](https://github.com/paulghaddad/Precourse/tree/master/Lesson8-JS-V)
* Classes
* `prototype`

[JS VI](https://github.com/paulghaddad/Precourse/tree/master/Lesson9-JS-VI)
* Callbacks
* More Array Methods

[JS VII](https://github.com/paulghaddad/Precourse/tree/master/Lesson10-JS-VII)
* Closure

[JS VIII](https://github.com/paulghaddad/Precourse/tree/master/Lesson11-JS-VIII)
* Recursion