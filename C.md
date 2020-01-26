* [Working with C](#working-with-c)
  * Compiling
* [Principal Structure of Programs](#principal-structure-of-programs)
  * Grammar
* [Control Flow](#control-flow)
* [Types and Operators](#types-and-operators)
* [Basic Values and Data](#basic-values-and-data)
* [Derived Data Types](#derived-data-types)
* [Functions](#functions)
  * [main](#main)
* [C Library Functions](#c-library-functions)
  * [Input, Output and File Manipulation](#input-output-and-file-manipulation)

***

# Working with C

## Compiling

There are three compilers to consider:
* c99
* clang
* gcc

Flags:
* `Wall`: warn about all issues
* `Werror`: make any warnings errors, and in turn, fail on compilation

[gcc documentation on -W](https://gcc.gnu.org/onlinedocs/gcc-4.6.3/gcc/Warning-Options.html)

# Principal Structure of Programs

## Grammar

A C program consists of the following grammar elements:
* Special words: Part of the C language, ie, `#include`, `int`, `return`.
* Punctuation:
  * Five kinds of brackets: `{} () [], /* */, <>`
  * Two kinds of separators or terminators: `,` and `;`
* Comments: two kinds: `/* ... */` and `//`
* Literals: Fixed values that we defined, such as `4` and `"element zu"`.
* Identifiers: Names that we or the C standard give to certain entities: ie, `A`, `i`, `main`, `size_t` and `EXIT_SUCCESS`.
  * Data objects: Variables, such as `A`, `i`
  * Type aliases: Specify the type of a new object, such as `size_t`, and end with a trailing `_t`
  * Functions: `main` and `printf`
  * Constants: `EXIT_SUCCESS`
* Functions
* Operators

### Declarations

Before an identifier can be used in a program, it must be declared, to give the compiler information about its type.

* All identifiers in a program must be declared.

```
int main(void);
double A[5];
size_t i;
```

### Scopes

Two types:
* Block Scope: inside a function definition or inside a construct delimited by `{ ... }`, such as a `for` loop.
* File Scope: Such as `main`, that is not within `{ ... }`. Identifiers in this scope are known as globals.

### Definitions

Declarations only specify the kind of object an identifier refers to, not what the concrete value is, nor where it can be found. This is the **definition**.

* Declarations specify identifiers; definitions specify objects.

* An object is defined at the same time it is initialized

```
// This is a declaration  of i that also defines the object it refers to
// It also tells the compiler to store the value
size_t i = 0
```

This is another initializer. Note that it is missing the element at position 2, and by default, it will be initialized to 0.

```
double A[5] = {
  [0] = 9.0,
  [1] = 2.9,
  [4] = 3.E+25,
  [3] = .00007,
}
```

### Statements

Statements are actions using identifiers. There are three main flavors:
* Iteration: such as a `for` loop.
* Function calls
* Function return

An important point about function calls is that C uses **call by value** for function arguments, not **call by reference**. The former doesn't change the argument, whereas the latter can. While C doesn't use call by reference, it uses pointers to pass control of a variable to a function (and change it).

# Control Flow

There are five conditional statements:
* `if`
* `for`
* `while`
* `do`
* `switch`

Note when evaluating conditions in such statements:
* The value 0 represents logical false.
* Any value different from 0 represents logical true.
* Don't compare to 0, false or true; instead use the type system

Also, all scalars have a truth value

![](https://github.com/paulghaddad/dotfiles/blob/master/images/c/scalar_types.png)

The following keywords are also useful in iteration statements:
* `break`: stops and exits the loop
* `continue`: exits the current iteration of the loop, but then goes back to the condition and possibly enters the loop on a subsequent iteration

## do

The condition is first checked after the do statement is executed once. Also note the trailing semicolon;
```
do {
  x *= (2.0 - a*x);
} while (fabs(1.0 - a*x) >= eps);
```

## Switch

```
switch (arg) {
  case 'm': puts "this is m");
            break;
  case 'n': puts "this is n");
            break;
  default: puts ("This is the default");
}
```

Note that once you jump into a block, execution continues until you reach a `break` or the end of the block. In this case, if count is `3`, all statements after `case 3` will be executed:

```
switch (count) {
  default: puts ("++++...++++");
  case 4: puts ("++++");
  case 3: puts ("+++");
  case 2: puts ("++");
  case 1: puts ("+");
  case 0:;
}

/// Output:
+++
++
+
```

Caveats:
* `case` values must be integer constant expressions
* `case` labels must not jump beyond a variable definition

# Standard Library Functions

Useful functions from `<stdlib.h>`:
* `strtod`: Convert string to double

Useful functions from `<stdio.h>`:
* `puts`: Outputs a line with the string that is passed as an argument

# Types and Operators

`size_t` are values that correspond to "sizes". It represents values in the range 0 to `SIZE_MAX`.

The following tables show the operators for:
* values
* objects
* types

![Value Operators](https://github.com/paulghaddad/dotfiles/blob/master/images/c/value_operators.png)

![Object Operators](https://github.com/paulghaddad/dotfiles/blob/master/images/c/object_operators.png)

![Type Operators](https://github.com/paulghaddad/dotfiles/blob/master/images/c/type_operators.png)

## Increment/Decrement operators

```
Prefix version
++x: Do the operation first and then return the result, similar to x+=1

Postfix version
x++: Return the value before the operation and perform the object modification afterwards
```

## Other Operators

* Note that division between two integers will truncate the result. So `5/9 => 0`. But if an integer is divided by a float, the result will be a float.

## Booleans

Remember that `false` and `true` are fancy names for `0` and `1`. Any logic operator like `a and b` returns `false` or `true`.

# Basic Values and Data

## Abstract State Machine

* All values are numbers or translate into numbers in C.
* All values have a type that is statically determined.
* Possible operations on a value are determined by its type.
* A value's type determines the results of all operations.

Basic Types

There are two different classes of numbers, each with two subclasses:
* Unsigned integers
* Signed integers
* Real floating point numbers
* Complex floating point numbers

They differ according to their precision, which is the range of values they can hold.

![](https://github.com/paulghaddad/dotfiles/blob/master/images/c/table_5-1.png)

* Remember that `char` and `bool` types are simply narrow integer types.
* Use `size_t` for sizes, cardinalities or ordinal numbers.
* Use `unsigned` for small quantities that can't be negative.
* Use `signed` for small quantities that bear a sign.
* Use `ptrdiff_t` for large differences that bear a sign.
* Use `double` for floating-point calculations.
* Use `double complex` for complex calculations.

## Implicit Conversions

For most mixed operations between values of different types, whenever the range of one type fits into the range of the other, the result has the type of the wider range.

* Avoid operations with operands of different signedness.
* Use unsigned types whenever you can.
* Choose your arithmetic types such that implicit conversions are harmless.

## Explicit Casting

To cast an expression to a type (this won't affect the type of the components of the expression):

```
(type-name) expression

(double) n // n is unchanged
```

## Named Constants

* All constants with a particular meaning must be named, and all constants with different meanings must be distinguished.
* An object of `const`-qualified type is read-only.

To create an array of constant strings, we don't use `char const[]`. Instead, we use `char const*const`:

```
char const*const bird[3] = {
  "raven",
  "magpie",
  "jay",
};
```

## Enumerations

An enumeration is a list of constant integer values that allows us to associate constant values with names, and is an alternative to `#define`.

```
enum digit { NO, YES };
```

The first name has the value 0, the second 1, and so on., unless specified:

```
enum days { SUN = 1, MON, TUE, WED, THU, FRI, SAT }; // MON is 2, etc
```

# Derived Data Types

## Arrays

* Arrays are not pointers, although they are closely related.

To declare:

```
double a[4];

// multi-dimensional arrays
double C[M][N];
```

Array operations:
* An array in a condition evaluates to `true`
* Arrays can't be compared.

There are two types of arrays: Fixed-Length Arrays and Variable-Length Arrays

* The length of an FLA is determined by an integer constant or by an initializer.

Initializers:

```
double E[] = { [3] = 42.0, [2] = 37.0 } // positions 0 and 1 are initialized to 0.0
double F[] = { 22.0, 17.0, 1.0 };
```

You can use the `sizeof` operator to calculate the length of an array:

```
(sizeof A) / (sizeof A[0])
```

When arrays are passed as parameters, they are passed by reference.

A string is simply an array of chars terminated by 0.

To initialize a string:

```
// These four are all equivalent:
char jay0[] = "jay";
char jay1[] = { "jay" }
char jay2[] = { 'j', 'a', 'y', 0 };
char jay3[4] = { 'j', 'a', 'y', };

// This is not a string since it isn't 0 terminated

char jay2[] = { 'j', 'a', 'y' };
char jay3[3] = { 'j', 'a', 'y', };
```

Also note that a character constant like `'x'` is different than a string containing a single letter: `"x"`. The former is an integer used to produce the numeric value of the letter `x` in the machine's character set. The latter is an array of characters than contains one character plus the null character.

### Functions from string.h

Operate on char arrays:
* memcpy
* memcmp
* memchr

String functions:
* strlen
* strcpy
* strcmp
* stroll
* strchr
* strspn
* strcspn

# Functions

## Simple Functions

Prototype: the declaration and definition, including a parameter type-list and a return type.

* All functions must have prototypes.
* A function's `return` must be consistent with its type.

Use `void` in two cases:
* a definition or prototype that doesn't take in any parameters.
* the function doesn't return a value

## main

* Only use one of the following prototypes:

```
int main(void);
int main(int argh, char* argv[argc+1]);
```

* Use `EXIT_SUCCESS` or `EXIT_FAILURE` as return values for `main`.
* You can call `exit(s)` inside `main` to terminate early. It is equivalent to `return s`.
* For the arguments to `main` in the second version, all arguments are transferred as strings.
* `argv[0]` holds the name of the program invocation.

# C Library Functions

Functions defined in a C library have one or both of the following properties:
* Platform abstraction layer: abstracts over platform-specific implementations such as files, IO, etc. `puts` is an example.
* Basic tools: Work the same across platforms and implement common tasks, such as `strtod`.

`printf` is an example of having both properties. It generates a string (basic tools) and then outputs it (platform-specific).

The table below lists common C library headers:

![C Library Headers](https://github.com/paulghaddad/dotfiles/blob/master/images/c/c_library_headers.png)

## Input, Output and File Manipulation

* `puts`: simply outputs a string with no formatting
* `putchar`: output a character
* `printf`: simply outputs a string with formatting

Format specifications for `printf` and similar functions:

When selecting the specifier, there are normally multiple options to choose from. Use the one most appropriate for the _meaning_ of the value the output should convey.

* Use `%d` and `%u` for integer values.
* Use `%x` for bit patterns.
* Use `%g` to print floats.

The modifier, `LL`, specifies the width of the type. Using an inappropriate width my lead it to read more or fewer bytes. For this reason, `%zu` is very common.

The width, `WW`, and `.PP` controls the appearance of a value. For example:
* `%20.10g` specifies an output field of 20 characters with at most 10 significant digits.

Use `%+d`, `%#X` and `%a` for conversions that are later read from a file.

![ Format specifiers for printf and similar functions](https://github.com/paulghaddad/dotfiles/blob/master/images/c/table_8-7.png)

![Hexadecimal values and bit patterns](https://github.com/paulghaddad/dotfiles/blob/master/images/c/table_8-8.png)

![Format modifiers for printf and similar functions](https://github.com/paulghaddad/dotfiles/blob/master/images/c/table_8-9.png)

![Format flags for printf and similar functions](https://github.com/paulghaddad/dotfiles/blob/master/images/c/table_8-10.png)