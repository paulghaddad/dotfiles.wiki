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