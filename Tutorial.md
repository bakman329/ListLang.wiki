# ListLang Tutorial
ListLang is a complex beast made of simple components.

At it's core, everything going on in a ListLang program goes on in the stack. A stack is a last-in-first-out data structure, meaning that the most recent element to be put on the stack, or the element at the top, is the first to come off.

The basic operations of a stack are adding element to the top, or "pushing" an element, and taking the top element, or "head", off, called "popping".

So, in Computer Science terms, the most recent element to be "pushed", is the first to be "popped".

 ListLang is the language used to manipulate this stack. It does this by combining several powerful operations. To understand ListLang, one must understand these operations.

## 0-9
The digits zero through nine act as keywords in ListLang. When the program reads one of these digits, it pushes its value to the top of the stack.

ListLang can only read one digit at a time, so:

`5` creates this stack: `5`

and `52` creates this stack: `5, 2`

To create multi-digit numbers, one must build them using operations on single-digit numbers.

For example:

501 = (5 * (9 + 1) * (9 + 1)) + 1

## a-z, A-Z
ListLang can also handle ASCII characters. You can read about ASCII [here](https://en.wikipedia.org/wiki/ASCII), but, in short, it is one of the ways for computers to store letters. It does this by storing letters as numbers.

```
65: 'A'
66: 'B'
...
90: 'Z'
----------
97: 'a'
98: 'b'
...
122: 'z'
```

When the program reads an ASCII character, it pushes its numeric value to the top of the stack.

For example:

`aB` creates the stack `97, 66`

## '#'
The hashtag/hash mark/number sign prints, or outputs, the whole list. It does nothing else, and doesn't affect the list in any way.

## ,
A comma simply pops the top of the stack. This is useful, for example, after calculations that leave useless information at the top of the stack.

## @
The "at" sign empties the whole list. This is useful when you are done doing a calculation, or when you want a clean slate to work with.

## '[' and ']'
Square brackets are used to create loops. Simply put, the program will run all code between a set of square brackets until the top of the stack equals zero at the end of a run. If the top of the stack equals zero when the open bracket is first hit, the loop never runs.

Loops can also be nested, meaning that you can run loops inside of loops, and so on.

## +, -, *, /, ^
These are the arithmetic operators of ListLang. For those who are unfamiliar, the asterisk is multiplication, the slash is division, and the caret is exponent.

These operators work by popping the top two values of the stack, calculating the result between then, and pushing this result.

`5 2 +` pushes 5, then 2, then pops them both and pushes the result, `7`

For non-commutative operations, or operations where order matters, the order is as follows:

`item-before-top $ top-item`

Where the dollar-sign represents the operation.

`6 3 /` evaluates to `6 / 3`, which equals `2`

## =, >, <
These are the comparison operators of ListLang. They represent equality, greater than, and less than respectively. Similarly to the arithmetic operators, these pop the top two elements of the stack, do the operation, and push the result.

The results are numeric, where 1 is true, and 0 is false.

The order is as follows:

`item-before-top $ top-item`

Where the dollar-sign represents the operation.

## !
An exclamation point pops the top of the stack, inverts it, then pushes the result. If the top of the stack is equal to zero, the result is one. If it is anything but zero, the result is zero.

## | and &
The pipe character and the ampersand are the logical "or" and "and" operators of ListLang.

The pipe, representing "or", pops the top two elements of the stack, and pushes a one if either of them are non-zero, or pushes a zero if both of them are zero.

The ampersand, representing "and", pops the top two elements of the stack, and pushes a one if both of them are non-zero, or pushes a zero if either or both of them are zero.

## :
The colon swaps the top two elements of the list. This operator is crucial, as, along with the dollar sign, it is the only way to access other elements of the stack.

## $
The dollar sign is another way to access elements in the stack. When called, it pops the top element of the stack, and stores it in `n`. It then attempts to clone the element that is n elements before the top to the top of the stack.

Remember, in programming, we start counting at `0`

If the stack is `1, 2, 3`, `1$` makes the stack `1, 2, 3, 2`

If there is no element at the location, the popped element is restored.

Thanks to /u/NewbornMuse on Reddit for his help on this!

## . and "
The period and double-quote pop the top of the stack, and then print them as either a number(period), or ASCII character(quote).

## _
The underscore duplicates and pushes the top element of the stack. This is useful when you want to use an operator that pops the top value, but want to keep that value in the stack.

## ~, `
The tilde and grave(located to the left of the "1" key) are used to get user input, and push it to the stack as either a digit(1-9), or an ASCII character(a-z, A-Z).

Tilde takes one character, and grave takes any amount, terminated by a newline.

Note that the input prompt for both allows an arbitrary number of character, but tilde will only push the first character given.

# Conclusion
These are all of the operators in ListLang. If you gain a grasp of these concepts, doing more complex things with ListLang will become simple.