### Morning session 

Code coverage tool coverage.py connected with the project. 

The MVP shared with Sophie.

### Mob Session

We refactored code to divide class Interpreter to Tokeniser and Parser, with Interpreter as the overarching class. 

We focused on the development of Parser that compares the keys of the tokens (previously created by create_token method) with the grammar rule from the pars_dict, parser dictionary. 

We created a script that allows for running all the tests at once, and displays the code coverage, as well as the status of the tests: passing/failing. 