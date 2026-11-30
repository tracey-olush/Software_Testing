# LO4
Results come from [LO3.md](LO3.md)

## 4.1 Identifying gaps and omissions
- Ten LocalStack tests (six DynamoDB and four S3) could not execute because Testcontainers would not run. Thus, the application’s interactions with actual containerised storage services could not be fully verified. Tests using mocked dependencies cannot provide equivalent evidence of real service integration.
- Overall instruction coverage was 96%, but the config package achieved only 58% and the root dispatch package 37%. One class and five methods were also not covered. These areas should be examined to establish whether important behaviour is untested.
- JaCoCo measures code execution rather than whether tests detect incorrect behaviour. Thus, a high instruction and branch coverage does not establish that the tests identify.
- Though there was a load test in SystemHTTPTest, a single test provides limited evidence of performance under different workloads. Further testing with varying request volumes and concurrency would have been better.
- The load test submits requests with unique manifest numbers, and does not vary in volume or concurrency.
- The system HTTP tests use in-memory repositories and a simulated tariff service rather than the actual AWS-backed configuration. These do not verify the complete application operating with S3 and DynamoDB together. Running end-to-end tests against containerised storage services would be better. 
- The duplicate check and the shipment write are separate operations, so two simultaneous requests with the same manifest number could both pass the check. I tested it with concurrentDuplicateRegistrationsAllowOnlyOneRegistration which is tagged with known defect as it does not pass the check.

## 4.2 Establish target levels
1.  Have at least 95% instruction and line coverage across application packages. ChargeCalculator and ShipmentRegistrationService, should have 100% instruction coverage due to their importance in calculating charges and registering shipments.
2. Execute all 36 planned integration tests, with 100% passing. S3 archiving and DynamoDB operations should be verified using LocalStack rather than relying exclusively on mocked dependencies. 
3. Process 500 HTTP requests using 20 concurrent threads, with a 95th percentile response time below 500 ms. 
4. Verify that invalid requests, missing resources and duplicate manifests produce the expected error responses. External tariff failures should be handled without crashing the application or leaving incomplete registrations. 
5. Verify that parcel charges follow the specified tariff, weight, base fee and fuel surcharge rules. Calculated charges should be rounded to two decimal places. 
6. Verify that every supported endpoint returns the expected HTTP status code and response structure for valid requests, invalid input and missing resources. 
7. Verify that each successful registration creates exactly one shipment record and one corresponding archived manifest.

## 4.3 Evaluate target levels
|                                                                              Achieved result                                                                              | Target |                                                                                                    Evaluation                                                                                                     |
|:-------------------------------------------------------------------------------------------------------------------------------------------------------------------------:|--------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------:|
|        96% instruction, 93.5% line and 100% branch. Both ChargeCalculator and ShipmentRegistrationService are within packages achieving 100% instruction coverage.        | 1      | Mostly met. Overall instruction and branch coverage exceeded the targets, although line coverage was slightly below 95%. The critical calculation and registration components achieved full instruction coverage. |
|  141 of 130 tests passed, 1 failed. Six DynamoDB and four S3 LocalStack tests could not execute because Testcontainers would not run. 26 out of 36 integration tests ran  | 2      |                                        Partially met. Almost all executed tests passed, but the ten outstanding tests leave actual S3 and DynamoDB integration unverified.                                        |
|                            SystemHTTPTest successfully tested 500 requests using 20 concurrent threads, and all performance assertions passed.                            | 3      |                                                     Met for the tested workload. The application satisfied the defined 95% response-time threshold of 500 ms.                                                     |
|                  Tests covered malformed manifests, missing shipment references, duplicate manifests, tariff failures and registration/deletion faults.                   | 4      |                                                            Largely met. The tests demonstrate that the application handles expected failure scenarios.                                                            |
|                                        ChargeCalculatorTest covers parcel charge calculations and rounding. All four tests passed.                                        | 5      |                                Met for the tested scenarios. The tests provide evidence that the calculation and rounding rules are implemented correctly for the selected inputs.                                |
| Controller, integration and system HTTP tests exercised successful requests, invalid manifests, duplicate registrations and missing resources. All executed tests passed. | 6      |                                             Met for the tested scenarios. The application returned the expected responses for the tested valid and invalid requests.                                              |
|                                 Tests examined successful registration, retrieval, deletion and cleanup following registration failures.                                  | 7      |                      Partially met. Application-level behaviour is tested, but the non-executed LocalStack tests prevent confirmation of the complete S3 and DynamoDB persistence workflow.                       |

Overall, the testing achieved strong results, particularly in code coverage, API behaviour and the tested performance 
workload. However, the 92.9% test execution rate means that the full planned tests were not completed. 

## 4.4 Improvements
The best improvement would be to resolve the Testcontainers issue and run the ten outstanding LocalStack tests. This 
would verify that S3 archiving and DynamoDB operations work correctly together, rather than relying on mocked or 
in-memory implementations. Any failures should be investigated and resolved thus, strength the second target level. 


Review the uncovered code in the config and root dispatch packages to determine whether important behaviour is 
currently untested. Include targeted tests for relevant configuration and error-handling. This would help meet the 
95% coverage target, particularly the 95% line coverage target (first target level) that was not achieved.


Introduce tests with varied request volumes and concurrency to strengthen the third target level and increase confidence 
in performance of the system. In addition, adding more boundary values for ChargeCalculator test would help exceed the 
fifth target level. 