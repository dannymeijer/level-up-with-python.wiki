What is Python?
==============


Python history
--------------
_Information was originally taken from wikipedia, content was adjusted for current format_

### 1980’s:
Python was conceived by the Dutch Guido van Rossum while he was at CWI (Centrum Wiskunde & Informatica - English: "National Research Institute for Mathematics and Computer Science").
Van Rossum is Python's principal author, and his continuing central role in deciding the direction of Python is reflected in the title given to him by the Python community, Benevolent Dictator for Life (BDFL).  However, van Rossum stepped down as leader on July 12, 2018.

Python was designed as a successor to CWIs ABC programming language capable of exception handling and interfacing with the Amoeba operating system
van Rossum started the implementation of Python in 1989. 

> Fun fact: Python was named for the BBC TV show Monty Python's Flying Circus

### 1990's:
In February 1991, Van Rossum published the code (labeled version 0.9.0) to alt.sources.
Already present at this stage in development were classes with inheritance, exception handling, functions, and the core datatypes of list, dict, str and so on. Also in this initial release was a module system borrowed from Modula-3; Van Rossum describes the module as "one of Python's major programming units". Python's exception model also resembles Modula-3's, with the addition of an else clause.

Python reached version 1.0 in January 1994. The major new features included in this release were the functional programming tools lambda, map, filter and reduce. Van Rossum stated that "Python acquired lambda, reduce(), filter() and map(), courtesy of a Lisp hacker who missed them and submitted working patches". Also 1994 comp.lang.python, the primary discussion forum for Python, was formed, marking a milestone in the growth of Python's userbase.

### 2000's:
Between 2000 and 2010 several version of Python 2.x were released.

 * October 2000 saw the release of Python 2.0. It introduced a _garbage collection system_ capable of collecting reference cycles, as well as _list comprehensions_ - a feature borrowed from the functional programming languages SETL and Haskell. Python's syntax for this construct is actually very similar to Haskell's, apart from Haskell's preference for punctuation characters and Python's preference for alphabetic keywords.

 * On March 6, 2001 _The Python Software Foundation (PSF)_ was launched. This is an American nonprofit organization devoted to the Python programming language, modelled after the Apache Software Foundation. All code, documentation and specifications added, from the time of Python 2.1's alpha release onward, is now owned by the Python Software Foundation (PSF).

 * Python 2.1 was released in 2001 on  April 15. Python 2.1 was close to Python 1.6.1, as well as Python 2.0.

 * Python 2.2 was released in December 2001; a major innovation was the unification of Python's types (types written in C) and classes (types written in Python) into one hierarchy. This single unification made Python's object model purely and consistently object oriented. Also added were generators which were inspired by Icon. This release included a change to the language specification to support nested scopes, like other statically scoped languages.

 * Python 2.5 was released in September 2006 and introduced the with statement, which encloses a code block within a context manager, allowing Resource Acquisition Is Initialization (RAII)-like behavior and replacing a common try/finally idiom.

 * 2008 marks a significant milestone, as Python 3.0 (also called "Python 3000" or "Py3K") was released on December 3, 2008. It was designed to rectify fundamental design flaws in the language — the changes required could not be implemented while retaining full backwards compatibility with the 2.x series, which necessitated a new major version number. 

 * Python 2.6 was released on October 1, 2008 to coincide with Python 3.0 (released two months later on 2008-12-03), and included some features from that release, as well as a "warnings" mode that highlighted the use of features that were removed in Python 3.0.

### 2010's:
Similarly, Python 2.7 (released July 3th, 2010) coincided with and included features from Python 3.1, which was released on June 26, 2009. Parallel 2.x and 3.x releases then ceased, and Python 2.7 was the last release in the 2.x series.

In November 2014, it was announced that Python 2.7 would be supported until 2020, but users were encouraged to move to Python 3 as soon as possible. Python 2.7 support ended on January 1, 2020, along with code freeze of 2.7 development branch. A final release, 2.7.18, occurred on April 20, 2020, and included fixes for critical bugs and release blockers. This marks the end-of-life of Python 2.


Python 2 vs Python 3
--------------

Python 3.0 was released on December 3, 2008. It was designed to rectify fundamental design flaws in the language. The guiding principle of Python 3 was: "reduce feature duplication by removing old ways of doing things". Python 3.0 was developed with the same philosophy as in prior versions. However, as Python had accumulated new and redundant ways to program the same task, Python 3.0 had an emphasis on removing duplicative constructs and modules, in keeping with "There should be one— and preferably only one —obvious way to do it".

Nonetheless, Python 3.0 remained a multi-paradigm language. Coders could still follow object-oriented, structured, and functional programming paradigms, among others, but within such broad choices, the details were intended to be more obvious in Python 3.0 than they were in Python 2.x.

### Compatibility
Python 3.0 broke backward compatibility, and much Python 2 code does not run unmodified on Python 3. Python's dynamic typing combined with the plans to change the semantics of certain methods of dictionaries, for example, made perfect mechanical translation from Python 2.x to Python 3.0 very difficult. 

### Features
Some of the major changes included for Python 3.0 were:

 * Changing print so that it is a built-in function, not a statement.  
   This made it easier to change a module to use a different print function, as well as making the syntax more regular. In Python 2.6 and 2.7, `print()` is available as a builtin but is masked by the print statement syntax, which can be disabled by entering `from __future__ import print_function` at the top of the file

 * Removal of the Python 2 `input` function, and the renaming of the `raw_input` function to `input`. Python 3's `input` function behaves like Python 2's `raw_input` function, in that the input is always returned as a string rather than being evaluated as an expression

 * Moving `reduce` (but not `map` or `filter`) out of the built-in namespace and into `functools`. The rationale being code that uses reduce is less readable than code that uses a for loop and accumulator variable

 * Adding support for optional function annotations that can be used for informal type declarations or other purposes

 * Unifying the str/unicode types, representing text, and introducing a separate immutable `bytes` type; and a mostly corresponding mutable `bytearray` type, both of which represent arrays of bytes

 * Removing backward-compatibility features, including old-style classes, string exceptions, and implicit relative imports

 * A change in integer division functionality: in Python 2, `5 / 2` is `2`; in Python 3, `5 / 2` is `2.5`. (In both Python 2 (2.2 onwards) and Python 3, a separate operator exists to provide the old behavior: `5 // 2` is 2)

Subsequent releases in the Python 3.x series have included additional, substantial new features; all ongoing development of the language is done in the 3.x series.
As of 