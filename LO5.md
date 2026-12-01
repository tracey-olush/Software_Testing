# LO5

## 5.1 Identify and apply review criteria


|                   Location                    |        Criterion        |                                                                   Finding                                                                   |                                         Test                                         |
|:---------------------------------------------:|:-----------------------:|:-------------------------------------------------------------------------------------------------------------------------------------------:|:------------------------------------------------------------------------------------:|
| ShipmentRegistrationService.register, line 58 |       Concurrency       |                    manifestExists then put is not atomic; two requests can both pass the check. no enforced uniqueness.                     |            concurrentDuplicateRegistrationsAllowOnlyOneRegistration fails            |
|   ShipmentQueryService.delete, lines 57-58    |    Failure handling     | Index item is removed before the S3 object. If archive.remove throws, the item is gone, the retry returns 404 and the manifest is orphaned. | deletePropagatesAnArchiveFailure checks only the exception, not the resulting state  |
|  InMemoryShipmentRepository.remove, line 49   | Fake-versus-real memory |                    Always returns false, even after removing; DynamoShipmentRepository.remove returns true in that case.                    | InMemoryShipmentRepositoryTest.removeDeletesTheItem does not assert the return value |
|     ShipmentRegistrationService, line 63      |    Duplicated rules     |                           Manifest key format is built instead of using ManifestKeys.keyFor which can mismatches.                           |    only guarded by an equality assertion in registersArchivesAndIndexesAShipment     |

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
