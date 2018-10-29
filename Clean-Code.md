* [Meaningful Names](#meaningful-names)
* [Functions](#functions)
* [Comments](#comments)
* [Formatting](#formatting)
* [Objects and Data Structures](#objects-and-data-structures)
* [Boundaries](#boundaries)
* [Unit Tests](#unit-tests)
* [Smells and Heuristics](https://github.com/paulghaddad/dotfiles/wiki/Clean-Code#code-smells-and-heuristics)

***


# Meaningful Names

## Principles

### Use intention-revealing names

The name of a variable, function or class should answer all the big questions: why does it exist?; What does it do? How is it used?


### Avoid Disinformation

* Avoid leaving false clues that obscure the meaning of code. Avoid words whose entrenched meanings vary from our intended meaning. An example is the class name `AccountList` when it's not actually a list.
* Don't use names which vary in small names from other names.

### Make meaningful distinctions

* Don't use number-series naming, such as a1, a2, a3...
* Noise words are a meaningless distinction. What is the difference between `ProductInfo` or `ProductData`? `Product` means the same thing and `info` and `data` are indistinct clutter words.
* Avoid redundant noise words, such as using `variable` as part of a variable name or `table` in a table name.
* Distinguish names in such a way that the reader knows what the differences are.

### Use pronounceable names

* Names must be easy to pronounce, otherwise you can't talk about them with others.

### Use searchable names

* Single-letter names and numeric constants aren't easily searched for.

### Avoid mental mapping

* Do not force your readers to mentally translate your names into other names they already know. For example, using a single-letter name that the reader must translate into the actual concept.

### Class names

* Classes and objects should have nouns or noun phrase names like `Customer`, `Account` or `AddressParser`. 
* Avoid words like `Manager`, `Processor`, `Data` or `Info` in the name of a class.
* A class name should not be a verb.

### Method names

* Methods should have verb or verb phrase names like `post_payment`.

### Don't be cute

### Pick one word per concept

*  Pick one word for one abstract concept and stick with it. For example, don't use `fetch`, `retrieve` and `get` in different classes; they do the same thing.

### Don't pun

* Avoid using the same word for two different purposes. For example, an `add` method in one class should do something similar if it's included in another class. Don't use `add` in one context to concatenate two values and then to add an item to a collection in another context.

### Use solution domain names

* Use computer science terms, pattern names, etc as your readers will be familiar with them.
* It is not good to always use a problem domain name because they may have to ask others what it means.

### Use problem domain names

* When there is no general solution domain name for what you're doing, use the name from the problem domain.
* Separating solution and problem domain concepts is part of the job of a good programmer.

### Add meaningful context

* Most names are included in well-named classes and functions that provide additional context to a name.
* For example, the variable `state` has context inside a `Address` class, but not outside of it. 
* A last resort is prefacing the name with the context: `addressState`.

### Don't add gratuitous context

* Don't do things like preface all classes with a prefix, like `GSDAddress`.
* Shorter names are generally better than longer ones, as long as they are clear.
* Add no more context to a name than is necessary.

# Functions

## Principles

### Small!

Functions should be very small. Kent Beck writes functions that are 2-4 lines long, each transparently obvious and telling a story.

```
# Strive to go from this
def render_page_with_setups_and_teardowns(page_data, is_suite):
  is_test_page = page_data.has_attribute("Test")
  if is_test_page:
    test_page = page_data.get_wiki_page()
    new_page_content = StringBuffer()
    include_setup_pages(test_page, new_page_content, is_suite)
    new_page_content.append(page_data.get_content())
    include_teardown_pages(test_page, new_page_content, is_suite)
    page_data.set_content(str(new_page_content))

    return page_data.get_html()

# To this
def render_page_with_setups_and_teardowns(page_data, is_suite):
  if is_test_page(page_data):
    include_setup_and_teardown_pages(page_data, is_suite)    

  return page_data.html()
```

#### Blocks and Indenting

Short functions implies that blocks within `if`, `else` and other control statements should be one line long. Each line is likely a function call. This will keep the enclosing function small and add documentary value because the function called in the block can have a descriptive name. This also implies that functions should not hold nested structures. Therefore, the level of indentation should not be greater than one or two. 

### Do One Thing

Functions should only do one thing and do it well!  If a function does only those steps that are one level below the stated name of abstraction, then the function is doing one thing. The entire purpose of a function is to decompose a larger concept into smaller ones.

The code below cannot be extracted into another function at a lower level of abstraction; to do so would be to restate the code without changing its level of abstraction. Thus, this function is doing one thing.

```
def render_page_with_setups_and_teardowns(page_data, is_suite):
  # extracting the if statement into another function would merely be restating it
  # without changing its level of abstraction
  if is_test_page(page_data):
    include_setup_and_teardown_pages(page_data, is_suite)    

  return page_data.html()
```

#### Sections within Functions

It follows from doing one thing well that functions shouldn't be separated into various sections, such as declarations, initializations and computing. This is doing more than one thing

### One Level of Abstraction per Function

Statements within functions should be at the same level of abstractions to ensure they are doing one thing. Mixing levels of abstraction within a function is always confusing and readers may be unable to tell whether a particular expression is an essential concept or a detail. Worse, it leads to more details accruing to the function over time.

#### Reading code from top to bottom: The Stepdown Rule

Code should read like a top-down narrative. Every function should be followed by those at the next level of abstraction so that we can read the program, descending one level of abstraction at a time as we read the list of functions. Following this rule also keeps code at a single level of abstraction, and also keeping functions short and making sure they do one thing.

Check out Example 3-7 on page 50-51; each function introduces the next, and each function remains at a consistent level of abstraction.

### Switch Statements

It's hard to make small switch statements because they always do `N` things. Sometimes they are necessary, and when they are, we can make sure each switch statement is buried in a low-level class and is never repeated, through polymorphism.

```
# Problems with this function:
# 1. It's large, and when new employee types are added, it
# will grow.
# 2. It does more than one thing
# 3. It violates the single responsibility principle because
# there is more than one reason for it to change.
# 4. It violates the Open-Closed principle because
# it must change whenever new types are added
# 5. Other functions will have to take on the switch structure,
# such as `is_payday` or `deliver_pay`, because they are dependent on the class

def calculate_pay(employee):
  if e.type == 'COMMISSIONED':
    return calculate_commissioned_pay(employee)
  elif e.type == 'HOURLY':
    return calculate_hourly_pay(employee)
  elif e.type == 'SALARIED':
    return calculate_salaried_pay(employee)
```

The solution is to use polymorphism to send messages to the different subclass types, which can handle the message.

### Use Descriptive Names

Choose good names for small functions that do one thing. The smaller and more focused a function is, the easier it is to choose a descriptive name. This will also allow you to follow Ward's principle:

> You know you are working on clean code when each routine turns out to be pretty much what you expected.

Don't be afraid to make a long name. A long descriptive name is better than a short enigmatic name, and it is also better than a comment.

Choosing descriptive names will clarify the design of the module in your mind and help you to improve it. It is not uncommon that hunding for a good name results in a favorable restructuring of your code. Also be consistent in your names, using similar phrases, such as `include_...`, for similar functions.

### Function Arguments

Ideally, a function has zero arguments (say achieved through the use of instance variables so you don't have to pass arguments into functions). Next best is one. Try to avoid three or more when possible.

Arguments are even harder from a testing perspective. You have to write tests for every possible combination of arguments.

#### Common monadic forms

There are three common 1-argument forms:

1. Asking a question about the argument: `file_exist(file.txt)`.
2. Operating on the argument, transforming it and _returning_ it.
3. It's an event, where there's no output. The overall program is meant to interpret the function call as an event and use the argument to alter the state of the system.

Regardless of which case it is, choose function names that make the distinction clear.

#### Flag Arguments

Flag arguments are a terrible practice because it complicates the signature of the method and by definition has the function do more than one thing. Avoid if possible and just use two functions instead (say if the flag is a Boolean.

#### Dyadic Functions

While not evil, functions with two arguments are more challenging to use than ones with a single argument. We first need to understand what both arguments are, and often there is no natural ordering.

For example, two arguments to create a point object makes sense because it is natural to have two Cartesian coordinates, ordered `x, y`:

```
point = Point(1, 2)
```

But consider asserts; it is difficult to understand which argument comes first:

```
assert(expected, actual)
```

#### Triads

Three-argument functions should almost always be avoided.

#### Argument Objects

When a function needs more than 2 or 3 arguments, it is likely that some of those arguments can be wrapped into a class of their own:

```
def make_circle(x, y, radius):
  // 

point = Point(center)
def make_circle(point, radius):
 //
```

The concept of `point` above is a concept all its own and it make sense to pass it in as a single object. When groups of variables are passed together, they are likely part of a concept that deserves a name of its own.

#### Argument Lists

If variable arguments are all treated identically, they are actually considered a single unit. So the following functions have 1, 2 and 3 arguments:

```
monad(*args)
dyad(name, *args)
triad(name, count, *args)
```

#### Verbs and Keywords

Choosing good names for a function can go a long way toward explaining the intent of the function and the order and intent of the arguments. In the case of a monad, the function and argument should form a nice verb/noun pair: `write_field(name)`. This tells us the "name" thing is being "written" with this function; it also hints that `name` is a field.

### Have No Side Effects

Functions with side effects should be avoided. They promise to do one thing, but they also do _hidden_ things. It could be unexpectedly changing variables in its class, the parameters passed in or even system globals. They cause confusion and often result in strange temporal couplings and order dependencies.

```
def check_password(user_name, password):
  user = User.find(user_name)
  if user:
    coded_phrase = user.get_phrase_encoded_by_password()
    phrase = Cryptographer.decrypt(coded_phrase, password)
    if phrase.valid():
      Session.initialize() # Side effect!
      return True

  return False
```

In addition to checking the password, the function above about initializes a session (and destroys an existing one). This creates a temporal coupling because the function can only be called at certain times: when the session can be initialized. If called out of order, session data may be inadvertently lost. If you must have a temporal coupling, you should make it clear in the name of the function, such as `check_password_and_initialize_function`.

#### Output Arguments

Output arguments occur when the input to a function, say a file, is changed inside a function and later returned. 

```
append_footer(report)
```

Unless you read the function signature, it is difficult to see this happen. In OO programming, it is better to call a method on the object:

```
report.append_footer()
```

In general, output arguments should be avoided. If your function must change the state of something, have it change the state of its owning object.

### Command Query Separation

Functions should either do something or answer something, but not both. Either your function should change the state of an object, or it should return some information about that object. Doing both often leads to confusion.

In the function below, the function sets the value of a named attribute and returns `True` if successful and `false` otherwise. 

```
def set(attribute, value):
 ///
 return True

# This often leads to odd statements:
if (set("username", "pw"))...
```

From the reader's view, it is difficult to determine what is occurring. Is it asking whether the `username` attribute was previously set to `pw`? Or is it asking whether the `username` attribute was successfully set to `pw`? It's not clear because `set` can be a verb or adjective.

The solution is to separate the **command** from the **query** so it's not ambiguous:

```
if (attribute_exists("username"):
  set_attribute("username", "pw")
```

### Prefer Exceptions to Returning Error Codes

Returning error codes from command functions is a subtle violation of common query separation because it promotes consumers using error code return values in `if` statements.

```
if delete_page == E_OK:
```

This does not suffer from verb/adjective confusion but does lead to deeply nested structures. When you return an error code, you create the problem that the caller must deal with the error immediately.

```
if delete_page == E_OK:
  if registry.delete_reference(page.name) == E_OK:
    ///
else:
  logger('delete failed')
  return E_ERR
```

Instead, you exceptions instead of returned error codes, then the error processing code can be separated from the happy path code and can be simplified:

```
try:
  delete_page(page)
  registry.delete_reference(page.name)
except Exception as e:
  logger(e.message)
```

#### Extract Try/Except Blocks

`try/except` blocks are ugly in their own right. They confuse the structure of the code and mix error processing with normal processing. So it is better to extract the bodies of the `try` and `except` blocks out into functions of their own.

```
def delete(page):
 try:
  delete_page_and_all_references(page)
except Exception as e:
  log_error(e)

def delete_page_and_all_references(page):
  delete_page(page) 
  registry.delete_reference(page.name)

def log_error(error):
  logger(e.message)
```

In the above, the `delete` function is all about error processing. It is easy to understand and then ignore. The 
`delete_page_and_all_references` function is all about the processes of fully deleting a page. Error handling can be ignored. This provides a nice separation that makes the code easier to understand and modify.

#### Error Handling is One Thing

Since functions should do one thing, and since error handling is one thing, it should live in a separate function. 

### Don't Repeat Yourself

Duplication may be the root of all evil in software. Many principles and practices have been created for the purpose of controlling or eliminating it: database normalization; object-oriented programming to concentrate code into base classes; structured programming; aspect-oriented programming; and component-oriented programming. All are strategies for eliminating duplication.

### Structured Programming

The goals of structure programming (every function and every block within a function should have one entry and one exit, so only one `return`, no `break` or `continue` statements), those rules serve little benefit when functions are very small. Only larger functions benefit from these rules. So if you keep your functions small, then the occasional `return`, `break` or `continue` statement does not harm and can sometimes be more expressive than the single-entry, single-exit rule.

### How Do You Write Functions Like This?

The way to achieve small, focused functions is not to start out with them. First, get everything down, no matter how long or ugly the function is. Make sure you have a suite of tests around every case, and then start refining the code. Shrink the methods and reorder them, extract classes, all the while keeping the tests passing. 

### Summary

Every system is build from a domain-specific language designed by the programmers to describe the system. Functions are the verbs of that language, and classes are the nouns. The art of programming is the art of language design.

Master programmers think of systems as stories to be told rather than programs to be written. They use the facilities of their chosen programming language to construct a much richer and more expressive language that can be used to tell that story. Part of that domain-specific language is the hierarchy of functions that describe all the actions that take place within that system. In an artful act of recursion, those actions are written to use the very domain-specific language they define to tell their own small part of the story.

This chapter has been about the mechanics of writing functions well. If you follow the rules herein, your functions will be short, well named and nicely organized. But never forget that your real goal is to tell the story of the system, and that the functions you write need to fit cleanly into a clear and precise language to help you with that telling

# Comments

## Principles

Truth can only be found in one place: the code. Only the code can truly tell you what it does. It is the only source of truly accurate information. Therefore, though comments are sometimes necessary, we will expend significant energy to minimize them.



### Comments do not make up for bad code

Clear and expressive code with few comments is far superior to cluttered and complex code with lots of comments. Rather than spend your time writing the comments that explain the mess, spend it cleaning that mess.

### Explain yourself in code

Explain yourself in code, not comments. In many cases it's simply a matter of creating a function that says the same thing as the comment you want to write.

```
# Bad
# Check to see if the employee is eligible for full benefits
if ((employee.flags and HOURLY_FLAG) and (employee.age > 65)):
  ...

# Good
if employee.is_eligible_for_full_benefits():
  ...
```

### Good comments

* Legal comments: ie copyright info, etc.
* Informative Comments
* Explanation of intent
* Clarification
* Warning of consequences
* TODO comments
* Amplify the importance of something that may otherwise seem inconsequential 

### Bad comments

* Mumbling
* Redundant comments
* Misleading comments
* Mandated comments
* Noise comments
* Commented out code
* Too much information

# Formatting

## Principles

### The Purpose of Formatting

The coding style and readability set precedents that continue to affect maintainability and extensibility long after the original code has been changed beyond recognition. Your style and discipline survive, even though your code does not.

### Vertical Formatting

It is possible to build significant systems out of files that are typically 200 lines long, with an upper limit of 500. Although this is not a hard and fast rule, it should be considered very desirable. Small files are usually easier to understand than large files are.

#### The Newspaper Metaphor

Think of your code as a newspaper. You read it vertically and expect to start with a headline that describes the story at a high level with increasing detail as you move down. The same applies to your files. The name should be simple but explanatory. High-level concepts and algorithms should be at the top of the file and detail should increase as we move downward, until at the end we find the lowest level functions and details in the source file.

#### Vertical Openness Between Concepts

Nearly all code is read left to right and top to bottom. Each line represents an expression or a clause, and each group of lines represents a complete thought. Those thoughts should be separated from each other with blank lines.

Consider this code:

```
import math
def foo(x):
    if x >= 0:
        return math.sqrt(x)
    else:
        return None
def bar(x):
    if x < 0:
        return None
    return math.sqrt(x)
```

With this code:

```
import math

def foo(x):
    if x >= 0:
        return math.sqrt(x)
    else:
        return None

def bar(x):
    if x < 0:
        return None
    return math.sqrt(x)
```
The vertical separation functions like a paragraph break and separates different thoughts.

#### Vertical Density

If openness separates concepts, then vertical density implies close association. Lines of code that are tightly related should appear vertically dense.

```
# Bad
a = 0

b = 2

def foo(x):

    if x >= 0:

        return math.sqrt(x)

    else:
        # Return None
        return None

# Good
a = 0
b = 2

def foo(x):
    if x >= 0:
        return math.sqrt(x)
    else:
        return None
```

#### Vertical Distance

Concepts that are closely related should be kept vertically close to each other (unless they belong in separate files, but that is rare). The vertical separation should be a measure of how important each is to the understanding of each other. We don't want to hop around searching for related concepts.

_Variable Declarations:_ Variables should be declared as close to their usage as possible. Local variables should appear at the top of each function; control variables for loops should usually be declared within the loop statement.

_Instance Variables:_ Should be declared at the top of the class.

_Dependent Functions:_ If one funciton calls another, they should be vertically close, and the caller should be above the callee (if possible). This gives the program a natural flow.

_Conceptual Affinity:_ Certain bits of code want to be near other bits. They have a certain conceptual affinity. The stronger that affinity, the less vertical distance there should be between them. In addition to dependent functions, affinity may arise because a group of functions perform a similar operation, or they share a common naming scheme.

#### Vertical Ordering

We want function call dependencies to point in the downward direction: a function that is called should be below a function that does the calling. This creates a nice flow down the code from high level to low level, just like a newspaper article.

### Horizontal Formatting

Programmers prefer short lines, hence we should keep our lines short. Python has some [recommendations](https://www.python.org/dev/peps/pep-0008/#maximum-line-length), but in general, 80 is arbitrary and 100-120 is the upper limit.

#### Horizontal Openness and Density

Use horizontal white space to associate things that are strongly related and disassociate things that are more weakly related.

```
# Good
a = 100
def foo(a, b, c):

((a/b) * (a+b) # the spacing between the outside operators accentuates them over the inner parentheses

# Bad
a=100
def foo (a,b,c):

((a/b)*(a+b)
```

#### Horizontal Alignment

Prefer unaligned declarations and assignments.

```
# Good
foo = 0
dotfiles = 100
whale = 'blue'

# Bad
foo      = 0
dotfiles = 100
whale    = 'blue'
```

#### Identation

A file should be horizontally indented like an outside. Classes have no indent, functions are one-level in, and blocks are further indented. This provides visual clues to where scopes are and what you're dealing with.

#### Breaking indentation

Don't break the indentation rules for short statements or loops.

```
// Good
function(a,b) {
  return a + b
}

// Bad
function(a,b) { return a + b }
```

### Team Rules

A team and project should have a consistent set of rules. Once agreed to, stick with them (even if you disagree), because a project should read consistently from one file to the next.

# Objects and Data Structures

## Data Abstraction

Consider the code below. Both represent the data of a point on the Cartesian plane, but one exposes its implementation and the other hides it.

```
# Exposes implementation
class Point:
  def self.__init__(self, x, y):
    self.x = x
    self.y = y

  def get_x(self):
    return self.x

  def get_y(self):
    return self.y

# Hides implementation
class Point:
  def self.__init__(self, x, y):
    self.x = x
    self.y = y

  def set_catesian(self):
    //
 
  def get_R(self):
    //

  def get_theta(self):
    //

  def set_polar(self):
    //
```

The good thing about the latter approach is there's no way you can tell whether the implementation is in rectangular or polar coordinates.

But this is more than a data structure. The methods enforce an access policy. You can ready the individual coordinates independently, but you must set the coordinates together as an atomic operation. The former approach is clearly implemented in rectangular coordinates, and it forces us to manipulate those coordinates independently. _This exposes implementation._ 

Hiding implementation is not just a matter of putting a layer of functions between the variables. Hiding implementation is about abstractions! A class does not simply push its variables out through getters and setters. Rather it exposes abstract interfaces that allow its users to manipulate the _essence_ of the data, without having to know its implementation.

Here's another example. The first approach uses concrete terms to communicate the fuel level of the vehicle, whereas the second does so with the abstraction of percentage. In the concrete case, you know the underlying form of the data, whereas in the abstract case you don't.

```
class Vehicle:
  def get_fuel_tank_capacity_in_gallons(self):
    //

  def get_gallons_of_gasoline(self):
    //

class Vehicle:
  def get_percent_fuel_remaining(self):
    //
```

In both of the above cases the second option is preferable. We do not want to expose the details of out data. Rather we want to express our data in abstract terms. Serious thought needs to be put into the best way to represent the data that an object contains. The worst option is to blithly use getters and setters.

## Data/Objection Anti-Symmetry

There is a difference between objects and data structures. Objects hide their data behind abstractions and expose functions that operate on that data. Data structures expose their data and have no meaningful functions. They are virtual opposites and this anti-symmetry has wide-ranging implications.

Procedural code using data structures makes it easy to add new functions without changing the existing data structures. OO code, on the other hand, makes it easy to add new classes without changing existing functions.

In any complex system there are going to be times when we want to add new data types rahter than new functions.

## The Law of Demeter

## Data Transfer Objects

# Boundaries

This chapter covers boundaries in our code, such as third-party packages and components built by other teams in our company.

## Principles

### Using Third-Party Code

Strive not to use objects from external code around your system. Instead, encapsulate its use in a client or wrapper class. This will enforce only the methods you want your system to call on the external objects (ie we may not want to delete something from the object). In addition, if the interface to the object ever changes, you'll have to change the code in multiple spots, instead of it being isolated to one.

### Exploring and Learning Boundaries

Learning third-party code and integrating it is always hard. Instead of experimenting and using such code in production, write tests to explore our understanding of the third-party code: _learning tests._

In learning tests we call the third-party API as we expect to use it in our application. We can do controlled experiments that check our understanding of the portion of the API we use.

### Learning tests are better than free

Learning tests are an easy and isolated way to gain understanding on using an API. They are precise experiments to increase our understanding. They also have a positive effect on investment. When there are package updates or API changes, our tests will tell us if our use will break. Thus, our risk of using it is reduced.

A clean boundary should be supported by a set of outbound tests that exercise the interface the same way the production code does. Without these _boundary tests_ to ease the migration, we might be tempted to stay with the old version longer than we should.

### Using code that does not yet exist

THere is another kind of boundary, one that separates the known from the unknown. There are often places where are knowledge drops off the end. Sometimes what is on the other side of the boundary is unknowable (at least right now). 

To mitigate this, we can temporarily define our own interface the way we want it to be. This is usually done by putting a class between the unknown and the code that needs to use it: a client or facade. Thus, we are in control of the client code, and are also focused on what we are trying to accomplish. Moreover, only the facade needs to work out the details of interacting with the boundary. This design also give us a very convenient _seam_ in the code for testing.

[See this video for testing boundaries](https://thoughtbot.com/upcase/videos/testing-interaction-with-3rd-party-apis)

### Clean boundaries

Interesting things happen at boundaries, and change is one of those things. Good software designs accommodate change without huge investments and rework. When we use code that is out of our control, special care must be taken to protect our investment and make sure future change is not too costly.

Code at the boundaries needs clear separation and tests that define expectations. We should avoid letting too much of our code know about the third-party particulars. It's better to depend on something you control than on something you don't control, test it and end up controlling you.

We manage these boundaries by having very few places in the code that refer to them. We may wrap them around a wrapper class or may use a class (adapter) to convert from our perfect interface to the provided interface. Either way, our code speaks to us better and promotes internally consistent usage across the boundary, and has fewer maintenance points when the third-party code changes.

# Unit Tests

## The Three Laws of TDD

1. First Law: You may not write production code until you have written a failing unit test.

2. Second Law: You may not write more of a unit test than is sufficient to fail, and not compiling is failing.

3. Third Law: You may not write more production code than is sufficient to pass the currently failing test.

These three laws lock you into a cycle that is perhaps 30 seconds long. The tests and the production code are _written together_, with the tests just a few seconds ahead of the production code.

## Keeping Tests Clean

Test code is just as important as production code. It is not a second-class citizen, and requires thought, design and care. It must be kept as clean as production code. If you don't, it will be difficult to make changes to your production code because the two move in lock-step. If it's difficult to change and evolve your test suite, it will become more difficult to make changes to production code.

### Tests enable the -ilities

Without tests, it is difficult to change your code because every change can introduce a bug. It also makes your code inflexible to architecture changes. However, with tests, you can improve the architecture and design of your code easily, it is the key to keeping the design and architecture as clean as possible. They _enable_ change.

## Clean tests

Readability is the biggest thing to strive for when writing tests. It is even more important than the code. The same things that make code readable make your tests readable: clarity, simplicity and density of expression. In a test you want to say a lot with as few expressions as possible. You don't want the reader to have to understand a lot of details before the tests make sense. You should also use the **Four Phases** when structuring your tests.

### Domain-Specific Testing Language

As your tests evolve, you'll want to create helper functions that simplify your code by abstracting away unnecessary details while also getting rid of duplication. Functions such as `make_page`, `add_link_to`, etc.

### A dual standard

While production code needs to be efficient, it doesn't matter for test code if it makes the tests easier to understand.

## One assert per test

There is a rule that says "one assert per test", and while this is a good ideal, it may be better to strive for minimizing the number of asserts per test. There's a tradeoff between reducing the number of asserts (and increasing the number of tests) and having a lot of duplication (or needing to resort to before hooks and such.

### Single concept per test

A better rule than one assert per test is one _concept_ per test.

## F.I.R.S.T.

* Fast: Tests should be fast.
* Independent: Tests should not depend on each other. One test should not set up the conditions for the next test. You should be able to run each test independently and run the tests in any order you like. 
* Repeatable: Tests should be repeatable in any environment: from production to your laptop while offline.
* Self-validating: The tests should have a boolean output: they either pass or fail. 
* Timely: The tests need to be written in a timely fashion, just _before_ the production code is written.

***

# Code Smells and Heuristics

### Inappropriate information (C1)

Comments should be reserved for technical notes about the code and design. Change histories and other meta-data such as authors, last-modified-date, etc should not appear in comments.

### Obsolete Comment (C2)

A comment that is old, irrelevant and incorrect is obsolete. Comments get old quickly. It is best not to write a comment that will become obsolete. If you find an obsolete comment, it is best to update or delete it. Obsolete comments tend to migrate away from the code they once described. They become floating islands of irrelevance and misdirection in the code.

### Redundant Comment (C3)

A comment is redundant if it describes something that adequately describes itself:

```
i += 1 # increment i
```

Comments should say things that the code cannot say for itself.

### Poorly Written Comment (C4)

A comment worth writing is worth writing well. If you are going to write a comment, take the time to make sure it is the beast comment you can write. Choose your words carefully. Use correct grammar and punctuation. Don't ramble and don't state the obvious. Be brief.

### Commented-Out Code (C5)

When you see commented-out code, delete it! It's always in source control if you need it!

## Functions

### Too many arguments (F1)

Functions should have a small number of arguments. No argument is best, followed by one, two and three. More than three is very questionable and should be avoided with prejudice.

### Output arguments (F2)

Output arguments are counter-intuitive. Readers expect arguments to be inputs, not outputs. If your function must change the state of something, have it change the state of the object that it is called on.

### Flag arguments (F3)

Boolean arguments loudly declare that the function does more than one thing. They are confusing and should be eliminated.

### Dead function (F4)

Methods that are never called should be discarded. Keeping dead code around is wasteful. Don't be afraid to delete the function.

## General

### Incorrect behavior at the boundaries (G3)

Code should behave correctly. The problem is that we seldom realize just how complicated correct behavior is. Developers often write functions that they think will work, and then trust their intuition rather than going to the effort to prove that their code works in all the corner and boundary cases.

There is no replacement for due diligence. Every boundary condition, every corner case, every quirk and exception represents something that can confound an elegant and intuitive algorithm. Don't rely on your intuition. **Look for every boundary condition and write a test for it.**

### Duplication (G5)

Also known as DRY or "Once, and only once." Every time you see duplication in the code, it represents a missed opportunity for abstraction. That duplication could probably become a function or another class. By folding the duplication into such an abstraction, you increase the vocabulary of the language of your design. Other programmers can use the abstract facilities you create. Coding becomes faster and less error prone because you have raised the abstraction level.

The most obvious form of duplication is repeated code. These should be replaced with simple methods.

A more subtle form in the `case` or `if/else` chain that appears repeatedly in various modules, always testing for the same set of conditions. These should be replaced with `polymorphism`.

Even more subtle are the modules that have similar algorithms, but that don't share similar lines of code. This is still duplication and should be addressed by using the `template method` or `strategy` pattern.

### Code at wrong level of abstraction (G6)

It is important to create abstractions that separate higher level general concepts from lower level detailed concepts. Sometimes we do this with base classes to hold the higher level concepts and subclasses to hold the lower level concepts. When we do this, the abstraction must be complete. We want _all_ the lower level concepts to be in the subclasses and _all_ the higher level concepts to be in the base class.

For example, constants, variables or utility functions that pertain only to the detailed implementation should not be placed in the base class.

This rule also pertains to source files, components and modules. Good software design requires that we separate concepts at different levels and place them in different containers. Sometimes these containers are base classes or subclasses and sometimes they are source files, modules or components. Regardless, the separation need to be complete. We don't want lower-level concepts mixed together.

```
class Stack:
  def pop(self):
    //

  def push(self):
    //

  def percent_full(self):
    //
```

The `percent_full` method is at the wrong level of abstraction. Not all stacks need the concept of _fullness_; there are some stacks that could never know they are full. This method should be placed in a subclass, such as `BoundedStack`.

In summary, you cannot lie or fake your way out of a misplaced abstraction. Isolating abstractions is one of the hardest things that developers do, and there is no quick fix when you get it wrong.

### Vertical Separation (G10)

Variables and functions should be defined close to where they are used. Local variables should be declared just above their first usage and should have a small vertical scope. Local variables should not be far away from their usage.

Private functions should be defined just below their first usage. Finding a private function should be just a matter of scanning downward from the first usage.

### Function names should say what they do (G7)

Consider `new_date = date.add(5)`. What does it do? Add 5 days, months, etc? You can't tell from the call what it does.

If the function adds five days to the date, then it should be called `add_days_to`. If you have to look at the implementation of the function to know what it does, then you should work to find a better name or rearrange the functionality so that it can be placed in functions with better names.

### Functions should do one thing (G30)

It is often tempting to create functions that have multiple sections that perform a series of operations. Functions of this kind do more than _one_ thing, and should be converted into many smaller functions, each of which does _one thing_.

```
def pay():
  for employee in employees:
    if employee.is_payday():
      pay = employee.calculate_pay()
      employee.deliver_pay(pay)
```

This function does three things: loops over employees; check to see if it's the payday for each employee; and then pays the employee. Instead, split out this function so each function does _one_ thing.

```
def pay():
  for employee in employees:
    pay_if_necessary(employee)

def pay_if_necessary(employee):
  if employee.is_payday():
      calculate_and_deliver_pay(employee)

def calculate_and_deliver_pay(employee):
      pay = employee.calculate_pay()
      employee.deliver_pay(pay)
```

### Hidden Temporal Couplings (G31)

Temporal couplings are often necessary, but you should not hide the coupling. Structure the arguments of your functions such that the order in which they are called is obvious. Consider:

```
def dive(reason):
  saturate_gradient()
  reticulate_splines()
  dive_for_moog()
```

The order of the three functions is important. You must saturate the gradient before reticulating the splines, and then dive for the moog. The code does not enforce this temporal coupling. The functions could be called out of order. Instead, enforce the coupling by creating a bucket brigade. Each function produces a result the next function needs, so you can't call them out of order. Although the complexity of the code increases, the extra syntactic complexity exposes the true temporal complexity of the situation.

```
def dive(reason):
  gradient = saturate_gradient()
  splines = reticulate_splines(gradient)
  dive_for_moog(splines)
```

### Encapsulate boundary conditions (G33)

Boundary conditions are hard to keep track of. Put the processing for them in one place. Don't let them leak all over the code.

### Functions should descend only one level of abstraction (G34)

The statements within a function should all be written at the same level of abstraction, which should be one level below the operation described by the name of the function. This may be the hardest of these heuristics to interpret and follow. It is just too easy to mix levels of abstraction.

Finally, another benefit of breaking a function along lines of abstraction, you uncover new lines of abstraction that we obscured by the previous structure.

## Names

### Choose Descriptive Names (N1)

Don't be too quick to choose a name. Make sure the name is descriptive. Meanings tend to drift as software evolves, so frequently reevaluate the appropriateness of the names you choose.

The power of carefully chosen names is that they overload the structure of the code with description. That overloading sets the readers' expectations about what the other functions in the module do.

```
# Bad Code

def x():
  q = 0
  z = 0
  
  kk = 0
  while kk < 10: 
    if l[z] == 10:
      q += 10 + (l[z + 1] + l[z + 2])
      z += 1
    elif (l[z] + l[z + 1] == 10):
      q += 10 + l[z + 2]
      z += 2
    else:
      q += l[z] + l[z + 1]
      z += 2

  return q
```

```
# Good code: You can infer what it is doing, and you can even write
# the missing functions based on this inferred meaning. The magic numbers
# are no longer there and the algorithm structure is descriptive

def score():
  score = 0
  frame = 0
  frame_number = 0

 while frame_number < 10:
    if is_strike(frame):
      score += 10 + next_two_balls_for_strike(frame)
      frame += 1
    elif is_spare*frame)
      score += 10 + next_ball_for_spare(frame)
      frame += 2
    else:
      score += two_balls_in_frame(frame)
      frame += 2

  return score

def _is_strike(frame):
  return rolls[fame] == 10
```

The power of carefully chosen names is that they overload the structure of the code with description. The code is exactly what you expect.

### Choose Names at the Appropriate Level of Abstraction (N2)

Don't pick names that communicate implementation; choose names that reflect the level of abstraction of the class or function you are working in. Each time you make a pass over your code, look for some variable or function that is named at too low a level. Take the opportunity to change those names when you find them.

```
# Bad
class Modem:

  # This function is at too low a level of abstraction.
  # Modems may have other means of being connected.
  def dial(): 
    #

  def disconnect():
    #
  
  def send():
    #

  def receive():
    #

  def get_connected_phone_number:
    ##

# Good
class Modem:

  # Now it's at a higher level of abstraction. The names don't make any
  # commitments for phone numbers. Other connection strategies will work nicely.
  def connect(): 
    #

  def disconnect():
    #
  
  def send():
    #

  def receive():
    #

  # This change also affects this function name
  def get_connected_locator:
    ##
```

### Use Standard Nomenclature Where Possible (N3)

Names are easier to understand if they are based on existing convention or usage, such as using the word `Decorator` if you're using that pattern. Your programming language may also have conventions, such as `to_string`.  It's better to follow conventions like these than to invent your own. Teams will often invent their own standard system of names for a particular project, called _ubiquitous language_ by Eric Evans. Your code should use the terms from this language extensively. In short, the more you can use names that are overloaded with special meanings that are relevant to your project, the easier it will be for readers to know what your code is talking about.

### Unambiguous Names (N4)

Choose names that make the workings of a function or variable unambiguous. For example:

```
def do_rename():
  if refactor_references:
    rename_references()
  rename_page()

  path_to_rename.remove_name_from_end()
  path_to_rename.add_name_to_end()
  return PathParser.render(path_to_rename)
```

The name of this function does not say what the function does except in broad and vague terms. This is emphasized by the fact that there is a function named `rename_page` inside the function named `do_rename`! The names don't tell you anything about the difference between the two functions.

A better name for that function is `rename_page_and_optionally_all_references`. This may seem long, but it's only called from one place, so it's explanatory value outweighs the length.

### Use Long Names for Long Scopes (N5)

The length of a name should be related to the length of the scope. YOu can use very short variable names for tiny scopes, but use longer names for bigger scopes. Variable names like `i` and `j` and find if their scope is short:

```
def rollmany(n, pins):
  for i in range(n):
    g.roll(pins)
```

This is perfectly clear and would be obfuscated if the variable `i` were replaced with `roll_count`. On the other hand, variables and functions with short names lose their meaning over long distances. So the longer the scope of the name, the longer and more precise the name should be.

### Avoid Encodings (N6)

Names should not be encoded with type of scope information such as `m_` or `f`.

### Names Should Describe Side-Effects (N7)

Names should describe everything that a function, variable or class is or does. Don't hide side effects with a name. Don't use a simple verb to describe a function that does more than just that simple action.

