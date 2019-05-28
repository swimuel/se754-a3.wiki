# **Cyrus' Softeng 754 Part 2 Summary Notes**

## **Continuous Integration**

### What is Continuous Integration?
* Waterfall vs Agile
* Integration:
    - _Making different modules work together_.
    - We need integration for Modularisation (Divide and Conquer).
* Build:
    - Process of conversion from **source code** to **artifacts**.
    - Typical examples are **make**, **Apache (Maven || Ant || Gradle)**.
* _Definition: Continuous Integration is a practice where members integrate work frequently, and where each integration is then verified by an **automated build**, to detect integration errors ASAP._
* Travis CI
  - A **hosted, distributed** CI service used to build and test software projects hosted on Github

### CI Motivations
* Automated CI Architecture
  * - C/B P --> B,I,D --> RSA --> RAT --> RTR
* Distributed Builds allow faster, scalable code
  - CI Server delegates to slave virgin machines to run builds
* Continuous Delivery vs Continuous Deployment
  - With delivery, you _manually_ deploy to production, as opposed to deployment, where deploying to production is _automatic_.
* **Features of CI:**
  - **A connection to a version control repository** (provide single src point)
  - **A CI Server** (checks changes in src repo, runs integration build when changes)
  - **A Build Script** (script for testing/compilation/inspection of code)
    - Note diff of **private vs integration** build
  - **A Feedback Mechanism** (if build fails, what/who should be notified)
  
* **Subprocess features of CI:**
  - Database integration
  - Testing
  - Inspection

* **CI Advantages**
  - Reduce integration pain (**merge hell**)
  - Enables concurrent development for short periods of time
  - No large and complex integration steps (follows **XP Mantra** of doing small things frequently, as opposed to large hard things less frequently)
    - *Frequency reduces difficulty.*
  - Reduce repetitive process
  - Deployable software at **any time**
  - Greater discovery of defects
    - Rules on code coverage for any additional features
  - Improve project visibility
  - High quality software

### CI Best Practices
* Maintain a single source repository
* Automate the build
  * One command build, does it from scratch
* Build is **self-testing**
  * Run automated tests, automated, xUnit suites
* Everyone commits to the 'mainline' **daily**
* Every commit on mainline triggers the build on an integration machine/service
* Fix broken builds *immediately*
* Keep the build **fast**
* Test in a clone of prod environment (mimic production setting as well as possible)
* Results of latest build very visible

***

## **Test-Driven Development**

### What's TDD?
* *Definition: A software development process that relies on the repetition of a very **short** development cycle, where tests are written BEFORE the actual implementation.* (Note the focus is **not** on testing, but on a way to approach design).
* TDD emerged from agile/XP practices
* **Red-Green-Refactor** Cycle:
  * Write a test
  * Does not compile
  * Write needed API
  * Test compiles but fails **(RED)**
  * Implement
  * Test passes **(GREEN)**
  * Refactor tests + code **(REFACTOR)**
* Purposes:
  * Short iteration is meant to allow incremental development, where you can fine-tune the granularity
  * Refactoring is in an attempt to *reduce the dependency problem*

* "Test After" vs "Test Never"
  * Testing is normally seen as a step in the development process that is used to verify what is seen as *presumably* working code
  * If time-pressured, testing might be skipped, leaving software with a very low level of robustness
  * **Test-After** normally leads to code with LESS equivalent testability, thus leading to further potentially unecessary refactoring, and rewriting of code.

* **TDD as a design tool:**
  *  Writing tests is a way of formalising our requirements in code - thus, it is important that these accurately express what functional/non-functional requirements we desire.

* **TDD as a documentation tool:**
  * Documentation can frequently turn out to be out of date, and it's for this reason that we can use our **tests as living documentation**.
  * Test describes the context under which the software should be used, the intent of feature(s), and is *always up to date*
  * In the case that the tests are outdated, they will most likely **fail**.
  * Naming of tests must thus be **verbose**, using one of the following approaches:
    * **GIVEN, WHEN, THEN...**
    * **ARRANGE, ACT, ASSERT...**
  
* **TDD as a validation tool:**
  * Focus should be on quality *assurance*, as opposed to quality checking
  * Once again, **frequency reduces difficulty**

* TDD w/ CI:
  * Allows for testing often, and is also about speed by taking small steps

