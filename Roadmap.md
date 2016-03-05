### 0.5.0

* supporting `ceylon.test::testSuite` annotation to run test suites
* all `assertXXX` and `assumeThat` methods must take a one more `Boolean` argument which indicates should execution be interrupted or not if test failed
* disposing initialized values as soon as all related tests are completed (in 0.4.0 all inits are disposed when all tests are completed)
* intercepting overall test run start / finish events
* sorting test executions (functions) according to a given rule

### 0.4.0

* introducing matchers which can be used to simplify complex test conditions into a one flexible expression


### 0.3.0

* concurrent or sequential test execution
* parameterized testing with any annotation satisfied `ArgumentListProvider`
* conditional test execution
* test success reporting
* reporting using `Chart`s


### 0.2.0

* common initialization for a set of test functions
* storing some initialized data on context and retrieving them late from test context
* parameterized testing with `parameters` annotation

### 0.1.0

* asynchronous code testing using context the test code has to fill with failures
* multi-reporting, i.e. several errors can be reported for a one particular test execution
