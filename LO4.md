# LO4

## 4.1 Identifying gaps and omissions
- Ten LocalStack tests (six DynamoDB and four S3) could not execute because Testcontainers would not run. Thus, the application’s interactions with actual containerised storage services could not be fully verified. Tests using mocked dependencies cannot provide equivalent evidence of real service integration.
- Overall instruction coverage was 96%, but the config package achieved only 58% and the root dispatch package 37%. One class and five methods were also not covered. These areas should be examined to establish whether important behaviour is untested.
- JaCoCo measures code execution rather than whether tests detect incorrect behaviour. Thus, a high instruction and branch coverage does not establish that the tests identify. Mutation testing could provide additional evidence of test effectiveness.
- Though there was a  load test in SystemHTTPTest, a single test provides limited evidence of performance under different workloads. Further testing with varying request volumes and concurrency would have been better.
- The load test submits requests with unique manifest numbers, so it does not establish whether duplicate-manifest protection remains reliable when multiple requests attempt to register the same manifest simultaneously. Since duplicate checking and shipment insertion are separate operations, concurrent requests could potentially both pass the duplicate check and create duplicate records. A concurrent duplicate-registration tests would improve this.
- The system HTTP tests use in-memory repositories and a simulated tariff service rather than the actual AWS-backed configuration. These do not verify the complete application operating with S3 and DynamoDB together. Running end-to-end tests against containerised storage services would be better. 

## 4.2 Establish target levels
- Have at least 95% instruction and line coverage across application packages. ChargeCalculator and ShipmentRegistrationService, should have 100% instruction coverage due to their importance in calculating charges and registering shipments.
- Execute all 36 planned integration tests, with 100% passing. S3 archiving and DynamoDB operations should be verified using LocalStack rather than relying exclusively on mocked dependencies.
- Process 500 HTTP requests using 20 concurrent threads, with a 95th percentile response time below 500 ms.
- Verify that invalid requests, missing resources and duplicate manifests produce the expected error responses. External tariff failures should be handled without crashing the application or leaving incomplete registrations.
- Verify that parcel charges follow the specified tariff, weight, base fee and fuel surcharge rules. Calculated charges should be rounded to two decimal places.
- Verify that every supported endpoint returns the expected HTTP status code and response structure for valid requests, invalid input and missing resources.
- Verify that each successful registration creates exactly one shipment record and one corresponding archived manifest.

## 4.3 Evaluate target levels
|                                                                                    Achieved result                                                                                     |                                                                                                         Evaluation                                                                                                          |
|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------:|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------:|
| 96% instruction coverage, 93.5% line coverage and 100% branch coverage. Both ChargeCalculator and ShipmentRegistrationService are within packages achieving 100% instruction coverage. |      Mostly met. Overall instruction and branch coverage exceeded the targets, although line coverage was slightly below 95%. The critical calculation and registration components achieved full instruction coverage.      |
|                       128 of 138 tests executed successfully. Six DynamoDB and four S3 LocalStack tests could not execute because Testcontainers would not run.                        |                                                Partially met. All executed tests passed, but the ten outstanding tests leave actual S3 and DynamoDB integration unverified.                                                 |
|                                  SystemHTTPTest successfully tested 500 requests using 20 concurrent threads, and all performance assertions passed.                                   |                                                          Met for the tested workload. The application satisfied the defined p95 response-time threshold of 500 ms.                                                          |
|                         Tests covered malformed manifests, missing shipment references, duplicate manifests, tariff failures and registration/deletion faults.                         |                                                             Largely met. The tests demonstrate that the application handles several expected failure scenarios.                                                             |
|                                              ChargeCalculatorTest covers parcel charge calculations and rounding. All four tests passed.                                               | Met for the tested scenarios. The tests provide evidence that the calculation and rounding rules are implemented correctly for the selected inputs, although additional boundary-value testing could strengthen confidence. |
|       Controller, integration and system HTTP tests exercised successful requests, invalid manifests, duplicate registrations and missing resources. All executed tests passed.        |                                                  Met for the tested scenarios. The application returned the expected responses for the tested valid and invalid requests.                                                   |
|                                        Tests examined successful registration, retrieval, deletion and cleanup following registration failures.                                        |                           Partially met. Application-level behaviour is tested, but the non-executed LocalStack tests prevent confirmation of the complete S3 and DynamoDB persistence workflow.                            |

Overall, the testing achieved strong results, particularly in code coverage, API behaviour and the tested performance 
workload. However, the 92.8% test execution rate means that the full planned tests were not completed. 

## 4.4 Improvements
The best improvement would be to resolve the Testcontainers issue and run the ten outstanding LocalStack tests. This 
would verify that S3 archiving and DynamoDB operations work correctly together, rather than relying on mocked or 
in-memory implementations. Any failures should be investigated and resolved. 


Review the uncovered code in the config and root dispatch packages to determine whether important behaviour is 
currently untested. Include Add targeted tests for relevant configuration and error-handling. This would help meet the 
95% coverage target, particularly the line coverage target that was not achieved.


Introduce tests for simultaneous registration attempts using the same manifest number to establish whether duplicate 
records can be created. In addition, testing test scenarios where shipment persistence fails and subsequent S3 archive 
cleanup fails. These tests would help identify potential inconsistencies and orphaned manifests, thus showing that 
the application maintains data integrity under failure conditions.