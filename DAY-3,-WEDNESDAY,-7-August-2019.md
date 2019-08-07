## Morning session: 

* Interpreter directly runs source language (Python, not Forest (?)), while compiler translates the instructions to machine code. --> we are certain we are building an interpreter. 

* Parser checks if the compilation of tokens received is compatible with the expected pattern (valid tokens in the expected order), an expression that can be evaluated is passed for evaluation. It (the parser) produces either the information about the syntax errors or the expression for evaluation. 

[A useful read on compiler vs interpreter](https://hackernoon.com/compilers-and-interpreters-3e354a2e41cf)

* QUESTION: What is the entity that does the action of evaluation? A: Python. To be explored further. 

* Machine code is binary code not readable for a human. Low-level languages: Machine language, Assembly - high-level C/Java/Python.
Machine code - has the least abstraction, the more high-level code the more abstraction present. Abstraction = not literal representation. 