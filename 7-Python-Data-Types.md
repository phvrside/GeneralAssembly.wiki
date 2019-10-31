# 7 - Python Data Types

## What’s in a Name?
Python is one of the most popular programming languages for data science. So, why is it called Python? Is it because the language is agile and efficient like its reptilian namesake? Click to the next slide and take your best guess.

## Learning Objectives
By the end of this lesson, you'll be able to:

* Demonstrate how to assign and manipulate variables.
* Define primitive Python data types and common use cases (e.g., `int`, `float`, `str`).
* Explain basic string indexing and built-in methods.

## Why Is Python Useful for Data Science?
* **It's open source**: You are not locked into using a particular company’s products.
* **It has a large community**: You can easily find answers to questions.
* **It's interpreted**: You can run code piece by piece without creating an executable file.
* **There is an abundance of third-party packages available**: Prewritten Python packages can be used for data science, video games, website back-ends, computer vision, and more.
* **It offers easy C integration**: Speed-critical routines can be written in the low-level language C and easily integrated.

## When Would You Not Use Python?
* When high performance or low memory usage is important.
* When direct access to hardware is required.
* When OS-specific GUI features are desired.
* When performing embedded systems programming where speed and memory footprint matter.

## How a Computer Program Works
Computer programs take three general steps to run:

1. **Loading data from the outside world into memory**. This involves loading data into variables, which are typically stored in your main memory (RAM). This data could come from files, database queries, API calls, keystrokes, mouse clicks, etc.

1. **Manipulating the data in memory**. Once data is stored in variables, your Python script can easily and efficiently access it.

1. **Exporting the data back to the outside world**. Once your script completes some processing, it must export the variables and store the result. This could mean writing to a file, writing to a database, or lighting pixels on the screen.

Most programming textbooks exclusively (and appropriately) focus on the second step. However, many students get lost when making a “real” program from what they learn in books. Typically, they miss how to load data into variables or how to export those variables back to the disk or screen.

## Running Python: Method 1
In data science, we generally run Python in three ways:

**Method 1: Interactively from the command line** (`python` or `ipython`). This method allows the user to type and evaluate one line of code at a time. It is called a REPL, which stands for Read, Evaluate, Print, Loop. It reads the user’s input, evaluates it, prints the output, then loops back to prompting the user for input. This is useful for quickly experimenting with short code snippets.

Try it out!

Throughout these lessons, we’ll ask you to experiment with Python. You can do so:

