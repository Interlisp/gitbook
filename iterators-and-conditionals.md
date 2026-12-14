# Iterators and Conditionals

Medley offers a set of useful functions and operators for conditionals and loops (e.g., `COND`, `IF`,
`AND`, `OR`, `FOR`, `WHILE`). It also provides us with functions to compare values
and understand their types.

You can refer to the [IRM](https://interlisp.org/documentation/IRM.pdf)'s _Lists and Iterative Statements_ chapter for an exhaustive list of
available options. Here are some examples:

`(FLOATP X)`: Returns `X` if `X` is a floating point number. Otherwise, it returns `NIL`.

`(NUMBERP X)`: Returns `X` if `X` is a number of any type. Otherwise, it returns `NIL`.

`(STRINGP X)`: Returns `X` if `X` is a string. Otherwise, it returns `NIL`.

`(EQP X Y)`: Returns T if `X` and `Y` are numbers and equal in value. Otherwise, it returns `NIL`.

`(EQUAL X Y)`: Returns T if X and Y are numbers with equal value, or strings with the same sequence of
characters, or lists where CAR of X and Y and CDR of X and Y are equal. Otherwise, it returns `NIL`.

{% hint style="info" %}
Functions ending with “P” are called _predicates._ They test a condition and return a true value
(any non-`NIL` object) or `NIL`.
{% endhint %}

#### Conditionals

You may have used `if/else` statements in other programming languages. In Interlisp, `COND` lets you chain 
together multiple conditional branches concisely. If you're familiar with `switch` statements in C++
or C#, or `match` blocks in Python, `COND` serves a similar purpose: evaluating conditions in order and
returning the result of the first one that succeeds.

A verbose conditional block like `(if A then B else if C then D else E)` can be rewritten instead as:

`(COND (A B) (C D) (T E))`

{% hint style="info" %}
`T`, which is Interlisp's _true_, marks the default value. If all previous condition checks return `NIL`, then the expression following
`T` is evaluated and returned.
{% endhint %}

The forms after `COND` are referred to as clauses.

(COND CLAUSE<sub>1</sub> CLAUSE<sub>2</sub> CLAUSE<sub>3</sub> ... CLAUSE<sub>N</sub>)

Each clause is evaluated in order and is a list of the form (P<sub>1</sub> C<sub>1</sub> ... C<sub>N</sub>). Here, P is the condition to be checked. If P<sub>1</sub> returns true, then C<sub>1</sub> to C<sub>1N</sub> are evaluated sequentially. If P1 is not true, then we evaluate P2 and then P3, and so on. If none of the conditions are true, then `COND` returns NIL.

***

**Do it yourself:** Write a small function using `COND` to identify whether a value is a string or a
number and print that answer.

Your function should look similar to this:

<figure><img src=".gitbook/assets/image (26).png" alt=""><figcaption></figcaption></figure>

***

#### Loops

Similar to other languages, you can use operators like FOR and WHILE to set up loops.

`(for X from 1 to 5 do (PRINT X))`

Medley has a large collection of iterative statement operators. Check out the IRM's
_Conditionals and Iterative Statements_ chapter for a full list. Here's a small collection:

`DO`: Evaluates the form/argument for each iteration.

`COLLECT`:  Puts the value of all iterations in a list.

`JOIN`: Returns a list with all values concatenated.

`SUM`: Returns the sum of all values.

`FROM`: Specifies the starting value.

`TO`: Specifies the end value.

`IN`: Steps through each element of a list, returning the first one that matches a given condition.

`WHEN`: Only runs when the condition is met.

***

**Do it yourself:** Write a loop to collect all the numbers from a list of mixed data in a new list.

<figure><img src=".gitbook/assets/image (25).png" alt=""><figcaption></figcaption></figure>

Can you put a loop inside a `COND` statement? Give it a try!



















