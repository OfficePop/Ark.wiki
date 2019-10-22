Ark is a programming language inspired by Lisp syntactically. The language is dynamically and strongly typed, meaning that a variable can not be implicitly converted to another type, and that any variable can hold any type.

**Note:** The words *terminal*, *shell*, and *command line* might be used compatibly in this article.

# Using the command line

ArkScript programs are compiled and launched through the command line:
* On Windows, press `Win` + `R`, then type `cmd` and press return: a black window with a blinking cursor will spawn.
* On Linux, press `CTRL` + `ALT` + `T` to open a terminal.

Then, type `Ark filename-here.ark` to execute your program. Ark programs are self-compiling, so no further is required.

# Comments

A comment is a piece of code which isn't read by the compiler, thus isn't executed. They can be leveraged as notes or reminders for what a particular block of code does.

Comments are written as follows:

```
#This is a comment!

# This is also a comment
# bla # bla # this is still valid
```

# Numbers

These are valid Ark numbers: `42`, `+4`, `-12.4`.  
These are **invalid** Ark numbers: `42e10`, `12,4`.

The largest value a number can hold in Ark is `1.79769e+308`.

# Booleans

Often, we need flags to say "yes", "no", or "empty". So we have `true`, `false`, and `nil` respectively.

# Strings


Strings are written using double quotes `"`, example: `"Hello, world!"`.

Unlike other languages, there aren't any *escape chars* in Ark, meaning that `\n` can't be used to add a new line in a string. To have a multi-line string, we would just write:

```
"Hello, world!
this is
a
multi-line
string!"
```

# Lists

Lists in Ark are heterogeneous, meaning that they can hold different types.

Examples:

```
[1 2]  # This is a list of 2 elements.
[ 1 4 "hello"]  # This is also a valid list, this time of 3 elements.

# We can also write lists using the longer notation:
(list 1 2 "hello" -4)
```

The notations `[...]` and `(list ...)` are interchangeable.

# Variables

In Ark, there are 2 types of "variables": *mutables* and *immutables*.

The immutable variables can't be modified or redefined, while mutable variables can. 

Example:

```clojure
(let a 12)  # Immutable variable.
(let a "hello")  # Cannot redefine constant.
(set a "world")  # Cannot modify constant.

(mut b [12 42 64])  # Mutable variable.
(mut b "hello")  # Operation is allowed.
(set b "ArkScript is cool!")  # Operation is allowed.
```

As demonstrated, a `mut` value, once defined, can be modified by typing `mut` or `set`. It's recommended to use `set` since it performs several internal checks where `mut` does not.    

`mut` can be used to redefine another mutable variable in case of loops:

```clojure
(while true (begin
    (let a 10)  # Error: Cannot use let to redefine a variable.
    # We would have to use mut instead, or put the definition outside
    # the loop, because the code is executed each time the loop runs.
))
```

# Displaying text in the terminal

We can display text (or numbers, booleans...) using the built-in function `print`:

```clojure
(print "hello world")  # Outputs hello world.

(let a 12)
(print a "hello" [42]) # a hello ( 42 )
```

The print function adds a space between each elements, and a new line at the end of the line.

**Note:** Lists are textually represented between `(` and `)`, values being separated by spaces. There are spaces before the closing paren and after the closing one, but there is no need to put those spaces when defining a list (That is, `[1 2 3]` and `[ 1 2 3 ]` are both valid and represent the same values).

----

[Next](Creating-your-first-program)
