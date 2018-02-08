# JavaScript
* [Grammar and Types](#grammar-and-types)
* [Functions](#functions)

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

### MDN Reference
  * [Defining Functions](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Functions#Defining_functions)
  * [Calling Functions](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Functions#Calling_functions)
  * [The Arguments Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Functions#Using_the_arguments_object)
  * [Function Parameters](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Functions#Function_parameters)
  * [Arrow functions](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Functions#Arrow_functions)
  * [this](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/this)
  * [#bind](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function/bind)
  * [#call](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function/call)
  * [#apply](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function/apply)

## LambdaCS JavaScript Notes

* [Introduction](https://github.com/paulghaddad/dotfiles/wiki/Introduction-to-Javascript)