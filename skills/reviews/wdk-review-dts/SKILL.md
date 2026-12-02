---
name: wdk-review-dts
description: Review and maintain WDK .d.ts type definitions (manual updates, exports, internal exclusion, interface/abstract declarations, no build:types).
user-invocable: true
argument-hint: "[project types/ directory or root]"
---

# WDK .d.ts Maintenance Review

You are reviewing the `.d.ts` type definitions of a WDK module. Apply the rules below. The rules are repository-agnostic — no WDK module is a "golden reference"; apply every rule to every module equally, and if existing declarations conflict with a rule, the declaration is the candidate for change, not the rule.

For each violation found, report:
1. **Rule violated** (e.g., TD1, TD2, etc.)
2. **File and line**
3. **The offending code**
4. **Suggested fix** with corrected code

Group findings by file. After all files are reviewed, provide a summary with total violation counts per rule.

---

## Type Definition Conventions

### TD1. Update `.d.ts` manually after API changes — do not run `npm run build:types`

After modifying public JSDoc, **do not** run `npm run build:types` (`tsc`). Instead, hand-edit the affected `.d.ts` files so they reflect the JSDoc/type changes, and commit the updated type files alongside the source changes. Only touch the declarations that actually changed.

---

### TD2. Update `types/index.d.ts` when adding new public types

Every new `@typedef` that's part of the public API must appear in `types/index.d.ts`. Add the corresponding declaration manually (see TD1).

---

### TD3. Export the whole public API from `index.js`

Every component of the module's public API must be exported from `index.js`, so consumers can import it from the module alone. Public and protected members are part of the public API, and so is every component their definitions reference, transitively. If a public method takes an argument of type `X`, `X` is part of the public API. If `X` has a property of type `Y`, `Y` is too, and so on. The same holds for return types, the errors in `@throws` (TD5), super-classes and parent-module types (TD4), and any other component a definition references.

```javascript
// index.js
export { default as WalletAccountBtc } from './src/wallet-account-btc.js'
/** @typedef {import('./src/wallet-account-btc.js').GetBalanceResult} GetBalanceResult */
```

---

### TD4. Re-export parent module types from child modules

When a module extends another WDK module's public types, re-export those types from the extending module's `index.js` so consumers don't need a direct dependency on the parent.

---

### TD5. Export every error the public API declares from both `index.js` and `types/`

Every error class declared in the `@throws` tags of the module's public API must be exported from `index.js` and have a corresponding declaration in `types/`. This includes the module's own error classes and the errors it throws from `@tetherto/wdk-wallet` or the WDK packages it builds on (e.g., `@tetherto/wdk-wallet-evm`), which are re-exported. Consumers need to catch and type-check errors, and should be able to import every name from the module alone, without a direct dependency on those packages.

---

### TD6. Exclude internal types from `types/` folder

Types for internal modules — modules that aren't part of the public API (TD3), such as those prefixed with `_` or inside `src/internal/` — must not appear in the public `types/` folder. Mark them `@internal` in JSDoc and never write declarations for them.

A component that the public API references is part of the public API (TD3), so it can't be internal. If a public or protected definition references an internal component, flag it: either make the component public (move it out of `src/internal/`, drop its `_` prefix), document it, and export it, or stop referencing it from the public API.

---

### TD7. Interfaces use `interface` in `.d.ts`

JSDoc `@interface` classes must be declared as `interface` (not `class`) in `.d.ts`.

```typescript
export class IElectrumClient { ... }            // wrong
export interface IElectrumClient { ... }        // correct
```

---

### TD8. Abstract classes use `abstract class` in `.d.ts`

JSDoc `@abstract` classes must be declared as `abstract class` in `.d.ts`.

---

### TD9. Update `.d.ts` manually after addressing review changes

After resolving review feedback that touches JSDoc or type annotations, hand-edit the affected `.d.ts` files (do not run `npm run build:types`) and include the updated declarations in the follow-up commit.

---

## Review Workflow

1. **Never regenerate** — do not run `npm run build:types` (`tsc`). Hand-edit the affected `.d.ts` files so they reflect the JSDoc/type changes, touching only the declarations that actually changed, and commit them alongside the source changes (TD1, TD9).
2. **Public API exported** — every new public `@typedef` appears in `types/index.d.ts`; every component of the public API, including every component its definitions reference transitively, is exported from `index.js`; parent-module types are re-exported from child modules; and every error class declared in the `@throws` of the public API, own or from another WDK package, is exported from both `index.js` and `types/` (TD2–TD5).
3. **Internal types excluded** — types for internal modules (not part of the public API, e.g., prefixed with `_` or inside `src/internal/`) must never appear in the public `types/` folder; mark them `@internal` and never write declarations for them; no public or protected definition references an internal component (TD6).
4. **Interface / abstract declarations** — confirm `@interface` classes are declared as `interface` (not `class`) and `@abstract` classes as `abstract class` in the `.d.ts` (TD7, TD8).
5. **Diff and audit** — diff the `types/` folder against its previous state and review every edit for correctness; treat every removed declaration as a possible public-API regression until you have confirmed the removal is intentional.
