---
name: wdk-review-jsdocs
description: Review WDK source files for JSDoc format and type-annotation conventions (JSDoc blocks, tags, type precision, imports/exports, naming).
user-invocable: true
argument-hint: "[file or directory path to source files]"
---

# WDK JSDoc & Type Annotation Review

Review the source files at the provided path (or the current project's `src/` directory if none given). Apply all rules below.

For each violation found, report:
1. **Rule violated** (e.g., R1, R2, etc.)
2. **File and line**
3. **The offending code**
4. **Suggested fix** with corrected code

Group findings by file. After all files are reviewed, provide a summary with total violation counts per rule.

---

# WDK Types & JSDoc Standards

You are reviewing source files for a WDK (Wallet Development Kit) module. Apply the rules below to identify JSDoc and type-annotation violations and suggest fixes.

The rules are repository-agnostic. No WDK module is a "golden reference" — apply every rule to every module equally. If existing code conflicts with a rule, the code is the candidate for change, not the rule.

---

## JSDoc Format Rules

### R1. Every JSDoc block must start with a plain-text description before any tags

Every block that documents a component, `@typedef {Object}` declarations included, starts with a description. Tags like `@param`, `@returns`, `@type` must not appear before it. The only blocks without a description are the minimal `/** @private */` and `/** @internal */` markers (R6) and single-line `@typedef {import(...)}` aliases (R10, R11).

**Violation:**
```javascript
/**
 * @param {Provider} provider - An ethers provider.
 * @returns {Promise<string>} The address.
 */
```

**Correct:**
```javascript
/**
 * Returns the wallet address from the given provider.
 *
 * @param {Provider} provider - An ethers provider.
 * @returns {Promise<string>} The address.
 */
```

---

### R2. Use `{Object}` (capitalized) in `@typedef` kind-markers and `@template` constraints, not `{object}`

```javascript
// wrong — use Object as the kind-marker
/**
 * The confirmed and unconfirmed balances of an account.
 *
 * @typedef {object} GetBalanceResult
 */

// correct
/**
 * The confirmed and unconfirmed balances of an account.
 *
 * @typedef {Object} GetBalanceResult
 */

@template {object} TSchema             // wrong
@template {Object} TSchema             // correct
```

This applies only to `@typedef` kind-markers and `@template` constraints. Using `{Object}` as a value type in `@param`, `@property`, `@returns`, or `@type` is forbidden — see R13 (the options-bag pattern in R25 is the only exception).

---

### R3. Dash separator required in `@property` and `@param`

Every `@param` and `@property` tag must have a dash between the name and the description.

```javascript
@param {string} address The wallet address.       // wrong
@param {string} address - The wallet address.     // correct
```

---

### R4. No `[param=value]` default syntax — state default in description text

```javascript
@param {number} [timeout=15000] - Connection timeout.                      // wrong
@param {number} [timeout] - Connection timeout (default: 15,000).          // correct
```

The ban covers `@template` too — declare generic type parameters with the brace form, never bracket-defaults:

```javascript
@template [TSignedTransaction=unknown]     // wrong
@template {unknown} TSignedTransaction     // correct
```

---

### R5. `@private` only on class/namespace members, not module-level constants

Module-level constants (even those prefixed with `_`) shouldn't use `@private`.

**Violation:**
```javascript
/**
 * Compiled multicall constructor bytecode.
 * @private
 * @type {string}
 */
const _MULTICALL_BYTECODE = ...
```
Drop `@private`; keep the description and `@type`.

---

### R6. Private members are marked `@private`; full documentation is optional but encouraged

Private methods and properties (prefixed with `_`, like protected ones) must carry at least `/** @private */`. Full documentation (description, `@param`, `@returns`, `@type`) is not required, but it is a significant readability improvement — especially for complex components — so never flag it as a violation. When a private member is documented, the block must follow the same rules as public ones (R1, R3, R28, …).

**Violation (missing `@private`):**
```javascript
async _getFeeEstimator (bundlerUrl) { ... }
```

**Correct (minimal):**
```javascript
/** @private */
async _getFeeEstimator (bundlerUrl) { ... }
```

**Correct (documented):**
```javascript
/**
 * Returns the fee estimator for the given bundler URL.
 *
 * @private
 * @param {string} bundlerUrl - The bundler's URL.
 * @returns {Promise<FeeEstimator>} The fee estimator configured for the bundler.
 */
async _getFeeEstimator (bundlerUrl) { ... }
```

Internal (`@internal`) constants and properties likewise don't need full documentation. A component that a public or protected definition references is part of the public API, so it can't be internal: flag it. Either make it public and document it fully, or stop referencing it from the public API.

---

### R7. `@protected` members need full documentation

Properties need description + `@protected` + `@type`. Methods need a full block: description, `@protected`, `@param` for every parameter, and `@returns`.

**Violation (property — missing description):**
```javascript
/** @protected @type {number} */
this._timeout = timeout
```

**Correct (property):**
```javascript
/**
 * Connection timeout in milliseconds.
 * @protected
 * @type {number}
 */
this._timeout = timeout
```

**Correct (method):**
```javascript
/**
 * Builds the Safe initialization data for the given config.
 *
 * @protected
 * @param {SafeConfig} config - The Safe construction config.
 * @returns {Promise<string>} The encoded initialization data.
 */
async _buildInitData (config) { ... }
```

---

### R8. Always provide full JSDoc on overridden methods

Copy the parent's JSDoc on the override. Keep the superclass description and only append implementation-specific details after it (e.g., "Establishes the connection to the server. This client sends stateless REST requests, so the method resolves without opening a connection.") — never replace the original description. Make documentation more blockchain-specific when possible — add `@example`, narrow return types, clarify behavior. Drop any inherited `@throws` tag the implementation can never throw (`wdk-review-errors` E4). When the parent has `@overload` blocks, copy every one of them (R27).

The example overrides `WalletManager.getAccount` from `@tetherto/wdk-wallet`. It keeps both overloads and their `@throws`, narrows the return types, and makes the `@returns` descriptions more specific than the parent's "The account." (R28):

```javascript
/**
 * Returns the wallet account at a specific index (see [BIP-44](https://github.com/bitcoin/bips/blob/master/bip-0044.mediawiki)). EVM accounts derive at m/44'/60'/0'/0/{index}.
 *
 * @example
 * const account = await wallet.getAccount(1)   // m/44'/60'/0'/0/1
 * @overload
 * @param {number} [index] - The index of the account to get (default: 0).
 * @param {Object} [options] - Account options.
 * @param {string} [options.signerName] - The signer name.
 * @returns {Promise<WalletAccountEvm>} The EVM account at the given index.
 * @throws {ValueError} If the index is not valid.
 * @throws {NoSuchElementError} If a signer name is given but no signer exists with that name.
 * @throws {InvalidSignerError} If the signer doesn't support account derivation.
 * @throws {DisposalError} If the wallet manager or the given signer has been disposed.
 */

/**
 * Returns the wallet account associated with a registered signer. For
 * non-derivable signers (e.g., private-key signers), returns the signer's
 * single account. For derivable signers, returns the wallet account at the
 * signer's root, with no further derivation.
 *
 * @overload
 * @param {string} signerName - The signer name registered via {@link addSigner}.
 * @returns {Promise<WalletAccountEvm>} The EVM account of the given signer.
 * @throws {NoSuchElementError} If no signer exists with the given name.
 * @throws {DisposalError} If the wallet manager or the given signer has been disposed.
 */
async getAccount (indexOrSignerName = 0, options = {}) { ... }
```

---

### R9. Use `@implements` for interfaces, `@extends` only for real inheritance

`@implements {IFoo}` for interface conformance; `@extends` only for actual class inheritance. Omit `@extends` when the `extends` keyword is already present — it's redundant.

**Violation:**
```javascript
/** @abstract @extends IElectrumClient */
export default class BaseClient extends IElectrumClient { ... }
```

**Correct:**
```javascript
/**
 * Base class for the clients that connect to an Electrum server.
 *
 * @abstract
 * @implements {IElectrumClient}
 */
export default class BaseClient { ... }
```

When the interface is generic, `@implements` must supply the concrete type argument, never the bare name:

```javascript
@implements {IWalletAccount}            // wrong — missing generic argument
@implements {IWalletAccount<Cell>}      // correct
```

---

## Type Import/Export Rules

### R10. Import types via single-line `@typedef`; local types from their folder's `index.js`, SDK types from the SDK

Don't use runtime `import` statements for type-only imports.

**Violation:**
```javascript
// eslint-disable-next-line no-unused-vars
import BaseClient from './transports/client/base-client.js'
```

**Correct:**
```javascript
/** @typedef {import('./transports/index.js').IElectrumClient} IElectrumClient */
```

Import the module's own types from the `index.js` of their folder when it has one (`./transports/index.js`), not from the file that defines them. Import SDK-originating types, WDK packages included, directly from the SDK package, never through local module files that merely re-export them — the module's root `index.js` too, which re-exports them only for consumers (`wdk-review-dts` TD3, TD4):

```javascript
/** @typedef {import('./wallet-account-read-only-evm.js').Authorization} Authorization */   // wrong
/** @typedef {import('ethers').Authorization} Authorization */                              // correct
```

---

### R11. Use short alias names in JSDoc, not full `import(...)` paths inline

Define a `@typedef` alias at the top of the file; use the short name in `@param`/`@returns`.

**Violation:**
```javascript
/** @param {import('./transports/mempool-electrum-client.js').MempoolElectrumConfig} config */
```

**Correct:**
```javascript
/** @typedef {import('./transports/index.js').MempoolElectrumConfig} MempoolElectrumConfig */
// later: @param {MempoolElectrumConfig} config
```

---

## Type Annotation Rules

### R12. Canonical type syntax: `x[]` not `Array<x>`; `Record<string, T>` not index signatures

```javascript
@returns {Promise<Array<ElectrumUtxo>>}     // wrong
@returns {Promise<ElectrumUtxo[]>}          // correct

@type {{ [name: string]: ISigner }}         // wrong
@type {Record<string, ISigner>}             // correct
```

Define `@typedef` types as the singular element type and apply `[]` at the usage site (`@param {BaseAssetFilter<T>[]} filter`) — don't bake array-ness into the typedef.

---

### R13. Type-precision ladder: specific `@typedef` > SDK type > `Record<string, unknown>` > (never bare `Object`)

When choosing a type for a property, parameter, or return value, walk this ladder top-to-bottom and stop at the first option that fits:

1. **A specific named `@typedef`** — preferred whenever the shape is known.
2. **An SDK type imported via `@typedef`** — when the SDK already publishes the type for the concept.
3. **`Record<string, unknown>`** — only when the shape is genuinely arbitrary (user-provided metadata blob).
4. **Bare `Object`** — **forbidden as a value type** in `@param`, `@property`, `@returns`, `@type`, except in the options-bag pattern of R25. (`@typedef {Object} Foo` is fine — that's the typedef-kind marker, see R2.)

If you write `{Object}` outside a `@typedef` declaration or an R25 options bag, you've taken a shortcut. Find the right type.

Two refinements at the extremes of the ladder:

- If even `Pick<>` of an existing type leaves a field union looser than the runtime contract (e.g., `number | bigint` where the method always produces `bigint`), define and export a new ad-hoc typedef with the exact types.
- If a parameter's shape is genuinely implementation-specific and unknowable at the interface level, type it `{unknown}` — don't borrow a semantically wrong concrete type just because it's importable.

**Violation:**
```javascript
@param {Object} txs - The transactions.
@returns {Promise<Object>} The receipt.
```

**Correct:**
```javascript
/** @typedef {import('abstractionkit').MetaTransaction} MetaTransaction */
/** @typedef {import('abstractionkit').UserOperationReceiptResult} UserOperationReceipt */
@param {MetaTransaction[]} txs - The transactions to send.
@returns {Promise<UserOperationReceipt>} The receipt.
```

`Record<string, unknown>` for known shapes is also wrong:
```javascript
@property {Record<string, unknown>} domain     // wrong (known shape)
@property {TypedDataDomain} domain             // correct
```

---

### R14. Use SDK types instead of redundant custom `@typedef`

When the SDK provides a type for a concept, reference it directly instead of redefining a local equivalent.

```javascript
/**
 * The domain of the typed data to sign.
 *
 * @typedef {Object} TypedDataDomain
 * @property {string} [name] - The name of the signing domain.
 * @property {string} [version] - The version of the signing domain.
 */                                                                  // wrong — redefines the ethers type

/** @typedef {import('ethers').TypedDataDomain} TypedDataDomain */   // correct
```

---

### R15. Create type aliases for SDK types to match module naming

When using types from external SDKs, create a `@typedef` alias matching the module's naming (`Transfer` → `SparkTransfer`).

**Violation:**
```javascript
@returns {Promise<Object>} The Spark transfer with the given id.
```

**Correct:**
```javascript
/** @typedef {import('@buildonspark/spark-sdk').Transfer} SparkTransfer */
@returns {Promise<SparkTransfer>} The Spark transfer with the given id.
```

---

### R16. `@returns` must include `| null` when method can return null

If the implementation can `return null`, the `@returns` type must explicitly include `| null`. Return `null` only where the method's contract defines it, e.g., `getTransactionReceipt` before the transaction is included in a block. A lookup that finds nothing throws instead, unless its inherited contract returns `null` for that case (R26).

```javascript
@returns {Promise<EvmTransactionReceipt>}          // wrong (the receipt is null until the transaction is in a block)
@returns {Promise<EvmTransactionReceipt | null>}   // correct
```

---

### R17. Use `@throws` for error conditions — one tag per distinct condition

Document errors with `@throws`, stating the condition each one is thrown under. Give each distinct failure condition its own `@throws` tag — never merge conditions into one tag.

An error that carries a `reason` (e.g., `TransactionError`) covers one condition, the operation failing, and its `reason` tells the cases apart: one tag such as `@throws {TransactionError} If the transaction fails with an error.` is correct. Don't split it per reason.

R17 applies to the tags a module writes itself. A tag copied from the parent under R8 keeps the parent's wording, even when it names more than one trigger, such as `@throws {DisposalError} If the wallet manager or the given signer has been disposed.` Don't flag it. If the override can throw it for only some of those triggers, narrow the wording to them (`wdk-review-errors` E4).

```javascript
@throws {NoSuchElementError} If no signer exists with that name or the signer doesn't support derivation.   // wrong — merged
@throws {NoSuchElementError} If a signer name is given but no signer exists with that name.      // correct
@throws {InvalidSignerError} If the signer doesn't support account derivation.      // correct
```

---

### R18. Use `@see` for external documentation URLs

Link external protocol specs, RFCs, or API docs with `@see`. A link inside a description copied from the parent under R8 stays as the parent wrote it.

```javascript
@see https://electrum.readthedocs.io/en/latest/protocol.html#blockchain-address-get-balance
```

---

### R19. Use `@abstract` for abstract methods, `@interface` for interface classes

```javascript
/**
 * Interface for the clients that connect to an Electrum server.
 *
 * @interface
 */
export default class IElectrumClient {
  /**
   * Connects to the Electrum server.
   *
   * @abstract
   * @returns {Promise<void>} Resolves once the connection is established.
   */
  async connect () { throw new NotImplementedError('connect()') }
}
```

---

### R20. Union types for mutually exclusive config options

When a config object has mutually exclusive options (paymaster token vs. sponsorship policy), model them as a union of one typedef per option, not all properties on one type.

```javascript
/**
 * The configuration for paying gas fees with a paymaster token.
 *
 * @typedef {Object} TokenConfig
 * @property {string} paymasterTokenAddress - The address of the token used to pay gas fees.
 */

/**
 * The configuration for gas fees sponsored by a sponsorship policy.
 *
 * @typedef {Object} SponsorshipConfig
 * @property {string} sponsorshipPolicyId - The id of the policy that sponsors gas fees.
 */

/**
 * The wallet configuration: either a paymaster token or a sponsorship policy.
 *
 * @typedef {TokenConfig | SponsorshipConfig} Config
 */
```

---

### R21. No blank line between `*/` and the declaration it documents

```javascript
/**
 * Verifies a message's signature.
 */
                                  // wrong (blank line)
async verify (message, sig) { ... }

/**
 * Verifies a message's signature.
 */
async verify (message, sig) { ... }   // correct
```

---

### R22. Define `@typedef` for structured return types

When a method returns an object with multiple properties, define a named `@typedef` instead of an inline anonymous type.

```javascript
@returns {Promise<{confirmed: bigint, unconfirmed: bigint}>}    // wrong
```

```javascript
/**
 * The confirmed and unconfirmed balances of an account.
 *
 * @typedef {Object} GetBalanceResult
 * @property {bigint} confirmed - Confirmed balance in satoshis.
 * @property {bigint} unconfirmed - Unconfirmed balance in satoshis.
 */
@returns {Promise<GetBalanceResult>} The account's confirmed and unconfirmed balances.
```

---

### R23. Ensure `.d.ts` types match runtime types

The `.d.ts` declarations must reflect runtime behavior. If a value is `bigint` at runtime, the `.d.ts` must not declare it as `number`. When a third-party value's declared type resolves to `any`, verify its actual runtime type before writing it into JSDoc or `.d.ts` — don't guess.

---

### R24. Remove unused `@typedef` imports

If a `@typedef` import is no longer referenced in the file, remove it. Same for types re-exported from `.d.ts` that aren't part of the public API.

---

### R25. Use named `@typedef` for inline object types in `@type` annotations

When a class property's `@type` uses an inline object type with multiple properties, extract it into a top-level `@typedef`. This mirrors R22 but applies to `@type` on class members.

**Violation:**
```javascript
/**
 * Cached viem clients.
 * @protected
 * @type {{ publicClient: PublicClient, bundlerClient: BundlerClient } | undefined}
 */
this._viemClients = undefined
```
Define `ViemClients` as a typedef and reference it by name.

Boundaries of the named-typedef rule:

- Never use inline object literals anywhere — including `.d.ts` generic arguments: `extends WdkBaseAssetRegistry<{ id: string; ... }>` → `extends WdkBaseAssetRegistry<TokenAsset>`.
- Alias primitive unions repeated across many fields: `@typedef {string | number} Blockchain`, in a block with its own description (R1).
- But do **not** create a typedef for a single-use options parameter. Document it inline — `@param {Object} [options] - The transaction's options.` plus dotted `@param {boolean} [options.isActivation] - ...` per property (or dotted `@property {Object} [content]` + `@property {boolean} [content.confirmed]` entries inside a typedef) — so every field still gets a description. Together, these dotted forms are the options-bag pattern: the only sanctioned use of `{Object}` as a value type (see R2, R13).

---

### R26. `undefined` vs `null` convention

- **`undefined`** — uninitialized optional/cached properties, and absent optional values (pass `undefined`, never an empty `{}` placeholder).
- **`null`** — a value the method's contract defines as possibly absent, such as a receipt not available yet (`T | null`, never `T | undefined`), and key-material properties cleared by `dispose()` (type them `Type | null` per the base-class disposal contract).
- **Neither** — a lookup that finds nothing throws (e.g., `NoSuchElementError`); it never returns `null` or `undefined` in its place, unless its inherited contract returns `null` for that case (`wdk-review-errors` E5).

```javascript
/**
 * The cached value, set on first use.
 *
 * @protected
 * @type {SomeType | null}
 */
this._cachedValue = null                       // wrong — uninitialized cache is undefined

@returns {T | undefined} The matching asset, or `undefined` if no asset matches.   // wrong — a lookup that finds nothing throws
@returns {T | null} The matching asset, or `null` if no asset matches the id.      // wrong — same

@returns {T} The asset with the given id.                                           // correct
@throws {NoSuchElementError} If no asset matches the id.

const providerOpts = config.chainId ? { staticNetwork: true } : {}                 // wrong — use undefined, not {}
```

---

### R27. Overloads: one `@overload` block per mode, with overload-specific names and `@throws`

When a method has `@overload` JSDoc, each overload's `@param` name should reflect the specific type for that overload — not the implementation's generic union name.

**Violation:**
```javascript
@overload
@param {string | Uint8Array} seedOrAccount - The seed phrase.

@overload
@param {WalletAccountEvm} seedOrAccount - An existing account.
```

**Correct:**
```javascript
@overload
@param {string | Uint8Array} seed - The seed phrase.

@overload
@param {WalletAccountEvm} account - An existing account.
```

Document distinct construction/usage modes as separate `@overload` blocks in the first place — never a single union-typed parameter (`{string | Uint8Array | ISigner} seedOrSigner`), even when the implementation is shared. Keep each overload's `@throws` specific to that overload: drop discriminator clauses ("...and index is a number") already implied by its signature.

Each `@overload` block is a separate comment, followed by a blank line. R21 applies only to the last block, directly above the implementation.

---

### R28. Every documented field needs a meaningful description

`@param`, `@property`, `@returns`, `@throws`, and member descriptions must contain a non-empty, useful sentence that adds information beyond the type and name. Empty descriptions, single-word descriptions that just restate the parameter name, and "the X" tautologies are forbidden.

Descriptions must also be *behaviorally accurate*: state how multiple filter conditions combine (AND vs OR); respect ownership semantics (`dispose` closes only *internal* connections when clients can be injected — say so); never imply an outcome that doesn't hold in every case (e.g., "Omit to use the default signer" when omission also works without one). Every `@returns` tag carries a meaningful text description alongside the type — including on `@protected` methods returning `void`.

If a default exists, include it per R4.

For `@protected` methods (part of the public API), this rule applies fully — protected ≈ public for documentation purposes. Private and `@internal` members are the only exceptions: they need no documentation beyond `@private` or `@internal` (R6), but if documented, this rule applies.

**Violation (no description):**
```javascript
@property {string} projectName
@property {boolean} [enabled]
```

**Violation (tautology):**
```javascript
@param {Config} config - The config.
@returns {Account} The account.
```

**Correct:**
```javascript
@property {string} projectName - Free-form identifier appended to every UserOperation callData. Max 50 bytes.
@property {boolean} [enabled] - Whether the identifier is appended (default: true).
```

---

### R29. No implementation-detail prefixes in public type names

Type names in the public API describe *what* the type represents, not *how* it's used. Prefixes like `Cached*`, `Internal*`, `Tmp*`, `Resolved*`, `Pending*` describe lifecycle/usage state — those go in code comments or in a `@property` description, not the type name.

```javascript
@typedef {Object} CachedTransactionQuote     // wrong
@typedef {Object} TransactionQuote           // correct
```

If the cache-vs-fresh distinction matters at the type level (rare), encode it as `@property {boolean} fromCache` rather than baking it into the name.

---

### R30. Compound type names use SDK-aligned word-break casing

When a type name is built from a multi-word technical term that has established casing in the relevant SDK or specification, match that casing exactly.

| Term | Wrong | Correct |
|---|---|---|
| On-chain identifier | `OnchainIdentifier` | `OnChainIdentifier` |
| User operation | `Useroperation` | `UserOperation` |
| Bundler URL | `Bundlerurl` | `BundlerUrl` |
| Typed data | `Typeddata` | `TypedData` |
| Multi-chain | `Multichain` | `MultiChain` |

This applies equally to property and parameter names — `onChainIdentifier`, not `onchainIdentifier`. When in doubt, search the SDK's published types for the exact casing.

---

### R31. Use `Pick<Config, ...>`, not `Partial<Config>`, when the function only needs specific fields

`Partial<Config>` says "any subset, including the empty object" — right for *override* parameters where the caller may supply zero or more fields. Wrong for a method that *requires* a specific subset.

If a method uses three of Config's eight properties, declare exactly those three: `Pick<Config, 'a' | 'b' | 'c'>`. Documents the dependency at the type level; prevents callers from passing unrelated fields.

**Violation:**
```javascript
/**
 * Creates the Safe account for the given config.
 *
 * @protected
 * @param {Partial<EvmErc4337Config>} config - The Safe-construction settings of the wallet config.
 * @returns {Promise<SafeAccount>} The created Safe account.
 */
async _createSafeAccount (config) {
  const v = config.safeModulesVersion ?? '0.3.0'
  const e = config.entryPointAddress
  const i = config.onChainIdentifier
  // only these three are read
}
```

**Correct:**
```javascript
/**
 * Creates the Safe account for the given config.
 *
 * @protected
 * @param {Pick<EvmErc4337Config, 'safeModulesVersion' | 'entryPointAddress' | 'onChainIdentifier'>} config -
 *   The Safe-construction subset of the wallet config: module version, entry-point address, and optional on-chain identifier.
 * @returns {Promise<SafeAccount>} The created Safe account.
 */
async _createSafeAccount (config) { ... }
```

When the same `Pick` is used in multiple places, lift it to a named typedef.

The same discipline applies to override parameters: a per-call config-override is `Partial<...>` of the specific overridable subset — e.g., `Partial<TokenConfig | SponsorshipConfig>` (R20) — not `Omit<Config, 'transferMaxFee'>` of the full config. Pick the utility type that expresses exactly what may be overridden.

---

### R32. Descriptions state what the component is or does — nothing else

No design rationale, backwards-compatibility or historical notes, meta-commentary on how to access members, restating what a tag already conveys (`@internal` means "not public API" — don't repeat it), or listing fields documented by their own `@property`/`@param` tags. Behavioral prose belongs on the methods exhibiting the behavior, not on `@typedef` declarations. Error-class descriptions say what the error represents, not when it is thrown. Never use company- or team-internal jargon (e.g., "Phase 1") anywhere in documentation: every term must make sense outside the organization.

**Violation:**
```javascript
/**
 * A minimal, cross-chain signer interface. Chain-specific signers can extend
 * this contract with additional capabilities (e.g., signTransaction, signPsbt),
 * which are intentionally kept out of the base to remain chain-agnostic.
 */
```

**Correct:**
```javascript
/**
 * A minimal, cross-chain signer interface.
 */
```

---

### R33. Flexible input types for numerics and chain identifiers

User-facing numeric inputs (amounts, fees, limits) must accept `number | bigint`, and blockchain chain identifiers must accept both string and numeric forms, so callers can pass any valid representation. This applies to inputs only — outputs keep the exact runtime type (R23).

**Violation:**
```javascript
@property {bigint} [swidgeMaxFee] - The maximum total fee for swidge operations.
@property {string} chainId - The chain the asset lives on.
```

**Correct:**
```javascript
@property {number | bigint} [swidgeMaxFee] - The maximum total fee for swidge operations.
@property {string | number} chainId - The chain the asset lives on.
```

---

### R34. Brackets for omittable params; `{T | undefined}` for non-omittable ones

Mark trailing optional arguments with brackets (`[param]`), never a `| undefined` union. Conversely, a possibly-undefined positional parameter followed by a required parameter can never be omitted at the call site — type it `{T | undefined}`, not `[param]`.

**Violation:**
```javascript
@param {string | string[] | undefined} wallet - The wallet names.        // trailing optional — use brackets

// _isActivatingTransfer (type, value) — value is required
@param {string} [type] - The transaction's contract type.               // cannot be omitted — not optional
```

**Correct:**
```javascript
@param {string | string[]} [wallet] - The wallet names.
@param {string | undefined} type - The transaction's contract type.
```

---

### R35. Don't use `@deprecated` to mask a breaking type change

If methods no longer accept a type, marking the old type `@deprecated` doesn't avoid the break — the methods already reject it. Either add overloads that genuinely still accept the old type, or remove the unsupported type entirely (including its re-exports) and take the break honestly.

---

## Review Workflow

1. **JSDoc structure** — every block starts with a description (R1); `{Object}` not `{object}` (R2); no blank line before declaration (R21).
2. **Tag formatting** — dash separators in `@param`/`@property` (R3); defaults in description text (R4).
3. **Visibility** — `@private` only on class members (R5); private members carry `@private`, full docs optional (R6); `@protected` has full annotation (R7).
4. **Inheritance** — overrides have full JSDoc (R8); `@implements` vs `@extends` (R9); `@abstract`/`@interface` (R19).
5. **Imports** — `@typedef {import(...)}` not runtime imports (R10); short aliases not inline paths (R11); no unused imports (R24).
6. **Type annotations** — canonical type syntax (R12); precision ladder (R13); SDK types preferred (R14, R15); unions for mutually exclusive options (R20); typedef for structured returns (R22); typedef for inline `@type` on properties (R25); `undefined` vs `null`, and lookups that find nothing throw (R26); `Pick<Config>` not `Partial<Config>` (R31); flexible numeric/chain-id inputs (R33); brackets vs `| undefined` on positional params (R34).
7. **Completeness** — meaningful, behaviorally accurate descriptions on every documented field (R28); concise, purposeful descriptions (R32); `| null` when applicable (R16); one `@throws` per condition (R17); `@see` for docs (R18); `.d.ts` types match runtime types (R23); no `@deprecated` masking a breaking change (R35).
8. **Naming** — no impl-detail prefixes (R29); SDK-aligned casing (R30); overload-specific param names (R27).
