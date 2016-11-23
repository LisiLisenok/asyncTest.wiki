
### 0.6.0  
* Deprecate TestSuite class and perform initialization and disposing with annotations.  
* Introduce test rules which are another way to perform initialization / disposing and are either top- or class- level values.  
* Introduce test runners which has to invoke test function.  
* Type-parameterized testing: test function may be generic and may be instantiated with different generic parameters. 
* Deprecate test groups and test maintainer due to complexity, requirements to store data somewhere and small impact on testing procedure.  
* Introduce async annotation duplicating testExecutor(`class AsyncTestExecutor`).  
* Introduce factory annotation to instantiate some classes using factories.  
* TimeOut annotation.  
* Repeat test annotation.  


### 0.5.0

* All `assertXXX` and `assumeThat` methods must take a one more `Boolean` argument which indicates should execution
  be interrupted or not if test failed.
* Disposing initialized values as soon as all related tests are completed (in 0.4.0 all inits are disposed when all
  tests are completed).
* Intercepting overall test run start / finish events.
* Organizing test functions into groups:
  * Each group is one of `package` level or `class` level. Top level functions are added to `package` level
    while members are added to `class` level.
  * If group is `class`, corresponding object must be instantiated just a once for overall test run.
  * If object of `class` group supports initialization - perform it.
  * Provide a way to sort groups. Execute groups sequentially according to sort order.
  * Functions in particular group may be executed sequentially or concurrently depending on some flag.
  * Listen group test finish event. Provide test results with the event.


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
