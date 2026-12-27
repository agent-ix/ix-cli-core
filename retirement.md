# E · Review the retirement of `@agent-ix/ix-cli-core`

**Decision pending.** This document prepares a later owner review under
[FR-206](https://github.com/agent-ix/ix-cli/blob/main/spec/functional/host/FR-206-retire-typescript-packages.md). Keep this slice on hold until
[slice D](https://github.com/agent-ix/ix-cli/blob/main/plan/age-2382-retire-typescript.md) has been accepted.
The registry, published packages and repository remain available.
This change touches documentation only.

## Consumers and replacement

The last TypeScript host and its local and elements packages consume this
framework. They move together in slice D of ix-cli. The other public consumers
were checked on 2026-12-27. Private consumers are listed on AGE-2382.

| Consumer | Source | Own tests | Needed before the notice |
|---|---|---|---|
| cli-agent-evals | Moved off in cli-agent-evals#28 (`dcbca294`) | `pnpm test` at that commit: 26 passed | A release. The newest one on npm, 0.3.1, still depends on this framework |
| ix-flow | Moved off in ix-flow#51 (`d9acf315`) | Recorded on AGE-2382 | A release. The newest one on npm, 0.3.5, still depends on this framework |
| filament-examples | Indirect: `agent-evals` pins cli-agent-evals 0.3.0 | None recorded | Move to the new cli-agent-evals release and pass its own tests |

**New consumer releases must precede the notice.** Until then a new install of
a current consumer release pulls the deprecated package. The same order applies
to each private consumer: release it without this framework, move the
repositories that pin the old release, then send the notice. The owner may
instead decide to drop a consumer. ix-flow also locks the published 0.12.0
through a development dependency on its own release 0.3.5, for comparison only.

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
3. Confirm that each consumer above has a release without this framework and that
   no maintained repository pins an older one.
4. Obtain recorded owner clearance before sending a registry notice. Confirm
   that an exact historical version and its locked dependencies still install.
5. If the owner agrees, record a dated decision explicitly naming
   `agent-ix/ix-cli-core` on AGE-2382 **after** the switch and **before**
   archiving. Missing evidence keeps the repository open. Registry notices
   and repository archiving remain separate operator actions.
