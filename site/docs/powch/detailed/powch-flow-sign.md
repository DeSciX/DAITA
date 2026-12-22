# Design: SIGN Flow (Transactions & Messages)

## 1. Overview

The SIGN flow handles the secure signing of Ethereum transactions, personal messages, or typed data. Implemented by **SignFlowController**; started on `POWCH_SIGN`, `POWCH_SIGN_TX`, `POWCH_SIGN_MESSAGE`, or `POWCH_SIGN_TYPED_DATA` with options including `type`, `tx` / `message` / `domain`+`types`+`value`, and `address`. **requirements.vaultUnlocked:** true — FlowRunner shows the sign-in tap step (UnlockPromptView) before starting this flow if the vault is locked (and credential exists). There is no AUTH_REQUIRED state; PREPARE_DATA assumes the vault is already unlocked.

The controller uses **PowchData.resolveAddress(address)** to get cardId and keyIndex, and **PowchData.signTransaction** / **signMessage** / **signTypedData** (with makeApiRequest from context) for signing.

## 2. State Machine (As-Built)

States and transitions match `SignFlowController` in Powch's React layer.

```mermaid
stateDiagram-v2
    [*] --> PREPARE_DATA

    state PREPARE_DATA <<choice>>
    PREPARE_DATA --> REQUIRE_WALLET: No keys in wallet
    PREPARE_DATA --> SELECT_WALLET: Multiple keys and no address chosen
    PREPARE_DATA --> ESTIMATE_GAS: Key resolved

    REQUIRE_WALLET --> PREPARE_DATA: dispatchFlow WalletConnectFlowController then retry

    SELECT_WALLET --> ESTIMATE_GAS: SELECT
    SELECT_WALLET --> [*]: CANCEL (reject)

    ESTIMATE_GAS --> CONFIRM_MESSAGE: message
    ESTIMATE_GAS --> SHOW_CONFIRM_UI: transaction or typed data

    CONFIRM_MESSAGE --> EXECUTE_SIGN: APPROVE
    CONFIRM_MESSAGE --> [*]: CANCEL (reject)
    SHOW_CONFIRM_UI --> EXECUTE_SIGN: APPROVE
    SHOW_CONFIRM_UI --> [*]: CANCEL (reject)

    EXECUTE_SIGN --> [*]: resolve(signature)
```

| State | Type | View / Action |
| :--- | :--- | :--- |
| `PREPARE_DATA` | action | Vault is already unlocked (FlowRunner pre-flight). **PowchData.resolveAddress(address)** → cardId, keyIndex; require wallet when no cards; multiple keys and no address → SELECT_WALLET; else → SHOW_CONFIRM_UI |
| `REQUIRE_WALLET` | action | `context.dispatchFlow(WalletConnectFlowController, …)` ("Import a wallet to sign this message/transaction"); on success set ctrl.data.address → PREPARE_DATA; closed or no wallet → reject `WALLET_REQUIRED` |
| `ESTIMATE_GAS` | action | Transaction: the service's real estimate; message and typed data: no gas call |
| `CONFIRM_MESSAGE` | UI | SignMessageView: requesting origin (the browser-stamped `event.origin`, never a host-supplied name), the full message exactly as signed (`core/messageSignDisplay.js`: invisible and bidi characters as `⟦U+XXXX⟧`; warnings for hex data (also hex a message starts with), a 32-byte hash, transaction-shaped JSON at any depth), its length, the signing wallet; Cancel / Sign message, which stays disabled for 700 ms after anything displayed changes and, when a warning is shown, until the user ticks the acknowledgement; APPROVE → EXECUTE_SIGN |
| `SELECT_WALLET` | UI | PowchTransactionFlow (mode: 'select'); SELECT(address, keyIndex) → SHOW_CONFIRM_UI; CANCEL → reject |
| `SHOW_CONFIRM_UI` | UI | PowchTransactionFlow, for a transaction or typed data (address, keyIndex, txData, amount, recipient, gasEstimate; it only signs, never submits); APPROVE → EXECUTE_SIGN; CANCEL → reject |
| `EXECUTE_SIGN` | action | **PowchData.signTransaction(cardId, txData, makeRequest)** / **signMessage** / **signTypedData**; resolve(result) |

## 3. Events & Transitions

| Event | Source | Next State / Effect |
| :--- | :--- | :--- |
| (flow start) | Machine | `PREPARE_DATA` (vault already unlocked by FlowRunner) |
| (internal) | PREPARE_DATA | `REQUIRE_WALLET` \| `SELECT_WALLET` \| `SHOW_CONFIRM_UI` |
| (internal) | REQUIRE_WALLET | `PREPARE_DATA` after successful WalletConnectFlowController (ctrl.data.address set) |
| `SELECT` | PowchTransactionFlow (select mode) | `SHOW_CONFIRM_UI` (address, keyIndex in data) |
| `APPROVE` | PowchTransactionFlow (confirm) | `EXECUTE_SIGN` |
| `CANCEL` | PowchTransactionFlow | reject |

**One sign at a time.** `SignFlowController.exclusiveDialog`: `flowDialog.admit` refuses a sign request while any flow is open and not hidden, and any start while a sign is open and not hidden, with `FLOW_STILL_RUNNING` at once; the open flow is shown again. Every host request reaches the flow runner: the provider queues app events (`core/appEventQueue.js`) instead of keeping one.

A host's `POWCH_OPEN` never hides or replaces a sign screen that is showing: it is refused `SIGN_SCREEN_SHOWING` (`flowDialog.admitHostOpen`). After a Cancel (the button or closing the dialog), a new sign request from the same origin is refused `SIGN_COOLDOWN` for 3 s, decided in `flowDialog.admit` through `SignFlowController.refuseStart`, so a refused request never occupies the dialog or disturbs an open one (`flows/signCancelCooldown.js`). The button's 700 ms timer runs from the view's effect (StrictMode-safe). A bare 64-hex message is warned about as a possible login code or a hash of something else.

**Refused before any screen:** a message above 64 kB (`MESSAGE_TOO_LARGE`, never truncated) and an EIP-4361-shaped sign-in message (any chain, any line) whose domain is not the requesting host, compared case-insensitively (`SIGN_IN_DOMAIN_MISMATCH`), both in `messageOf`.

**No sign without a screen:** the host command `POWCH_SIGN_WITH_SESSION` is removed; a host that sends it receives `HOST_COMMAND_REMOVED` naming `POWCH_SIGN_MESSAGE`.

**Codes a host receives:** `USER_CANCELLED` (Cancel on a confirm), `WALLET_REQUIRED` (no wallet, none added), `MESSAGE_NOT_TEXT` (a message that is not a non-empty string), `MESSAGE_TOO_LARGE`, `SIGN_IN_DOMAIN_MISMATCH`, `SIGN_COOLDOWN`, `FLOW_STILL_RUNNING` (another flow is open), `SIGN_SCREEN_SHOWING` (POWCH_OPEN while a sign is on screen), `HOST_COMMAND_REMOVED`.

## 4. Background Actions (Non-Visual)

*   **Resolve key**: **PowchData.resolveAddress(address)** yields `{ walletId: cardId, keyIndex }` (or null). When no cards exist, flow requires wallet (REQUIRE_WALLET). Signing uses the cached `_prfKey` when vault is unlocked.
*   **Signing**: **PowchData.signTransaction(cardId, txData, makeRequest)**, **signMessage**, **signTypedData** perform signing via PowchData.
