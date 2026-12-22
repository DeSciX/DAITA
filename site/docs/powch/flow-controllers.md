# Flow Controllers

Flow controllers are headless state machines that encapsulate business logic for multi-step user interactions. They are React-agnostic JavaScript classes that receive a context object with dependencies.

## BaseFlowController

**Location:** Powch's React layer, `BaseFlowController` module

All flow controllers extend BaseFlowController. **Default** `requirements = { vaultUnlocked: true }`; AuthFlowController overrides to `false`. **FlowRunner** checks before starting: if `vaultUnlocked` is true and the vault is locked (but credential exists), it shows the sign-in tap step (UnlockFlowController / UnlockPromptView) first; if the user cancels it the flow is rejected. See [architecture.md](./architecture.md).

### Context API

Flow controllers receive a context object from PowchAppProvider (built by FlowRunner):

| Method | Purpose |
|--------|---------|
| `completeRequestInternal(result)` | Complete the current request |
| `dispatchFlow(Controller, options)` | Start a nested flow |
| (data) | Flows call **PowchData.unlockWithOptions(options)** (sign-in tap only), **PowchData.createPasskeyBlobWithCachedOptions()** (New-account tap only), **PowchData.saveCards(cards, options)** for auth and persistence. No authService or powchClient.login in context. |

---

## AuthFlowController

**Location:** Powch's React layer, `AuthFlowController` module

Purpose: "Get ID Card for Site" — user identification, authentication (biometric), and data sharing consent. Triggered by `POWCH_LOGIN` or `POWCH_AUTH`. **requirements.vaultUnlocked:** false (this flow handles unlock/create itself).

The new-user commit path is `CREATE_PASSKEY_BLOB` (wallet pair deferred, not sent with `powch_register_finish`) →
`COLLECT_EMAIL_TOS_PK` (collect-only, no network) → `CONSENT_GATE` → **`SUBMIT_TOS`** (always: master wallet via
`register_powch_wallet_address`, then `descix_accept_tos` with the verified email, whatever the host requested) →
`FINISH`. Empty `require` ⇒ the host page receives the session only. The welcome step (Buy with Card / Buy with Crypto
/ No thanks) is not a state of this flow: it is the first-run walkthrough that follows a sign-in which completed the
account's onboarding ([FirstRunFlowController](#firstrunflowcontroller)).

### State Machine (restructured 2026-04-22 via T-FLOW-PASSKEY-FIRST)

```mermaid
stateDiagram-v2
    [*] --> CHECK_SESSION
    CHECK_SESSION --> PROMPT_TYPE: vault locked (sign-in needs a tap)
    CHECK_SESSION --> CONSENT_GATE: already unlocked, consent done
    CHECK_SESSION --> COLLECT_EMAIL_TOS_PK: unlocked, no identity card
    CHECK_SESSION --> FINISH: already unlocked, consented

    PROMPT_TYPE --> TRY_UNLOCK: RETURNING
    PROMPT_TYPE --> CREATE_ON_POWCH: NEW (top level)
    PROMPT_TYPE --> CREATE_AT_TOP_LEVEL: NEW (frame under a cross-origin host)
    CREATE_ON_POWCH --> CREATE_PASSKEY_BLOB: CREATE
    CREATE_AT_TOP_LEVEL --> FINISH: TOP_LEVEL_CREATED (the window created the account)

    TRY_UNLOCK --> CHECK_EMAIL_CARD: success
    TRY_UNLOCK --> UNLOCK_FAILED: error

    UNLOCK_FAILED --> CREATE_PASSKEY_BLOB: CREATE
    UNLOCK_FAILED --> PROMPT_TYPE: BACK

    CREATE_PASSKEY_BLOB --> COLLECT_EMAIL_TOS_PK: success (new user)
    CHECK_EMAIL_CARD --> CONSENT_GATE: has identity card
    CHECK_EMAIL_CARD --> COLLECT_EMAIL_TOS_PK: no identity card (fallback)

    COLLECT_EMAIL_TOS_PK --> CONSENT_GATE: SUCCESS
    COLLECT_EMAIL_TOS_PK --> [*]: CANCEL (stays NOT_AUTHENTICATED)

    CONSENT_GATE --> SUBMIT_TOS: pendingTos
    CONSENT_GATE --> FINISH: consent granted
    CONSENT_GATE --> SHOW_CONSENT_UI: consent needed
    SHOW_CONSENT_UI --> SUBMIT_TOS: APPROVE (pendingTos)
    SHOW_CONSENT_UI --> FINISH: APPROVE
    SUBMIT_TOS --> FINISH: account connected (completedOnboarding)
    SHOW_CONSENT_UI --> [*]: DENY
    FINISH --> [*]
```