* By using Repl.it: Navigate to [https://repl.it/languages/python3](https://repl.it/languages/python3), where you can easily type code, run it, and see output in a user-friendly environment.
* Or in the terminal: Open your terminal (hit `command+space`, then type `terminal`). Next, type `ipython` at the command prompt. Now you can evaluate individual lines of code, such as `1 + 1`, by typing them and pressing `enter`.

## Running Python: Methods 2 and 3
**Method 2: As a script** (`python <script_name>`). By saving Python code in a file, we can run it automatically. This is useful when writing complex programs or automated programs that you want to run repeatedly. We can also store frequently used routines in a file and import them in an interactive session.

**Method 3: From a Jupyter Notebook** (`jupyter notebook`). Jupyter is also a REPL, but it allows us to easily save our inputs and outputs in a user-friendly way.

**Pro tip**: Consider using the program `ipython` (“interactive Python”). This program was created as an enhancement for Python’s bare-bones REPL. It adds useful features such as syntax highlighting and “magic commands” that begin with `%`. Jupyter Notebook is actually built on top of IPython — it passes each input cell to `ipython` in the background and shows you the result.

## Python Enhancement Protocols
Python enhancement protocols, or PEPs, are documents that explain the why behind each new Python feature. A new PEP must be written for the community for a new feature to be considered.

Here are some example PEPs. There’s no need to read them all now, but keep them in mind and refer back as you develop your Python coding ability:

* [**PEP 8 — Style Guide for Python Code**](https://www.python.org/dev/peps/pep-0008/). Ever wonder how many spaces to use, the maximum line length, or when to use uppercase variables? Read this!

* ![**PEP 20 — The Zen of Python**](https://www.python.org/dev/peps/pep-0020/). Every language has an underlying philosophy. The gist of Python’s is: Prefer readable slow code over hard-to-read performant code.

* [**PEP 465 — A Dedicated Infix Operator for Matrix Multiplication**](https://www.python.org/dev/peps/pep-0465/). This more recent PEP explains the rationale behind adding a new Python 3 operator for matrix multiplication.

Easter Egg

Open your terminal and try running:

`python`

then:

`import this`.

## Operators
In Python, operators act on one or two objects and evaluate to a single object. For example:

* `1 + 1` evaluates to `2`. (The numbers here are the objects and the `+` is the operator.)

* `'a' + 'b'` evaluates to `'ab'`. (The letters here are the objects and the `+` is again the operator.)

An integer added to an integer evaluates to an integer. A string added to a string evaluates to a string.

Make sure you actively try these yourself in the REPL. Pro tip: Behind the scenes, Python actually [converts each operator into a function call](https://docs.python.org/3/library/operator.html#mapping-operators-to-functions)! For example, `'a' + 'b'` is evaluated as `'a'.__add__('b')`. The dot indicates that we are calling a method of the `'a'` object. We’ll look at objects in more detail in Lesson 2.

## Operators (Cont.)
It’s important to know the data type on each side of the operator. This defines what the operator will produce. For example, think about what you might expect the following operators to evaluate to, then try them out:

* `'a' * 3`

* `3 * 'a'`

* `'a' * 2.5`

The results of these operators do “make sense,” given what we know about multiplication. People created many of Python’s libraries to follow the same logic, so we can usually guess correctly what might work.

Note that there is no “correct” answer with regard to these outputs. How these operators act on specific data types was determined by a person. They could have just as easily been defined so that multiplying a string by an integer resulted in a syntax error. In fact, this is the case in many languages, such as C.

## The Assignment Operator
The assignment operator is a single equals sign (`=`). It associates a name with a value. For example:

* `num_cookies = 3`

* `first_name = 'Sally'`

The assignment operator is different from the equals sign we’re familiar with from math. Instead of asserting that the two sides are equal, the assignment operator defines a name. It first evaluates the right-hand side, then associates the name on the left-hand side with the result of the evaluation. The two lines of code above work like so:

* An integer object is created with a value of `3`, then we point the name `num_cookies` to it.

* A string object is created with a value of `'Sally'`, then we point the name `first_name` to it.

## The Assignment Operator (Cont.)
Here is an example of where newbies often get confused:

`num_cookies = 3

num_cookies = num_cookies + 1`

Clearly, `num_cookies` cannot be equal to one more than itself! However, recall that `=` is not a comparison. Instead, it’s a definition. So, we first evaluate the right-hand side, `num_cookies + 1`, to be `4`. Next, we point the name `num_cookies` to it.

## The Comparison Operator
In Python, the equality sign you know from math class is represented as double equals, `==`. This operator compares two objects and evaluates to either `True` if the values are the same, or `False` if the values differ. For example:

* `2 == 2 → True`

* 2 == 3 → False`

* `'hi' == 'hi' → True`

* `'hi' == 'bye' → False`

It is important to note that `==` is an operator just like `+`. Compare the following:

* `num_cookies = 1 + 2 → 3`

* `is_confirmed = 'yes'`

* `is_confirmed == 'yes' → 'True'`

Pro tip: Use parentheses to avoid any possible ambiguity when combining multiple operators. For example, `('1' + '2') == '12'`.

Python has a number of comparison operators. You can view them, and much more, in the [online documentation](https://docs.python.org/3/library/stdtypes.html).

## Data Types and Binary
Your computer stores everything (integers and text characters) in binary as 1s and 0s. Data types tell the computer how to interpret these 1s and 0s. For example, the sequence `01000001` can represent either the integer `65` or the character `'A'`.

## Python Data Types
Python comes with only a few data types. The complete list of built-in data types is:

* `None`

* Booleans

* Numbers (i.e., `int`, `float`, `long`, `complex`)

* Strings

* Lists

* Tuples

* Sets

* Dictionaries

Data science libraries add new data types to Python — examples include `ndarray` (NumPy), Series (Pandas), and DataFrame (Pandas).

## Integers
* Whole numbers are integers with an optional `+` or `-` prefix — e.g., `3`, `82`, `38218`, `+3`, `-71`.

* In Python, integers can be as large as desired†

But be careful! In Python 2, an integer divided by an integer is an integer. This way, all operations maintain the same data type. However, this is a common source of confusion for new users because you’ll see things like `2 / 3 = 0` and `5 / 2 = 2`. Python 2 is truncating the results, i.e., the (floored) quotients.

**Pro tip**: The `%` modulus operator returns the remainder.

In Python 3, the divisions above produce “floating point” (non-integer) numbers, for example, `2 / 3 = 0.6666666...` and `5 / 2 = 2.5`. Python 3 also adds the quotient operator `//` that will you give the same integer result as `/` in Python 2.

We’ll be working in Python 3, but it’s important that you understand the differences in case you encounter code written in Python 2.

Try experimenting with the built-in `type()` function (e.g., `type(72)`).

† Assuming your desires are within the bounds of [your computer's memory](https://docs.python.org/3/library/sys.html?highlight=sys%20maxsize#sys.maxsize). For most modern computers, the biggest integer will be 2^{64}2 
64
  (assuming it's a 64-bit computer). Below is code illustrating this for your reference:

`>>> import sys;\
... sys.maxsize
9223372036854775807`

## Floats
* By default, decimal numbers are stored as floating point numbers. They are called floating point because they are internally stored using scientific notation. For example, the number `3500.0` is stored as `3.5 x 10^3`.
(Note that to enter this number in Python, however, we could input it as `3500.0` directly or as `3.5e3 `using scientific notation.) The position of the period “floats” up and down the number as the exponent changes.

* Any number containing a decimal point before and/or after a digit is interpreted as a float (e.g., `0.32`, `.32`, `83.7823`, `1.00`).

* In Python 3, dividing two integers will always return a float, even if the division does not result in a decimal part. For example, `6 / 3` (an integer divided by an integer) will return `2.0` (a float).

**Be careful**: Floating point numbers are stored using a limited number of bits, so they have numeric limits. For example, try `0.1 + 0.7 == 0.8`:

`>>> 0.1 + 0.7 == 0.8
False`
Note the `>>>` denotes the input field of a python interpreter.

The result is `False`!

Taking a closer look at how python evaluates `0.1 + 0.7`, we get the following:

`>>> 0.7 + 0.1
0.7999999999999999`
Shouldn't we get `0.8`? This is an illustration of the limitation of [float precision](https://docs.python.org/3/tutorial/floatingpoint.html).

**How do we defend against this error?**

Whenever you are comparing floats, we can use the `isclose()` function in the `math` module, as such:

`>>> import math;\
... math.isclose(0.1 + 0.7, 0.8)
True`
* Note: the `;\` allows us to write two lines of code and execute them simultaneously.
* Note #2: the `...` denotes the second line of input to the python interpreter.
* Note #3: you will not see the input prompt markings if you're using a service like [repl.it](https://repl.it/languages/python3) , which uses a non-standard python interpreter.

## Boolean
Boolean values are either `True` or `False`. Internally, they are stored as integers: `1` if `True` and `0` if `False`.

Boolean variables are often called flags, as they indicate whether or not something is present. For example, `email_is_valid` could be a flag that indicates a valid email address.

* When naming a Boolean variable, it is often helpful to prefix it with `is_` or `has_` to clearly mark it is a flag.

* * Example: `has_header`, `is_first`, `is_blue`
* Recall that the comparison operator `==` always evaluates to `True` or `False`.

## Strings
A string is a sequence of characters. To indicate a string in Python code, enclose it with quotation marks.

Single quotes (`'`) and double quotes (`"`) are equivalent in Python. If your string contains a single quote, then enclose it with double quotes, and vice versa. Examples include:

* `first_name = 'Charles'`

* `html = '<a href="https://generalassemb.ly/"></a>'`

Try `type('some text')`.

## Escape Characters
Strings may also contain characters with special meanings, like a newline (`\n`), a tab (`\t`), or a special Unicode character.

To use these, prefix them with a backslash, as shown above. You can enter a backslash as `\\`. For example:

* `'Line One\nLine Two'`

* `"A list:\n\t- Bullet 1\n\t- Bullet 2"`

To view these lines as intended without the backslashes, just print them (i.e., `print("A list:\n\t- Bullet 1\n\t- Bullet 2"))`.

## Multi-Line Strings
A third way of defining strings exists: the multi-line string. By enclosing text in three quotation marks (`"""` or `'''`), you can write multi-line strings that preserve newlines. For example, this code:

` """ 

Header

* Line Two

* Line Three

 """`
becomes `"\nHeader\n\t- Line Two\n\t- Line Three"`.

## Data Type Conversions
Most built-in data types have a built-in function (**a constructor**) that assists with conversions. For example, we saw that `float(3)` creates a new `float` object. `str(72)` returns a string representation of the integer `72`. `bool(82)` returns `True` for any non-zero integer. `None`, `True`, and `False` do not have constructors, as they are singular values.

## Indexing
Because a string is a sequence of characters, we can get the value of any individual character. In Python, we accomplish this using zero-based indexing, where the first character is referenced by index `0`. Therefore, the last character in the string would be referenced by one less than the number of characters.

We can use the built-in `len()` function on any Python object that might have a length. Here, the length of a string is the number of characters it contains.

We can use the indexing operator `[]` to get a particular character in the string.

Suppose we define `title = 'President'`. Then, `title[0]` is the character `'P'`. `len(title)` evaluates to `9`, as there are nine characters in `'President'`. So, `title[8]` is the character `t` because of zero-based indexing. More generically, `title[len(title)-1]` evaluates to `'t'`.

## Indexing (Cont.)
Because `title` is a name that just points to the `'President'` object, you can also index into a newly created string. For example, `'giraffe'[0]` evaluates to `'g'`. Here, a string object is created and then indexed into. When we wrote `title[0]`, it looked up the object that `title` pointed to and then indexed into it.

Later on we’ll discuss **slicing**, an extension of indexing.

**Explore**: What do you think might happen if you index by a negative number? What if you index by a number greater than the length of the string? Do your answers agree with the choices the Python language designers made?

## Everything Is an Object!
With Python, you’ll hear that “everything is an object.” But, what does this mean? An object is just a particular grouping of functions and variables. An object’s functions are called methods — functions that “belong to” an object and typically act on its variables.

For example, a string contains variables — characters. It also contains methods that act on the string; for example, `upper()` converts the string to uppercase. These methods are called by adding a period after the variable name.

Let’s look at `'cat'.upper()`. This first creates a new string object and then calls its `upper()` method. This function returns an object; in this case, the uppercase string `'CAT'`. If you set `animal = 'cat'`, then you can call `upper()` in the same way with `animal.upper()`. Here, it looks up the object animal points to, then calls its `upper()` method.

## Everything Is an Object (Cont.)
To view the methods available in a REPL or Jupyter Notebook, type `'cat'`. (with a trailing period), then hit the `tab` key (only if you are using `ipython`). Alternatively, you can call the built-in `dir()` function (short for “directory”) — i.e., `dir('cat')`. To see what each method does, call the `help()` function (i.e., `help('cat'.upper)`). You can also refer to the [documentation online](https://docs.python.org/3/library/stdtypes.html#string-methods). It’s worth it for practice to try out each of the string methods, as you’ll be using them often.

Try out some of the other string methods, too. Define a new string variable name containing your full name. Then, using the techniques above, test some of the available methods. In particular, try `name.capitalize()`, `name.title()`, `name.islower()`, `name.replace('a', 'b')`, `name.center(40)`, and `name.center(40, '*')`.

**Pro tip**: Note that `'cat'.upper` is a name, too. It points to an object — a function object. Try `type('cat'.upper)`. When Python sees an open parenthesis immediately following a name, it knows that you must be making a function call.

## Wrapping Up
Here’s what we covered in this lesson:

* Python’s role in data science.
* How to assign and manipulate variables.
* Primitive Python data types and common use cases (e.g., int, float, str).
* Basic string indexing and built-in methods.

Feel free to go back and review this material as needed.