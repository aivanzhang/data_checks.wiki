Suppose you want to run only a subset of a check's rules. There are four ways this can be done. 

# 1) Remove the `rule_` prefix
For functions that you don't want to run as rules, you can simply remove the prefix. For example:
```python
from data_checks.data_check import DataCheck

class MyFirstDataCheck(DataCheck):
    def rule_my_first_successful_rule(self, data="Hello World"):
        # Call functions to check the data
        assert data == "Hello World"
        # Return nothing if the rule passes
    
    def my_first_failed_rule(self):
        # Call functions to check the data
        # Throw an exception if the rule fails
        print("This rule does not run")
```

# 2) Override the `defined_rules` method
The `defined_rules` method in `DataCheck` allows you to specify which methods are rules. For example:
```python
from data_checks.data_check import DataCheck

class MyFirstDataCheck(DataCheck):
    def rule_my_first_successful_rule(self, data="Hello World"):
        # Call functions to check the data
        assert data == "Hello World"
        # Return nothing if the rule passes
    
    def rule_my_first_failed_rule(self):
        # Call functions to check the data
        # Throw an exception if the rule fails
        assert False

    def my_first_helper_function(self):
        # This function will not be run as a rule
        raise Exception("This function should not be run as a rule")

class MySecondDataCheck(MyFirstDataCheck):
    @classmethod
    def defined_rules(cls) -> list[str]:
        # Only runs my_first_successful_rule
        return ["rule_my_first_successful_rule"]

```

# 3) Use `DataCheck(excluded_rules=[...])` (Suite Only)
For checks defined within a suite, you can specify which rules to exclude from the check with the `excluded_rules` parameter. For example:
```python
from data_checks.data_suite import DataSuite
from data_checks.data_check import DataCheck

class MyFirstDataCheck(DataCheck):
    def rule_my_first_successful_rule(self, data="Hello World"):
        # Call functions to check the data
        assert data == "Hello World"
        # Return nothing if the rule passes
    
    def rule_my_first_failed_rule(self):
        # Call functions to check the data
        # Throw an exception if the rule fails
        assert False

class MyFirstDataSuite(DataSuite):
    @classmethod
    def checks(cls) -> list[type | str | Check]: # or group_checks for GroupDataSuite
        return [MyFirstDataCheck(excluded_rules=["rule_my_first_failed_rule"])]
```
would exclude `my_first_failed_rule` from the check.

# 4) Use `DataCheck(rules_params={...}, only_run_specified_rules=True)` (Suite Only)
For checks defined within a suite, you can specify which rules to run and their params with the `rules_params` parameter. Then utilize the `only_run_specified_rules` flag to run only those rules. For example:
```python
from data_checks.data_suite import DataSuite
from data_checks.data_check import DataCheck

class MyFirstDataCheck(DataCheck):
    def rule_my_first_successful_rule(self, data="Hello World"):
        # Call functions to check the data
        assert data == "Hello World"
        # Return nothing if the rule passes
    
    def rule_my_first_failed_rule(self):
        # Call functions to check the data
        # Throw an exception if the rule fails
        assert False

class MyFirstDataSuite(DataSuite):
    @classmethod
    def checks(cls) -> list[type | str | Check]: # or group_checks for GroupDataSuite
        return [MyFirstDataCheck(rules_params={"rule_my_first_failed_rule": {}}, only_run_specified_rules=True)]
```
would run only `rule_my_first_failed_rule` with no params.