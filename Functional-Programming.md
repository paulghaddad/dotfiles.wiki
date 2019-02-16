* [First Class Functions](#first-class-functions)

***

# First Class Functions

Examples in Python:

```
# Function Composition

def f(x):
    return x + 2

def g(h, x):
    return h(x) * 2

print(g(f, 42)) # 88

# Closure

def addx(x):
    def _(y):
        return x + y
    return _

add2 = addx(2)
add3 = addx(3)

print(add2(2), add3(3)) # (4, 6)

# Currying

def f(x, y):
    return x * y

def f2(x):
    def _(y):
        return f(x, y)
    return _

print(f2(2)) # function
print(f2(2)(3)) # 6
```