---
name: wdk-review-module
description: Pre-review a WDK wallet or protocol module against the contribution guide, checking every rule and checklist item and reporting pass, fail, not run, or n/a. Use before requesting a WDK source review.
user-invocable: true
argument-hint: "[module root directory]"
---

# WDK Module Pre-Review

Review the module at the provided path (or the current project if none given) against the [contribution guide](https://docs.wdk.tether.io/tools/create-wdk-module/). Read the guide first. If this skill and the guide disagree, the guide wins. If the page has no "Pre-Review Checklist" section, say so and review against this skill alone.

## Before you start

- Run every command from the module root.
- Use the package manager the repo declares (`packageManager` in `package.json`, or its lockfile). Commands below use npm; run the equivalent, such as `pnpm test` for `npm test`, and say which you ran.
- Install dependencies from the lockfile (`npm ci`, `pnpm install --frozen-lockfile`, or `yarn install --frozen-lockfile`).
- Use a `bare` at least as new as the highest `engines.bare` in the packed install, because that is what ships. In the packed install directory, `grep -rhoE --include=package.json '"bare": *">=[^"]+"' node_modules | sort -uV | tail -1` prints the highest. A `bare` in the module's `devDependencies` counts if it is new enough. Otherwise install `bare` in a scratch directory with your usual install process and use that one. An old `bare` is a reason for not run, never for fail.

## Results

Give every item one result, with its evidence (the command and outcome, or the file and line):

- **pass**: you ran the command or read the code, and it holds.
- **fail**: it does not hold. Give the smallest fix.
- **not run**: you could not check it. Say what is missing. If you checked only part of an item, give the result for that part and add "partly not run:" with what is missing.
- **n/a**: it does not apply to this module type, or the module has no such code path. Say why.

Mark each fail **critical** (callers break, funds or transactions can be lost, or the package can't be installed or run), **major** (a requirement isn't met), or **minor** (documentation or hygiene).

A tool missing from your machine is a reason for not run. A defect in the module's own files or scripts on a platform it supports, such as line endings or a script that can't start on Windows, is a fail; name the platform.

Code that is still a stub, a `TODO`, or returns `undefined` where the contract returns a value is a fail ("not implemented"), not a pass or n/a. When one cause fails several items, give each its result and write "same cause as Mx" instead of repeating the fix.

A claim in a README is not evidence that the code does it. Do not use real funds, real keys, or paid APIs unless the user says so. End with the count of each result, then the failures ordered by severity.

## Rules

### All modules

- **M1. Run on Bare.** `exports["."].bare` points to an entry that exists and loads `bare-wdk-runtime`, as the CLI generates. This is a static check; it doesn't run the entry.
- **M2. Resolve one copy of `@tetherto/wdk-wallet`.** `package.json` declares a version range, not an exact version. No WDK package it depends on pins `@tetherto/wdk-wallet` to an exact version. If one does, fail and name it, even when it is an official `@tetherto` package. For a protocol, the fix is to declare that package (for example `@tetherto/wdk-wallet-evm`) as a peer dependency so the host's copy is used. For a wallet built on it, name the upstream pin as the cause.
- **M3. Keep failures distinct.** Invalid input, unsupported operations, missing or invalid configuration (a constructor throws `ValueError` for either, even when the parent constructor declares none), missing records, and provider failures throw. They never become an empty or successful result, whether by `catch`, early return, or empty stub; a missing record returns `null` only where the inherited contract says so. WDK errors are reused where one fits, and every thrown error extends `WdkError`, except external errors that can't occur by construction and are left to propagate. An override throws only the errors its super-class definition declares, or their sub-classes (`UnsupportedOperationError` only where declared); a method the module adds may throw any fitting error that extends `WdkError`. Each of these errors has `@throws`. `NotImplementedError` and `AssertionError` never appear in `@throws`.
- **M4. Never lose a transaction.** After a submission, every result and error path keeps the transaction identifier and partial-execution details. A failed submission is distinct from an unknown broadcast outcome: an error raised before the transaction is broadcast, such as a rejected signature or a failed estimate, is a failure, not an unknown outcome. If the module hands submission to the host account, pass when no code after the submission can throw or drop the result. n/a if the module adds and overrides no submission path.
- **M5. Add, don't redefine.** The module extends the base class for its type in the latest `@tetherto/wdk-wallet` release (`npm view @tetherto/wdk-wallet version`). A wallet built on another WDK wallet, such as `@tetherto/wdk-wallet-evm`, extends that package's classes instead. Each override keeps the parameters, meaning, and return shape of the method it replaces, and constructors keep every overload of the parent.
- **M6. Export what callers need.** `index.js` exports the whole public API, including every type that public and protected definitions reference, transitively, and re-exports the types of the parent module it extends, each with a declaration in `types/`. Every error in `@throws` is exported from `index.js` and declared in `types/`, including the errors from `@tetherto/wdk-wallet` and other WDK packages, so callers can import every name from this package alone.
- **M7. Leave secrets and logs to the host.** `grep -rnE "console\.[a-z]+\(" src index.js bare.js` finds nothing. Provider requests and telemetry are disclosed in the README.

### Protocol modules

- **M8. Sign with the host's account.** Signing and submission go only through the account given to the constructor. There is no seed or private key input, and no second signer.
- **M9. Use the chain's types.** A module bound to one chain types the account and transactions with that chain module's classes (for EVM, `WalletAccountEvm` and `EvmTransaction`), not the base interfaces, and doesn't check at runtime for methods those types guarantee.
- **M10. Report status honestly.** An unrecognized status value in a successful response, including a transaction receipt, maps to `pending` for swidge and SDA, or `in_progress` for fiat. A transaction that exists but has no receipt yet is `pending`. Invalid identifiers, missing records (an unknown id or hash), and failed requests throw; a failed lookup is never reported as `pending`. n/a for swap, bridge, and lending.
- **M11. Honor fee caps.** When the caller sets a fee cap the interface defines, such as `swapMaxFee`, and the costs exceed it, the module throws `MaximumFeeExceededError`, and its `@throws` says the error is thrown only when a cap is set.

### Wallet modules

- **M12. Override both account factories.** A variant that changes the account class overrides `getAccount()` and `getAccountByPath()`. Every factory, including `toReadOnlyAccount()`, returns the module's own classes.
- **M13. Clear their own state.** Extra keys or sessions are cleared in `dispose()`, after `super.dispose()`.

## Checklist

### Package

- **M14. Name.** `name`, with or without an `@scope/` prefix, matches what the CLI generates: `wdk-wallet-<chain>[-<variant>]`, `wdk-protocol-<swap|bridge|lending>-<name>-<chain>`, or `wdk-protocol-<fiat|swidge|sda>-<name>`. `npm view @tetherto/<name without scope> version` returns 404, because official package names are reserved, unless the module is that `@tetherto` package. If the package is already published, `npm view <name> maintainers` lists the maintainers for the user to confirm. If `package.json` has `"private": true`, note that it blocks publishing.
- **M15. Scaffold leftovers.** `find . -path ./node_modules -prune -o -name '*{{*' -print` finds nothing. A match means the project was generated on Windows by `create-wdk-module` 1.0.0-beta.4 or earlier; regenerate it on macOS or Linux, or with a release newer than 1.0.0-beta.4. `grep -rnIE "TODO|FIXME" --exclude-dir=node_modules --exclude-dir=.git .` finds nothing. The scaffold leaves `TODO` markers in `src/`, `tests/`, and `SECURITY.md`, and each one must be resolved and removed. List every match.
- **M16. Lint and types.** `npm run lint` passes. Note what the lint configuration leaves out. The declarations in `types/` match the code. Do not run `build:types`. Every file named in `main`, `types`, and each `exports` condition is in the packed tarball, and each `types` path names a `.d.ts` file, not a folder. If the release workflow builds other files before publishing, run that build first, except `build:types`. Pass when this prints nothing:

  ```bash
  npm pack --dry-run --json --ignore-scripts | node -e '
  const files = new Set(JSON.parse(require("fs").readFileSync(0))[0].files.map(f => f.path))
  const p = require("./package.json")
  const walk = v => typeof v === "string" ? [v] : Object.values(v ?? {}).flatMap(walk)
  const paths = [p.main, p.types, ...walk(p.exports)].filter(Boolean).map(s => s.replace(/^\.\//, ""))
  for (const s of paths) if (!files.has(s)) console.log("missing:", s)'
  ```

  A missing declarations file is a critical fail.
- **M17. Dependencies.** Every entry in `dependencies` is imported and used by `src/`, `types/`, `index.js`, or `bare.js`. Nothing they import is only in `devDependencies`.
- **M18. Packed install.** Pass when the install succeeds and the last command prints exactly one version:

  ```bash
  DIR="$(mktemp -d)"
  TARBALL="$DIR/$(npm pack --silent --pack-destination "$DIR")"
  (cd "$DIR" && npm init -y >/dev/null && npm install "$TARBALL" @tetherto/wdk && npm ls @tetherto/wdk-wallet --all | grep -o 'wdk-wallet@[^ ]*' | sort -u)
  ```

  `npm ls` exits 0 even when it finds two versions, so read the printed list. If a dependency pins the second copy, name that dependency's exact `@tetherto/wdk-wallet` pin as the cause.

### Behavior

- **M19. Tests.** `npm test` passes, and `grep -rnE "(test|it)\.todo" tests` finds nothing. Test runners report a suite of only `todo` tests as passed, so a pass needs real tests. Each public method the module defines or overrides has at least one passing test, and each `@throws` in `src/` has a test that triggers it through a public method. An inherited `@throws` the module can never throw is removed, not tested.
- **M20. Main flow.** A test runs the main flow through `@tetherto/wdk` and a real wallet package, with no mocks or stubs of the wallet, the provider API, or the chain, on a fork at a known block, or on a local dev chain started from a fixed state (such as Bitcoin regtest, TRON TRE, or `solana-test-validator`). If the provider's API serves mainnet only, fork mainnet at the latest block when the test starts, request a live quote for the forked account, and execute it on the fork. If the chain or provider can run on none of these, an automated live run on a testnet replaces it, never mainnet. Otherwise, an approved waiver in the README replaces this item. Give the block height, or the network and transaction hash, for the review request. The main flow is:
  - **wallet:** `registerWallet()`, `getAccount()`, read a balance, sign, and send one transfer;
  - **protocol:** `registerWallet()`, `registerProtocol()`, get the protocol from the account, and run its main operation, such as `swap()`, `bridge()`, `supply()`, `buy()`, or `createDepositAddress()`.
- **M21. Live coverage.** Live tests include at least one read or quote per supported network, and one complete write per flow kind on at least one network or on a mainnet fork at the latest block. The README lists any missing live coverage as a known gap, with the reason.
- **M22. Disposal.** If the module holds extra state, tests dispose through both the account and the manager and assert the state is gone.
- **M23. Bare runtime.** The main flow runs from the packed Bare entry with `bare <file>`, not through `npm test`, or the README documents an approved waiver. A test that only imports the entry does not count. If there is no main-flow test, fail with the same cause as the main flow.
- **M24. Companion skills.** Run `wdk-review-jsdocs`, `wdk-review-dts`, `wdk-review-errors`, and `wdk-review-tests`. Report their violation counts per skill: `wdk-review-jsdocs` and `wdk-review-tests` both number their rules R1, R2, …

### Documentation

- **M25. README.** It has install steps, a runnable example, configuration, supported chains and operations, errors with caller actions, fees and fee caps, known limitations, supported WDK versions, and support contacts. An example is runnable when it runs as written once the documented configuration and environment variables are set. Without the credentials to run it, mark the item partly not run. List what is missing.
- **M26. Changelog.** `CHANGELOG.md` records each release, with migration steps for breaking changes.
- **M27. Security policy.** `SECURITY.md` says how to report a vulnerability privately.
- **M28. Caveats.** Each caveat that applies (bundler, Bare, credentials, real funds) exists and sits next to the run commands, not only in example comments. A missing caveat is a fail.
- **M29. Credentials.** The repository holds no real credentials. If tests or examples read `process.env`, `.env.example` lists every variable they read.
- **M30. Example assets.** Examples in the README and `examples/` (not test fixtures) use Tether assets or neutral placeholders.
