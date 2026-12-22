---
name: php-patterns
description: Apply idiomatic PHP design when implementing, reviewing, or refactoring PHP services, controllers, jobs, and libraries.
---

# PHP Patterns

## Establish the contract

Read the nearest composer.json, CI runtime matrix and a neighboring implementation. Check the minimum supported PHP version before introducing enums, readonly properties or newer type syntax. Respect existing PSR-4 mappings and framework boundaries. Avoid adding a framework to plain PHP.

## Preserve PHP semantics

- Validate request data before coercion. For a PATCH field, use array_key_exists when explicit null means clear and absence means unchanged. The null coalescing operator treats both alike. Avoid empty() when "0" is valid.
- Use native types for stable contracts and PHPDoc for shapes, generics and list element types. Check callers before tightening signatures or enabling strict_types. Named arguments make public parameter names relevant.
- After filtering a list, reindex with array_values if the API promises a JSON array. Preserve keys for maps. Test sparse keys and the empty case.
- Keep money in the project's decimal representation or integer minor units. Make rounding and timezone conversions explicit at boundaries.

## Services and persistence

Keep validation and HTTP mapping near the controller. Use existing Laravel form requests and policies or Symfony validators and voters where present. Map only allowed fields and scope reads and writes to the authorized tenant.

Bind query values and allowlist dynamic sort columns. Check relation access in loops for N+1 queries. Keep related writes atomic and dispatch dependent work after commit. For guaranteed delivery use the project's outbox or equivalent. Make retried jobs safe against duplicate effects.

Catch specific expected exceptions, preserve the previous exception when translating, and let the application's handler report unexpected failures. Verify changed contracts with focused tests.
