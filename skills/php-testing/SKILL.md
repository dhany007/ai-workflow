---
name: php-testing
description: Design, write and run PHP unit, integration and feature tests with PHPUnit, Pest or the existing framework test harness.
---

# PHP Testing

## Select the test boundary

Read existing tests, Composer scripts, phpunit.xml or its distribution version and any Pest bootstrap. Match installed runner conventions and the repository's test base class.

- For pure logic, use a unit test with named datasets for meaningful boundaries.
- For request validation, authorization or serialization, exercise the actual route. Assert status, response shape and persisted effects. Include a denied request and verify no write occurred.
- For queries, constraints and transactions, use an isolated test database. Confirm the resolved connection is disposable before migrations or reset helpers. Use the production database engine when testing engine-specific behavior.

## Choose regression cases

For a PATCH bug distinguish omitted, null, zero and invalid input. For a retried job, run the same payload twice and verify the durable effect occurs once. For time-dependent code freeze the clock and restore it during teardown.

Fake external HTTP, mail or queues at their boundaries. When a queue fake only proves dispatch, test handler behavior separately. Transaction-wrapped tests may hide after-commit behavior. Use the project's commit-aware harness for those cases.

## Verify

For a bug, reproduce the expected failure before fixing when practical. Check that the assertion fails for the intended reason. Use the repository wrapper or a focused command such as `vendor/bin/phpunit --filter testUpdatesOrder tests/OrderTest.php` or `vendor/bin/pest tests/OrderTest.php`. Then run the affected suite. Report skipped tests, missing services and any suite left unrun.
