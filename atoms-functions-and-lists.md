# Atoms, Functions and Lists

#### Atoms and S-Expressions

The most basic Lisp object is the _atom_. An atom can be a number (e.g., `10`, `3.1415`) or a symbol (e.g., `+`, `SETQ`, `REVERSE`).
You can assign a value or function to an atom and use the atom to refer to it.
Some atoms' definitions come built into the language, like `+` for the arithmetic addition function, or `PROMPTWINDOW` for
the prompt window.

#### Lists

A _list_ is an ordered collection of objects.  They are fundamental to the
language: the name Lisp comes from "List Processing." 

A list can contain atoms, such as numbers or symbols, and other lists.  We use lists to
hold structured data and, just as importantly, to represent Lisp programs.

One of Lisp's special powers is _homoiconicity_ - the ability to represent both code and data
using the same structure: lists. Most programming languages let us automate the manipulation of
data. In Lisp, we can go further: we can manipulate our code as data.
This lets us write programs that inspect, transform, and generate other programs.
Pretty cool!

Lists are built of pairs of objects.  The `CONS` function (from "construct")
creates a pair, or a **cons cell**.  A cons cell contains two parts:

* The **CAR**, the first element
* The **CDR**, the second element

These are historical terms that have persisted from the earliest Lisp implementation.
To make them easier to read, Common Lisp also defines `FIRST` as an alias for `CAR` and `REST`
as an alias for `CDR`.

Every list in Lisp is made of cons cells linked together.
A single cons cell can hold atoms or other cons cells in either its CAR or CDR.
Lists end when a CDR is `NIL`.

{% hint style="info" %}
The examples in this section assume you're using an Interlisp Exec and have set your
readtable to `XCL`. See [how to do this here.](understanding-and-navigating-the-interface.md#who-line)
{% endhint %}

Lisp writes lists as a left parenthesis (`(`) followed by the list's contents, if any, and ending with
a right parenthesis (`)`).

For example:

* `(CONS 1 2)` produces the _dotted pair_ `(1 . 2)`. Here `1` is the CAR and `2` is the CDR.
* `(LIST 1 2 3)` produces `(1 2 3)`, which is shorthand for `(CONS 1 (CONS 2 (CONS 3 NIL)))`.
Each cons cell links one element to the rest of the list.
* `(LIST 1 2 (LIST 3 4))` produces `(1 2 (3 4))`. Lists can contain other lists.

The `LIST` function is a convenient way to build a chain of cons cells.

#### S-expressions

Atoms and lists are collectively known as "symbolic expressions," more
commonly called "s-expressions."  You'll come across this term a lot in Lisp.

In other words, atoms are s-expressions and lists are s-expressions that contain other s-expressions.
`(A (B C) D)` is a list containing three s-expressions: `A`, `(B C)`, and `D`.

#### Functions

You probably already know what functions are if you're coming from another programming language.
Functions help us organize our code and save us the trouble of repeating ourselves.
Think of them as an easy way to ask the computer to complete a complex task. Rather than describing
the task every time, we describe it once and call it by its name when needed. It's good practice to give
functions simple but descriptive names.

In Lisp, a function has three key components:

1. A name so we can _call_ (run) it. Calling a function tells the computer to start the task.

2. The function's _arguments_, also called parameters.

3. "Forms" that lay out the logic the function should execute.
Think of forms as logic encapsulated as lists that uses the arguments passed.

In Interlisp, we can define a function with `DEFINEQ`.

`(DEFINEQ (MY-FUNCTION (X Y) (PRINT X) (PRINT Y)))` defines a function called `MY-FUNCTION`
with the arguments `X` and `Y` and two forms, `(PRINT X)` and `(PRINT Y)`.
When it runs it will call the built-in `PRINT` function twice, executing
`(PRINT X)` and `(PRINT Y)`.

We call functions by enclosing them in parentheses with the data we're _passing_ them:
`(MY-FUNCTION 10 20)`.

{% hint style="info" %}
When you try this out, make sure you are in an Interlisp Exec. `DEFINEQ` is specific to Interlisp.
{% endhint %}

`(DEFINEQ (RETURN-SEVEN () (+ 3 4)))` defines a function that returns the value `7` when
it's called.  It accepts no (`()`) arguments. The expression `(+ 3 4)` is the last (and only!) form in
the function body.

{% hint style="info" %}
Refer to the [Interlisp Reference Manual's](https://interlisp.org/documentation/IRM.pdf) _Function Definition, Manipulation and Evaluation_
chapter to learn more about functions!
{% endhint %}




