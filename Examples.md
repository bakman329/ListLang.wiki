# Examples
Many people learn best when given examples of foreign concepts, so here are some simple examples.

## Hello, World
The traditional first step in learning a language is printing "Hello, World"

An important thing to remember is that the stack is last-in-first-out. This means that we must push the string of text backwards.

In addition to this, characters are represented by ASCII, so to push any character but a-z and their capital counterparts, we'll have to push their numerical values manually. For our case, this includes the comma and the space.

So let's get started. I'll provide the whole program, then explain it in sections.

```
0 dlroW 391+*2+ 491+*4+ olleH
["],
```

Note that all spaces and newlines are ignored, and are here only for formatting.

Let's start with the first line.

First off, we see a zero. Remember how loops work? They run the code inside them until they hit a zero. If they never hit a zero, they continue forever, in an infinite loop. So, we put a zero at the bottom of the stack to denote the end of a string(the name for a string of characters). This concept exists in some traditional programming languages, and it is called a "null-terminated string".

We then see "dlroW". This is the word "World" spelt backwards, as noted above.

After this, we see a seemingly random string of numbers and symbols. However, they are actually rather simple. Remember that non-alphabetical characters must be expressed numerically, and how ListLang only understands one-digit numbers? These are the arithmetic representations of the numbers 32((3 * (9 + 1)) + 2) and 44((4 * (9 + 1)) + 4), which are the ASCII representations of a space and a comma, respectively.

At the end of this first line, we see "Hello" backwards, for reasons that have been discussed.

Now for the second line.

Brackets denote loops, so here we are running the quote operator, which pops and prints an the ASCII value of the top of the list, until we hit a zero. Our string is null terminated, so once all of our characters are exhausted, the list ends. This leaves a zero on top of the stack, which we pop(see the comma) for cleanliness.