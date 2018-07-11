# Principles

## Meaningful Names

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