### States

| State | Type | Description |
|-------|------|-------------|
| `CHECK_SESSION` | action | In a Continue-on-Powch window (`options.topLevelCreate`) → CREATE_ON_POWCH. With `options.signInOptions` (the locked vault's Unlock Vault tap in CardsHomeView took them; `PowchAppProvider` `unlockVault`; the lock screen holds them only while it is shown on screen in a visible document, `components/unlockVaultSignIn.js` + `useShownOnScreen`, so a closed sidebar or hidden tab issues no `powch_login_begin`) → TRY_UNLOCK with those options, no Returning/New choice; no credential known on this device → throws. If vault already unlocked: check identity card; go to FINISH, CONSENT_GATE, or COLLECT_EMAIL_TOS_PK. Else → PROMPT_TYPE (a stored credential too: sign-in starts only from a tap). |
| `PROMPT_TYPE` | UI | PowchMainView — returning vs new user. Entry prefetches the sign-in and registration options (ceremonyOptions.js); each button is disabled until its options load. NEW (and UNLOCK_FAILED CREATE) asks `core/createPlacement.js`: top level → CREATE_ON_POWCH (the create screen); a frame under a cross-origin host → the same tap opens the Powch window (`openTopLevelCreate`) → CREATE_AT_TOP_LEVEL, no create() in the frame. |
| `TRY_UNLOCK` | action | Entered only from a tap; PowchData.unlockWithOptions(options) with the prefetched options (get() is the first await); on success → CHECK_EMAIL_CARD; on error → UNLOCK_FAILED. Bound to the account this Powch holds when it holds one (`PowchData.credentialId`): that credential is the request's one `allowCredentials` entry, and an assertion by any other is refused `PASSKEY_NOT_THIS_ACCOUNT` before `powch_login_finish` (no session minted or adopted, no queued Site Pass written). With no account held (first visit, after a sign-out, storage cleared) the server's discoverable options pass as they are. |
| `UNLOCK_FAILED` | UI | UnlockFailedView — the browser's own error, except a get() that returned no PRF output (`PasskeyNoWalletKeyError`), titled "This passkey cannot unlock a wallet" with the specific message; Try again (RETRY, disabled until fresh sign-in options load), Create New Account or Back. CREATE (disabled until registration options load) → as PROMPT_TYPE NEW. While an account is held it also offers "Use a different Powch account": the sign-out (`flows/signOut.js`: the host is told `POWCH_SIGNED_OUT`), then the sign-in choice with no account held; and Create New Account is a switch too: a one-line confirm ("This signs you out of the current account on this panel."), then the same sign-out, and the sign-in choice says to choose New User, whose tap starts the creation with no account held. NEW and CREATE are refused by name while an account is held. |
| `CREATE_PASSKEY_BLOB` | action | PowchData.createPasskeyBlobWithCachedOptions (createOnTap: the registration options prefetched on screen entry; create() is the first await; not ready → fails loud, no refetch) — the derived wallet pair is stashed on `ctrl.data.pendingWallet`, NOT sent to the backend. On success for new-user path → COLLECT_EMAIL_TOS_PK. Entered in a framed document → throws naming the routing defect (no create() call); create() reported PRF but no output and the `get()` that asks the new passkey for it needs a new tap (`PasskeyPrfConfirmationNeededError`) → CONFIRM_PASSKEY_PRF; the passkey provider returned no PRF output (`PasskeyProviderRefusedError`, thrown before `powch_register_finish`) → PASSKEY_PROVIDER_REFUSED; any other failure → CREATE_FAILED |
| `CONFIRM_PASSKEY_PRF` | UI | ConfirmPasskeyPrfView — "Confirm your passkey once more to finish". CONFIRM → CONFIRM_PASSKEY_PRF_RUN; BACK → PROMPT_TYPE (CREATE_ON_POWCH in the Powch window). Nothing is registered yet. |
| `CONFIRM_PASSKEY_PRF_RUN` | action | `PowchData.confirmPasskeyPrfAndFinishCreate(pending)`: `get()` against the new passkey is the first await; its PRF output finishes the account → COLLECT_EMAIL_TOS_PK. No output → PASSKEY_PROVIDER_REFUSED; another failure → CONFIRM_PASSKEY_PRF with the browser's error. |
| `PASSKEY_PROVIDER_REFUSED` | UI | PasskeyProviderRefusedView — titled with the provider named from the refused passkey's AAGUID ("Chrome on Mac cannot protect a wallet"; an unknown AAGUID reads "Your passkey provider cannot protect a wallet" and shows the AAGUID): the measured reason (`prf-not-supported` or `prf-no-output`), the providers that can, nothing registered. CREATE_ANOTHER_WAY (disabled until fresh registration options load) → CREATE_PASSKEY_BLOB, with every refused credential id in `excludeCredentials` (createOnTap reads `ctrl.data.refusedCredentialIds`); BACK → PROMPT_TYPE, or CREATE_ON_POWCH in the Powch window, whose frame is not told of the refusal and keeps waiting. |
| `CREATE_AT_TOP_LEVEL` | UI | ContinueOnPowchView — New account in a frame under a cross-origin host opened this Powch page at the top level in a new window (`core/topLevelCreate.js` `openTopLevelCreate`, from the tap itself); this screen waits. TOP_LEVEL_CREATED carries the window's DeSciX session (and credential id): stored in this document's App Shell (`ctx.adoptSessionInfo`, `core/shellSession.js`: `loginWithSessionToken` + LOGIN_SUCCESS) → FINISH (`completedOnboarding`), which answers the host's request with it. The vault here stays locked (its key stayed in the window that created the passkey): the first-run walkthrough that follows asks for one "Unlock your wallet" tap before its welcome step. TOP_LEVEL_FAILED (the window's reason; it stays open), TOP_LEVEL_CLOSED, a CREATED report without a session or without the passkey's credential id (nothing is adopted) and a refused open are shown; CONTINUE_ON_POWCH opens the window again. |
| `CREATE_ON_POWCH` | UI | CreateOnPowchView, the create screen, always at the top level: the top-level Powch page after NEW, or the Continue-on-Powch window (the user chose New account in the frame). It shows the backed-up-provider warning for this browser (`core/passkeyProviderCopy.js` `backedUpProviderWarning`, from the user agent and platform; a browser it cannot name gets the generic text) with an "I've read this" box: READ_BACKUP_WARNING `{ read }` sets `ctrl.data.backupWarningRead`, and Create your passkey is disabled, and CREATE refused by name, until it is ticked. CREATE → CREATE_PASSKEY_BLOB; in the Continue-on-Powch window the account then registers through SUBMIT_TOS → FINISH, and the window hands the session to the frame (`reportCreated`) and closes. CREATE_FAILED there reports its error (`reportFailed`), offers no sign-in, and BACK returns here. No Powch opener: a plain account creation, which says so. |
| `CHECK_EMAIL_CARD` | action | Returning-user branch: if identity card exists → CONSENT_GATE; else fallback to → COLLECT_EMAIL_TOS_PK |
| `COLLECT_EMAIL_TOS_PK` | UI | CollectEmailTosPkView — consolidated email + TOS. **Collect-only (no network):** stashes the payload on `ctrl.data.pendingTos` → CONSENT_GATE. |
| `CONSENT_GATE` | action | Decides the host-page share only. No PII requested → `consentedFields=[]` and continue; requested + `hasConsent(origin, require)` → silent continue; else → SHOW_CONSENT_UI. Continuation is SUBMIT_TOS when `pendingTos` exists, else FINISH. |
| `SUBMIT_TOS` | action | Account commit, independent of `consentedFields` (accepting the DeSciX ToS is the user's consent for DeSciX to hold the account): `register_powch_wallet_address` with the master wallet address + signature (this session's pair, else re-derived from the held cloudKey), then `descix_accept_tos` with the verified email (any-token gate runs server-side). A missing verified email or master wallet rejects with that reason before any write. Gate PASS: MASTER_ID card + vault persist (local), `completedOnboarding` → FINISH. Gate FAIL: reject — user stays NOT_AUTHENTICATED. |
| `SHOW_CONSENT_UI` | UI | ConsentView — approve or deny |
| `FINISH` | action | Result filtered by consented fields via canonical `ConsentRules` matchers; completeRequestInternal(result); resolve(result). The result states the facts the panel acts on: `signInCompleted`, `answeredHostSignIn`, `completedOnboarding`, `accountHandedToFrame` (a Continue-on-Powch window that hands the account to its frame) and `hostCommunityId` (the host's `communityId`, carried, never looked up here); the host receives only `factories.toHostSafe`'s allowlist. |

### Events

| Event | Source | Effect |
|-------|--------|--------|
| `RETURNING` | PowchMainView | → TRY_UNLOCK |
| `NEW` | PowchMainView | top level → CREATE_ON_POWCH; a frame under a cross-origin host → opens the Powch window, CREATE_AT_TOP_LEVEL. Only with no account held: while one is held, New User confirms a sign-out first and sends no NEW (a NEW then is refused by name) |
| `RETRY` | UnlockFailedView | → TRY_UNLOCK |
| `CREATE` | UnlockFailedView | → as `NEW` |
| `READ_BACKUP_WARNING` | CreateOnPowchView | `{ read }` → `ctrl.data.backupWarningRead`; re-render |
| `CREATE` | CreateOnPowchView | → CREATE_PASSKEY_BLOB once the warning is marked read; before that, throws |
| `BACK` | UnlockFailedView | → PROMPT_TYPE |
| `SUCCESS` | CollectEmailTosPkView | Stash payload (email, tosAccepted) on `ctrl.data.pendingTos` — NO network call — → CONSENT_GATE. The server commit happens in SUBMIT_TOS after consent resolves. |
| `APPROVE` | ConsentView | Persist consent via setSiteSettings if rememberChoice → SUBMIT_TOS (pendingTos) / FINISH |
| `DENY` | ConsentView | Reject request |

### Removed states (T-FLOW-PASSKEY-FIRST Chunk 4)

- `VERIFY_AIRDROP_WALLET` — the pre-passkey TokenGateView preview is gone. The
  token gate now runs server-side inside `descix_accept_tos` on the submitted
  form, guaranteeing the user cannot reach CONNECTED without passing it.
- `COLLECT_EMAIL` (standalone) — merged into the consolidated `COLLECT_EMAIL_TOS_PK`.
| `APPROVE` | ConsentView | Persist consent via setSiteSettings if rememberChoice → FINISH |
| `DENY` | ConsentView | Reject request |

### Props (AuthFlowProps)

Use `AuthFlowProps.login(opts)` for internal calls; host payloads use `AuthFlowProps.from(payload)`.

| Field | Type | Description |
|-------|------|-------------|
| `origin` | string | Requesting site origin |
| `require` | string[] | Required data fields |
| `purpose` | string | Display purpose text |
| `brand` | object | Site branding |
| `communityId` | string | Optional. The host page's community id (its token symbol in lowercase, 1-7 ASCII letters or digits; a malformed value refuses the request `COMMUNITY_INVALID` on arrival). The sign-in only carries it to its result; the first-run walkthrough looks it up. A display hint for Buy with Card; no sign-in, consent, Site Pass or signing step reads it. |

---

## FirstRunFlowController

**Location:** Powch's React layer, `FirstRunFlowController` module; when it runs and how it ends: `flows/firstRun.js`.

The run-once first-run walkthrough. `FlowRunner.endTopLevelFlowView` starts it (`firstRun.firstRunDue`) after a sign-in whose flow completed the account's onboarding (`completedOnboarding`, set by SUBMIT_TOS here or reported by the Continue-on-Powch window) that answered no host's request. It does not start in a Continue-on-Powch window that hands the account to its frame (`accountHandedToFrame`) or that has no frame to hand it to (`createdWithoutFrame`: the window shows its created notice only). A sign-in that answered a host's request confirms "Signed in." and closes the panel first; the walkthrough is then offered from the panel as "Finish wallet setup" (`firstRun.firstRunDeferred`, view state `firstRunOffer`, started by `FlowRunner.startFirstRun`). "Once" is the account fact: every later sign-in of the account states `completedOnboarding` false. **requirements.vaultUnlocked:** false (it asks for the unlock tap itself).

| State | Type | Description |
|-------|------|-------------|
| `START` | action | Vault unlocked → LOAD_COMMUNITY; locked → UNLOCK_WALLET; this Powch holds no account (`PowchData.credentialId`) → throws |
| `UNLOCK_WALLET` | UI | UnlockPromptView with `firstRun`: "Your account is ready", one "Unlock your wallet" tap, "Not now". Shown when the account was created in the Continue-on-Powch window: the vault key (the passkey's PRF output) stays in that window, and this frame's own get() needs a tap here. Only the handed-over account's passkey may answer: the hand-back stored its credential id (`PowchData.credentialId`), and the tap (`ceremonyOptions.unlockOnTap` → `PowchData.unlockWithOptions(options)`) is bound to the account held, as every unlock is (see AuthFlowController TRY_UNLOCK). Sign-in options are prefetched on entry; UNLOCK → UNLOCK_ON_TAP (get() is the first await) → LOAD_COMMUNITY; a failure returns here with its error. |
| `LOAD_COMMUNITY` | action | The community hint (the host's `communityId`, else the community a top-level Powch URL names: one path segment of 1-7 ASCII letters or digits, either case, `deepLinkRouting.topLevelCommunityId`) looked up with Cloud's guest-allowed `get_community` (`flows/hostCommunity.js` `loadCommunity`). Never fails the walkthrough: its state is `none`, `loaded`, `unknown` (`COMMUNITY_INVALID` / `COMMUNITY_UNKNOWN`) or `failed` (`COMMUNITY_LOOKUP_FAILED`), with a console error naming the code → WELCOME (or BUY_WITH_CARD after its Retry). |
| `WELCOME` | UI | OnboardingEntryChoice: Buy with Card (FIAT), Buy with Crypto (CRYPTO), No thanks (SKIP). With the host's checked community it names that community's token. |
| `BUY_WITH_CARD` | UI | FiatStubScreen for the community state: loaded → its token, checkout (`buyActions.startCommunityTokenCheckout`, purchase_type `community_token`) in a tab opened by the click itself and sent to the validated Stripe URL; DONE after it opened. None → "No community is selected"; unknown → "not found"; failed → "could not be loaded" with Retry (RETRY_COMMUNITY). Only a loaded community can be bought. |
| `BUY_WITH_CRYPTO` | UI | CryptoStubScreen: no crypto rail; calls nothing |

Every ending resolves `{ firstRunEnded, how: 'checkout-opened' | 'skipped' | 'closed' }`, including the dialog's close. Then (`firstRun.endFirstRun`) the panel stays open on the landing tab (PORTFOLIO, or the pending claim or offer link's tab). The walkthrough never starts after a sign-in that answered a host's request: that sign-in confirms "Signed in." and closes the panel first (`flows/signedInNotice.js`).

---

## SignFlowController

**Location:** Powch's React layer, `SignFlowController` module

Handles signing of Ethereum transactions, personal messages, or typed data. Triggered by `POWCH_SIGN`, `POWCH_SIGN_TX`, `POWCH_SIGN_MESSAGE`, or `POWCH_SIGN_TYPED_DATA`.

### State Machine

**requirements.vaultUnlocked:** true. FlowRunner unlocks the vault before this flow starts; no AUTH_REQUIRED state.

```mermaid
stateDiagram-v2
    [*] --> PREPARE_DATA

    state PREPARE_DATA <<choice>>
    PREPARE_DATA --> REQUIRE_WALLET: No keys in wallet
    PREPARE_DATA --> SELECT_WALLET: Multiple keys, no address
    PREPARE_DATA --> ESTIMATE_GAS: Key resolved

    REQUIRE_WALLET --> PREPARE_DATA: After WalletConnectFlowController

    SELECT_WALLET --> ESTIMATE_GAS: SELECT
    SELECT_WALLET --> [*]: CANCEL

    ESTIMATE_GAS --> CONFIRM_MESSAGE: message
    ESTIMATE_GAS --> SHOW_CONFIRM_UI: transaction (real estimate) or typed data

    CONFIRM_MESSAGE --> EXECUTE_SIGN: APPROVE
    CONFIRM_MESSAGE --> [*]: CANCEL
    SHOW_CONFIRM_UI --> EXECUTE_SIGN: APPROVE
    SHOW_CONFIRM_UI --> [*]: CANCEL

    EXECUTE_SIGN --> [*]: resolve(signature)
```

### States

| State | Type | Description |
|-------|------|-------------|
| `PREPARE_DATA` | action | A message that is not a non-empty string is refused `MESSAGE_NOT_TEXT`; the address resolves to a chip (ChipLegality). Vault is already unlocked by FlowRunner. |
| `REQUIRE_WALLET` | action | Dispatch WalletConnectFlowController as nested flow; closed without a wallet → `WALLET_REQUIRED` |
| `SELECT_WALLET` | UI | WalletConnectView (selection only) |
| `ESTIMATE_GAS` | action | A transaction's real estimate from the service; a message or typed data makes no gas call |
| `CONFIRM_MESSAGE` | UI | SignMessageView: the requesting origin (browser-stamped), the full message as signed (`core/messageSignDisplay.js`: hidden characters as `⟦U+XXXX⟧`, warnings), the signing wallet; Cancel / Sign message |
| `SHOW_CONFIRM_UI` | UI | PowchTransactionFlow (transaction or typed data) |
| `EXECUTE_SIGN` | action | **PowchData.signTransaction(cardId, txData, makeRequest)** / **signMessage** / **signTypedData**; resolve(result) |

### Nested Flows

SignFlowController can dispatch WalletConnectFlowController when the user has no wallet keys. Auth is handled by FlowRunner pre-flight (vault unlock before the flow starts).

### Options

| Option | Type | Description |
|--------|------|-------------|
| `type` | string | 'transaction' \| 'message' \| 'typedData' |
| `tx` | object | Transaction object (for type='transaction') |
| `message` | string | Message to sign (for type='message') |
| `domain`, `types`, `value` | object | EIP-712 typed data (for type='typedData') |
| `address` | string | Specific address to sign with |
| `origin` | string | Requesting site origin |

---

## WalletConnectFlowController

**Location:** Powch's React layer, `WalletConnectFlowController` module

Handles wallet selection, import, generation, and optional message signing. Triggered by `POWCH_CONNECT_WALLET` or as a sub-flow from SignFlowController.

### State Machine

**requirements.vaultUnlocked:** true. FlowRunner unlocks the vault before this flow starts; no ACQUIRE_PRF state. LOAD_FROM_POWCH goes directly to SHOW_UI (vault already unlocked).

```mermaid
stateDiagram-v2
    [*] --> SHOW_UI

    SHOW_UI --> HANDLE_EXISTING_SELECTION: SELECT_EXISTING
    SHOW_UI --> HANDLE_DISPATCH_IMPORT: DISPATCH_IMPORT
    SHOW_UI --> HANDLE_GENERATE: GENERATE_WALLET
    SHOW_UI --> SHOW_UI: LOAD_FROM_POWCH
    SHOW_UI --> PROCESS_CONFIRMATION: CONFIRM
    SHOW_UI --> [*]: CANCEL

    HANDLE_EXISTING_SELECTION --> SHOW_UI
    HANDLE_DISPATCH_IMPORT --> SHOW_UI
    HANDLE_GENERATE --> SHOW_UI

    PROCESS_CONFIRMATION --> [*]: resolve(result)
```

### States

| State | Type | Description |
|-------|------|-------------|
| `SHOW_UI` | UI | WalletConnectView - wallet selection/import UI |
| `HANDLE_EXISTING_SELECTION` | action | Set selected address from existing wallet |
| `HANDLE_DISPATCH_IMPORT` | action | Dispatch ImportFlowController as sub-flow; on resolve return to SHOW_UI |
| `HANDLE_GENERATE` | action | Generate new random wallet |
| `PROCESS_CONFIRMATION` | action | Sign message if needed; a new key → VAULT_SAVE_PROMPT (vault-save tap step), else resolve |

### Events

| Event | Source | Effect |
|-------|--------|--------|
| `SELECT_EXISTING` | WalletConnectView | → HANDLE_EXISTING_SELECTION |
| `DISPATCH_IMPORT` | WalletConnectView (Import from backup) | → HANDLE_DISPATCH_IMPORT (sub-flow to ImportFlowController) |
| `GENERATE_WALLET` | WalletConnectView | → HANDLE_GENERATE |
| `LOAD_FROM_POWCH` | WalletConnectView | → SHOW_UI (vault already unlocked by Runner) |
| `CONFIRM` | WalletConnectView | → PROCESS_CONFIRMATION |
| `CANCEL` | WalletConnectView | Reject request |

### Key Persistence

When a new key is imported or generated, the flow creates a CRYPTO_WALLET card and saves it from the vault-save tap step (vaultSaveStep.js: **PowchData.saveCards(cards, options)**, get() as the tap's first await). See [data-security-architecture.md](./data-security-architecture.md) for the single-entry-point and vaultOps pattern.

### Props (WalletConnectFlowProps)

**Strict enforcement:** FlowRunner requires Props instances from factories only. Use factories:

- `addWallet()` — View event (hamburger "New Wallet", Cards plus)
- `connect(opts)` — Host POWCH_CONNECT_WALLET; always purpose 'connect', `signatureMessage` null (a host that sends one is refused `HOST_FIELD_REFUSED` naming `POWCH_SIGN_MESSAGE`); only Powch-composed text reaches `sign()`
- `sign(opts)` — SignFlow sub-flow (REQUIRE_WALLET)
- `selectOnly(opts)` — SignFlow when wallets exist

| Field | Type | Description |
|-------|------|-------------|
| `purpose` | string | 'add_wallet' \| 'sign' \| 'connect' |
| `signatureMessage` | string | Optional message to sign on connect |
| `startMode` | string | Initial mode ('import' \| 'create' \| null) |
| `instruction` | string | Display instruction text |
| `isRequirement` | boolean | True when called as sub-flow |

---

## ImportFlowController

**Location:** Powch's React layer, `ImportFlowController` module

Handles importing an existing private key. Used as a **standalone flow** (e.g. from hamburger) or as a **sub-flow** when the user selects "Import from backup" in WalletConnectView.

### Props (ImportFlowProps)

Factories: `standard()`, `fromKey({ privateKey, label })`; host uses `ImportFlowProps.from(payload)`.

### Key Operations

Import flow creates CRYPTO_WALLET cards and persists them in one write from the vault-save tap step. No addKey/commit; see [data-security-architecture.md](./data-security-architecture.md).

---

## PrintWalletFlowController

**Location:** Powch's React layer, `PrintWalletFlowController` module

"Print my wallet": the wallet sheet (the 24 words and the master private key as hex) in mode `review`, behind a passkey tap (**PowchData.printWalletSheet(options)**, get() first). Entry points: Portfolio, the menu, and Wallet Manager's Security tab (`openPrintWallet()`). Stores nothing on the server.

**Props (PrintWalletFlowProps):** Use `PrintWalletFlowProps.standard()`; no host invocation.

### State Machine

The one state comes from `flows/printWalletStep.js`, shared with AuthFlow's mandatory step:

- `START` (action): `PRINT_WALLET` at the top level; `PRINT_WALLET_AT_TOP_LEVEL` in a frame under a cross-origin host
- `PRINT_WALLET` (UI, PrintWalletView): events REVEAL (the tap; vault-write options prefetched on entry), MARK_PRINTED { confirmed }, CONTINUE (refused until "I have printed or written it down" is ticked; resolves), CANCEL (rejects)
- `PRINT_WALLET_AT_TOP_LEVEL` (UI, ContinueOnPowchView purpose review): CONTINUE_ON_POWCH opens the top-level Powch window with `powch_sheet=review`; TOP_LEVEL_CREATED stores the window's session and resolves; BACK rejects

---

## PaymentFlowController

**Location:** Powch's React layer, `PaymentFlowController` module

Handles payment flows. Currently stubbed for future implementation.

---

## Flow Lifecycle

### Starting a Flow

PowchAppProvider starts flows via **FlowRunner.runFlow(FlowClass, options, deps)**. FlowRunner shows the pre-flight sign-in tap step if the flow has `requirements.vaultUnlocked` and the vault is locked, then builds context and starts the flow. Flows call **PowchData.unlockWithOptions(options)**, **PowchData.createPasskeyBlobWithCachedOptions()**, **PowchData.saveCards(cards, options)**, **PowchData.signTransaction(cardId, ...)** etc. directly. See [architecture.md](./architecture.md).

### Completing a Flow

Flows complete by calling `completeRequestInternal(result)`:

```javascript
// In FINISH state
async execute() {
  if (this.state === 'FINISH') {
    const result = {
      email: this.data.email,
      wallet: PowchData._vault?.toJSON?.() ?? null,  // or result from login
      credentialId: PowchData.credentialId,
    };
    await this.context.completeRequestInternal(result);
  }
}
```

`completeRequestInternal` delegates to `PowchData.completeAuth(result)` which sets credentialId, updates appState, and clears flowData.

---

## Detailed Documentation

For implementing new flows, see [implementing-flows.md](./implementing-flows.md). For current architecture and ceremony detail, see [architecture.md](./architecture.md). For granular state-by-state documentation, see:
- [detailed/powch-flow-sign.md](./detailed/powch-flow-sign.md)
- [detailed/powch-flow-wallet-connect.md](./detailed/powch-flow-wallet-connect.md)
- [detailed/powch-flow-payment.md](./detailed/powch-flow-payment.md)
