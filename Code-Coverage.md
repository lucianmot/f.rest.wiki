## Coverage.py
Coverage.py is one of the most popular code coverage tools for Python. It uses code analysis tools and tracing hooks provided in Python standard library to measure coverage. It runs on major versions of CPython, PyPy, Jython and IronPython. You can use Coverage.py with both unittest and Pytest.

### How to use Coverage.py with unittest
https://github.com/audreyr/how-to/blob/master/python/use_coverage_with_unittest.rst
https://pypi.org/project/coverage/

### Getting started is easy:

Install coverage.py from the coverage.py page on the Python Package Index, or by using “pip install coverage”. For a few more details, see Installation.

Use coverage run to run your program and gather data:

# if you usually do:

`$ python my_program.py arg1 arg2`

# then instead do:

```
$ coverage run my_program.py arg1 arg2
blah blah ..your program's output.. blah blah
Use coverage report to report on the results:
```

`$ coverage report -m`
```
Name                      Stmts   Miss  Cover   Missing
-------------------------------------------------------
my_program.py                20      4    80%   33-35, 39
my_other_module.py           56      6    89%   17-23
-------------------------------------------------------
TOTAL                        76     10    87%
```
For a nicer presentation, use coverage html to get annotated HTML listings detailing missed lines:

`$ coverage html`