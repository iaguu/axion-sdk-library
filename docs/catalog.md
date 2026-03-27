# SDK Catalog

## Purpose

Use this catalog as the first stop for SDK discovery.

## SDKs

### `axion-auth-sdk`

Use for authentication flows, tokens, session wiring, and identity-aware integrations.

### `axion-core-sdk`

Use for shared primitives, domain utilities, transport abstractions, and common client helpers.

### `axion-data-sdk`

Use for data access, typed API integration, and Axion data workflows.

### `axion-pay-sdk`

Use for payment flows, checkout integrations, paytag operations, and billing-related automation.

## Migration note

Older workflows may reference each SDK directly. The preferred discovery path is now:

1. `axion-sdk-library`
2. target SDK repository
3. tagged release or package distribution
