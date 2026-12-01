# LO5

## 5.1 Identify and apply review criteria
#### ShipmentRegistrationService
I reviewed ShipmentRegistrationService both manually by tracing the registration sequence and using JaCoCo. I 
judged it against the following criteria:

**Error handling**: I found that if saving a shipment fails, the service attempts to remove the previously archived manifest. 
However, if this cleanup also fails, an orphaned manifest could remain in S3 and the exception from the cleanup replaces 
the original DynamoDB exception.


**Data Consistency**: I found that duplicate checking and shipment persistence are separate operations. Simultaneous 
requests with the same manifest number could both pass the duplicate check before either shipment is saved.


**Coverage**: I used JaCoCo and found a 100% instruction and branch coverage. 

After the manual review, I included two automated tests to back up the review with executable evidence. (cleanupFailureDuringPersistenceFailureIsPropagated 
and concurrentDuplicateRegistrationsAllowOnlyOneRegistration). 

#### Controllers
I also reviewed the controllers and ProblemReportAdvice both manually, by tracing how each exception type is turned into an HTTP response, and using JaCoCo. I judged it against the following criteria:

**Error handling**: I found the advice maps each expected failure to a specific status and error code. Any other unexpected fails returns a generic 500 with error code = INTERNAL_ERROR.  


**Different responsibilities**: I found that the controllers only translate between HTTP and the services, and all error formatting is in one place. That keeps failure behaviour consistent across endpoints, because every unexpected failure takes the same route.

**Coverage**: I used JaCoCo and found a 100% instruction coverage for the controller package. I also check the responses were correct as coverage does not guarantee that. 

After the manual review, I added unexpectedRepositoryFailureDuringRetrievalReturns500 which checks that checks that the API returns 500 with errorCode = INTERNAL_ERROR when IllegalStateException queries are made.



I applied a similar review approach to other classes, using my findings to find which areas needed more tests.

## 5.2 Construct an appropriate CI pipeline
I implemented a continuous integration (CI) pipeline using GitHub Actions. which is under .github/workflows/ci.yml. 
The pipeline automates the compilation, testing and quality checks.

#### Triggers
- push requests
- pull requests 
- a nightly schedule at 2:00 UTC
- manual

#### Build and test
The build-and-test runs on an Ubuntu environment and has a 15-minute timeout
- checks repository using actions/checkout
- installs java 21
- enables maven dependency caching to reduce repeat downloads
- executes mvn -B test-compile to compile 
- runs all tests
- generates JaCoCo coverage report
- runs the known-defect tests as a separate step after the main tests
- uploads surefire test reports and JaCoCo coverage reports as a test-report artifact


#### Nightly
The nightly only runs when triggered manually or due to the schedule. It depends on the successful completion of 
build-and-test and has a 30-minute timeout. It checks out and sets up java 21 the same way
- runs performance tests
- runs PIT mutation tests 
- uploads Surefire and PIT reports as a separate nightly-reports artifact.

![img_2.png](img_2.png)

## 5.3 Automate aspects of the testing

| Automations          | Method                                                                                                    | Result                                                         |
|----------------------|-----------------------------------------------------------------------------------------------------------|----------------------------------------------------------------|
| Functional tests     | Unit, integration and system (HTTP) tests run on every push and pull request                              | see 5.4                                                        |
| Coverage measurement | JaCoCo report generated on each build and uploaded                                                        | 96.2% instruction, 93.5% line, 100% branch                     |
| Known weaknesses     | known-defect tests run as their own step, kept apart from the main results                                | the concurrency finding                                        |
| Mutation testing     | PIT runs in the nightly job. A mutant is killed when a test fails because of the introduced change        | 95% mutation coverage, 99% test strength                       |
| Performance          | The performance test runs in the nightly job and assesses response times, throughput and request failures | load scenario (500 requests, 20 threads) passed its assertions |

## 5.4 Demonstrate the CI pipeline functions
The successful execution of the GitHub Actions workflow demonstrates that the implemented CI pipeline operates as 
expected. The pipeline completed in approximately 3 minutes and 46 seconds and generated two report artifacts. The 
JaCoCo and PIT reports provide evidence of the coverage and effectiveness of the automated tests as seen in 5.3.

![img.png](img.png)
![img_1.png](img_1.png)
