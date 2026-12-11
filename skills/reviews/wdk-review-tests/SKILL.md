---
name: wdk-review-tests
description: Review WDK test suites for compliance with established testing conventions (assertions, mock boundaries, isolation, coverage, naming, structure).
user-invocable: true
argument-hint: "[file or directory path to test files]"
---

# WDK Test Suite Review

Review the test files at the provided path (or the current project's test directory if none given). Apply all rules below.

For each violation found, report:
1. **Rule violated** (e.g., R1, R2, etc.)
2. **File and line**
3. **The offending code**
4. **Suggested fix** with corrected code

Group findings by file. After all files are reviewed, provide a summary with total violation counts per rule.

---

# WDK Testing Standards

You are reviewing test files for a WDK (Wallet Development Kit) module. Apply the rules below to identify violations and suggest fixes.

The rules are repository-agnostic. No WDK module is a "golden reference" — apply every rule to every module equally. If existing code conflicts with a rule, the code is the candidate for change, not the rule.

---

## Rules

### R1. Assert concrete values, never properties or types

Every assertion must compare against a known, pre-computed concrete value. Flag any assertion that checks a type, pattern, range, or mere existence.

**Violation:**
```javascript
expect(typeof result).toBe('string')
expect(fee).toBeGreaterThan(0)
expect(result).toBeDefined()
expect(result).not.toBe(null)
expect(result).toMatch(/^0x[a-f0-9]+$/)
```

**Correct:**
```javascript
expect(result).toBe(EXPECTED_HASH)
expect(fee).toBe(202_000n)
```

If the test mocks all external dependencies, the return value is deterministic — compute and hardcode it.

**Exceptions:** do **not** flag these:
- `toBeUndefined()` — it asserts a concrete value (`undefined`) and is functionally equivalent to `toBe(undefined)`.
- `toBeInstanceOf(ErrorClass)` on a thrown error — the error's class is part of the method's contract, which callers handle.

---

### R2. Verify mock calls with exact arguments

Every mocked dependency must be asserted with `toHaveBeenCalledWith` using exact expected arguments. `toHaveBeenCalled` (without arguments) is insufficient. Limit `expect.any()`, `expect.objectContaining()`, and `expect.arrayContaining()` to cases where the concrete value genuinely cannot be determined.

**Violation:**
```javascript
expect(mockClient.getBalance).toHaveBeenCalled()
```

**Correct:**
```javascript
expect(mockClient.getBalance).toHaveBeenCalledWith(EXPECTED_ADDRESS)
```

**Exception:** `toHaveBeenCalled()` without argument verification is acceptable when the method takes no arguments — `toHaveBeenCalledWith()` adds nothing there.
```javascript
expect(mockClient.disconnect).toHaveBeenCalled()   // disconnect() takes no args — OK
```

---

### R3. One unit per test — and no redundant tests or assertions

Each unit test must exercise exactly one method of the system under test. A test that calls `sign()` and then passes the result to `verify()` is an integration test. Hardcode the expected signature instead.

The rule is about data: never use the output of a SUT method as an input or an expected value of the method under test; hardcode it. Creating or deriving the object under test (e.g., constructing the account) is setup, not a second unit, and may happen in the test or in a hook when every test in the suite needs it.

The converse also holds: merge test cases that cover the same scenario; delete weak type/shape assertions subsumed by a stronger exact-value assertion; drop assertions whose failure is already implied by a later step (e.g., checking a returned `hash` looks valid before fetching the transaction by that hash); don't re-test inherited methods in subclass suites; don't repeat unit-covered assertions (paths, key-pair shapes, indexes) in integration tests.

When such a test is valuable end-to-end, move it to `tests/integration/` (for modules that have them) instead of deleting it — and keep a unit test that constructs the intermediate input manually. Helper functions from the underlying SDK (not the SUT) may be used to build that input (e.g., build the signed cell with ton SDK utilities rather than calling `signTransaction()`).

**Violation (redundant assertions):**
```javascript
const signedTx = await account.signTransaction(TRANSACTION)
expect(typeof signedTx).toBe('string')          // implied by the broadcast below
expect(signedTx.startsWith('0x')).toBe(true)    // implied by the broadcast below
const hash = await provider.send('eth_sendRawTransaction', [signedTx])
```

**Violation:**
```javascript
test('should sign and verify', () => {
  const sig = account.sign(MESSAGE)
  expect(account.verify(MESSAGE, sig)).toBe(true)   // exercises two units
})
```

**Correct:**
```javascript
test('should sign a message', () => {
  expect(account.sign(MESSAGE)).toBe(EXPECTED_SIGNATURE)
})
```

---

### R4. Only test the public components of the public API

Don't write tests for internal modules. Don't call or access members prefixed with `_`, whether private or protected. Protected members are part of the public API, but the public methods that call them cover them indirectly; a protected method no public method calls can't be reached by users and isn't worth testing.

**Violation:**
```javascript
account._tronWeb = mockTronWeb
expect(account._account.privateKey).toBe(null)
```

**Correct:** use `jest.unstable_mockModule` to inject mocks via the module system instead of assigning private properties.

The same holds when a test must check internal state, e.g., that `dispose()` cleared the account's keys: observe it through the public API, such as a public getter (`keyPair`) or a method that throws `DisposalError` once the account is disposed.

If a test file targets an internal module, one that isn't part of the public API, e.g., `src/memory-safe/` or `src/multicall.js`, flag it for removal.

---

### R5. Assert the error class, reason, and message

When testing that a method throws, assert the error's class, its `reason` when the class takes one, and its message. Bare `.toThrow()` doesn't verify the right error was thrown, and a message alone doesn't catch the wrong class or reason, which are what callers handle.

**Violation:**
```javascript
await expect(account.send(opts)).rejects.toThrow()
await expect(account.send(opts)).rejects.toThrow('Insufficient balance')   // message only
```

**Correct:**
```javascript
const promise = account.send(opts)
await expect(promise).rejects.toBeInstanceOf(TransactionError)
await expect(promise).rejects.toMatchObject({
  reason: TransactionErrorReason.INSUFFICIENT_BALANCE,
  message: 'The account does not have enough funds to send the transaction.'
})
```

`toMatchObject` on a thrown error, with `reason` and `message` as concrete values, is the expected form: the limit on partial matching applies to mock-call arguments, not to thrown errors.

---

### R6. Assert all relevant return fields

When a method returns an object (e.g., `{ hash, fee, status, to, value }`), assert every relevant field — not just `status`.

**Violation:**
```javascript
const result = await account.sendTransaction(opts)
expect(result.status).toBe('success')   // missing hash, fee
```

**Correct:**
```javascript
const { hash, fee, status } = await account.sendTransaction(opts)
expect(hash).toBe(EXPECTED_HASH)
expect(fee).toBe(EXPECTED_FEE)
expect(status).toBe('success')
```

---

### R7. Use `toBe` for primitives, `toEqual` only for objects/arrays

For primitives (strings, numbers, bigints, booleans), use `toBe` (strict equality). Reserve `toEqual` for deep comparisons of objects and arrays.

---

### R8. Hooks hold only the setup every test in the suite shares

The code in a hook (`beforeAll`, `beforeEach`, …) runs as part of each test in its suite, so it may call methods of the system under test, such as creating or deriving the account under test, as long as every test in the suite needs that setup. Setup that only some tests need belongs at the beginning of those tests. Never use the SUT to compute expected values: hardcode them, or get them from external tools (`bitcoin-cli`, hardhat RPC, ethers provider).

**Violation:**
```javascript
beforeEach(async () => {
  account = new WalletAccountEvm(SEED, "0'/0/0")
  address = await account.getAddress()   // expected value computed by the SUT
})
```

**Correct:**
```javascript
const ADDRESS = '0x1234...'   // hardcoded known value

beforeEach(() => {
  account = new WalletAccountEvm(SEED, "0'/0/0")   // shared by every test in the suite
})
```

---

### R9. Only mock external dependencies

Only mock methods that interact with external services (network, I/O, blockchain nodes). Pure functions, static utility methods, and local computations must use their real implementations. The one exception is a dummy class standing in for an interface or abstract class (see Mock setup pattern).

**Violation:** mocking `TronWeb.address.toHex`, `decodeSparkAddress`, or `ethers.parseEther` — these are pure functions.

**Correct:** mock `provider.getBalance`, `client.sendTransaction`, `fetch` — these interact with external systems.

When using `jest.unstable_mockModule`, spread the real module exports and override only what needs mocking:
```javascript
import * as realModule from '#libs/spark-sdk'
jest.unstable_mockModule('#libs/spark-sdk', () => ({
  ...realModule,
  SparkClient: { create: jest.fn().mockReturnValue(mockClient) }
}))
```

---

### R10. New methods must have tests

Every new public method added in a PR must have corresponding unit tests. Flag any new method in source code that lacks coverage.

---

### R11. Cover parameter variants and edge cases

When a method accepts optional parameters (`limit`, `offset`, `direction`, `confirmationTarget`, etc.), there must be test cases covering those variants. Edge cases like null returns and boundary values must also be covered.

Coverage stops at the documented contract. Do not test inputs the method's contract disallows or that the parameter types already exclude (e.g., `null` where the parameter is typed as a string) — the no-defensive-programming rule applies to tests too. Flag such tests for removal. Inputs whose rejection IS part of the documented contract (a `@throws` condition, e.g. an empty or blank string where the doc says it throws) still require tests — only inputs excluded by the parameter types or disallowed by the contract are off-limits. An inherited `@throws` whose condition the implementation can never trigger must not exist: flag the tag for removal instead of asking for a test.

**Violation:**
```javascript
test('should throw when the signer name is not a string', () => {
  expect(() => wallet.addSigner(null, signer)).toThrow('Signer name is required.')
})   // the contract types name as a string — this case can't occur
```

---

## Test Data Conventions

### Naming
- **Stub return values** (data returned by mocks): `DUMMY_` prefix + `SCREAMING_CASE` — `DUMMY_BALANCE`, `DUMMY_TX_HASH`, `DUMMY_BALANCE_MAP`.
- **Input parameters / options** (data passed to the method under test): no prefix, `SCREAMING_CASE` — `OPTIONS`, `TRANSACTION`.
- **Placeholder strings in values**: `dummy-` prefix (not `mock-`) — `'https://dummy-provider.url/'`.

### Realism
Test fixtures must use realistic values that match actual SDK types. Property names must match the real type definitions.

Violation: using `{ address: '0x...' }` when the real type defines `{ depositAddress: '0x...' }`.

In integration tests, use a distinct hardcoded external address as the transaction recipient (e.g., `to: 'TCmGCGFR8ApgtEoq2kpHUgWDCFPrktxPD2'`) instead of reusing another derived account of the wallet under test — unless the recipient's balance is itself under test.

### Seed phrases
Use realistic BIP-39 seed phrases, not trivially repeated words:
```javascript
// BAD
const SEED = 'abandon abandon abandon abandon abandon abandon abandon abandon abandon abandon abandon about'
// GOOD
const SEED = 'cook voyage document eight skate token alien guide drink uncle term abuse'
```

---

## Test Structure Conventions

### Lifecycle hooks
- `beforeAll` — expensive shared setup only (heavy initialization). Integration test infrastructure, such as a local node, starts from the jest setup script instead (see Integration Test Conventions).
- `beforeEach` — per-test state (account creation, blockchain state reset, mock configuration).
- `afterEach` — cleanup (`dispose`, `clearMocks` if needed).
- `afterAll` — teardown of what `beforeAll` set up.

Put setup in a hook only when every test in the suite needs it; otherwise do it at the beginning of the tests that need it.

### Mock setup pattern
Define mock function references at the top level. Configure return values inside individual tests, or in a hook when every test in the suite shares them:
```javascript
import * as tronweb from 'tronweb'

const getBalanceMock = jest.fn()

jest.unstable_mockModule('tronweb', () => ({
  ...tronweb,
  default: jest.fn(() => ({ trx: { getBalance: getBalanceMock } }))
}))

test('should return balance', async () => {
  getBalanceMock.mockResolvedValue(DUMMY_BALANCE)
  // ...
})
```

Wiring a mock into the module factory, e.g., a constructor or `create` that returns the object holding the mock functions, is not stubbing and belongs at the top level, as above. Return values of the mock functions themselves are stubs: configure them in tests or shared hooks.

Do not save and restore globally mocked functions (e.g., `global.fetch`) in unit tests — the real implementation is never used, so `afterEach` teardown that restores it is dead code.

A component that doesn't interact with external services may be replaced by a test double only when it is an interface or an abstract class (e.g., a signer interface). Implement such a double as a plain dummy class (`class DummySigner { derive () { return this } async getAddress () { return 'dummy-address' } dispose () {} }`), not factory functions returning jest-mock object literals. A concrete class uses its real implementation, unless it interacts with external services. The methods of a dummy class aren't jest mocks, so their calls aren't asserted with `toHaveBeenCalledWith`; when a test must assert how the SUT calls one, use a jest mock function instead.

### Test naming
- Describe behavior, not implementation: `'should close and clean up connections'`, not `'should call wallet.cleanupConnections'`.
- Top-level `describe` uses the class under test in unit tests (`describe('WalletAccountEvm', () => { ... })`) and the module name in integration tests (`describe('@tetherto/wdk-wallet-evm', () => { ... })`).
- Keep names concise.

### Directory structure
- Test directory: `tests/` (not `test/`).
- Unit tests: `tests/wallet-account-*.test.js`, `tests/wallet-manager-*.test.js`.
- Integration tests: `tests/integration/module.test.js`.
- Integration helpers: co-located in `tests/integration/helpers.js`.

### Constants placement
- Constants used in multiple tests within a `describe`: declare at the `describe` scope.
- Constants used in only one test: declare in the test body.
- Don't put all constants at the top of the file if they're only used in specific suites.

---

## Integration Test Conventions

### Environment
- Run on a local fork at a known block number (hardhat or an equivalent tool), or on a local dev chain started from a fixed state. If the provider's API serves mainnet only, fork mainnet at the latest block when the tests start, request a live quote for the forked account, and execute it on the fork. Only when none of these is possible, run on a live testnet in a fully automated environment, with no manual steps (e.g., a faucet sends the needed tokens when the tests start). Never send a transaction to mainnet.
- Minimize required environment variables — use internally set values where possible.
- Integration tests must be atomic: one scenario per test.
- Commit precompiled contract artifacts (`tests/artifacts/*.json`) — never compile contracts at test time.
- Prefer node tooling that minimizes custom config (hardhat-equivalents like tronbox/TRE, `solana-test-validator`) over hand-configured docker nodes.
- Start test infrastructure programmatically from a jest setup script — not via npm-script orchestration (`concurrently -k ... 'npm run rpc' 'jest ...'`).
- Do environment prep (e.g., funding test accounts) in the shared setup helper, not in per-file `beforeAll` hooks.

### Structure
- Each integration test implements a complete scenario in its own `test()` block.
- Use `beforeEach`/`afterEach` for per-test setup/teardown, not `beforeAll` for per-test state.
- On a fork, reset blockchain state between tests with `hardhat_reset` or equivalent. On a testnet, where state can't be reset, keep each test independent without a reset, e.g., with fresh accounts funded by the faucet.
- Don't split a single scenario into multiple sequential tests that share state.

### Verification
- Use the test network's node or provider (the local fork, or the testnet) to independently verify transaction effects (Transfer events, balance changes, block inclusion).
- Assert all fields: `hash`, `fee`, `value`, `to`, `status`.
- Use exact fee assertions — fetch the actual fee from the chain and compare.
- For balance checks: fetch the real balance from the provider; don't rely on accumulated state.

---

## Review Workflow

1. **Assertions** — flag `typeof`, `toBeDefined`, `toBeGreaterThan`, `toMatch`, `expect.any()` where the concrete value can be determined, or missing `toHaveBeenCalledWith` arguments. `toBeUndefined()`, and `toBeInstanceOf(ErrorClass)` on a thrown error, are acceptable.
2. **Mock boundaries** — only external-facing methods mocked; pure functions use real implementations.
3. **Test isolation** — each test exercises one method and never feeds a SUT output into the method under test, and duplicate tests / subsumed assertions are removed; hooks hold only setup shared by every test in the suite, and never compute expected values with the SUT; state reset per-test (on a testnet, tests independent without a reset).
4. **Public components only** — no tests of internals; no access to `_`-prefixed members, private or protected, even to check internal state such as disposal.
5. **Errors** — every rejection asserts the error class, its `reason` when the class takes one, and its message.
6. **Return-value coverage** — every relevant field on returned objects is asserted.
7. **Equality** — `toBe` for primitives, `toEqual` only for deep objects/arrays.
8. **Coverage** — every new public method has tests; parameter variants and edge cases covered, but nothing beyond the documented contract.
9. **Test data** — `DUMMY_`/`SCREAMING_CASE` naming, `dummy-` (not `mock-`) for placeholder strings, realistic SDK-shaped fixtures, real BIP-39 seed phrases.
10. **Structure** — `tests/` directory, lifecycle hooks used correctly, constants scoped to where they're used, top-level mock refs configured per-test or in a hook shared by the whole suite, no global-mock teardown, dummy classes (not factories) as doubles, and only for interfaces and abstract classes.
11. **Integration** — local fork at a known block, or a mainnet fork at the latest block for a mainnet-only provider API (an automated testnet only when neither is possible; never a mainnet transaction), committed artifacts, infra started from jest setup, one scenario per test, independent on-chain verification, all fields asserted, distinct external recipient address.
