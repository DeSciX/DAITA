# Developer Guide: Implementing Flows

**Audience:** Developers extending Powch with new user flows or maintaining existing flow controllers.

This guide describes how to create and wire flow controllers in Powch. Flows are headless state machines that encapsulate business logic and render UI via a ViewRegistry. See [flow-controllers.md](./flow-controllers.md) for flow-specific documentation and [architecture.md](./architecture.md) for the broader platform design.

---

## 1. Overview

Flows are **headless state machines** — they manage logic and state transitions but do not render. React views are selected by view name; PowchModal resolves view names from the ViewRegistry and forwards user events back to the active flow.

- **FlowRunner** runs flows and handles pre-flight (the sign-in tap step when a flow needs the vault unlocked).
- **BaseFlowController** provides the state-machine engine; all flows extend it.
- **Views** receive props from the flow and emit events via `onNext`, `onCancel`.

---

## 2. Flow Contract

### Requirements

Flows declare `static requirements = { vaultUnlocked: boolean }`:

- **`vaultUnlocked: true`** (default): FlowRunner unlocks the vault before starting. Use for flows that need to read/write vault data (sign, import, export, wallet manager).
- **`vaultUnlocked: false`**: Flow handles unlock itself (e.g. AuthFlowController for login/create).

```javascript
// BaseFlowController default
static requirements = { vaultUnlocked: true };

// AuthFlowController override
static requirements = { vaultUnlocked: false };
```

### Context API

Flow controllers receive a `context` object from FlowRunner:

| Method | Purpose |
|--------|---------|
| `dispatchFlow(FlowClass, options)` | Start a nested (sub-) flow; parent resumes on resolve |
| `signWithSession(message, address)` | Sign with the chip holding `address` (`flows/signSession.js`); for a flow that already showed a screen (the wallet-connect proof). Not a host command |
| `completeRequestInternal(result)` | Complete host request (auth, sign) |
| `isVaultUnlocked` | Whether vault is unlocked |
| `wallet` | Current wallet projection |
| `credentialId`, `hasCredential` | Passkey state |

Flows call **PowchData** directly for persistence: `PowchData.saveCards(cards, options)`, `PowchData.printWalletSheet(options)`, etc. — passkey taps take options from ceremonyOptions.js, fetched before the tap No separate auth service in context.

---

## 3. Flow Props

Flows use explicit Prop classes to unify caller intent and runtime state. **Strict enforcement:** callers must pass Props instances from factory methods only. FlowRunner throws if a flow with `FlowClass.Props` receives a plain object.

### FlowPropsBase

All flow Props extend `FlowPropsBase`:

```javascript
export class FlowPropsBase {
  static from(obj) {
    return Object.assign(new this(), obj ?? {});
  }
  toJSON() {
    return { ...this };
  }
}
```

`from()` is used internally by factories; callers must use factory methods, not `from()`.

### Per-Flow Props and Factories

Each flow that needs structured input defines a Props class with static factory methods:

| Flow | Props Class | Factories |
|------|-------------|-----------|
| AuthFlowController | AuthFlowProps | `login(opts)` |
| WalletConnectFlowController | WalletConnectFlowProps | `addWallet()`, `connect(opts)`, `sign(opts)`, `selectOnly(opts)` |
| ImportFlowController | ImportFlowProps | `standard()`, `fromKey(opts)` |
| PrintWalletFlowController | PrintWalletFlowProps | `standard()` |

### Usage

**Internal call sites (PowchAppProvider, sub-flows):** Use factories for intent:

```javascript
runFlow(WalletConnectFlowController, WalletConnectFlowProps.addWallet(), deps);
runFlow(AuthFlowController, AuthFlowProps.login(), deps);
dispatchFlow(ImportFlowController, ImportFlowProps.standard());
```

**Host payloads:** Host adapters use purpose-specific factories:

```javascript
// POWCH_CONNECT_WALLET from postMessage
runFlow(ConnectFlow, WalletConnectFlowProps.connect(normalized), deps);

// POWCH_LOGIN / POWCH_AUTH — creates/updates SITE_PASS on FINISH for the host origin
runFlow(AuthFlow, AuthFlowProps.login(payload), deps);
```

When `POWCH_LOGIN` or `POWCH_AUTH` completes (FINISH), a SITE_PASS card is created or updated for the requesting origin via `PowchData.upsertSitePassForOrigin()`. The host may pass optional `brand: { name, iconUrl, bgColor, shortDescription }` in the payload to customize the site pass.

### FlowRunner Strict Enforcement

When a flow declares `static Props = SomeFlowProps`:

- If `options instanceof FlowClass.Props`: use as-is.
- Else: **throw** an error. Plain objects are not accepted.

Flows without `Props` (SignFlow, WalletManager) continue to accept plain objects.

---

## 4. Creating a New Flow

### Step 1: Extend BaseFlowController

Define a script with `initial` and `states`. Each state is either:

- **`type: 'UI'`**: Renders a view; `view` must exist in ViewRegistry; `on` maps events to transitions.
- **`action`**: Async function; no UI; call `ctrl.transition()` or `ctrl.resolve()`.

```javascript
import { BaseFlowController } from './BaseFlowController.js';
import { userCancelled } from './userCancelled.js';

export class MyFlowController extends BaseFlowController {
  constructor(props, context) {
    const script = {
      id: 'MY_FLOW',
      initial: 'SHOW_UI',
      states: {
        SHOW_UI: {
          type: 'UI',
          view: 'MyView',
          props: (ctrl) => ({ message: ctrl.props.message }),
          on: {
            SUBMIT: 'HANDLE_SUBMIT',
            CANCEL: (ctrl) => ctrl.reject(userCancelled('User cancelled my flow')),
          }
        },
        HANDLE_SUBMIT: {
          action: async (ctrl) => {
            await PowchData.doSomething(ctrl.props);
            ctrl.resolve({ success: true });
          }
        }
      }
    };
    super(script, props, context);
  }
}
```

