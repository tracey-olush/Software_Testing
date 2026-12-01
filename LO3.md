# LO3
Refer to requirements from [LO1.md](LO1.md) and coverage from [JaCoCo.png](JaCoCo.png).

## 3.1 Range of techniques
The testing for Dispatch Manifest Hub followed the test plan established in Section 2, although not every proposed 
scenario was implemented.


**Unit testing (92 tests)** uses JUnit to verify individual classes and their behaviour. **Mockito** is used to isolate 
dependencies in service tests, allowing scenarios such as duplicate registration, tariff failures and storage errors 
to be tested without relying on the actual external services.


**Integration testing (36 tests)** examines interactions between application components and external dependencies. The unverified
10 tests were to simulate LocalStack through Testcontainers: DynamoShipmentRepositoryLocalStackTest (6 tests) verifies 
DynamoDB operations, and S3ArchiveLocalStackTest (4 tests) verifies S3 archiving behaviour.


**System testing (5 tests)** evaluates the application through its HTTP interface. SystemHTTPTest (4 tests) completes HTTP 
workflows and includes a load test, while SystemRestTariffTest (1 test) examines the application interacting with the 
REST tariff service.


There are additional tests. The **fault inject tests (5 test)** examines registration failure scenarios and failure handling 
during shipment deletion. The **lifecycleTest (1 test)** tests application lifecycle behaviour. The **concurrency test (1)** checks 
how the system deals with two simultaneous registrations of the same manifest number. The **load test (1)** check whether
500 requests on 20 threads had 95% assertion. The **negative test** were included within the integration and system tests.
**PIT tests** were added to the continuous integration pipeline and check whether the tests detect small injected faults.
**Web-layer tests** were used to verify HTTP response match the requirements. (Requirements: 2, 4, 17, 18, 19, 20, 26, 31, 32)


Black-box testing techniques like  equivalence partitioning, boundary-value analysis and error guessing were used.
Equivalence partitioning is used in testing for valid and invalid manifests, and different tariff outcomes. Boundary-value 
analysis is used in the charge calculations for two-decimal-place rounding boundaries to verify HALF_UP. Error guessing is
used in tests with malformed JSON, duplicate manifest numbers, unavailable tariff services, missing shipment 
references and storage failures.


Lastly, JaCoCo was used as a code coverage tool to support white-box testing by measuring instruction, line and branch 
coverage. This identifies code that has not been exercised in tests. Mockito supports controlled testing of internal 
service behaviours by isolating dependencies and verifying the interactions.

## 3.2 Evaluation criteria
#### Code coverage
JaCoCo instruction, line and branch coverage were used to measure how extensively the tests exercises the 
application's implementation. Instruction and line coverage helped identify code that had not been executed, while 
branch coverage is used for evaluating conditional logic. Thus, having 100% branch coverage shows that all measured 
conditional branches were addressed. Thus, functional coverage is needed alongside code coverage as code can execute 
without behaving correctly.

#### Functional coverage
Functional coverage was used to assess whether the tests adequately address the application's specified requirements 
(1 - 20 and 25 - 32). Evaluating the different scenarios like successful registration, duplicate manifests, and 
deletion helps determine whether the system behaves as expected from an external user's perspective. The addition of negative scenarios, like 
malformed requests and missing shipment references, also show that invalid operations produce appropriate responses.

#### Reliability and PIT test
The number of successfully run tests and their pass rate were selected to evaluate whether the tests have consistent 
evidence of correct behaviour. A high pass rate indicates that the tested scenarios produced their expected outcomes.
Furthermore, the pit test (mutation) check whether the tests fail when the code is changed in small ways. However, it
can only cover the faults the PIT injects.

## 3.3 Testing results

| Result                                              | Count       |
|-----------------------------------------------------|-------------|
| Total tests                                         | 141         |
| Executed                                            | 131 (92.9%) |
| Passed                                              | 130         |
| Failed                                              | 1           |
| Not executed (Testcontainers could not be resolved) | 10          |

The concurrentDuplicateRegistrationsAllowOnlyOneRegistration() test failed as it was a known defect and tagged. The application
allows two users to register the same manifest at the same time, when one should be rejects and other accepted.


JaCoCo [JaCoCo.png](JaCoCo.png):

| Metric               | Result                   |
|----------------------|--------------------------|
| Instruction coverage | 96% (65 of 1,706 missed) |
| Branch coverage      | 100% (0 of 22 missed)    |
| Line coverage        | 93.5% (18 of 276 missed) |
| Methods missed       | 5 of 104                 |
| Classes missed       | 1 of 40                  |

**Mutation test:** 95% mutation coverage and 99% test strength. [LO5.md](LO5.md).


**Load test:** SystemHTTPTest ran 500 requests on 20 threads and the p95 assertion passed

## 3.4 Evaluate results
The results show that all 130 executed tests passed showing that the functions tested 
behave as expected. The high instruction and line coverage measured by JaCoCo suggest that relatively little of the 
application's implementation was left untested. The branch coverage also shows that both outcomes of the measured 
conditional branches were exercised. The PIT results show that the tests check the behaviour of the applications and not 
just run it.


However, 10 tests could not be run as Testcontainers could not be resolved so S3 and DynamoDB integration using local 
stack could not be tested. This creates a gap in the container-dependent integration scenarios and are not included in the 
coverage figures from JaCoCo. This is relevant as mocked repository tests cannot fully demonstrate that the application 
interacts correctly with the actual containerised storage services. Thus, requirements 10, 11, 12, 13, 14, 15, 16, 27 and 29 are
only covered using mock tests and in-memory repositories.


The uncovered AwsClientsConfig class is another 
limitation. Although the storage integration tests exercise the S3 and DynamoDB implementations, they do not necessarily 
exercise the application's production AWS client configuration. A focused Spring context test could verify that this 
configuration loads and creates the expected beans. In addition, there is only one scenario for the load test. 
