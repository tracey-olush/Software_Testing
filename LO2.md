# LO2
Refer to requirements from [LO1.md](LO1.md)

## 2.1 Construction of the test plan
The test was based on the function and non-functional requirements stated in LO1. I 
divided by approach into unit, integration and system tests.


The plan was to test as developing, following the principles of Test-Driven Development (TDD). As each requirement was 
implemented, corresponding test cases were identified to establish the expected behaviour. This also allowed additional 
tests to be introduced when implementation decisions revealed further potential failure scenarios. 


**Unit tests** focused on components with predictable inputs and outputs. For example, ChargeCalculatorTest verifies 
that parcel charges are calculated using the correct tariff values, parcel weights and fuel surcharge.
(Requirements: 1, 2, 8, 25)


As the registration service used several dependencies, I used **Mockito**. It controlled the responses of the tariff client,
archive and repository, allowing individual failure scenarios to be done without relying on external services. Thus, 
ShipmentRegistrationServiceTest successfully tests registration, duplicate manifest handling and parcels that cannot be rated.
(Requirements: 3, 4, 9, 17, 19, 20, 26, 32)


**Integration tests** verified that components behaved correctly when connected to external dependencies. The tariff client 
tests simulate HTTP responses and Testcontainers are used to test the storage implementations against containerised S3 and 
DynamoDB dependencies. I plan to simulate a failure and verify that the archive is removed, preventing an incomplete registration from remaining in storage.
(Requirements: 7, 10, 11, 12, 13)


**System tests** verifies the application through its HTTP endpoints. This is submitting manifests, retrieving shipments, 
accessing original archived manifests, listing shipments by carrier and deleting shipments. I also include negative scenarios 
like malformed JSON, invalid manifests, duplicate submissions and requests for non-existent shipment references. These 
tests verify that the application returns the appropriate HTTP responses rather than simply checking the happy-path.
(Requirements: 2, 4, 5, 6, 13, 14, 15, 16, 18)


The **known-defect tag** are for tests where the implementation was found to go against the stated requirements.

## 2.2 Evaluate Quality of Test Plan
**Strengths**
 - The test plan provides broad coverage of the application's main requirements by combining unit, integration and system 
testing. 
 - It includes negative scenarios to assess how the application responds to invalid inputs, irretrievable tariff 
and storage operation fails. 
- It tests the registration failure and storage cleanup. Since the registration uses two separate storage
systems, a successful HTTP response does not guarantee it has been stored consistently. Simulating a DynamoDB failure 
after the S3 archive operation provides evidence that the application handles partial failures rather than leaving 
incomplete records behind.
- It uses Mockito which makes it possible to reproduce specific dependency responses and failure conditions consistently 
- It uses Testcontainers which provides stronger evidence that the storage implementations work against actual containerised services. This reduces the risk of relying 
entirely on mocked behaviour that might conceal integration problems.

**Limitations**
- The tests cannot represent every possible combination of external service failures.
- There is only one load scenario.
- The systems uses mocks thus cannot guarantee that the application will behave identically when interacting with an independently
  running external service.
- The system tests use in-memory repositories and a simulated tariff service.

## 2.3 Instrumentation of Code
I used test assertions, dependency verification and JaCoCo to assess the behaviour and test coverage of the application.

- Assertions tests provide direct evidence that the application produces the expected results. For example, the charge 
calculation tests compare the calculated parcel charge against an expected value.
- Assertions and verification of dependency interactions help make the internal application behaviour observable during testing.
- ArgumentCaptor stores which S3 key was achieved thus allows the test to check if the same key was removed after a failure. 
- JaCoCo was used to measure code coverage by recording which instructions and branches were executed during the 
testing. (96% instruction, 100% branch) It was only used as a supporting instrument for evaluating the completeness of the tests as coverage does not determine if output was correct.
- Latch-based probe was uses two latches in manifestExists so both threads pause at the duplicate check at the same time, making the race condition repeatable

## 2.4 Evaluate Instrument
Captors check that the right key was targeted. The latch-based probe checks the weakness found in the code review and works for the concurrency requirement (32).


JaCoCo shows clearly where tests do not reach. However, the report shows a significant cap in the configuration layer with 
AWSClientsConfig having 0% instruction coverage. All 60 of its instructions, where not executed as the Testcontainers could not be resolved. 
In comparison, the other seven classes in the configuration package achieved 100% instruction coverage.


Having more  diagnostic information around the registration and storage would improve instrumentation. Structured 
logging could make it easier to trace whether the manifest archive, DynamoDB write and any subsequent cleanup operation 
succeeded or failed. Information like shipment reference and operation being performed, would make failures easier to investigate.


Overall, the combination of assertions, dependency verification, captors, Testcontainers and JaCoCo provides a useful level of 
observability during testing. However, additional configuration tests and more contextual diagnostic logging would 
strengthen the instrumentation and provide greater confidence in the application's behaviour.
