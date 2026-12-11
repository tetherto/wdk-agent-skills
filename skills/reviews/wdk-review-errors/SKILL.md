---
name: wdk-review-errors
description: Review WDK wallet and protocol modules for error-contract compliance with their super-classes from @tetherto/wdk-wallet or other WDK packages (declared @throws only, external-dependency error mapping, LSP-safe narrowing, NotImplementedError/AssertionError usage).
user-invocable: true
argument-hint: "[file or directory path to source files]"
---

# WDK Error Contract Review

Review the source files at the provided path (or the current project's `src/` directory if none given). Apply all rules below.

For each violation found, report:
1. **Rule violated** (e.g., E1, E2, etc.)
2. **File and line**
3. **The offending code**
4. **Suggested fix** with corrected code

Group findings by file. Report each site once, under its most severe rule, and list any other rules it breaks. After all files are reviewed, provide a summary with total violation counts per rule.

---

# WDK Error Standards

You are reviewing source files for a WDK (Wallet Development Kit) wallet or protocol module. Every such module extends classes or implements interfaces from `@tetherto/wdk-wallet` (e.g., `IWalletAccount`, `WalletAccountReadOnly`, `SwapProtocol`, `ISwidgeProtocol`), or from another WDK package it builds on (e.g., `WalletAccountEvm` from `@tetherto/wdk-wallet-evm`, for an EVM variant). Apply the rules below to identify places where an implementation breaks its error contract and suggest fixes.

The rules are repository-agnostic. No WDK module is a "golden reference" — apply every rule to every module equally. If existing code conflicts with a rule, the code is the candidate for change, not the rule.

## Error contract

The error contract of a method the module inherits or overrides is the `@throws` tags of its definition in the method's **super-class**: the nearest ancestor that defines the method, whatever package it comes from. Follow the `extends` chain first; fall back to the interfaces a class implements (`@implements`) only when no class in the chain defines the method.

A super-class may narrow the contract it inherits, and the narrowed contract binds every sub-class below it. If an abstract class implements an interface whose method declares error `X`, but drops `X` from its own definition of that method, none of its sub-classes may throw `X`. For example, `ISwapProtocol.quoteSwap` declares `ReadOnlyAccountRequiredError` while `SwapProtocol.quoteSwap` doesn't, so a module that extends `SwapProtocol` must not throw it from `quoteSwap`.

A method the module adds, which no super-class defines (e.g., `approve` in `@tetherto/wdk-wallet-evm`), has no inherited contract: its own `@throws` tags are its contract, and the rules below apply against them.

Breaking an error contract violates the Liskov Substitution Principle (LSP): a consumer written against the super-class catches exactly the errors the super-class declares, so any other error a sub-class throws escapes that handling. Treat throwing an error outside the contract, and replacing a declared error with a different outcome, as **critical** bugs.

To review a method, always open its definition in the super-class first and compare the implementation against it — never against a sibling implementation (another module extending the same super-class). The contract is the latest release of the package that defines the super-class (e.g., `npm view @tetherto/wdk-wallet version`). If the installed copy in `node_modules` is that version, read it there; otherwise download the latest release to a scratch directory (for example with `npm pack @tetherto/wdk-wallet@<version>`), read it there, and note the installed version in the summary. In `@tetherto/wdk-wallet`, the definitions are in its `src/` directory: `wallet-account-read-only.js`, `wallet-account.js`, and `wallet-manager.js` for wallets, and `protocols/<type>-protocol.js` (for example `protocols/swidge-protocol.js`) for protocols. The error classes are in `errors.js` and `protocols/errors.js`.

---

## Error Hierarchy (reference)

All errors extend `WdkError`. Throwing a **sub-class** of a declared error satisfies the contract (e.g., `ReadOnlyAccountRequiredError extends AccountRequiredError`, so a method declaring `@throws {AccountRequiredError}` may throw either).

| Module | Errors |
|--------|--------|
| `@tetherto/wdk-wallet` | `ValueError`, `NoSuchElementError`, `InvalidSignerError`, `InvalidTokenError`, `ProviderRequiredError`, `ProviderError` (with `ProviderErrorReason`), `TransactionError` (with `TransactionErrorReason`), `TransferError` (with `TransferErrorReason`), `MaximumFeeExceededError`, `TimeoutError`, `DisposalError`, `UnsupportedOperationError` |
| `@tetherto/wdk-wallet/protocols` | `AccountRequiredError`, `ReadOnlyAccountRequiredError`, `SwapError` (with `SwapErrorReason`), `BridgeError` (with `BridgeErrorReason`), `SupplyError` (with `SupplyErrorReason`), `WithdrawError` (with `WithdrawErrorReason`), `BorrowError` (with `BorrowErrorReason`), `RepayError` (with `RepayErrorReason`), `BuyError` (with `BuyErrorReason`), `SellError` (with `SellErrorReason`), `SwidgeError` (with `SwidgeErrorReason`), `SdaError` (with `SdaErrorReason`) |
| Special | `NotImplementedError`, `AssertionError` |

This table is a snapshot — the `errors.js` files of the latest release are authoritative.

---

## Rules

### E1. Only throw errors declared in the super-class `@throws` (or their sub-classes)

A method may throw only the errors listed in the `@throws` tags of its definition in the super-class, or errors whose class extends one of them. Throwing anything else — a generic `Error`, a `TypeError`, a raw error from an external library, or a `WdkError` the super-class doesn't declare — is a **critical** LSP violation. The same applies to the method's own `@throws` tags: an implementation must never declare an error that is not in the super-class contract. The only errors exempt from this rule are `NotImplementedError` and `AssertionError`, which signal bugs in our implementation, not contract errors; external errors that cannot occur by construction, left to propagate untouched instead of being handled; and a constructor's `ValueError` for its configuration, described below.

Apart from those external errors, every error the public API throws extends `WdkError`. A module may define its own error classes, but doesn't have to. In a method that overrides or implements a super-class definition, a module's error must extend one of the errors that definition declares: a method whose contract declares `SwidgeError` may throw a `FooExecutionError extends SwidgeError`, but not a `FooExecutionError extends WdkError`. A method the module adds, with no inherited contract, may throw any fitting error that extends `WdkError`, from WDK or the module's own, and declares each one in its own `@throws`.

A constructor may throw `ValueError` for missing or invalid configuration, even when the parent constructor declares no `@throws`, and declares it with `@throws`. It never checks at runtime what its parameters' declared types already guarantee. It keeps the parent's overloads, including an optional `[config]`, and its `@param` description names the required fields.

**Violation** (`WalletAccountEvm.sendTransaction` in wdk-wallet-evm — `IWalletAccount.sendTransaction` declares no `@throws {Error}`):
```javascript
/**
 * ...
 * @throws {Error} If the simulation of the transaction reverts, as an ethers error with code `CALL_EXCEPTION`.
 */
async sendTransaction (tx) {
  ...
  return await this._sendPopulated(tx, ...)   // lets the ethers error escape as-is
}
```

**Correct** — translate the failure into the declared error, a `TransactionError` with the proper reason:
```javascript
/**
 * ...
 * @throws {TransactionError} If the transaction fails with an error.
 */
async sendTransaction (tx) {
  ...
  try {
    return await this._sendPopulated(tx, ...)
  } catch (error) {
    if (isError(error, 'INSUFFICIENT_FUNDS')) {
      throw new TransactionError('The account does not have enough funds to send the transaction.', {
        reason: TransactionErrorReason.INSUFFICIENT_BALANCE,
        cause: error
      })
    }

    if (isError(error, 'CALL_EXCEPTION')) {
      throw new TransactionError('The transaction reverted.', {
        reason: 'REVERTED',   // no TransactionErrorReason value fits yet
        cause: error
      })
    }

    throw error   // never reached in production: only an unexpected bug reaches this
  }
}
```

When translating, pass the original error as `cause` if the error class accepts one, i.e., its constructor takes an `options` argument. Errors whose constructor takes only a message (`TimeoutError`, `DisposalError`, `ProviderRequiredError`, `AccountRequiredError`, `ReadOnlyAccountRequiredError`, …) have no `cause`: don't pass one. Check the constructor in the `errors.js` files of the latest release. Always set `reason` on every error class that takes one, using a value from its matching `<Name>ErrorReason` enum: `ProviderError`, `TransactionError`, and `TransferError` among the wallet errors, and every operation error among the protocol errors (`SwapError`, `BridgeError`, `SupplyError`, `WithdrawError`, `BorrowError`, `RepayError`, `BuyError`, `SellError`, `SwidgeError`, `SdaError`). When no value in the enum fits, pass a descriptive `UPPER_SNAKE_CASE` string, such as `'REVERTED'`, until the enum gains one. Never leave `reason` unset.

---

### E2. Map the errors of external dependencies to declared errors — after checking what they can throw

For every call outside this module, check which errors it can throw and decide which can actually occur in this implementation. That includes SDKs, RPC clients, `ethers` and `fetch`, and the host account and any other WDK package. Errors already in the method's contract pass through unchanged. Translate every other error that can occur into an error from the method's contract; for a host-account call, that includes a raw revert error and a WDK error the method doesn't declare. Never let an external failure that can occur escape unmapped. Which failures can occur (network failure, auth failure, revert, insufficient funds, invalid input rejected by the library, …) depends on the dependency and on the network or protocol behind it: derive them for each call from the dependency's code and documentation, never from a fixed list.

Translate selectively: match on the error's class or code and re-throw what you didn't match. The re-throw exists only to surface our own bugs: in production, execution never reaches it. A blanket `catch` that converts every error into one declared error also converts bugs into contract errors and hides them.

A revert maps to the operation error the method declares: `TransactionError` or `TransferError` for wallet methods (e.g., `TransferError` for `transfer` and `quoteTransfer`), or the protocol's own error (`SwapError`, `BridgeError`, …) for protocol methods. Set its `reason` from the matching `<Name>ErrorReason` enum, or a descriptive `UPPER_SNAKE_CASE` string when no value fits.

The translation examples in these rules are illustrative: they assume the errors they match are the only ones the call can raise in that module. For a real call the set depends on the dependency and the network or protocol, so derive it as above.

**Violation:**
```javascript
async getBalance () {
  return await this._provider.getBalance(await this.getAddress())   // ethers errors escape as-is
}

async quoteSwap (options) {
  try {
    return await this._sdk.quote(options)
  } catch (error) {
    throw new SwapError(error.message)                          // blanket catch: every failure becomes SwapError, no reason, no cause
  }
}
```

**Correct:**
```javascript
async getBalance () {
  try {
    return await this._provider.getBalance(await this.getAddress())
  } catch (error) {
    if (isError(error, 'TIMEOUT')) {
      throw new ProviderError('The provider timed out.', { reason: ProviderErrorReason.REQUEST_TIMEOUT, cause: error })
    }

    if (isError(error, 'SERVER_ERROR')) {
      throw new ProviderError('The provider failed to respond.', { reason: ProviderErrorReason.INTERNAL_SERVER_ERROR, cause: error })
    }

    throw error   // never reached in production: only an unexpected bug reaches this
  }
}

async quoteSwap (options) {
  try {
    return await this._sdk.quote(options)
  } catch (error) {
    if (error instanceof SdkInsufficientBalanceError) {
      throw new SwapError('The account does not have enough tokens to perform the swap.', {
        reason: SwapErrorReason.INSUFFICIENT_TOKEN_BALANCE,
        cause: error
      })
    }

    throw error   // never reached in production: only an unexpected bug reaches this
  }
}
```

---

### E3. Don't handle external errors that cannot occur by construction

You do not need to handle every error an external dependency can throw. If the implementation guarantees the condition that triggers an error never arises, don't expect it and don't handle it — e.g., a library function that throws when no provider is set, called by an implementation that always passes a valid provider. Letting such an error propagate untouched is the desired behavior: if it ever surfaces, it immediately tells us that our own implementation is wrong (e.g., it doesn't actually always pass a provider).

This is also why a selective `catch` ends with `throw error`: the errors that can occur are all matched and translated above it, so the re-throw is reached only by an error that cannot occur by construction, that is, by a bug in our implementation. Don't flag the re-throw itself. Flag a `catch` that lets an error which can occur reach it: that is a missing translation.

Flag handlers that translate or swallow errors which cannot occur given the surrounding code — they add dead code and, worse, would disguise our own bugs as legitimate contract errors.

**Violation:**
```javascript
// this._provider is always set in the constructor
try {
  return await sdk.getQuote({ provider: this._provider, ...options })
} catch (error) {
  if (error instanceof SdkMissingProviderError) {
    throw new ProviderRequiredError('The protocol requires a provider.')   // can never happen — and would hide a bug if it did
  }
  throw error
}
```

**Correct:**
```javascript
return await sdk.getQuote({ provider: this._provider, ...options })
```

When in doubt whether a condition can occur, verify it from the code paths that reach the call (constructor, config validation, earlier guards) — not from assumptions.

---

### E4. Implementations narrow the super-class `@throws` to what they can throw — never widen it

A method may throw **fewer** errors than its super-class definition, provided it genuinely never needs to throw them, and it must then exclude them from its own `@throws` tags. For example, `ISwidgeProtocol.quoteSwidge` declares `ReadOnlyAccountRequiredError` for protocols that need a read-only account to quote costs; an implementation that can estimate costs without an account never throws it and drops it from its `@throws`.

Narrowing is mandatory: keeping an inherited tag the implementation can never throw is a violation, because it documents an outcome that can't happen and a condition no test can reach. This applies to concrete implementations: interfaces and `@abstract` methods declare what their implementations may throw. Widening is always a violation.

**Correct (narrowed):**
```javascript
/**
 * Quotes the estimated costs and output of a swidge operation.
 *
 * @param {SwidgeOptions} options - The swidge options.
 * @returns {Promise<SwidgeQuote>} The quoted swidge details.
 * @throws {ValueError} If the swidge options are not valid.
 * @throws {ProviderError} If the provider fails to quote the swidge.
 * @throws {SwidgeError} If the swidge fails with an error.
 */
async quoteSwidge (options) { ... }   // never needs an account, so ReadOnlyAccountRequiredError is omitted
```

Also flag the inverse inconsistency: an error the body can throw (directly or by propagating from a callee) that is in the super-class contract but missing from the method's own `@throws`.

---

### E5. Narrowing must never change the method's behavior

An error may be excluded only when the condition that triggers it cannot arise in the implementation. Replacing a declared error with a different outcome — returning `0`, `0n`, `null`, `false`, an empty array, or silently ignoring the condition — changes the method's behavior and violates LSP, even if it looks like a purely semantic change. This is a **critical** violation. The same holds for a lookup that finds nothing: it throws the error its contract declares (e.g., `NoSuchElementError`), never returns `null` or `undefined` in its place, unless its inherited contract returns `null` for that case.

Fee caps follow the same rule. A fee cap (e.g., `swapMaxFee`) is optional for the caller, who may or may not give one at construction. But if the contract declares `MaximumFeeExceededError` for a method, every implementation must throw it when a cap was given and the costs exceed it; ignoring the cap changes the method's behavior. When no cap is given the condition can't arise, so document in the method's `@throws` that the error is thrown only when a fee cap is set.

**Violation** (`getTokenBalance` declares `@throws {ValueError} If the token's address is not valid.`):
```javascript
async getTokenBalance (tokenAddress) {
  if (!isAddress(tokenAddress)) {
    return 0n
  }
  ...
}
```

**Correct:**
```javascript
async getTokenBalance (tokenAddress) {
  if (!isAddress(tokenAddress)) {
    throw new ValueError(`'${tokenAddress}' is not a valid token address.`)
  }
  ...
}
```

---

### E6. Never declare `NotImplementedError` or `AssertionError` in `@throws`

These are special errors that are not part of any method's contract. `NotImplementedError` signals a missing override; `AssertionError` signals a bug in our implementation. Neither is something a consumer should ever handle, so neither may appear in a `@throws` tag — in interfaces, abstract classes, or implementations. The same goes for external errors that cannot occur by construction and are left to propagate: they surface only when our implementation is wrong, so they are not documented either.

```javascript
@throws {NotImplementedError} If the method is not implemented.            // wrong — remove
@throws {AssertionError} If the account's address is not set.              // wrong — remove
```

---

### E7. `NotImplementedError` is only a placeholder for missing implementations

`NotImplementedError` may be thrown only by:
- methods of `@interface` classes, which always throw it;
- `@abstract` methods of abstract classes, which have no default implementation and must be overridden by sub-classes.

A concrete class must never throw `NotImplementedError`: every abstract/interface method must be overridden with a real implementation. If an implementation cannot support an operation, it may throw `UnsupportedOperationError` **only** when the super-class declares it for that method; otherwise the operation must be implemented.

**Violation:**
```javascript
export default class WalletAccountReadOnlyFoo extends WalletAccountReadOnly {
  async getTokenBalance (tokenAddress) {
    throw new NotImplementedError('getTokenBalance(tokenAddress)')   // concrete class still throws the placeholder
  }
}
```

---

### E8. `AssertionError` only for internal invariants — and as rarely as possible

`AssertionError` is reserved for internal checks that must never fail in production: if one is thrown, our implementation is wrong. Use it only to guard delicate invariants that would otherwise be very hard to debug — e.g., `WalletAccountReadOnly.getAddress` asserts the address is set, catching a sub-class that calls `super(undefined)` and then forgets to override `getAddress`.

Flag any `AssertionError` used for:
- validating caller input — use `ValueError` (or the declared error);
- runtime conditions that can legitimately occur (missing provider, network failure, disposed account, …) — use the declared error;
- invariants that are trivially guaranteed by the surrounding code — the check is noise; remove it.

Generally we don't need assertion errors: question every new one.

---

## Review Workflow

1. **Resolve contracts** — for each public method, locate its definition in its nearest super-class (the nearest ancestor that defines it, following `extends` before `@implements`), in whatever package defines it, and collect that definition's `@throws` tags. For a method no super-class defines, its own `@throws` tags are the contract.
2. **Thrown errors** — every `throw` in the method body (and every error propagating from internal helpers it calls) is a declared error or a sub-class of one; no generic `Error`, built-in, or undeclared `WdkError`, other than `NotImplementedError`, `AssertionError`, a constructor's `ValueError` for its configuration, and the final re-throw of a selective `catch`. When translating, `reason` is set where the error takes one, and `cause` where the error accepts one.
3. **External dependencies** — for each external call, list what it can throw; every error that can occur is translated into a declared error with selective matching, `reason` (where the error takes one), and `cause` (where the error accepts one); errors that cannot occur by construction are not handled, and reach only the final re-throw.
4. **Own `@throws`** — the method's `@throws` is a subset of the super-class contract (plus `ValueError` on a constructor that validates its configuration) and lists exactly the contract errors the body can actually throw: none missing, and none it can never throw.
5. **Behavior preservation** — no declared error condition is replaced by a sentinel return value or silently ignored.
6. **Special errors** — `NotImplementedError` and `AssertionError` never appear in `@throws`; `NotImplementedError` is thrown only by interface and abstract methods; every `AssertionError` guards a genuine internal invariant.