***

## **JUnit**

### Software Testing Overview
* *Definition: A repeatable process that VERIFIES or VALIDATES the behaviour of a tested target, in a:*
  * determined situation
  * with determined inputs
  * expectations of predefined outputs
  
* **Testing Methods:**
  * White-Box Testing
    * Test the INTERNAL, CLEAR structure of an application
    * Exercise paths through the source code (control flow testing)
  * Black-Box Testing
    * Examine functionality *without* knowing any internal implementation
    * No biases caused by programmers
    * This is insufficient to guard against complex or high-risk situations


* **Testing Levels:**
  * Unit Testing
    * **Verify functionality of individual units of src code**
    * Advantages: Find problems early, facilitate change
  * Integration Testing
    * **Verify interfaces and interactions between components**
    * Different types:
      * Big-Bang (all developed modules are coupled and tested)
      * Incremental (Top-down, bottom-up, mixed)
  * System Testing
    * **Verify system's compliance with its specified requirements**
    * Check **both** functional and non-functional aspects
      * e.g GUI, performance testing, security/usability testing
  * Acceptance Testing
    * **Verify the customer will accept the software provided**
    * Questions to ask, such as: 
      * who defines level of acceptance testing
      * who creates/executes tests
      * what is the pass/fail criteria for these tests
      * when + how is payment made?

* **Testing Design:**  
  * Tests are independent of each other, and should be sourced *directly* from requirement specifications
  * Should have positive and negative tests for req specs
  * Based on dev's past experiences with testing (error guessing / exploratory testing)
  
  * Black-box testing design techniques:
    * Equivalence class partitioning
      * Minimise the number of tests, whilst maintaining reasonable test code coverage
    * Boundary Value Analysis
      * Extends from equiv. class, more appropriate where input is continuous
    * Decision Table Testing
      * Capture certain requirements/specifications 
    * 

### xUnit
* Collective name for testing frameworks
* Have common components:
  * Test Case
    * Basic element for unit testing, used to verify code against a **specific** requirement
    * Checks if postconditions match expected results
  * Test Suite
    * A collection of test cases
      * Allows aggregation of setup routine execution (e.g DB setup)
      * Aggregation by similarity, and feature
      * Regression testing facilitation
  * Test Fixture
    * The fixed state used as a baseline for running tests, to **ensure a well known and fixed environment for repeatable results**
      * setup() and tearDown() functions
    * Advantages:
      * ease test code design by separating code into *different functions* 
      * Allows for **test independence**: no two tests need 
  * Test Runner
    * An executable program that runs test implemented using xUnit
      * Input: assembly containing test suites + fixture
      * Output: writing test results to the console or log files

### Junit
* Unit testing framework for Java
* Features:
  * Annotations to identify test methods
  * Various assertions
  * Test runners
  * organisable into suites
  * Green/Red bar indicators

* Create a Test Case
  1. Create a java class
  2. Add a test method (____test)
  3. Annotate method with **@Test**
  4. Implement test condition

* Create a Test Suite
  1. Create a java class
  2. Attach **@RunWith(Suite.Class)** annotation
  3. Add reference to test classes using @Suite.SuiteClasses

* Create a Test Runner
  1. Create a Java class
  2. Use **JUnitCore.runClasses()** to run test cases
  3. Get result of test cases run in a Result object
  4. Use **Result.getFailures()** to get failures
  5. Use **Result.wasSuccessful()** to check if all test cases pass

* Create a Fixture
  1. **@BeforeClass** - execute ONCE before all test methods
  2. **@AfterClass** - execute ONCE after all test methods
  3. **@Before** - execute before each test method
  4. **@After** - execute after each test method

* Ignore Test and Timing
  * Annotation: **@Ignore** to ignore a test method in a class
  * To check against infinite loops, use **@Test(timeout=1000)**

***

## **Mock Objects for TDD**

