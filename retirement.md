# E · Review the retirement of `@agent-ix/ix-cli-core`

**Decision pending.** This document prepares a later owner review under
[FR-206](https://github.com/agent-ix/ix-cli/blob/main/spec/functional/host/FR-206-retire-typescript-packages.md). Keep this slice on hold until
[slice D](https://github.com/agent-ix/ix-cli/blob/main/plan/age-2382-retire-typescript.md) has been accepted.
The registry, published packages and repository remain available.
This change touches documentation only.

## Consumers and replacement

The last TypeScript host and its local and elements packages consume this
framework. They move together in slice D of ix-cli. cli-agent-evals
moved off in cli-agent-evals#28 and ix-flow in ix-flow#51 (`d9acf315`, checked
on 2026-12-27). ix-flow still locks the published 0.12.0 through a development
dependency on its own release 0.3.5. These two and the private consumers
tracked under AGE-2382 each need their consumer test record on that ticket, or
the owner's decision to drop that consumer.

| Old responsibility | Destination |
|---|---|
| CLI status, stream handling, version and precedence | [ix-cli-kit](https://github.com/agent-ix/ix-cli-kit) |
| Command composition, settings and secret storage | [ix-cli](https://github.com/agent-ix/ix-cli) host and registry, ix-config and ix-secrets |
| Device login and host-keyed sessions | The optional agent-ix/auth module and the native credential boundary |
| Installation, discovery and activation | Native ix-marketplace and the [ix-module contract](https://github.com/agent-ix/ix-module) |
| JavaScript plugin hooks and oclif wrappers | Withdrawn. The Rust host admits manifest routes and launches executables. |

The old framework declares direct dependencies on `@agent-ix/ts-plugin-kit` and
`@agent-ix/ix-ui-cli`. Hold both successor slices until the last maintained core
consumer has left. Preserve the published dependency graph for rollback.

## Proposed registry text

Scope: **every published version** of `@agent-ix/ix-cli-core`. No other
package is in scope. This is text for the owner to review.

> Use ix-cli-kit for Rust CLI infrastructure. Use the Rust ix host for ix commands. There is no drop-in npm replacement for this framework.

## Decision record

1. Retain the exact head and the installed dependency report of every consumer.
   Attach its migration tests or the decision to drop it to AGE-2382.
2. Confirm the Rust switch, the closed rollback window and the merged host source removal.
   Keep all installed historical versions available for recovery.
3. Obtain recorded owner clearance before sending a registry notice. Confirm
   that an exact historical version and its locked dependencies still install.
4. If the owner agrees, record a dated decision explicitly naming
   `agent-ix/ix-cli-core` on AGE-2382 **after** the switch and **before**
   archiving. Missing evidence keeps the repository open. Registry notices
   and repository archiving remain separate operator actions.
