A well written front-end test is one that is _comprehensive_, _logic-free_ and _independent of other tests in the suite_.  This guide covers the norms, conventions and best-practises incorporated in order to produce good quality unit tests for front-end testing.   

_NB: Oppia employs the [Jasmine](https://jasmine.github.io/) framework for writing tests, and [Karma](https://karma-runner.github.io/latest/index.html) for running its tests._ 

# Purpose of writing unit-tests
Before writing any piece of test code, the context of the system or component that you are testing must be clear. You should have a fair idea on what the test is trying to achieve. We write tests in order to check if the code works as intended, but more importantly, we write tests to check for errors. 

Good tests depend upon good code. If you are designing a test while simultaneously developing a component, ensure that the component is refactored and testable. However, if you are writing a test for an already developed component, it is important to first understand the complete context and ideal functionality of that component. 

Ensure that you have the correct environment set up, before proceeding to design tests.

# Designing a test
Throughout the Oppia codebase, certain conventions are followed to ensure consistency and clarity. Following are the standards for designing a test:

## Naming the spec file
For Spec files, the filename is divided into four parts, combined using periods. The first part pertains to the file functionality, the second to the type of functionality, the third to the nomenclature spec followed by the extension that comprises the fourth part. Here is a comprehensive guide to the naming convention.

For example, _UserInfoObjectFactory.ts_ is the component we are designing tests for. The corresponding test file name would be _UserInfoObjectFactorySpec.ts_.

## Location
The corresponding spec file for each component is located in the same directory as the component itself. For example, both _UserInfoObjectFactory.ts_ and _UserInfoObjectFactorySpec.ts_ are located in the same directory, _user_. 

This implies that you should write the test in the same _pull request (PR)_ in which you have introduced a new functionality, such that there is 100% code coverage.

To test code coverage, Oppia works with a coverage tool that displays what fraction of the front-end code is currently covered by unit tests. After running the tests you can view the results at  `../karma_coverage_reports/[your chrome version]/index.html` and clicking through will show exactly which parts of the code are still in need of tests.

## General scheme
All tests follow a generalised design scheme for organising code called, **AAA**. This stands for 'Arrange', 'Act', and 'Assertion.'   

 We will see this format via the means of an example. Consider the following spec file, [UserInfoObjectFactorySpec.ts](https://github.com/oppia/oppia/blob/develop/core/templates/dev/head/domain/user/UserInfoObjectFactorySpec.ts). This spec file tests whether the corresponding user component creates the correct user-info component or not. 

* **Arrange:** In this phase, the inputs required for the test are set up. We also initialise the component under test as follows: 

   
    `var UserInfoObjectFactory = null; `

* **Act:** The object, method or function of the component, that is to be tested is called. Here we call the `createFromBackendDict()` function and pass values initialised in the arrange phase, in order to test it.   

 
    `var userInfo = UserInfoObjectFactory.createFromBackendDict(sampleUserInfoBackendObject);`


* **Assertion:** Using matchers, we apply some assertions and expectations to check whether the test passes. In the spec file, the following are examples of assertions are made:
  *   `expect(userInfo.isModerator()).toBe(true);`
  *   `expect(userInfo.isAdmin()).toBe(false);`

## Test suite
The name of the test suite should directly correspond to the component that is being tested.  Oppia follows a convention of including spaces in the name of the test suite, as opposed to camelCase, which is followed across all spec.ts files.

For example, the spec file, _UserInfoObjectFactorySpec.ts_ tests the functionality of the _UserInfoObjectFactory_ component. Thus, the test suite corresponding to this component is called `User info factory`.

## Specs
The number of tests within a particular test suite correlate directly to the number of execution paths. 
  
Each test name should correspond to the particular execution path that is being tested. That is, the name of each test should be based on a particular expected behaviour of the component. 

_NB: All test names begin with _'should'_ followed by the execution path that they are testing._

For example, there are two execution paths being tested in the _UserInfoObjectFactorySpec.ts_ file, each pertaining to a specific unique behaviour of the component under test. These unique specs test two unique behaviours of the component, which are named as follows: _should create correct UserInfo object from backend dict_ and _should create correct default UserInfo object_, respectively. 

While naming the test suite in the describe block and naming the individual tests, it is important to keep in mind that when the _describe_ block and _it_ block are read in succession, a complete sentence should be formed. 

For example, in the _UserInfoObjectFactorySpec.ts_ file, the _describe_ block is named _'User info factory'_. It contains two _it_ blocks, _should create correct UserInfo object from backend dict_ and _should create correct default UserInfo object_, respectively. While reading test suite along with its respective tests, the following are the results: _"User info factory should create UserInfo object from backend dict"_ and "User info factory should create correct default UserInfo object."

> As the codebase is currently being migrated to Angular 8, tests in Oppia are not written with arrow functions. For now, they are to be written using normal JavaScript functions.

# How to write a test a method involving async or backend API calls
(work in progress)


# Writing good front-end tests
High quality front-end tests abide by certain protocols and principles, such that they yield fast and effective results. The key points for designing good front-end tests are listed here:

1. The test should not be fragile. It should be designed for the long run for a generalized input scheme pertaining to the component, such that it does not break often.

   The spec should aim at testing the functionality of the component, and not its implementation. Keep in mind that we are testing the output, and not the way in which the desired output is being generated. This would allow change or future optimisation in the implementation of the component without affecting the generated output. Thus, focus on the _"what"_ and not the _"how"_ while designing tests.

2. The execution of one test should not affect the execution or outcome of another test in the same suite or otherwise. Each test should run in isolation, independent of the presence of other tests.

   Having a set up and tear down is healthy practise. A set up using the `beforeEach()` or `beforeAll()` functions before each test allows you to set up the required criteria for that particular test. The `afterEach()` and `afterAll()` functions ensure appropriate clean up after the test has been executed, removing any scope of impact on other tests in the same suite.  
   
   Set up and tear down methods are also useful if functionalities and variables are going to be reused between tests. If there is a dependency between modules, it is recommended to mock the dependency.  

3. All tests within the suite should be unique, each testing an atomic behaviour of the component. If the expected behaviour of the component is not atomic, break it down into multiple execution paths and build atomic tests around them. 

   Each test should be highly granular and specific, testing only one outcome at a time. This helps ensure that the test itself is _logic free_.

4. Good tests minimise external and environmental effects on the results. The test should be able to produce the same results regardless of conditions like _time_, _device OS_ and _network status_. The test should be reproducible, independent of running order as well.

5. Good tests are comprehensive. They are written with intent, having the correct interface and context of the component in mind. A good test should be designed such that the elements can be directly manipulated using mock objects and external tools. 

6. Appropriate _SUCCESS_ and _FAILURE_ messages are characteristic of high quality tests. Upon failure, the error message should be detailed in a way that it tells us what went wrong. Also, whenever errors that are raised depend on a specific variable, it is important to use _regex_ so that the test does not break.


# Upon failure of tests
There are multiple reasons why your test may fail. Such as,
* The correct scenario and context of the component was not clear while designing the test. The component under test is expected to behave in a particular way, however the test designed for it is testing its behaviour in a different context, one in which it is not expected to deliver results. Thus it is important to first fully understand what the component is supposed to do.

* Environment issues may be interfering with the normal running of the test suite. Here it is important to ensure the correct testing environment, along with its dependencies has been set-up prior to testing.

* There is a bug in the code, i.e., the component is not functioning as intended and needs to be worked upon.

Before checking in any commits to the Oppia repository, ensure that every single test passes. To read about running tests using the Karma testrunner correctly, refer to this [wiki](https://github.com/oppia/oppia/wiki/Running-Tests).
