---
name: php-lint-workflow
description: Run scoped PHP syntax, formatting and static analysis checks with project tools such as Pint, PHPCS, PHP-CS-Fixer, PHPStan, Larastan or Psalm.
---

# PHP Lint Workflow

## Choose scope and tools

Locate the owning Composer package. Read scripts, CI and tool configuration before invoking wrappers. Include staged, unstaged and new PHP files relevant to the task. Skip deleted files, vendor and generated caches. Use the project's container or local binaries. Inspect scripts for writes before a check-only request.

## Run checks

Use the configured subset of these examples from the package root, replacing paths with real files. On Windows use the installed .bat proxies when appropriate.

- Syntax per file: `php -l "src/Order.php"`. Check the exit status for each file. This does not validate class loading or template rendering.
- Style: `vendor/bin/pint --test src/Order.php`, `vendor/bin/phpcs src/Order.php` or `vendor/bin/php-cs-fixer fix --dry-run --diff src/Order.php`. Follow the project's chosen standard.
- Types: `vendor/bin/phpstan analyse src/Order.php` or `vendor/bin/psalm src/Order.php`. Keep configured bootstrap and framework extensions. For shared signatures, traits or configuration changes run the owning package's normal analysis to cover callers.

## Resolve findings

Trace nullable values, array offsets and inferred model types to their source. Fix incorrect assumptions before adding annotations. Preserve configured levels and baselines. Compare with the same check on an available base revision before calling a finding pre-existing. Label uncertain attribution explicitly.

For requested fixes, constrain formatters to relevant paths, inspect the diff and rerun checks. Report scope, new findings, remaining issues and skipped tools separately. Route bootstrap failures to php-build-resolver.
