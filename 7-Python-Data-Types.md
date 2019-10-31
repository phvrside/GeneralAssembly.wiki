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