A cancellation is made only by `flows/userCancelled.js` (`userCancelled()`, code `USER_CANCELLED`); a dialog's Cancel and close buttons end the flow with `cancelActiveFlow()`. A surface that shows a flow's failure uses `flowFailureText(err, fallback)`, which shows nothing for a cancellation. Never compare an error's message text.

Every non-UI step is an action: once started it runs to its real outcome. While one runs (`BaseFlowController.actionInFlight`), the screen on show is re-published with `inFlight: true` and says the step is in progress, and `cancelActiveFlow()` refuses (returns false) instead of making a cancellation. The dialog's close (X, Esc, backdrop, a view's Cancel) then HIDES it: `flows/flowDialog.js` owns close, hide (the panel's close), reopen (`showActiveFlow()` in the Powch context, the host's `POWCH_OPEN`) and the rule that a hidden flow's screens stay hidden until reopened. Starting a new top-level flow while an action is in flight is refused with `FLOW_STILL_RUNNING`, naming the running flow by its `script.title`, and the running flow is shown again. A flow class with `static exclusiveDialog = true` (SignFlowController) is also refused while any flow is open and not hidden, and nothing replaces it while it is open and not hidden. Every flow script declares `title`.

A flow with no screen (the holdings refresh) runs with `runBackgroundFlow()`: beside the open flow, never ending it. Every holdings refresh goes through the provider's one refresh (`refreshHoldings()` in the Powch context, `ctx.refreshHoldings()` in a flow; `flows/holdingsRefresh.js` joins a running refresh only for the same account, `PowchData.holdingsOwner`); a Send form's "Refresh balances" is `flows/refreshBalances.js`.

### Step 2: Add the View to ViewRegistry

In `PowchModal.jsx`, import your view and add it to `ViewRegistry`:

```javascript
import { MyView } from './views/MyView.jsx';

const ViewRegistry = {
  // ...
  MyView,
};
```

### Step 3: Register for Host Invocation (Optional)

If the flow should be startable from host postMessage, add it to `FlowRegistry.js`:

```javascript
import { MyFlowController } from './MyFlowController.js';

export const FlowRegistry = {
  // ...
  POWCH_MY_FLOW: MyFlowController,
};
```

Add the command to `ALLOWED_HOST_COMMANDS` in PowchAppProvider.

### Step 4: Add View Event Handler (Optional)

For standalone entry (e.g. hamburger menu, Cards home), add a `PowchViewEvent` and handler:

**PowchData.js:**

```javascript
OPEN_MY_FLOW: 'OPEN_MY_FLOW',
```

**PowchAppProvider.jsx** (view event switch):

```javascript
case PowchViewEvent.OPEN_MY_FLOW:
  if (flowDepsRef.current) runFlow(FlowRegistry.POWCH_MY_FLOW, {}, flowDepsRef.current);
  break;
```

**Context:**

```javascript
openMyFlow: () => PowchData.emitViewEvent(PowchViewEvent.OPEN_MY_FLOW),
```

---

## 5. Sub-Flow Pattern (Handoff)

Parent flows can delegate to child flows. The child replaces `activeFlowRef`; when it resolves, the parent continues.

### Usage

In an **action** step, call `dispatchFlow`:

```javascript
HANDLE_DISPATCH_IMPORT: {
  action: async (ctrl) => {
    await ctrl.context.dispatchFlow(ImportFlowController, ImportFlowProps.standard());
    return ctrl.transition('SHOW_UI');
  }
}
```

FlowRunner passes `_isInternalTransition: true` so the child does not conflict with an existing active flow.

### Example: Import from Backup

WalletConnectFlowController dispatches ImportFlowController when the user selects "Import from backup". The ImportFlowController shows its own UI (WalletManagerView in import mode), saves the card via `PowchData.saveCard()`, and resolves. The parent returns to `SHOW_UI`; the context wallet now includes the new key.

---

## 6. Entry Points

| Entry Type | Mechanism |
|------------|-----------|
| **Host command** | `POWCH_*` postMessage → FlowRegistry → `runFlow(FlowRegistry.POWCH_X, payload, deps)` |
| **View event** | `PowchData.emitViewEvent(OPEN_X)` → view event handler → `runFlow(...)` |
| **Context action** | `openPrintWallet()` → emit view event → runFlow |
| **Sub-flow** | `ctrl.context.dispatchFlow(ChildFlow, opts)` from parent action |

---

## 7. Reference Flows

| Flow | Purpose | Entry Points |
|------|---------|--------------|
| **ImportFlowController** | Import private key; creates CRYPTO_WALLET card | Hamburger "New Wallet" (via WalletConnect), WalletConnect dropdown "Import from backup" |
| **PrintWalletFlowController** | The wallet sheet: 24 words + master private key hex (review) | Portfolio, menu and Wallet Manager "Print my wallet" |
| **WalletConnectFlowController** | Select/create/import wallet; optional sign | Hamburger "New Wallet", Cards home Wallets plus, SignFlow sub-flow |
| **AuthFlowController** | Login/register; passkey, email, consent | Host POWCH_LOGIN, openUi |

---

## 8. Related Documentation

| Document | Description |
|----------|-------------|
| [flow-controllers.md](./flow-controllers.md) | Flow state machines and events |
| [architecture.md](./architecture.md) | FlowRunner, SyncManager, flow contract |
| [developer-guide.md](./developer-guide.md) | Platform overview, deployment cases |