### Mock Objects
* In OO World, dependencies are everywhere
* Dependencies means there is normally **higher overhead** with setting up unit tests (e.g setup DB, setup system clock, prepare data for clustering etc.)
* This setup can result in *slowing* of our unit tests and test suites (going against the CI approach of having fast builds).
* To achieve being able to use dependencies without needing to test them alongside, we use...
* **Mock Objects**
  * *Definition: a simulated object that mimics the behaviour of a real object in a **controlled** way. Allows us to replace the real object on which a SUT (system under test) relies upon.*
  * Mock Objects have:
    * The **same interface**, thus allowing us to build code around dependencies, with the code not knowing the difference between the real and the mock objects
  * We can then specify the behaviour to enforce, of our Mock Objects, e.g:
    * Which methods to be invoked
    * What parameters are to be passed
    * What values to be returned
    * What order methods should be invoked
* Similar concepts to Mock Objects:
  * Test Double (generic name for all the following, incl. Mock)
    * Dummy Object - a substitute for *real* method arguments (nevery actually used)
    * Test Stub - test-specific object that feeds the desired inputs into a SUT, to *replace* a real object
    * Test Spy - captures indirect output of calls made to another component by a SUT used for later verification
    * Fake Object - a much lighter-weight implementation replacing a component on which a SUT depends (e.g using hash-tables to replace an actual DB)

* Steps to using Mock Objects:
  1. Mock away external dependencies and *insert* the mocks into the code under test
  2. Execute the code under test
  3. Validate that the code executed correctly

* *When should we use Mock Objects?*
  * If an object otherwise produces non-deterministic results (thus you are given the choice to force deterministic behaviour)
  * A state of the object is difficult to create or reproduce (e.g network error)
  * Execution is slow (mocking is way faster)
  * The objects does NOT yet have a concrete implementation (you can mock interfaces)
  * The object needs to include information and/or methods *exlusively* for testing purposes

* **Mockito: A Java Mocking Framework**
  * Mocking framework with clean and simple API (simply include as a gradle/maven dependency)
  * Use of static **Mockito.mock(x.class)** for mocking an object of type x
  * Use of static **Mockito.Spy(new X())** to create a spy on an object (uses real methods unless otherwise specified not to)
  * **Mockito.when().thenReturn()** used to enforce behaviour of an object within the when() clause, when called on a particular method, with particular values
  * **Mockito.when().thenThrow(new Exception())** used to specify when exceptions should be thrown by a mock object
  * **Mockito.verify(object.call(params...), times(n))** used to verify if a mock object has had a certain call on it, n number of times

***

## **TDD Best Practices**
* Naming
  * Important to **separate** your code and tests (e.g src/main/java and test/main/java)
  * Structure your test package the same as your main package
  * Name classes with a convention, related to *what* they test
  * Use descriptive names for test methods, to explain:
    * The conditions of the system
    * The action that will be taken on the system
    * The expected behaviour and/or result from the system
    * *Don't rely only on comments for test objectives (as they don't appear in the test runner*.
    * **Should describe a single behaviour**

* Dan North's Naming Convention
  * Test statements begin with *should*
  * Focus on what is *expected* from the object, rather than methods being tested

* TDD Processes (Core set of TDD Practices)
  * Write a test prior to implementation code
  * Only write new code *once* the test is failing
  * Re-run all tests every time the implementation is changed
  * *All tests should pass before new test is written*
  * Refactor tests *only* when all tests are passing safely

* Development Practices
  * Write simple code
  * Minimise assertions
  * Tests should be independent of each other (Test Fixture)
  * Use test doubles (e.g mock/spy)
  * Use setUp() and tearDown() methods

* TODO List
  * Contains deferred work (to not distract us from our current work)
  * Contains anything that needs to be addressed, just not immediately
  * Software tools like Eclipse contain components for TODO lists

### TDD for Good Design

* SOLID Principles:
  * **Single Responsibility Principle**
    * Class should have only one reason to change
  * **Open Closed Principle**
    * Entities should be open for extension, but closed for modification.
  * **Liskov Substitution Principle**
    * Derived classes *must* be substitutable for their base classes
  * **Interface Segregation Principle**
    * A Client should not be forced to implement an interface that it doesn’t use.
  * **Dependency Inversion Principle**
    * Depend on Abstractions not on concretions

