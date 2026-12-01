# mcp-kiko Deprecation Plan

> **Status**: Legacy maintenance mode
> **Replacement**: KikoBooks Connector Platform
> **Customer distribution targets**: ChatGPT, Claude, and Meta Muse
> **Customer products**: KikoBooks for CB and Accountant.World for CA

## Decision

`@agentkiko/kikobooks-mcp-server` is not the long-term connector architecture. It requires a local Node.js/stdio process and an organization API key, so it does not provide native browser OAuth installation, platform directory distribution, centralized revocation, or a consistent customer experience.

New connector features must not be added here. New work belongs in the KikoBooks app repository under the hosted Connector Platform initiative.

## What Remains Supported Temporarily

- Critical security fixes.
- Compatibility fixes required by an existing release.
- Documentation and migration guidance.
- Existing local `stdio` users during the migration window.

## What Is Frozen

- New accounting, CRM, proposal, workflow, or reporting tools.
- ChatGPT, Claude, or Meta adapter work.
- OAuth server/client work.
- VS Code customer onboarding.
- New npm-first product messaging.
- New platform partnerships or directory submissions from this package.

## Replacement Gates

The package will be deprecated and the repository archived only after all of these are true:

1. Hosted KikoBooks and Accountant.World connectors connect through browser OAuth.
2. ChatGPT and Claude private pilots pass tenant-isolation, scope, revocation, and output-minimization tests.
3. The hosted read catalog covers the useful existing read scenarios.
4. Public support, privacy, terms, and migration documentation point to hosted connectors.
5. Any active users receive a deprecation notice and migration period.
6. Product/API contract references are removed or intentionally retained as historical documentation.
7. Security review approves removal of the local API-key path from primary onboarding.

## Retirement Sequence

1. Mark repository and npm package legacy.
2. Stop feature releases; allow security-only patches.
3. Publish hosted connector pilots.
4. Move public website and help documentation to hosted installation.
5. Announce npm deprecation with a final security/compatibility release if required.
6. Run the final `npm run verify` and release check.
7. Deprecate the npm package using the supported npm deprecation mechanism with the replacement URL.
8. Archive the GitHub repository after support references and directory metadata are migrated.
9. Preserve tags, provenance, advisories, and historical releases.

## User Migration

Existing users should disconnect or revoke the local organization API key after moving to a hosted connector. No user should paste that key into ChatGPT, Claude, Meta Muse, or any other hosted assistant as the replacement mechanism.
