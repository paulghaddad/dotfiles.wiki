# Contents

* [Tips](https://github.com/paulghaddad/dotfiles/wiki/Python#tips)
* [Documentation](https://github.com/paulghaddad/dotfiles/wiki/Python#documentation)
* [Boolean Values and Expressions](https://github.com/paulghaddad/dotfiles/wiki/Python#boolean-values-and-expressions)
* [Objects](https://github.com/paulghaddad/dotfiles/wiki/Python#objects)
* [Functions](https://github.com/paulghaddad/dotfiles/wiki/Python#functions)
* [Scopes](https://github.com/paulghaddad/dotfiles/wiki/Python#scopes)
* [Collection Protocols](#collection-protocols)
* [Strings](https://github.com/paulghaddad/dotfiles/wiki/Python#strings)
* [Loops](https://github.com/paulghaddad/dotfiles/wiki/Python#loops)
* [Lists](https://github.com/paulghaddad/dotfiles/wiki/Python#lists)
* [Tuples](https://github.com/paulghaddad/dotfiles/wiki/Python#tuples)
* [Range](https://github.com/paulghaddad/dotfiles/wiki/Python#range)
* [Enumerate](https://github.com/paulghaddad/dotfiles/wiki/Python#enumerate)
* [Dictionaries](https://github.com/paulghaddad/dotfiles/wiki/Python#dictionaries)
* [Comprehensions](https://github.com/paulghaddad/dotfiles/wiki/Python#comprehensions)
* [Sets](https://github.com/paulghaddad/dotfiles/wiki/Python#sets)
* [Iterables](https://github.com/paulghaddad/dotfiles/wiki/Python#iterables)
* [Lambdas](https://github.com/paulghaddad/dotfiles/wiki/Python#lamdas)
* [Generator Functions](https://github.com/paulghaddad/dotfiles/wiki/Python#generator-functions)
* [Generator Expressions](https://github.com/paulghaddad/dotfiles/wiki/Python#generator-expressions)
* [Modules and the Import System](#modules-and-the-import-system)
* [sys Module](#sys-module)
* [Command Line](https://github.com/paulghaddad/dotfiles/wiki/Python#command-line)
* [Exceptions](https://github.com/paulghaddad/dotfiles/wiki/Python#exceptions)
* [Classes](https://github.com/paulghaddad/dotfiles/wiki/Python#classes)
* [Object Internals and Custom Attributes](#object-internals-and-custom-attributes)
* [Files and Resources](https://github.com/paulghaddad/dotfiles/wiki/Python#files-and-resources)
* [Documentation](https://github.com/paulghaddad/dotfiles/wiki/Python#documentation)
* [Python Libraries](#python-libraries)
* [Pytest](#pytest)
* [Organizing Large Programs](#organizing-large-programs)
* [Good Articles](#good-articles)

***

## Tips

### Cool functions

* `sum`: sum the items in an iterable in a functional style. [Documentation](https://docs.python.org/3/library/functions.html#sum)
* `max`: return the largest item in an iterable or list of arguments. [Documentation](https://docs.python.org/3/library/functions.html#max)

### Useful components of the Python Standard library

* The [OrderedDict](https://docs.python.org/3.7/library/collections.html#collections.OrderedDict) class that remembers the order entries were added.
* The [Counter](https://docs.python.org/3.7/library/collections.html#collections.Counter) class that implements a cache-like interface.

### 10 tips for leveling up:

1. Consider the Zen of Python
2. Follow PEP8
3. Be familiar with the docs
4. Write as little code as you can: Strive to make your programs as short and as simple as possible (but no shorter and no simpler) and that you should practice this style of coding as much as you can.
5. Read as much code as you can.
6. Use the built-in data structures over all else: Turn first to Python's built-in structures before writing your own classes to hold data. Python's various data types can be combined with nearly unlimited flexibility and have the advantage of years of debugging and optimization.
7. Dwell on generators and comprehensions: These are core to Pythonic coding. Look at examples of their use and practice them.
8. Use the standard library
9. Write as few classes as you can: Write your own classes only if you must. Experienced Pythonistas tend to be very economical with classes, knowing that designing good classes isn't trivial and that any classes they create are also classes they have to test and debug.
10. Be wary of frameworks.

### Zen of Python

Can view with `import this`.

* Beautiful is better than ugly.
* Explicit is better than implicit.
* Simple is better than complex.
* Complex is better than complicated.
* Flat is better than nested.
* Sparse is better than dense.
* Readability counts.
* Special cases aren't special enough to break the rules.
* Although practicality beats purity.
* Errors should never pass silently.
* Unless explicitly silenced.
* In the face of ambiguity, refuse the temptation to guess.
* There should be one-- and preferably only one --obvious way to do it.
* Although that way may not be obvious at first unless you're Dutch.
* Now is better than never.
* Although never is often better than *right* now.
* If the implementation is hard to explain, it's a bad idea.
* If the implementation is easy to explain, it may be a good idea.
* Namespaces are one honking great idea -- let's do more of those!

### Miscellaneous

* [PDB Commands](https://docs.python.org/3/library/pdb.html)
  * `where`: the current line of execution to be done, along with the call stack.
  * Use the `-i` flag to drop you in a PDB session when running a file.
  * A useful technique is to use the `-i` flag, and then `import pdb`. Then if you use the `pdb.pm()` method, it will launch a pdb session right where the failure occurred. Very useful.

## Documentation

To get help on an object at the REPL:

```
help(math)
help(math.factorial)
```

Using `pydoc`:

```
pydoc int
```

## Boolean Values and Expressions

What is `True` and what is `False`:
* The numbers `0`, `0.0` and `0+0j` are all `False`; any other number is `True`.
* The empty string `""` is `False`; all others are `True`.
* The empty list `[]` is `False`; any other is `True`.
* The empty dictionary `{}` is `False`; any other is `True`.
* The empty set `set()` is `False`; any other is `True`.
* `None` is always `False`.

Comparison operators:
* Boolean operators: `<`, `<=`, `!=`, etc.
* Membership in sequences: `in` and `not in`.
* Object equality: `is` and `not is`.

Expressions that return a Boolean value may be combined into more complex expressions using `and`, `or` and `not`.

```
if 0 < x and x < 10:

# this can also be written as:

if 0 < x < 10:
```

## Objects

Variables are object references. When we assign from one variable to another, we are simply referencing one object with another. The assignment operator always binds to names, it never copies an object by value. **In Python, variables are named references to objects.**

The `a is b` idiom tests for equality of identify: do both variables (references) point to the same object.

```
r = [2, 4, 6]
s = r
s[1] = 17

# r and s point to the same object. When the modification through s occurs, it is reflected in r.
s => [2, 17, 6]
r => [2, 17, 6]

r is s => True
```

```
p = [4, 7, 11]
q = [4, 7, 11]

p is q => False # p and q are not the same object (by id)
p == q => True # The values of p and q are equivalent, however. They have equivalent contents, but aren't the same object.

```

Useful functions with all objects:
* `id(ojb)`: returns a unique identifier for an object.
* `type(obj)`: returns the type of the object passed in.
* `dir(obj)`: returns the attributes of an object.
* `obj.__name__`: The name of a function or module.
* `obj.__doc__`: The docstring of a function or module.

## Functions

### Function Arguments

When objects are passed into a function as an argument, it is the actual object that's passed in, not a copy! Python uses a "pass by object" reference. The value of the reference is copied, not the value of the object.

```
# Case 1
m = [9, 12, 15]
def modify(k):
  k.append(29)

modify(m)
print(m) => [9, 12, 15, 29]

# Case 2
f = [14, 23, 27]

def replace(g):
  g = [2, 3, 4]

  
replace(f)

print(f) => [14, 23, 27] # Although f was passed in and g initially referenced this object, g was reassigned in the function and pointed to a separate object. g was rebound to another value. 
```

To accept an arbitrary number of arguments:

```
def f2(*nums):
    return sum(nums)

f2(7, 9, 1, 3, 4, 9, 0)  # 33

# And to destructure an array to pass into a function as arguments:
f2(*a) # 22

```

### Default arguments

Default arguments are evaluated and referenced when the function is defined. Therefore, if they are a mutable object such as a list, they can change on 

```
def sum(a, b=2):
  return a + b

sum(2, 3) => 5
sum(2) => 4
```

### Keyword arguments

```
def message(title, punctuation='!'):
  return title + exclamation

# Can be called in the following ways
message('My message', '*') # by position
message(punctuation='.', message='My message') # by keyword argument
message(message='My message', punctuation='.') # by keyword argument, but in different order

To accept an arbitrary number of arguments:
def f4(**kwargs):
    for key, value in kwargs.items():
        print(f"key: {key}, value: {value}")

f4(a=12, b=30)
# key: a, value: 12
# key: b, value: 30


and to destructure a dictionary into keyword arguments:

d = {
    "monster": "goblin",
    "hp": 3
}

f4(**d)
```

## Scopes

There are four name scopes in Python:

1. Local: Inside the current function.
2. Enclosing: Any and all enclosing functions.
3. Global: Top-level of module.
4. Built-in: Provided by the built-ins module.

Names are looked up in the narrowest relevant context and go up if not found (from Local to Built-in).

If a variable is declared outside a function, it is global. You can look up its value without an error. But if you try to modify it, you'll get an error unless you use the `global` keyword. This essentially reminds you that you're modifying the variable outside the current function scope. The same pattern holds for nested functions. You can read a variable declared in the outer function from the inner function, but not modify it, unless you use the `nonlocal` keyword.

* [Reference documentation 1](https://docs.python.org/3/faq/programming.html#why-am-i-getting-an-unboundlocalerror-when-the-variable-has-a-value)
* [Reference documentation 2](https://docs.python.org/3/faq/programming.html#what-are-the-rules-for-local-and-global-variables-in-python)

```
# You can read a global variable
>>> x = 10
>>> def bar():
...     print(x)
>>> bar()
10

# But you can't modify it
>>> x = 10
>>> def foo():
...     print(x)
...     x += 1 # the compiler recognizes x as a local variable, not the global variable x
>>> UnboundLocalError: local variable 'x' referenced before assignment

# unless you use the global keyword
>>> x = 10
>>> def foobar():
...     global x
...     print(x)
...     x += 1
>>> foobar()
10

>>> print(x)
11 # this has modified the global variable x, a side effect

# the same pattern applies in nested functions
>>> def foo():
...    x = 10
...    def bar():
...        nonlocal x
...        print(x)
...        x += 1
...    bar()
...    print(x)
>>> foo()
10
11
```

## Collection Protocols

* To implement a protocol, objects must support certain operations. For example, the container protocol requires the implementation of membership testing using `in` and `not in`.
* There are 7 collection protocols that are implemented by a subset of types:
  * Container: str, list, range, tuple, bytes, set, dict
  * Sized: str, list, range, tuple, bytes, set, dict
  * Iterable: str, list, range, tuple, bytes, set, dict
  * Sequence: str, list, range, tuple, bytes
  * Mutable Sequence: list
  * Mutable Set: set
  * Mutable Mapping: dict

## Strings

Characteristics:
* In Python 3, `bytes` contains sequences of 8-bit values, `str` contains sequences of Unicode characters. `bytes` and `str` instances can't be used together with operators like `+`.
* In Python 2, `str` contains sequences of 8-bit values, `unicode` contains sequences of Unicode characters. `str` and `unicode` _can_ be used together with operators if the `str` only contains 7-bit ASCII characters.
* Have the data type: `str`.

Useful methods: 
* `join` is preferred over `+` for concatenation because it doesn't rebind to a new object.
* A common idiom for concatenating text is calling `join` on an empty string.
* `'a,b,c'.split(',')`
* `partition` divides a string into three, around a separator: prefix, separator, suffix: `departure, separator, arrival = 'London:Ediburgh'.partition(':')`
* `format` to insert values into strings.

### Multiline Strings

Use the `'''` or `"""`:

```
"""
This is a multi-
line string!
"""
```

### Escape Sequences

Such as `\n` and `\t. See the documentation [here](https://docs.python.org/3/reference/lexical_analysis.html#string-and-bytes-literals).

Python also supports raw strings, which don't respect escape sequences:

```
path = r'C:\Users\Paul'
=> 'C:\\Users\\Paul'
```

### String Constructor

Use `str` to construct strings from other types:

```
str(16) => '16'
str(16.0) => '16.0'
```

### Bytes

Similar to strings, except they are not immutable sequences of unicode characters as strings are. Instead, they are sequences of bytes (integers) with values from 0 to 256.

It is crucial to understand the differences between bytes and strings because bytes are used in many cases:
* File resources
* Network resources
* HTTP responses

```
# Byte literals:
byte_literal = b'data'
type(byte_literal) => <class 'bytes'>
```

[Documentation of unicode encodings](https://docs.python.org/3/howto/unicode.html)

To convert between strings and bytes, you must know the encodings.

```
string = 'Paul'
data = string.encode('utf-8')
=> b'Paul'
data.decode('utf-8')
=> 'Paul'
```

Remember that the byte type is important because Files, Network Resources and HTTP Responses are in the byte format, not unicode strings.

### Formatting Strings

There are three ways to format strings:
* `format` method
* `%` operator - will be deprecated in future
* String interpolation with `f` strings

```
# format method with positional arguments
"The {0} is {1}".format("sky", "blue)

# format method with named parameters
"My name is {name} and my city is {city}".format(name="Paul", city="Boston")

# Formatting strings with %
"My name is %s" % ("Paul")

# f-strings
name = "Paul"
f"My name is {name}"
``` 

To gain more precision over the formatting, you can use [string format specifiers](https://docs.python.org/3/library/string.html#format-specification-mini-language).

## Loops

### For Loops

### Loop Keywords

The `break` keyword exits out of the innermost loop.

## Lists

Mutable sequences of ordered objects.

List constructor: allows us to create lists from other data types:

```
list('paul')
=> ['p', 'a', 'u', 'l']
```

Useful methods:
* Slicing: extracts parts of a list `seq[start:stop]`
  * `[:stop]` slices from the beginning to the stop position.  
  * `[start:]` slices from the start position to the end.
  * `[:]` is an important idiom for copying a list.

```
# Slicing techniques
# Append list to end of list
x = [1, 2, 3, 4]
x[len(x):] = [5, 6, 7]
=> [1, 2, 3, 4, 5, 6, 7]

# Append list to front of list
x[0:] = [-1, 0]
=> [-1, 0, 1, 2, 3, 4, 5, 6, 7]

# Remove elements from list
x[1:-1] = []
=> [-1, 7]
```

* `append`: Add a single element to a list. If this element is another list, it's appended as a sublist:

```
x = [1, 2, 3, 4]
y = [5, 6, 7]
x.append(y) => [1, 2, 3, 4, [5, 6, 7]]
```
* `extend` is like `append`, except that it appends lists differently:

```
x = [1, 2, 3, 4]
y = [5, 6, 7]
x.extend(y) => [1, 2, 3, 4, 5, 6, 7]
```

* Shallow copy a list: `seq.copy()` or `list(seq)`.z
* Repeat lists using `*`: `seq * 3`
* Find the position of an element: `seq.index(item) => index or ValueError`
* Count matching elements: `seq.count(item)`
* The `in` and `not in` operators test for membership.
* `max` and `min` to find the largest and smallest elements.
* Delete elements by index or slice: `del seq[index]` / `del seq[:2].
* Remove the first instance of an element  by value: `seq.remove(item)`.
* Insert elements: `seq.insert(index, item)`.
* Concatenate lists: `list_a + list_b` (results in a new list).
* In-place extension of lists: `list_a += list_b` or `list_a.extend(list_b)`.
* Reverse in-place: `list.reverse()`
* Sort in-place: `list.sort()` (accepts reverse and key arguments).
* Sort and return a new list: `sorted(list)`.
* Reverse and return a new list: `reversed(list)`.

To do a custom sort, pass in a function to the `key` parameter:

```
my_list = ['add', 'bc', 'cbbb']
my_list.sort(key=lambda x: len(x))
=> ['bc', 'add', 'cbbb']
```

To initialize a list ahead of time, use the `*` operator. This operation is common for working with large lists whose size is known ahead of time. Although you can use `append` to add elements and automatically expand the list as needed, you obtain greater efficiency by using `*` to correctly size the list at the start of the program.

```
z = [None] * 4
=> [None, None, None, None]
```

### Summary of List Operations

![Summary of List Operations](https://github.com/paulghaddad/dotfiles/blob/master/images/python/list_operations.png)

## Tuples

Characteristics:
* Immutable sequences of objects: `('abc', 1, 'hello')`
* Element access with square brackets (zero-based indexing).
* len(t) for the number of elements.
* Iteration with `for` loops.
* Concatenation with the `+` operator.
* Can nest tuples within tuples.
* Single element tuples require an trailing comma: `('abc',)`
* If you return multiple elements from a function, they are returned as a tuple.
* You can test for containment with the `in` and `not in` operators.

You can create a tuple from an iterable series of objects:

```
tuple([1, 2, 3]) => (1, 2, 3)
```

You can also create tuples from existing ones with `+` and `*`:

```
x = (1, 2, 3)
x + x
  => (1, 2, 3, 1, 2, 3)
2 * x
  => (1, 2, 3, 1, 2, 3)
```

Tuple unpacking:

```
# Used to destructure a tupled
(a, b) = (1, 2)

# You can just omit the parentheses on the left hand side, too
a, b = (1, 2)

# Or both sides
a, b = 1, 2

a => 1
b => 2
```

You can swap two variables in Python:

```
a = 'hello'
b = 'world'
a, b = b, a
```

You can use `*` to absorb any number of elements. The starred element receives all the surplus items as a list; if there are none, it is an empty list.

```
x = (1, 2, 3, 4)
a, b, *c = x 
  a => 1
  b => 2
  c => (3, 4)

a, *b, c = x 
  a => 1
  b => (2, 3)
  c => 4

# Lists can also be used as delimiters
[a, b] = 1, 2
  a => 1
  b => 2
```

Use `list` and `tuple` to convert between lists and tuples:

```
list((1, 2, 3, 4))
  => [1, 2, 3, 4]

tuple([1, 2, 3, 4])
  => (1, 2, 3, 4)
```

## Range

* Represents an arithmetic progression of integers.
* To construct: `range(5, 10) => 5, 6, 7, 8, 9`
* To create a list: `list(range(5, 10) => [5, 6, 7, 8, 9]`
* You can provide a step argument: `list(range(0, 2, 10)) => [0, 2, 4, 6, 8]`

If you need a counter, use the `enumerate` function:

```
t = [1, 2, 3]

for i, v in t:
  ...
```

Range arguments:

```
range(5)            stop                0,1,2,3,4
range(5, 10)        start, stop         5,6,7,8,9
range(10, 20, 2)    start, stop,step    10,12,14,16,18
```

## Enumerate

`enumerate` provides concise syntax for looping over an iterator and getting the index of each item from the iterator as you go. It's better than looping over a range and indexing into a sequence.

You can also supply a second parameter to specify the number from which to begin counting:

```
for i, flavor in enumerate(flavor_list, 1): # start from index 1
  print flavor
```

## Dictionaries

Mutable mappings of keys to values.

Starting in Python 3.6, dictionaries preserve the order the keys were created and return them in that order (ie, if you use the `keys` method).

Useful methods:
* Constructor: `dict()`. Can pass in a list a key-value tuples or keyword arguments.
* Shallow copy: `dictionary.copy()`or pass an existing dictionary to the `dict()` constructor.
* Extend/Merge a dictionary: `dictionary.update(key1=value1, key2=value2)`. If there are duplicate values, the key-value pairs passed to update replace with existing key-value pairs.
* Iterate by unpacking a tuple: `for k, v in dictionary`.
* Test for membership: `in` and `not in` operators.
* Remove an element by key: `del dictionary[key]`.
* Safely get a key's value and provide an optional default: `get(key, default)`.
* Safely get a key's value and _set_ the default if it's not in the dictionary: `setdefault(key, default)`.

![Dictionary Operations](https://github.com/paulghaddad/dotfiles/blob/master/images/python/dictionary_operations.png)

## Comprehensions

A one line for-loop to create a new list, dictionary or set from a sequence. 

```
x_squared = [item * item for item in x if item > 2]

x_squared_dict = {item: item * item for item in x}

#Doing the same with `map` would require a lambda:


a = [1, 2, 3, 4, 5]
squares = map(lambda x: x ** 2, a)
squares = [x**2 for x in a] # simpler and no lambda

# Furthermore, to achieve the conditional expression with
# map would require filter as well:

even_squares = [x**2 for x in a if x % 2 == 0]
alt = map(lambda x: x**2, filter(lambda x: x % 2 == 0, a))

# You can use do nested loops in comprehensions

x = ['A', 'B', 'C']
y = ['1', '2', '3']

comp = [letter+number for letter in x for number in y]
  => ['A1', 'A2', 'A3', 'B1', 'B2', 'B3', 'C1', 'C2', 'C3']
```

Summary points:
* List comprehensions are clearer than the `map` and `filter` build-in functions because they don't require extra lambda expressions. (Note: 'map' doesn't automatically produce a list/tuple/set/dict result, instead a map iterable)
* List comprehensions allow you to easily skip items from the input list, a behavior `map` doesn't support without help from `filter`.
* Dictionaries and sets also support comprehension expressions.

## Sets

Unordered collection of unique, immutable elements.

Creating sets:
* Create a set: `{1, 2, 3}`.
* Create an empty set: `set()`.
* Create a set from an iterable series of values: `set(list_a)`.

Useful methods:
* Membership: `in` and `not in`.
* Add an element: `set_a.add(element)`.
* Add multiple elements: `set_a.update([1, 2, 3])`.
* Remove an element: `set_a.remove(element)` (raises KeyError if not present) or `set_a.discard(element)` (always succeeds).
* Shallow copy: `set_a.copy()` or `set(set_a)`.

Set algebra methods:
* Union: `set_a.union(set_b)` or `set_a | set_b`
* Intersection: `set_a.intersection(set_b)` or `set_a  & set_b`
* Difference (elements in set_a that aren't in set_b): `set_a.difference(set_b)`.
* Symmetric Difference (elements that are in set_a and set_b but not both): `set_a.symmetric_difference(set_b)` or `set_a ^ set_b`
* Test whether one set is a subset of another: `set_a.issubset(set_b)`.
* Test whether one set is a superset of another: `set_a.issuperset(set_b)`.
* Test whether two sets have no common elements: `set_a.isdisjoint(set_b)`.

Frozensets: Because sets aren't immutable and hashable, they can't can't to other sets. The `frozenset` set type is immutable and hashable, and thus, can be members of other sets:

```
x = set([1, 2, 3, 1, 3, 5])
z = frozenset(x)
x.add(z)
  => {1, 2, 3, 5, frozenset({1, 2, 3, 5})}
```

## Iterables

**All comprehensions should be purely functional, with no side effects, such as printing to the console.**

Useful built-in functions for iterables:
* `any()`
* `all()`
* `zip()`
* `sum()`
* `min()`
* `max()`
* `enumerate()`

### List Comprehensions

```
words = ['I', 'love', 'python']
word_lengths = [len(word) for word in words]

# Any iterable can be used, for example, range
[factorial(f) for f in range(20)]
```

### Set Comprehensions

```
words = ['I', 'love', 'python']
word_lengths = {len(word) for word in words} # This will eliminate duplicate values in the word_lengths set
```

### Dictionary Comprehensions

```
country_to_capital = {'United States': 'Washington', 'Britain': 'London'}

Using comprehensions, we can invert the dictionary
capital_to_country = {capital: country for country, capital in country_to_capital.items()}
```

### Filtering Predicates

All the comprehensions support a filtering predicate:

```
[x for x in range(10) if is_prime(x)]
```

### Iteration Protocols

* **Iterable Protocol**: Iterable objects can be passed to the built-in `iter()` function to get an _iterator_: `iterator = iter(iterable)`
* **Iterator Protocol**: Iterator objects can be passed to the built-in `next()` function to fetch the next item: `item = next(iterator)`

In short, these two protocols work in tandem. You first create an iterator using the iterable protocol. In turn, items in this iterator can be fetched with the iterator protocol with `next`. High-level iteration constructs such as for loops and comprehensions are built on top of the iteration protocols.

```
iterable = ['Spring', 'Summer', 'Autumn', 'Winter']
iterator = iter(iterable)
next(iterator)
=> 'Spring'
next(iterator)
=> 'Summer'
next(iterator)
=> 'Autumn'
next(iterator)
=> 'Winter'
next(iterator)
=> StopIteration Exception
```

Using the fact that an exception is raised, idioms such as the following are possible:

```
def first(iterable):
    iterator = iter(iterable)
    try:
        return next(iterator)
    except StopIteration:
        raise ValueError('iterable is empty')
```

### Lambdas

Short functions can be written as lambdas with the form:

```
lamda parameter1, parameter2, ...: expression
```

They are anonymous functions that are defined inline, saving you from defining a function elsewhere, particularly if it won't be reused. Here's another example:

```
t2 = {
  'FtoK': lamda deg_f: 273.15 + (deg_f - 32) * 5 /9,
  'CtoK': lamda deg_c: 273.15 + deg_c
}

t2['FtoK'](32)
=> 273.15
```

## Generator Functions and Objects

* Specify iterable sequences: all generators are iterators.
* Generators are lazily evaluated; the next value in the sequence is computed on demand.
* Can model infinite sequences

```
def gen123(): # this is a generator function since it has at least one yield
    yield 1
    yield 2
    yield 3

g = gen123() # this gives us a generator object

next(g)
=> 1
next(g)
=> 2
next(g)
=> 3
next(g)
=> StopIteration Exception

# Generators can be used in for loops
for v in gen123():
    print(v)

=> 1
=> 2
=> 3
```

Generators are also stateful.
* They resume execution.
* They maintain state with local variables
* They can have complex control flow
* They are lazily evaluated

Another example:

```
# One benefit of generator functions is that we can have
# complex logic determining the next item to yield

def ints(start, end):
  i = start
  while i <= end:
    yield i
    i += 1
```

Here's an example of using two generators in a pipeline to take the first three unique items in a collection:

```
def take(count, iterable):
  counter = 0
  for item in iterable:
    if counter = count:
      return
    counter += 1
    yield item

def run_take():
  items = [2, 4, 6, 8, 10]
  for item in take(3, items):
    print(item) # 2 4 6

def distinct(iterable):
  seen = set()
  for item in iterable:
    if item in seen:
      continue
    yield item
    seen.add(item)

def run_distinct():
  items = [5, 7, 7, 6, 5, 5]
  for item in distinct(items):
    print(item) # 5 7 6

def run_pipeline():
  items = [3, 6, 6, 2, 1, 1]
  for item in take(3, distinct(items)):
    print(item) # 3 6 2
```

Another benefit of generator functions is that we can use it to create infinite sequences:

```
def ints(start, end=None):
  i = start
  while i <= end or end is None:
    yield i
    i += 1
```

Each time you create a generator object, it is independent of any other generator object created from the same generator function.

## Generator Expressions

Similar to list comprehensions, except they allow you to later iterate over the generator object to use less memory:

```
x = [1, 2, 3, 4]
x_squared = (item * item for item in x)

for square in x_squared:
  print(square)

=> 1, 4, 9, 16
```

Take the form: `(expr(item) for item in iterable optional-for-ifs)`.

```
million_squares = (x * x for x in range(1, 1000001)) # this yields a generator object

# To force evaluation
list(million_squares)

# You can supply a generator object to a function like sum
sum(million_squares)
```

```
def sq(x):
  print(f"square called {x}")
  return x * x

g = (sq(x) for x in range(10) if x%2 == 0)

# no computation has been done yet
type(g)
  => <class 'generator'>

# find the first value for this generator expression
next(g)
  => square called 0
  => 0

next(g)
  => square called 2
  => 4

next(g)
  => square called 4
  => 16

next(g)
  => square called 6
  => 36

next(g)
  => square called 8
  => 64

# there's no more values so we'll get an exception
next(g)
  => Traceback (most recent call last):
     File "<stdin>", line 1, in <module>
     StopIteration

# The StopIteration exception is inconvenient because we'll
# have to deal with it in our code. However, you'll almost
# never call #next directly. Instead, you'll use the generator
# in a for-loop.

for x2 in (sq(x) for x in range(10) if x%2 == 0):
   pass

square called 0
square called 2
square called 4
square called 6
square called 8

# The for-loop calls next as many times as necessary to iterate
# through the generator, while also handling the StopIteration
# exception

# You can almost pass the generator into `list`, where it
# will call the generator and generate all values, putting
# them in the list

list(sq(x) for x in range(10) if x%2 == 0)
square called 0
square called 2
square called 4
square called 6
square called 8
[0, 4, 16, 36, 64]
```

**Similarities/Differences with List Comprehensions:**

Generators and list comprehensions share many similarities:

Syntax is similar:

```
# List Comprehensions
[term for-clause optional-for-ifs]

# Generator
(term for-clause optional-for-ifs)
```

Key differences:

* List comprehensions are denoted with `[ ]` while generators use `( )`.
* The computation for a generator doesn't get done all at once. A generator returns a value that is a **promise** to do the computation later.

### itertools

This module contains a set of functions and generators for processing an iterable series of data:

Useful functions:
* `count()`
* `islice()`
* `chain()`

## Modules and the Import System

Importing modules:

```
# this method requires you to precede method calls with the module name
import math 
math.sqrt(25) 

# this imports the factorial method into the current namespace
from math import factorial
factorial(4)

# rename imported methods for readability or namespace clashes
from math import factorial as fac # recommend to rarely use this
fac(25)

# import multiple functions from a module. The parentheses are options and allow for the functions to be split across multiple lines.
from math import (factorial, sqrt)

# import all functions from a modules (recommend to not use this)
form math import *
```

The `__name__` idiom. When run as a script on the command line instead of being imported as a module, `__name__` will evaluate to `__main__`. The below idiom will execute the `run` method when executed on the command line. This allows you to run the functions in a module yourself from the REPL or when testing.

```
if __name__ == '__main__':
    run()
```

### The Shebang

At the top of files, you'll often see `#! /usr/bin/env python3`

This is the unix `env` program to locate python3 on your path environment variable. This allows you to run a module directly without preceding it with the Python program on the command line:

```
$ ./module_name.py
```

### Docstrings

Use triple-quoted strings:

```
def my_function(x)"
    """This function performs some work!
    Args:
        x: the main argument

    Returns:
        A list of words
    """
```

Then you can access this from the REPL using `help(my_function)`. You can also get help for an entire module with `help(my_module)`.

### The Import System

* The `import` keyword is actually a wrapper around the `__import__` function:

```
# These are equivalent:

import itertools => <module 'itertools' (built-in)>

itertools = __import__("itertools")
itertools => <module 'itertools' (built-in)>
```

* You can also imitate the `as` keyword with `__import__`:

```
# Also equivalent

import itertools as it
it => <module 'itertools' (built-in)>

it = __import__("itertools")
it => <module 'itertools' (built-in)>
```

When importing modules, Python relies on a list of paths to look in. It is stored in the `sys.path` variable:

```
>>> sys.path
['', '/usr/local/Cellar/python/3.7.3/Frameworks/Python.framework/Versions/3.7/lib/python37.zip', '/usr/local/Cellar/python/3.7.3/Frameworks/Python.framework/Versions/3.7/lib/python3.7', '/usr/local/Cellar/python/3.7.3/Frameworks/Python.framework/Versions/3.7/lib/python3.7/lib-dynload', '/usr/local/lib/python3.7/site-packages']
```

You can change this list as necessary, either through modifying the `sys.paths` list or using the `PYTHONPATH` environment variable:

```
# Method 1
>>> sys.path.append('/foo/bar')
>>> sys.path
['', '/usr/local/Cellar/python/3.7.3/Frameworks/Python.framework/Versions/3.7/lib/python37.zip', '/usr/local/Cellar/python/3.7.3/Frameworks/Python.framework/Versions/3.7/lib/python3.7', '/usr/local/Cellar/python/3.7.3/Frameworks/Python.framework/Versions/3.7/lib/python3.7/lib-dynload', '/usr/local/lib/python3.7/site-packages', '/foo/bar']

# Method 2
PYTHONPATH=/foo/bar python3
>>> sys.path
['', '/foo/bar', '/usr/local/Cellar/python/3.7.3/Frameworks/Python.framework/Versions/3.7/lib/python37.zip', '/usr/local/Cellar/python/3.7.3/Frameworks/Python.framework/Versions/3.7/lib/python3.7', '/usr/local/Cellar/python/3.7.3/Frameworks/Python.framework/Versions/3.7/lib/python3.7/lib-dynload', '/usr/local/lib/python3.7/site-packages']
```

Python will iterate over this list to find the requested module.

## sys Module

The `sys` module provides access to variables and functions related to Python itself and the operating system, in addition to information on the import system. `sys.modules` is a dictionary that contains all loaded modules.

```
# Retrieve the list of currently imported modules
>>> import sys
>>> import os
>>> sys.modules['os']
<module 'os' from '/usr/local/Cellar/python/3.7.3/Frameworks/Python.framework/Versions/3.7/lib/python3.7/os.py'>
```

To retrieve the list of built-in modules:

```
>>> sys.builtin_module_names
('_abc', '_ast', '_codecs', '_collections', '_functools', '_imp', '_io', '_locale', '_operator', '_signal', '_sre', '_stat', '_string', '_symtable', '_thread', '_tracemalloc', '_warnings', '_weakref', 'atexit', 'builtins', 'errno', 'faulthandler', 'gc', 'itertools', 'marshal', 'posix', 'pwd', 'sys', 'time', 'xxsubtype', 'zipimport')
```
## Command Line

To access arguments from the command line, use the sys module:

```
import sys
command_line_options = sys.argv[1]
```

For advanced command line argument parsing, look at the argparse or docopt modules.

## Exceptions

### Catch an Exception

```
try:
    # do stuff
except Exception:
    # handle exceptions

# The except handler accepts multiple error types as a tuple
try:
    # do stuff
except (ValueError, TypeError):
    # handle both exceptions

# You can get access to the Error object
try:
    # do stuff
except ValueError as e:
    # you can now interrogate e

# Handle and then re-raise the error
try:
    # do stuff
except ValueError:
    # handling code
    raise # re-raises the original exception
```

More fine-grained exception-handling:

```
try:
    body
except exception_type1 as var1:
    exception_code1
except exception_type2 as var2:
    exception_code2
    .
    .
    .
except:
    default_exception_code
else:
    else_body # rarely used; only executes if the try body of the code is successful
finally:
    finally_body # executes after the try, except and else blocks are finished. They let you clean up whether an operation succeeds or not.
```

### Raise an Exception

```
raise exception(args)
```

### Exceptions as part of an API

Callers should be able to use functions and know what errors to expect. Then they can write code to handle these.

```
# sqrt is the function we're consuming/calling

try:
  sqrt(9)
  sqrt(-1) # we expect our function to return an exception
except ValueError as e: # this is error-handling code on the consumer's side
  # print info
```

### Good practices

1. Use common or existing exception types when possible instead of creating custom exceptions.
2. Don't guard against type errors.
3. Ask for forgiveness later: don't check for all possible pre-conditions before executing code. Simply execute the code and have a `except` block deal with any issues.


### Types of Python Exceptions

```
BaseException
    SystemExit
    KeyboardInterrupt
    GeneratorExit
    Exception
        StopIteration
        ArithmeticError
            FloatingPointError
            OverflowError
           ZeroDivisionError
        AssertionError
        AttributeError
        BufferError
        EnvironmentError
            IOError
            OSError
                WindowsError (Windows)
                 VMSError (VMS)
        EOFError
        ImportError
        LookupError
            IndexError
            KeyError
        MemoryError
        NameError
            UnboundLocalError
        ReferenceError
        RuntimeError
            NotImplementedError
        SyntaxError
            IndentationError
                TabError
        SystemError
        TypeError
        ValueError
            UnicodeError
                UnicodeDecodeError
                UnicodeEncodeError
                UnicodeTranslateError
        Warning
            DeprecationWarning
             PendingDeprecationWarning
             RuntimeWarning
            SyntaxWarning
             UserWarning
             FutureWarning
             ImportWarning
            
            UnicodeWarning
             BytesWarningException
```

### Custom Exceptions

To create a custom exception:

```
class MyError(Exception):
    pass
```

This will make MyError a subclass of Exception.

You can pass along information in the exception which can be accessed through the handler:

```
try:
    raise MyError("Some information about what went wrong")
except MyError as error:
    print("Situation:", error)

=> Situation: Some information about what went wrong
```

If there is multiple arguments, they are available as a tuple:

```
try:
    raise MyError("Some information", "my_filename", 3)
except MyError as error:
    print("Situation: {0} with file {1}\n error code: {2}".format(
        error.args[0],
 error.args[1], error.args[2]))

=> Situation: Some information with file my_filename
error code: 3
```

## Classes

### Class Basics

```
class Flight:
    # Define an initializer, which is not a constructor. It modifies an already-created object.
    def __init__(self, number):
        self._number = number # prefixed with an underscore because it's an implementation detail. It is distinct from the #number instance method
   
    # Defining an instance method
    def number(self):
        return self._number

f = Flight(16)
f.number() => 16
```

### Class and OO Example

```
class Flight:
    def __init__(self, number, aircraft):
        self._number = number
        # Example of composition
        self._aircraft = aircraft
   
    def number(self):
        return self._number

    def aircraft_model(self):
        # This follows the Law of Demeter because
        # the Flight class is delegating the model() call to the 
        # Aircraft class instead of reaching in: Flight().aircraft().model()
        return self._aircraft.model()

class Aircraft:
    def __init__(self, registration, model, num_rows, num_seats_per_row):
        self._registration = registration
        self._model = model
        self._num_rows = num_rows
        self._num_seats_per_row = num_seats_per_row

    def registration(self):
        return self._registration

    def model(self):
        return self._model

aircraft = Aircraft("123", "Boeing 777", num_rows=100, num_seats_per_row= 9)
flight = Flight("BA796", aircraft)

flight.aircraft_model => "Boeing 777"
```

### Class Variables

A class variable is associated with a class. To create one, you place it in the class body and refer to it by `ClassName.variable_name`.

```
class Circle:
    pi = 3.14159
    def __init__(self, radius):
        self.radius = radius
    def area(self):
        return self.radius * self.radius * Circle.pi
```

Better yet, you can make use of the special `__class__` attribute:

```
class Circle:
    pi = 3.14159
    def __init__(self, radius):
        self.radius = radius
    def area(self):
        return self.radius * self.radius * self.__class__.pi
```

However, note an oddity with class variables. If an instance variable is called, but doesn't exist, Python will attempt to find class variables with the same name. Some people make use of this to avoid using default values. Python will then create an _instance variable_ for the object, which will differ between objects.

### Static Methods and Class Methods

These methods are invoked on the class itself. The primary difference is class methods implicitly pass along the class they belong to, so you don't have to hardcode it. This is nice so subclasses can refer to themselves and not their parents.

**Example of a static method**

```
"""circle module: contains the Circle class."""
class Circle:
    """Circle class"""
    all_circles = []
    pi = 3.14159
    def __init__(self, r=1):
        """Create a Circle with the given radius"""
        self.radius = r
        self.__class__.all_circles.append(self)
    def area(self):
        """determine the area of the Circle"""
        return self.__class__.pi * self.radius * self.radius

    @staticmethod
    def total_area():
        """Static method to total the areas of all Circles """
        total = 0
        for c in Circle.all_circles:
            total = total + c.area()
        return total


>>> import circle
>>> c1 = circle.Circle(1)
>>> c2 = circle.Circle(2)
>>> circle.Circle.total_area()
15.70795
>>> c2.radius = 3
>>> circle.Circle.total_area()
31.415899999999997
```

**Example of a class method**

```
"""circle_cm module: contains the Circle class."""
class Circle:
    """Circle class"""
    all_circles = []
    pi = 3.14159
    def __init__(self, r=1):
        """Create a Circle with the given radius"""
        self.radius = r
        self.__class__.all_circles.append(self)
    def area(self):
        """determine the area of the Circle"""
        return self.__class__.pi * self.radius * self.radius

    @classmethod
    def total_area(cls):
        total = 0
        for c in cls.all_circles:
            total = total + c.area()
        return total
>>> import circle_cm
>>> c1 = circle_cm.Circle(1)
>>> c2 = circle_cm.Circle(2)
>>> circle_cm.Circle.total_area()
15.70795
>>> c2.radius = 3
>>> circle_cm.Circle.total_area()
31.415899999999997
```

### Inheritance

```
# This is an Abstract Base Class because it is not useful on it's own
# It requires a seating_plan method, which is defined on the child classes
class Aircraft:

    def self.__init__(self, registration):
        self._registration = registration

    def registration(self):
        return self._registration

    def num_seats(self):
        rows, row_seats = self.seating_plan()
        return len(rows) * len(row_seats)

# Defining inheritance
class AirbusA319(Aircraft):

    def model(self):
        return 'Airbus A319'

    def seating_plan(self):
        return range(1, 23), 'ABCDEF'

class Boeing777(Aircraft):

    def model(self):
        return 'Boeing 777'

    def seating_plan(self):
        return range(1, 56), 'ABCDEFGHJK'
```

### OO Principles in Python

Use Function Objects: Don't feel compelled to create classes without good reason. You can achieve good OO with simple functions. Remember functions are objects, too.

Tell, Don't Ask: We tell objects what to do; we don't ask for their state.

Polymorphism: Using objects of different types through a common interface.

Duck Typing: An object's fitness for purpose is determined by the attributes the object has at the **time of use**.

## Object Internals and Custom Attributes

When used on an object, the built-in [dir](https://docs.python.org/3/library/functions.html#dir) function returns a list of valid attributes for the object.

One of the attributes is `__dict__`, which returns a dictionary of our object's attributes as keys. You can actually modify (create, modify or delete) the object's attributes directly with this dictionary. However, it's best to use the following methods to do this:

* `getattr(object, name)`: Returns the value of the attribute. `getattr(x, 'foobar')` is equivalent to `x.foobar`. 
* `hasattr(object, name)`: Returns whether the object has the attribute
* `delattr(object, name)`: Deletes the attribute.
* `setattr(object, name, value)`: Sets the attribute.

### Customizing Attribute Access

There are two methods that are invoked during attribute access, which allow for customization during attribute lookup, deletion or setting:

* `__getattr__`: A fallback. Invoked after the requested attribute/property is not found by normal lookup.
* `__getattribute__`: Preemptive. Invoked instead of normal lookup.
* `__setattr__`: Preemptive. Invoked during normal attribute setting.
* `__delattr__`: Preemptive. Invoked during attribute deletion.

## Files and Resources

### Working with files:

Useful methods:
* Open a file: `open()`
* Write to a file: `write()`
* Closing a file: `close()`
* Move the file cursor to a specific part of the file: `seek(position)`
* Read a line: `readline()`
* Read all lines into a list: `readlines()`
* Write an iterable series of lines: `writelines()`

### Files as Iterators

```
f = open('filename.txt', mode='rt', encoding='utf-8') 
for line in f:
    print(line)
f.close()
```

### Context Managers

Used for resource clean-up. `open()` returns a context manager, for example.

There is no need to close the file using context managers.

```
with open('filename.txt', mode='rt', encoding='utf-8') as f:
    ## process file
```

`with` blocks work with any object that supports the context manager protocol. Context managers are actually syntactic sugar for a complex try-except-finally implementation.

## Documentation

You can retrieve the docstring from within Python with `__doc__`: `print(repr(palindrome.__doc__))`

Guidelines:
* Write documentation for every module, class and function using docstrings. Keep them up to date as your code changes.
* For modules, introduce the contents of the module and any important classes or functions all users should know about.
* For classes, document behavior, important attributes and subclass behavior in the docstring following the `class` statement.
* For functions and methods, document every argument, returned value, raised exception and other behaviors in the docstring following the `def` statement.

## Python libraries

### pip

```
# Basic syntax
pip install requests
pip uninstall requests

# Install from a repository; for example to
# test an unreleased version of a package
pip install -e git+http://github.com/package_name/#egg-packagename

# Upgrading
pip install --upgrade requests

# Use a specific version
python3.6 -m pip install requests==2.11.1
python3.6 -m pip install requests>=2.9

# Install the package in your home directory
# to avoid polluting the entire OS
pip install --user requests

# List packages you've already installed
pip freeze


```

### Virtual Environments

Self-contained directory structure that contains the python installation and its additional packages. Since it's self-contained, the libraries and modules in a virtual environment can't conflict with those in the main system or other venvs.

```
# Create virtual environment
python3.7 -m venv test-env

# Activate virtual environment
source test-env/bin/activate

# Inside the environment, you can use pip to manage packages as a standalone command
pip install requests

# Deactivate virtual environment* 
deactivate
```

### Useful Standard Library Modules and other libraries

* argparse and docopt: parsing command line arguments
* atexit: allows you to register functions for your program to call when it exits
* bisect: provides bisection algorithms for sorting lists
* calendar: date-related functions
* codecs: encoding and decoding data
* collections
* copy: copying data
* coverage: determine the % of code paths executed in your tests
* csv
* datetime
* fnmatch: matching unix-style filename patterns
* concurrent: async computation
* glob: matching unix-style path patterns
* io: io streams; also includes StringIO
* json
* logging
* multi-processing: allows you to run multiple sub-processes from your application, while providing an API that makes them look like threads
* operator: functions implementing basic Python operators to use as lambda functions
* os
* pathlib[https://docs.python.org/3/library/pathlib.html]
* pprint
* random
* re
* sched: event scheduler without using multi-threading
* select: access to the `select()` and `poll()` functions for creating event loops
* shutil: high-level file functions
* signal: handling POSIX signals
* sys, tty, termios: system and platform-specific modules
* tarfile[https://docs.python.org/3/library/tarfile.html]
* tempfile: creating temporary files and directories
* threading: high-level threading functionality
* uuid
* zipfile[https://docs.python.org/3/library/zipfile.html]

### tox

Runs unit tests in a clean virtual environment under multiple Python versions.

A typical `tox.ini` file:

```
[testenv]
deps=pytest # if a package not installed is needed to run the command
commands=pytest
```

`tox` will re-create the environment, install the new dependency and run the command.

To install many dependencies, use the `rfile` syntax.

Managing environments:

```
[tox]
envlist=py35,py36,pypy # specify the environments you want tox to run; this file will run these three envs plus testenv:py36-coverage

[testenv] # defines parameters for all venvs managed by tox
deps=pytest
commands=pytest

# you can define new environments with [testenv:_envname_]
[testenv:py36-coverage]
# this is using string interpolation to read any value in the tox file with {[env_name]variable_name
deps={[testenv]deps}
     pytest-cov
commands=pytest --cov=myproject
```

Finally, if you install the `detox` package, tox will run all environments in parallel instead of sequentially.

## Pytest

Good options:
* `-v` flag for verbose output

### Skipping tests

Skipping tests unconditionally and conditionally:

```
@pytest.mark.skip("Do not run this")
def test_false():
    assert False

# skip based on a condition
@pytest.mark.skipif(mylib is None, reason="mylib is not available")
def test_mylib():
    assert mylib.foobar() == 42

# you can even skip at runtime
def test_skip_at_runtime():
    if True:
        pytest.skip("Finally I don't want to run it.")

```

### Filtering tests

There are a few ways to filter tests:

* Simply passing the filename or directory as a command line argument to pytest
* `-k` flag to filter for a specific test: `pytest -v -k test_fail`
* Using the `pytest.mark` decorator

```
@pytest.mark.dicttest
def test_something():
    a = ['a', 'b']
    assert a == a

# To filter for tests marked as dicttest
pytest -v -m dicttest

# and even do more complex queries, including booleans such as and, or and not
pytest -v -m 'not dicttest'
```

### Running tests in parallel

The `pytest-xdist` plugin allows you to run tests in parallel. You can pass in the number of processes:

```
pytest --numprocesses=4
```

or simply let it determine how many CPUs your machine has:

```
pytest --numprocesses=auto
```

### Fixtures: Creating Objects for Tests

Fixtures are created before a test starts and deleted after it's complete. They are simple functions that return the desired objects.

```
# Simple fixture

@pytest.fixture
def database():
  return <database connection>

def test_insert(database):
  database.insert(123)

# Use generator in a fixture to tear down the fixture

@pytest.fixture
def database():
  db = <database connection>
  yield db
  db.close()

def test_insert(database):
  database.insert(123)

# Specify the scope the fixture should persist
# this fixture will be used for all test functions in the module

@pytest.fixture(scope='module')
def database():
  db = <database connection>
  yield db
  db.close()

# Mark some fixtures as automatically used before running tests
# in a module or class

@pytest.fixture(autouse=true)
def change_user_env():
  curuser = os.environ.get('USER')
  os.environ["USER"] = "foobar"
  yield
  os.environ["USER"] = curuser

def test_user(): # you don't need to pass the fixture in
  assert os.getenv("USER") == "foobar"

def test_insert(database):
  database.insert(123)
```

To see a list of fixtures in your tests:

```
pytest --fixtures
```

### Parameterized Test Scenarios

```
@pytest.fixture(params=["mysql", "postgresql"])
def database(request):
  d = myapp.driver(request.param)
  d.start()
  yield d
  d.stop()

def test_insert(database):
  database.insert("somedata")
```

## Controlling Tests Using Mocking

Any attribute accessed on a `mock.Mock` object is dynamically created at runtime; any value can be set to such an attribute.

```
from unittest import mock
m = mock.Mock()
m.some_attribute = "hello world"
m.some_attribute => "hello world"
```

You can dynamically create a method on a mock object as well.

```
from unittest import mock
m = mock.Mock()
m.some_method.return_value = 42
m.some_method() => 42

# it can also take in any arguments
m.some_method("with", "arguments") => 42
```

You can define mocks to have side effects as well

```
from unittest import mock
m = mock.Mock()

def print_hello():
  print("hello world")
  return 42

# The some_method function will have a side effect of calling print_hello
m.some_method.side_effect = print_hello
m.some_method()
  => "hello world"
  => 42

# we can also inspect how many times it was called
m.some_method.call_count => 1
```

Asserting methods were called with the action/assertion pattern

```
from unittest import mock
m = mock.Mock()

m.some_method('foo', 'bar')
m.some_method.assert_called_once_with('foo', 'bar') => True

# Use mock.ANY if you don't know the arguments to be passed
m.some_method.assert_called_once_with('foo', mock.ANY) => True
m.some_method.assert_called_once_with('foo', 'baz') => False
```

Patching a function, method or object from an external module


Context manager version: This replaces the target function with the function we provide so the code executed inside the context uses that patched method.

```
from unittest import mock
import os
def fake_os_unlink(path):
  raise IOError("testing")

with mock.patch('os.unlink', fake_os_unlink):
  os.unlink('foobar') => raises IOError with testing message
```

Decorator version: Replaces the target function within the context of an entire test function.

```
from unittest import mock

import pytest
import requests

class WhereIsPythonError(Exception):
  pass

def is_python_still_a_programming_language():
  try:
    r = requests.get("http://python.org")
  except IOError:
    pass
  else:
    if r.status_code == 200:
        return "PYthon is a programming language" in r.content
  raise WhereIsPythonError("Something bad happened")

def get_fake_get(status_code, content):
  m = mock.Mock()
  m.status_code = status_code
  m.content = content

  def fake_get(url):
    return m

  return fake_get

def raise_get(url):
  raise IOError("Unable to fetch url %s" % url)

@mock.patch('requests.get', get_fake_get(
  200, 'Python is a programming language for sure"))
def test_python_is():
  assert is_python_still_a_programming_language() is True

@mock.patch('requests.get', get_fake_get(
  200, 'Python is no more a programming language for sure"))
def test_python_is_not():
  assert is_python_still_a_programming_language() is False

@mock.patch('requests.get', get_fake_get(404, 'blah"))
def test_bad_status_code():
  with pytest.raises(WhereIsPythonError):
    is_python_still_a_programming_language()

@mock.patch('requests.get', raise_get)
def test_ioerror():
  with pytest.raises(IOError):
    is_python_still_a_programming_language()
```

Testing tips:
* Separate out concerns and don't do multiple things in one place; this makes code reuse natural and makes it easier to put test double in place.
* Take a purely functional approach when possible: ie, a single method should either be a pure function or change some state, but never do both. Then it's much easier to test the specific thing the function is doing. You can replace the calculation logic for test to provoke corner case behavior and use mocks and test doubles to check the expected state propagation occurs.
* For deeply layered stacks with complex cross-behavioral dependencies, you want to evolve the code so the contract between layers is simple, predictable and replaceable (particularly for testing).

## Organizing Large Programs

### Modules

* Normally a single file
* Loaded with `import`
* Represented with `module` objects
* Python locates modules in two ways:
  * From the list of paths is the `sys.path` module. This is a list of directories that Python searches through in order.
  * From the `PYTHONPATH` environment variable. This is a list of paths added to `sys.path` when Python starts.

### Packages

* Just a special module that can contain other modules, and allow you to define hierarchies of nested modules.
* Packages have a special `__path__` method that is a list of search paths of nested modules.
* A package is nothing more than a directory that contains a `__init__.py` file.
  * `__init__.py` files, which establish a module, are technically not needed for Python 3.3+. But they do provide a powerful tool for package initialization.
* By importing a package, and then calling the `.__file__` attribute on the package, it will return the `__init__.py` file for the package.

![Packages vs. Modules](https://github.com/paulghaddad/dotfiles/blob/master/images/python/modules_v_packages.png)

### Good Articles

[Python Itertools](https://realpython.com/python-itertools)