A well written front-end test is one that is _comprehensive_, _logic-free_ and _independent of other tests in the suite_.  This guide covers the norms, conventions and best-practises incorporated in order to produce good quality unit tests for front-end testing.   

_NB: Oppia employs the [Jasmine](https://jasmine.github.io/) framework for writing tests, and [Karma](https://karma-runner.github.io/latest/index.html) for running its tests._ 

# Purpose of writing unit-tests
Before writing any piece of test code, the context of the system or component that you are testing must be clear. You should have a fair idea on what the test is trying to achieve. We write tests in order to check if the code works as intended, but more importantly, we write tests to check for errors. 

If you are designing a test while simulataneously developing a component, ensure that the component is refactored and testable. However, if you are writing a test for an already developed component, it is important to first understand the complete context and ideal functionality of that component. 

Ensure that you have the correct environment set up, before proceeding to design tests.

# Designing a test
Throughout the Oppia codebase, certain conventions are followed to ensure consistency and clarity. Following are the standards for designing a test:

## Naming
Each test corresponds to a front-end component. The corresponding test file for each component is named by appending the word "Spec" to the component file name, using camelCase.

For example, `UserInfoObjectFactory.ts` is the component we are designing tests for. The corresponding test file name would be `UserInfoObjectFactorySpec.ts`

## Location
The corresponding spec file for each component is located in the same directory as the component itself. For example, both `UserInfoObjectFactory.ts` and `UserInfoObjectFactorySpec.ts` are located in the same directory, `user`.

## General Scheme
All tests follow a generalised design scheme for organising code called, **AAA**. This stands for 'Arrange', 'Act', and 'Assertion.'   

 We will see this format via the means of an example. Consider the following spec file, [UserInfoObjectFactorySpec.ts](https://github.com/oppia/oppia/blob/develop/core/templates/dev/head/domain/user/UserInfoObjectFactorySpec.ts). This spec file tests whether the corresponding user component creates the correct user-info component or not. 

* **Arrange:** The inputs required for the test are set up. We initialise the component under test as follows: 

   
    `var UserInfoObjectFactory = null; `

* **Act:** The object, method or function of the component, that is to be tested is called. Here we call the `createFromBackendDict()` function and pass values initialised in the arrange phase, in order to test it.   

 
    `var userInfo = UserInfoObjectFactory.createFromBackendDict(sampleUserInfoBackendObject);`


* **Assertion:** Using matchers, we apply some assertions and expectations to check whether the test passes. In the spec file, the following assertions are made:
  *   `expect(userInfo.isModerator()).toBe(true);`
  *   `expect(userInfo.isAdmin()).toBe(false);`
   

