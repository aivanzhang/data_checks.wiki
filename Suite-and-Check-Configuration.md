Additional features can be defined through the use of configurations for suites, checks, and rules in their respective configuration class methods (`check_config` and `suite_config`). There are currently two built-in features. Suites have a `schedule` field that creates the CRON schedule. Check configurations can define a `silenced_until` per rule that silences a rule until that point. **Make sure that the values for these configuration options are valid (see below).**

# Suite Configuration
The following suite configuration options are used by the system:
```python
from data_checks.data_suite import DataSuite

class MyFirstDataSuite(DataSuite):
    @classmethod
    def suite_config(cls) -> dict:
        return {
            "schedule": "* * * * *", # CRON schedule for the suite. If not provided, the default schedule (DEFAULT_SCHEDULE in the settings file) is used. If that is not provided, an error will be thrown.
        }
```

# Check Configuration
The following suite configuration options are used by the system:
```python
from data_checks.data_check import DataCheck

class MyFirstDataCheck(DataCheck):
    @classmethod
    def check_config(cls) -> dict:
        return {
            "param1": value1,
            "param2": value2,
            "rules_config": { # Configuration for each rule. If not provided, rule config will be empty dictionary.
                "rule_1": {
                    "silenced_until": "2021-08-22 00:00:00.359828-00", # "%Y-%m-%d %H:%M:%S.%f%z" formatted date or datetime until which the rule will be silenced. If not provided, rule will not be silenced.
                    ...
                },
                "rule_2": {
                    ...
                },
            }
        }
```
These configurations are stored in the database. The above `check_config` method stores the entire dictionary as the config for the check (excluding `rules_config`) and the specific configs under `rules_config` as the configuration for each rule. This can be useful for defining additional features for your checks and rules.
