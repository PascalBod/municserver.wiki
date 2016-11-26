# Source code installation

## Prerequisites

Source code requires Java 1.8.

## Eclipse

### Import

To install source code in _Eclipse_:
* clone the git repository. This create in your local folder a new folder, named `municserver`
* in Eclipse, create a new Java project. For __Project name__, use `municserver`. Uncheck __Use default location__ and set __Location__ to the above cloned `municserver` folder
* select `municserver` project in the _Package Explorer_ window, and go to menu __File / Properties / Java Build Path / Libraries__. Remove `municserver.jar`. Using __Library...__ button, add `JUnit` library (JUnit 4).

### Tests

Two _JUnit_ classes are provided. `DecodeJsonTest` allows to check how the JSON parsing library works. `ServerTest` performs functional tests, activating a test server and sending it a few JSON test documents.
