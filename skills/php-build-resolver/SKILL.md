---
name: php-build-resolver
description: Diagnose and fix PHP runtime, Composer dependency, autoload, framework bootstrap and failing PHP test or CI errors with minimal changes.
---

# PHP Build Resolver

## Reproduce the first failure

Capture the failing command, working directory and first actionable error. Match CI's container, PHP binary and environment. Compare `php -v`, `php --ini` and `php -m` inside the affected runtime. CLI and web workers can load different settings. Redact secrets from output.

## Isolate the cause

- Parse error: lint the reported file under the target PHP version. Inspect the preceding expression and syntax compatibility before editing.
- Platform mismatch: compare Composer constraints, config.platform and actual extensions. With a lockfile use `composer check-platform-reqs --lock`. Resolve the runtime mismatch instead of bypassing platform checks.
- Dependency failure: run `composer validate` and inspect the first conflicting constraint. Use `composer why-not vendor/package VERSION` with the actual target. For missing dependencies in a trusted checkout with a lockfile, use the project's install workflow. Inspect plugins and scripts for side effects. Avoid blanket updates and unintended lockfile changes.
- Class missing: verify namespace prefix, path case on Linux, class name and autoload-dev versus production installation. Regenerate autoload metadata only when stale. A missing dev tool may reflect a no-dev install.
- Bootstrap failure: trace the first application frame through service registration, generated configuration and required environment keys. Limit cache changes to the affected local environment.
- Assertion failure: isolate the test and confirm expected behavior before changing code or fixtures. Preserve meaningful assertions.

Rerun the smallest reproducer and the original failing command. Check the diff for unrelated generated files. Report the cause, fix and any remaining environment blocker.
