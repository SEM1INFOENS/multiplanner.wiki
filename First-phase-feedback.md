# Test coverage
Anything in models.py and functions.py should have 100% coverage. tests.py

Coverage enables to detect bugs. It enables to see problems :
- it’s setUp not SetUp (cf accounting/tests.py)
- Be careful that two tests should not have the same name (cf presentation/tests.py)

# Coding style
## Docstrings
- Documentation is not generated for all files (functions.py)
- Every function should have a docstring

## Code block commented
- These blocks should be removed

# Lack of specification
- For example, for optimisation problems, what is minimised is not précised

# Bugs
- More than two digits balance
- Sitting arrangement : doesn’t tell when there is no possible solution (not enough space)
- Sitting arrangement : bugs if you enter a float number of tables
- Notifications : events which invitation you cannot accept are still shown
- Problem if you create a group you are not member of, and add a transaction in this group it bugs

Other bug : if you use “1.0” as secrete mark
