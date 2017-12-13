Overview
---------

A CI job runs:

    maven stamp:dspot

This amplifies the tests modified in the last commit (or in the current pull request) 

This creates tests in `target/generated-tests/`

Optionally, those tests can be automatically pushed to a specific repository.