* Continuous Refactoring
  * TDD doesn't always lead to good design, and thus achieving the SOLID principles relies on the ability of the developer to refactor accordingly.
  * The idea of continuous refactoring is similar to continuous integration - without constant refactoring, we will end up with a *worse* design than BDUF (Big Design Up Front)
  * Note that refactoring applies to *both* production and test code

  * Code Smell:
    * *Any symptom in the source code repository that possibly signals a deeper problem* - node bugs, but design weaknesses
      * e.g Large Class
      * Too many code branches/loops
      * Long Methods
      * Too many parameters

  * Refactoring Patterns
    * Extract Method
      * Define private methods
    * Extract Interface/Base Class
      * Take out the presumably shareable properties of your concrete class into an interface/parent/abstract class, and then extend/implement
    *  Move method
    *  Add parameter
    *  Method parameter to constructor parameter
       *  Useful if multiple methods use a common parameter

***

## **TDD Miscellaneous**

### TDD for Legacy Code
* Legacy code = code without tests
* Common signs of legacy code = bugs, changes are expensive, fragile (not robust), difficult to understand, outdated documentation
* To be able to *change* legacy code, we need to:
    1. Identify change points
    2. Find test points
       * Create an end-to-end test of newly desired behaviour 
    3. Break dependencies
       * e.g **Extract and Override Call** - make private method protected, and override it in a derived child class, for the sake of easier testing and/or mocking
       * **Parameterise Constructor** - add additional parameters to constructor, for the sake of greater testability of the component (you can replace parameters with mocks instead)
    4. Write tests
       * Use mock objects if needed
    5. Make changes and refactor!

### TDD Misconceptions
* *'TDD requires much more time'*
  * TDD works to keep project as simple as possible
  * *Better* code quality upfront, can reduce the overall amount of time spent on it, due to a lack of continued maintenance issues, and/or debugging in the future
* *'With TDD, I don't need to spend time on analysis and/or designing architecture'*
    * Architecture analysis + design still important
* *'You need 100 test code coverage'*
  * Things like Views (e.g in MVC) may not need conventional tests, and would thus reduce overall code coverage
* *'Tests should be written by non-developers, e.g QAs'*
  * For prod code development, 'tests' should be seen more as **specifications**
* *'TDD works well with certain examples, but is not that applicable to most circumstances*
  * If you TEST FIRST, code is clearly TESTABLE
  * Problems lie with mocking dependencies, and writing *effective tests* (e.g equivalence class partitioning)

***

## **Introduction to BDD**

### BDD Motivation
* Essentially requirements were being lost, due to ambiguity around what meeting certain criteria meant.
* Concept introduced by Dan North:
* *Definition: BDD is a second-generation, agile methodology, describing a cycle of interactions with **well-defined outputs**, resulting in the delivery of working, tested software that matters.*
* Essentially the cycle of gathering, validating, and tweaking the requirements and subsequent solutions for a software project.
* BDD Process:
  * Issue tracker --> Failing Scenario --> Coding Phase (TDD) --> Passing Scenario --> Refactor --> Cycle
* Narrative/User Story/Behaviour
  * These address the WHY and WHO over the HOW
  * Format is:
    * **IN ORDER TO <REASON>**
    * **AS <ROLE>**
    * **I WANT TO <FEATURE>**

* Scenarios + Acceptance Criteria
  * We define scenarios to meet our user stories
  * Format is:
    * **GIVEN <CONTEXT>**
    * **WHEN <ACTION>**
    * **THEN <EFFECT>**

* BDD Advantages
  * Reduces communication barriers
    * Ensures common language, removing ambiguity
  * Living, executable documentation
    * Feature files reflect business requirements
    * Automated testing
  * Better understanding of the software
    * *Thinking* about a solution, prior to making it
  * Encourage better quality software
    * Team members increase their business knowledge

| TDD        | BDD           | 
| ------------- |-------------| 
| Unit Level     | Function/Integration Level |
| Inside-out      | Outside-in |
| Potentially misses business value | Starts with business value      |
| Documentation for **Coders** | For **Non-Coders**      |
| Fast Cycle (minutes) | Slow(er) turnout time (hours)   |
| Get feedback from the **code** | Feedback is from **POs + users**   |  

* BDD Frameworks
  * Numerous frameworks to look at, one in particular is **JBehave**

* **JBehave** Components
  * Runners
    * Main Functions
      * Parse the stories
      * Run all scenarios
      * Generate a report
    * What we usually need to do
      * Set parameters for *Configuration*
      * Specify the path pointing to stories
      * Associate Steps with the Runner
  
  * Steps
    * Code methods matching steps described in scenarios
      * @Given
      * @When
      * @Then