# LO5

## 5.1 Identify and apply review criteria
I reviewed selected components of the Dispatch Manifest Hub, focusing on error handling, data consistency and coverage.
I manually inspected ShipmentRegistrationService, tracing the registration sequence from duplicate checking through 
archiving and persistence, with particular attention to failure handling and data consistency.

**Error handling**: I found that if saving a shipment fails, the service attempts to remove the previously archived manifest. 
However, if this cleanup also fails, an orphaned manifest could remain in S3.


**Data Consistency**: I found that duplicate checking and shipment persistence are separate operations. Simultaneous 
requests with the same manifest number could both pass the duplicate check before either shipment is saved.


**Coverage**: Overall instruction coverage was 96.2%, with 93.5% line coverage and 100% branch coverage. The 
service package achieved 100% instruction coverage. However, the configuration package had only 58% instruction 
coverage, highlighting an area where additional testing could be beneficial.

## 5.2 Construct an appropriate CI pipeline
I implemented a continuous integration (CI) pipeline using GitHub Actions. which is under .github/workflows/ci.yml. 
The pipeline automates the compilation, testing and quality checks.

#### Triggers
- push requests
- pull requests 
- scheduled at 2:00 UTC
- manual

#### Build and test
The build-and-test runs on an Ubuntu environment and has a 15-minute timeout
- checks repository using actions/checkout
- installs java 21
- enables maven dependency caching to reduce repeat downloads
- executes mvn -B test-compile to compile 
- runs all tests
- generates JaCoCo coverage report
- if there is any known-defect testing, it is run after
- uploads surefire test reports and JaCoCo coverage reports as a test-report artifact


#### Nightly
The nightly only runs when triggered manually or due to the schedule. It depends on the successful completion of 
build-and-test and has a 30-minute timeout.
- checks repository
- installs java 21
- enables maven dependency caching
- tests performance and mutations
- introduces controlled changes to the application code to assess whether the existing tests detect them
- uploads Surefire and PIT reports as a separate nightly-reports artifact.

![img_2.png](img_2.png)

## 5.3 Automate aspects of the testing
The CI has several automated testing techniques to assess the application and make it easier to identify potential defects.

#### Automated functional testing
- Unit test: test individual components to verify that business logic produces the expected results
- Integration test: check interactions between components
- System test: verify the behaviour of the REST API through HTTP requests

#### Code coverage
- JaCoCo is used to measure which parts of the application are done by the automated tests
- 96.2% instruction coverage
- 93.5% line coverage
- 100% branch coverage

#### Mutation tests
- PIT added smalls changes to the application to assess whether the existing tests detect them
- A mutation is considered killed when a test fails because of the introduced change
- 95% mutation coverage
- 99% test strength


#### Performance test
- Performance tests are done in the nightly job
- The test assesses response times, throughput and request failures

## 5.4 Demonstrate the CI pipeline functions
The successful execution of the GitHub Actions workflow demonstrates that the implemented CI pipeline operates as 
expected. The screenshots below show the workflow completing successfully, with both the build-and-test and nightly 
jobs finishing without reported failures.


The pipeline completed in approximately 3 minutes and 46 seconds and generated two report artifacts. The test reports 
recorded 120 tests with no failures, errors or skipped tests. Additionally, the JaCoCo and PIT reports provide evidence 
of the coverage and effectiveness of the automated test suite.

![img.png](img.png)
![img_1.png](img_1.png)
