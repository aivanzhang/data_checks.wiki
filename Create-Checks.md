# Your First Check
The library exposes the `DataCheck` class (defined in `data_checks/data_check.py`) which you can use to write your checks. Begin by subclassing the `DataCheck` class:
```python
from data_checks.data_check import DataCheck

class MyFirstDataCheck(DataCheck):
    pass
```
Then define methods that check the data and will be executed when the check is run. These methods are called rules and are prefixed with `rule_`. For example:

```python
from data_checks.data_check import DataCheck

class MyFirstDataCheck(DataCheck):
    def setup(self):
        """
        Setup the check. Use this to load data, initialize models, etc.
        """
        super().setup() # DON'T FORGET TO CALL SUPER
        self.content = "Apple"

    def rule_my_first_successful_rule(self, data="Hello World"):
        # Call functions to check the data
        assert data == "Hello World"
        assert self.content == "Apple"
        # Return nothing if the rule passes
    
    def rule_my_first_failed_rule(self):
        # Call functions to check the data
        # Throw an exception if the rule fails
        assert False

    def my_first_helper_function(self):
        # This function will not be run as a rule
        raise Exception("This function will not be run as a rule")
```

:tada: That's it! :tada: You've created your first DataCheck. Now you can run it from the command line (see [[Command Line]]).

> 📝 NOTE\
> The example above uses assertions to check the data. You can however use any method you want to check the data. If a rule should fail, throw an exception. If a rule should pass, return anything.

# Passing Arguments
The rules above have default arguments. For checks that are run outside of a suite (see [[Advanced] Create Suites]]), either no arguments (excluding `self` or `cls`) or default arguments are required. For checks that are run within a suite, there are no such requirements as arguments can be specified by the suite.

# Defining Checks in `CHECKS_MODULE`
Your check should be written inside the specified `CHECKS_MODULE` in your settings file. For example, if you set `CHECKS_MODULE = "my_checks"`, then you should write your check in `my_checks/my_first_data_check.py`. Make sure that `CHECK_MODULE` and any nested modules are properly defined as directories (i.e. have an `__init__.py` file).

# More Advanced Checks
If you have existing check classes, you can still subclass `DataCheck` and use the library in the same manner noted above. Make sure that your class does not accidentally override any of the methods in `Check` (see `data_checks/base/check.py`) 

The `DataCheck` class is a simplified and beginner friendly subclass of the base `Check` class (`data_checks/base/check.py`). The user can also directly subclass the `Check` class to create more advanced checks (see [[References]]).
