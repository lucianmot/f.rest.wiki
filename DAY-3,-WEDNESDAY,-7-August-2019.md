### Morning research session: 

* Interpreter directly runs source language (Python, not Forest (?)), while compiler translates the instructions to machine code. --> we are certain we are building an interpreter. 

* Parser checks if the compilation of tokens received is compatible with the expected pattern (valid tokens in the expected order), an expression that can be evaluated is passed for evaluation. It (the parser) produces either the information about the syntax errors or the expression for evaluation. [A useful read on compiler vs interpreter](https://hackernoon.com/compilers-and-interpreters-3e354a2e41cf)

* QUESTION: What is the entity that does the action of evaluation? A: Python. To be explored further. 

* Machine code is binary code not readable for a human. Low-level languages: Machine language, Assembly - high-level C/Java/Python.
Machine code - has the least abstraction, the more high-level code the more abstraction present. Abstraction = not literal representation. 

### Mob programming: 

* Creating the list of tokens types
* Creating a method tokeniser that is going to take a string, iterate through it and spit out a token. 

**FINDING** Recognition of the complexity of our MVP. Assumed that it will be a quite straightforward process, but once we understood the essence of the translation between the user input, tokeniser, checker of the grammar rules (evaluation) and return it became apparent that we should start from the simplest possible translation - a single letter. That created a new perspective of how far the MVP was at this stage.

* Input to the Interpreter should always be a string. 

* MVP achieved. 

