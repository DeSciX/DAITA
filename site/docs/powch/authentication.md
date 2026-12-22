---
title: Authentication
description: Identity system, authentication flows, and session management
---

# Authentication Architecture

DeSciX uses **Powch** (zero-knowledge passkey wallet) as the sole authentication and wallet system for web users. Powch provides biometric-gated passkey authentication with a zero-knowledge architecture where the backend never sees the user's PRF output, CloudKey, or private keys.

## Core Principles

1. **Passkey = Identity**: A single passkey is 1:1 with a user account. The user ID is the WebAuthn `credentialId` (stable string; no prefix, no hash). The passkey ceremony atomically creates the user record and DeSciX session at the moment of passkey allocation.
2. **CloudKey is the Master Wallet (Deterministic)**: CloudKey IS the master crypto wallet private key. It is **deterministically derived** from the PRF output via a domain-separated KDF (e.g. `HKDF-SHA256(prfOutput, credentialId, "DeSciX-CloudKey-v1")`). The PRF uses a **system-wide salt** (`powch-prf-v1`) across Powch for consistency. This design enables stateless recovery: the CloudKey can be re-derived on any device with the passkey and keychain sync (iCloud, Google), without relying on largeBlob storage. The passkey's largeBlob is no longer required for CloudKey storage.
   - **One touch to crypto:** Registration derives and signs the wallet locally; after the ToS, `register_powch_wallet_address` stores it with its EIP-191 proof and `descix_accept_tos` upgrades to CONNECTED. See [prf-derived-master-wallet.md](./detailed/prf-derived-master-wallet.md).
3. **Backend is Blind to Key Derivation**: The DeSciX backend has no knowledge of the PRF output, CloudKey derivation, or passkey internals. It holds the passkey's public key (`USERS.passkey`), against which it verifies every sign-in signature, and the user document keyed by credentialId.
4. **Email is a REQUIRED, Verified KYC Attribute (the passkey remains the identity join key)**: The passkey is 1:1 with the account and IS the identity join key; a verified email is collected and verified after passkey creation but is REQUIRED to reach CONNECTED. Per **CEO-D-2026-07-07-EMAIL-REQUIRED-KYC** (reverses Q-FO-5): DeSciX is a legal contractual DAO with KYC obligations — a verified email is a condition of service, and email-less accounts cannot reach CONNECTED. Consent to SHARE the email with a host remains explicit, but possessing a verified email is mandatory.
5. **Cloud Vault is Opaque**: The backend stores an encrypted cloudVault blob keyed by the user ID (credentialId). It cannot read or interpret the contents.

## Login Status Progression

```
GUEST → NOT_AUTHENTICATED → CONNECTED   (terminal; entitlements acquired post-connect)
```

| Status | Trigger | What Exists | Capabilities |
|--------|---------|-------------|--------------|
| **GUEST** | Page load | Nothing | Browse featured communities (read-only) |
| **NOT_AUTHENTICATED** | Any passkey ceremony (register or login) | User record keyed by credentialId, optional wallet, DeSciX session. No email, no TOS. | **Low trust session**: Can call `descix_accept_tos`, `powch_send_verification_code`, `powch_vault_put`, `powch_vault_get`. Cannot use platform features until TOS + email. |
| **AUTHENTICATED** | `descix_accept_tos` (without wallet) | Email verified + TOS accepted, no wallet | Can browse communities, view apps. |
| **CONNECTED** | `descix_accept_tos` (with wallet already on record) | Email + TOS + wallet all present | Terminal account state. Full platform access. Zero entitlement is a valid resting state; feature access is an entitlement query (`verify_community_membership` / `verify_subscription` / on-chain `balanceOf`), NOT a login state. |

For passkey users, `NOT_AUTHENTICATED` -> `CONNECTED` happens in a single step because the wallet is registered during `powch_register_finish` and email + TOS are recorded together by `descix_accept_tos`.

Status transitions are one-way upgrades to prevent accidental downgrades from non-auth API responses.

## Identity Model

### Passkey-as-Identity: User ID = credentialId

For Powch (passkey) users, the **user ID is the WebAuthn `credentialId`** (stable string; no prefix, no hash). Sanitized only for Firestore document ID rules (e.g. replace `/` and `+`). This ID:
- Is the Firestore document ID in `UserCache/{userId}` (where userId = sanitized credentialId)
- Is the vault storage key in `PowchVaults/{userId}`
- Is the session key in `UserCache/{userId}/Sessions/{access_token}`

**User document creation** happens at the **moment of passkey allocation** on the backend. User document existence with `User.id === credentialId` (sanitized) is synonymous with Powch passkey allocation. Keychain sync (iCloud, Google) provides SSO across devices.

The **credentialId is determined by the authenticator** (e.g. Secure Enclave) at passkey allocation—the single WebAuthn registration ceremony. It is not chosen by the server or by `powch_register_begin`; it is returned in the attestation response after the user completes the biometric step. CloudKey is derived from PRF output and credentialId via a domain-separated KDF; the master wallet is derived from CloudKey.

Email is NOT the primary ID; it is a required verified attribute, and one email belongs to one account:

- `powch_send_verification_code` / `powch_verify_code` need the caller's session; the `EmailVerifications` record stores the requesting uid, and only that uid can verify it (`EMAIL_VERIFICATION_NOT_YOURS`) or attach the email.
- `descix_accept_tos` calls `assertEmailVerifiedFor(uid, email)` (record requested by this uid, verified, not past `expires_at`; a record with no uid field is refused as `EMAIL_VERIFICATION_UNBOUND`) and `User.assertEmailFreeFor(uid, email)` (`EMAIL_ALREADY_REGISTERED` when another passkey account holds the email; `EMAIL_ALREADY_REGISTERED_LEGACY` when the only holder is a pre-passkey account whose USERS doc id is the email). Each refusal is a 403 with that `error_code`; the Powch client shows each reason as its own message on the email step.
- `User.commitTosAndConnect` writes the `email_<hash>` ProviderIndex row, so `User.findByEmail` finds Powch accounts.

### Low Trust Session

After any successful biometric verification (register or login), the backend issues a session for that user ID. Until the user accepts TOS (and optionally verifies email), status is **NOT_AUTHENTICATED**. Allowed commands for this low-trust session:
- `descix_accept_tos`, `powch_send_verification_code`, `powch_verify_code`, `powch_vault_put`, `powch_vault_get`

All other platform features (communities, purchases, etc.) are gated until TOS (and wallet if required) are complete.

### Provider Links

A linked provider (GitHub) attaches to an account through the `provider_links` Map in the User model; linking is not a sign-in. Powch users have user ID = credentialId (sanitized).

```mermaid
flowchart LR
    subgraph Providers[Auth Providers]
        PowchAuth["Powch Passkey"]
        GitHub["GitHub (linked provider)"]
    end

    subgraph Identity[DeSciX Identity]
        Primary["Primary ID: credentialId or descix_{uuid}"]
        ProvLinks["Provider Links Map"]
    end

    subgraph Session[Session Management]
        Sess["UserSession (Unified)"]
    end

    PowchAuth -->|"registration creates; sign-in loads, never creates"| Primary
    GitHub -->|Links to| Primary

    Primary --> ProvLinks
    Primary --> Sess
```

## Authentication Entry Points

| Entry Point | Command(s) | Params | Who Uses It | Session Created By |
|-------------|-----------|--------|-------------|-------------------|
| **Powch Passkey (register)** | `powch_register_finish` | `attestation` | PWA new users | `createUserSession()` in the Powch microservice, after the registration verifies |
| **Powch Passkey (login)** | `powch_login_finish` | `assertion` | PWA returning users | `createUserSession()` in the Powch microservice, after the assertion signature verifies |
| **Email + TOS** | `descix_accept_tos` | `email, verified_email, tos_version, tos_accepted` | PWA (after passkey) | Creates new session with updated status |
| **API Signature** | `authenticate_by_signature` | `signature` | MCP/CLI/PWA auto-reconnect | `createUserSession()` in authHandlers |
| **Device Code** | `device_complete` | device/user codes | CLI pairing | `createUserSession()` in deviceAuthHandlers |

### Passkey verification

Every Powch session rests on a verified passkey ceremony (`@simplewebauthn/server`).

- **Registration** (`PowchAuth.finishRegistration`): the challenge must be a live, unused `registration` challenge; the response must verify for the request's origin and rpID with user verification; the passkey must report PRF. The credential's public key (COSE, base64url), counter, transports and rpID are then stored as `USERS.passkey` by the User model (`User.createForPasskey`, `@descix/platform-api`; fields `PASSKEY_FIELDS`), in the same Firestore `create()` that creates the account. An existing account for that credential id is refused (`CREDENTIAL_ALREADY_REGISTERED`, 409) and nothing is written.
- **Sign-in** (`PowchAuth.finishLogin`): the challenge must be a live, unused, base64url `login` challenge (`powch_login_begin` or `powch_write_wallet_begin`); the storage adapter's `takeChallenge` reads and deletes it in one Firestore transaction, so one assertion completes at most one ceremony. The stored passkey is loaded by the assertion's credential id (`User.passkeyOf`) and the assertion is verified against its public key: signature, origin, the rpID the passkey was registered for, user verification and counter. A sign-in never creates an account.
- **Refusals** are `PasskeyRefusalError` with a code from `PASSKEY_REFUSAL`, answered `{ status: 'ERROR', code, message }` with a 400, 403 or 409 (never 401, which the shell reads as an expired session). No refusal issues a session or writes an account.

| Code | Status | Meaning |
|------|--------|---------|
| `CHALLENGE_INVALID` | 400 | The challenge was never issued, expired, already used, or is for the other ceremony |
| `CREDENTIAL_UNKNOWN` | 403 | No account was registered with this passkey. The client shows the refusal and never signals the passkey provider (no `signalUnknownCredential` / `signalAllAcceptedCredentials`): a wrong or empty database would otherwise tell every returning user's authenticator to hide or delete the one passkey that derives their wallet |
| `CREDENTIAL_KEY_NOT_ON_FILE` | 403 | The account was registered before public keys were stored; its signature cannot be checked, so it cannot sign in until the operator upgrade below (`refuseCredentialWithoutKey`). Every account the earlier registration created is in this state: it wrote no public key. The message tells the holder a new account will NOT reach this account's wallet. Not signalled to the provider: the passkey still derives its master wallet key |
| `ASSERTION_INVALID` | 403 | The assertion did not verify (signature, origin, rpID, user verification, counter, id) |
| `RP_MISMATCH` | 403 | The passkey was registered for another rpID than this request's |
| `REGISTRATION_INVALID` | 400 | The registration response did not verify |
| `CREDENTIAL_ALREADY_REGISTERED` | 409 | An account already exists for this credential id |

### Operator upgrade of a key-less account

A key-less account keeps its passkey: its master wallet key and its vault key are derived from that passkey's PRF output and credential id (`deriveCloudKeyFromPRF` in the client's vault operations), so a new passkey could never reach them. The platform operator gives such an account its public key in-process, through one owner, the passkey-rekey module. Only two local operator tools reach it (no command, route or tool exposes it): a terminal script and the operator admin app's passkey-upgrade tab. The upgrade is operator-only; it is not available to app developers or account holders on their own.

- **Allowlist.** The operator names an email allowlist, which is required and fails closed. An account is judged by its `verified_email` only; one without a verified email, or whose verified email the allowlist does not name, is refused (`REKEY_NOT_ALLOWLISTED`) at the start and again at the write. The rule is the platform's operator email rule (`@descix/platform-api/operator`).
- **Checks before anything is written.** The upgrade refuses a malformed credential id, a missing account, an account the allowlist does not name, an account that is not the Powch passkey account of that credential (for example a Discord or Google account), and an account that already holds a key. Dry runs make the same checks and write nothing.
- **Account holder's part.** The holder signs two fresh single-use challenges (valid 10 minutes) in his own browser, at his keyboard, in one supervised sitting. From the two assertions the one ES256 public key both signatures share is recovered and both are verified against it with the same check sign-in uses. A non-ES256 passkey is refused, naming the algorithm.
- **Write and receipt.** The operator confirms the account id; the account is re-checked and the key is written in one transaction that re-runs the checks. The stored record is stamped `source: recovered` (a registration stores `registered`). A receipt naming the exact record is kept and is never deleted. The tool then re-reads the account and reports one final state: written, not written, or unverified.
- **Rollback.** A rollback removes exactly the recorded key, refuses an account that no longer exists, a key the account does not hold, and a key whose record is not `source: recovered`, and then re-reads the account and reports the final state.

Recovery authenticates nothing by itself: two assertions signed with any key that name the account recover that key. The assertions are taken only from the account holder's own browser, and afterwards his own sign-in must open the vault and show the wallet address on file. Before any read and again before each confirmation, the tool prints the GCP project, the Firestore database and the config secret name, and refuses a database other than the one measured from the booted environment's config.

The exact commands, error codes and exit codes are in the internal operator page, which is not published.

### Known limits

- **Account-existence oracle.** Sign-in answers differ for an unregistered credential id (`CREDENTIAL_UNKNOWN`), a key-less account (`CREDENTIAL_KEY_NOT_ON_FILE`) and a wrong signature (`ASSERTION_INVALID`), so anyone holding a fresh challenge can learn whether an account exists for a credential id. Credential ids are not secret (an account id is the `owner_id` of its apps).
- **No upgrade for a non-ES256 key-less account.** A public key can be recovered only from an ES256 (ECDSA P-256) signature; a key-less account whose passkey signs with another algorithm (EdDSA, RS256) has no upgrade path, and the upgrade refuses it naming the algorithm.

### Removed Commands

The following "double hop" commands have been removed. Session creation is now atomic within the ceremony finish commands:
- `descix_create_from_powch` (absorbed into `powch_register_finish`)
- `descix_login_with_powch` (absorbed into `powch_login_finish`)
- `descix_link_passkey`
- All `passkey_*` legacy commands (`passkey_reg_begin`, `passkey_reg_finish`, `passkey_reg_begin_new`, `passkey_reg_finish_new`, `passkey_login_begin`, `passkey_login_finish`, `passkey_link_begin`, `passkey_link_finish`)

Cloud's sign-ins outside Powch are removed; each answers 410 `COMMAND_REMOVED` naming Powch sign-in and `descix login`: `auth_google`, `get_google_config`, `auth_discord`, `get_discord_config`, `register_native_user`, `register_email_tos`, `login_wallet_session`. Web users sign in only with a Powch passkey; the CLI and MCP use the device flow (`device_complete`) and `authenticate_by_signature`.

## Powch as "Software Ledger"

Powch functions like a hardware wallet (Ledger) for web applications:

| Hardware Ledger | Powch (Software Ledger) |
|-----------------|-------------------------|
| Physical device holds keys | Device keychain holds passkey; CloudKey derived from PRF at biometric ceremony |
| Button press approves | Biometric (Face ID/Touch ID) approves |
| USB/Bluetooth connection | Modal UI connection |
| App requests signature | Publisher requests data/signature |
| User confirms on device | User approves in Powch modal |

**Key insight**: The publisher's code NEVER touches private keys. The DeSciX backend NEVER sees the PRF output, CloudKey, or wallet private key. Powch handles all sensitive operations behind the biometric gate.

### Data Boundary

| Data | Where It Lives | Backend Knows? |
|------|---------------|----------------|
| CloudKey (= master wallet PK) | Derived deterministically from PRF via KDF (no storage; re-derived on each biometric ceremony) | No |
| PRF output | Authenticator → client memory only (system-wide salt `powch-prf-v1`; 32 bytes) | No |
| PRF-derived encryption key | Client memory only (during session) | No |
| Encrypted cloudVault | `PowchVaults/{userId}` in Firestore (userId = credentialId) | Stores opaque blob only |
| User ID (= credentialId sanitized) | `UserCache/{userId}` in Firestore | Yes (the user record) |
| Verified email | Added to User doc after verification | Yes (after user consents) |
| Wallet address | Added to User doc at registration (`powch_register_finish`) | Yes (public address only) |

### Cryptographic Model (Deterministic CloudKey)

- **PRF Salt**: System-wide `powch-prf-v1` (used by the WebAuthn PRF extension). Consistent across all Powch operations for predictable derivation and cross-device sync.
- **CloudKey Derivation**: `CloudKey = HKDF-SHA256(prfOutput, credentialId, "DeSciX-CloudKey-v1")`. The PRF output is unique per passkey; credentialId binds the key to the user. No largeBlob storage required.
- **Tier-1/Vault Keys**: Additional keys derived from PRF output via HKDF with domain-specific info strings (e.g. `powch-wallet-v1`).

### Recovery & Device Loss Mitigation

Users without keychain sync (e.g. hardware keys, device-bound passkeys) risk orphaning their identity and wallet if the device is lost.

- **Keychain Sync Detection (Future)**: Future versions anticipate detecting non-synced authenticators in the Powch UX and warning users that their passkey may not recover on a new device. This enables users to add a backup passkey or use a synced provider (iCloud, Google) before it's too late.
- **Wallet sheet (mandatory)**: right after the passkey is created and before the email step, AuthFlow shows the wallet sheet: the 24 words (`cloudKeyToMnemonic`, Powch's encoding: not a standard wallet seed) and the master private key as hex, which any EVM wallet imports to reach the master address's funds (funds-only recovery: the account, vault and credits stay with the lost passkey). Continue needs "I have printed or written it down" and stores `recovery_confirmed_at` on the account (`powch_confirm_recovery`, owned by the User model). A sign-in whose `powch_login_finish` reports `recovery_confirmed_at: null` (the window was closed at the step, or the account predates it) demands the sheet before continuing. "Print my wallet" (Portfolio, the menu, Wallet Manager) shows it again behind a passkey tap. The server never sees the sheet; there is no Copy button. The sheet is never rendered in a frame under a host page: in the Powch panel on a site, the demand and "Print my wallet" open the top-level Powch window on it (`powch_sheet=demand|review`, the round trip New account uses), where one sign-in tap shows it, and that window hands its session back to the panel. The request names the account the panel holds (`powch_account`, a credential id checked for form on read), and only that passkey may answer the window's sign-in (compared before `powch_login_finish`); another is refused `PASSKEY_NOT_THIS_ACCOUNT`, nothing is signed in in the window, the panel is told why, and the window offers to close. Powch loaded at the top level binds its own sheet sign-in to the account it holds.

## New User Registration Flow

Registration uses **one** biometric ceremony. The credentialId and PRF result both come from that single WebAuthn create step. `powch_register_finish` is a server-only handler that verifies the attestation and creates the user; it does not trigger a second biometric ceremony.

```mermaid
sequenceDiagram
    participant User
    participant Powch as Powch_Client
    participant Cloud as DeSciX Cloud
    participant PowchSvc as Powch_Microservice

    User->>Powch: "New User" selected

    Note over Powch: REGISTER_PASSKEY
    Powch->>Cloud: powch_register_begin
    Cloud->>PowchSvc: WebAuthn options
    PowchSvc-->>Cloud: registration options
    Cloud-->>Powch: options

    Note over User,Powch: Single biometric ceremony (credentialId + PRF from authenticator)
    Powch->>User: Biometric ceremony (OS)
    User-->>Powch: attestation + PRF
    Note over Powch: credentialId from attestation; derive CloudKey = KDF(prfOutput, credentialId)
    Note over Powch: Derive wallet from CloudKey; sign message
    Note over Powch: Sign message with wallet PK

    Powch->>Cloud: powch_register_finish(attestation)
    Note over Cloud: Server-only - no second ceremony
    Cloud->>PowchSvc: verify attestation (zero-knowledge)
    PowchSvc-->>Cloud: verified + credentialId
    Note over Cloud: userId = credentialId (sanitized)
    Note over Cloud: Create User by userId (no wallet)
    Note over Cloud: createUserSession()
    Cloud-->>Powch: sessionInfo (NOT_AUTHENTICATED)

    Note over Powch: Store sessionInfo on AppData (no largeBlob write)

    Note over Powch: COLLECT_EMAIL with TOS checkbox
    Powch->>Cloud: powch_send_verification_code
    Cloud-->>User: Email with code
    User->>Powch: Enter code + check TOS box
    Powch->>Cloud: powch_verify_code
    Cloud-->>Powch: verified

    Powch->>Cloud: descix_accept_tos(email, tos_accepted, version)
    Note over Cloud: Record email + TOS on user
    Cloud-->>Powch: sessionInfo (CONNECTED)

    Note over Powch: Build MASTER_ID card
    Powch->>Cloud: powch_vault_put(cloudVault, revision: none)
    Cloud->>PowchSvc: store vault by userId (credentialId)

    Note over Powch: FINISH
    Powch-->>User: LOGIN_SUCCESS (CONNECTED)
```

## Returning User Login Flow

```mermaid
sequenceDiagram
    participant User
    participant PWA as PWA Shell
    participant Powch as Powch Client
    participant Cloud as DeSciX Cloud
    participant PowchSvc as Powch Microservice

    User->>PWA: Click "Sign In"
    PWA->>Powch: powch.request(require)

    Powch->>Cloud: powch_login_begin
    Cloud->>PowchSvc: auth options
    PowchSvc-->>Cloud: options
    Cloud-->>Powch: options

    Powch->>User: Biometric ceremony (OS)
    User-->>Powch: assertion + PRF

    Note over Powch: Derive CloudKey = KDF(prfOutput, credentialId)
    Powch->>Cloud: powch_login_finish(assertion)
    Cloud->>PowchSvc: verify assertion (zero-knowledge)
    PowchSvc-->>Cloud: verified + credentialId
    Note over Cloud: userId = credentialId (sanitized), get-or-create User
    Note over Cloud: createUserSession()
    Cloud-->>Powch: sessionInfo + token

    Powch->>Cloud: powch_vault_get (auth via DeSciX session)
    Cloud->>PowchSvc: fetch vault by userId (credentialId)
    PowchSvc-->>Cloud: encrypted cloudVault
    Cloud-->>Powch: cloudVault
    Note over Powch: Decrypt with derived CloudKey

    Powch-->>PWA: result with sessionInfo
    PWA->>PWA: completeOnboarding(sessionInfo)
    Note over PWA: LOGIN_SUCCESS
```

## WebAuthn by Browser Engine

Every `navigator.credentials` call (`create()` for a new account, `get()` for sign-in) runs in Powch's own document at `powch.<env>.descix.net`, never in a host shell or an app. That document is either the top window or the cross-origin sidebar frame of a host shell (depth 1). What the browser allows there depends on the engine:

| Engine | `get()` in the sidebar frame | `create()` in the sidebar frame | Powch as the top window |
|---|---|---|---|
| Chromium (Chrome, Edge, Android) | allowed: the frame is granted `publickey-credentials-get` | allowed: the frame is granted `publickey-credentials-create`, with a user activation | allowed |
| WebKit (Safari, and every browser on iOS and iPadOS) | allowed since WebKit 248192@main | **refused** | allowed |

- **WebKit refuses `create()` in any document that is not same-origin with all its ancestors**, before any permissions policy is read: WebCore `AuthenticatorCoordinator.cpp:171-172` rejects with `NotAllowedError` "The origin of the document is not the same as its ancestors." WebKit's permissions-policy parser has no `publickey-credentials-create` token, so no `allow` attribute on the host's iframe can grant it.
- **Consequence:** on iOS and iPadOS a new account can be created only when Powch is the top window (a tab or a popup at `powch.<env>.descix.net`). A host shell cannot create the passkey for Powch, because the rpID is the Powch host. Sign-in and every other Powch flow work inside the sidebar frame on both engines.
- **Measured** 2026-10-22 on an iPhone: top-level `powch.dev.descix.net` and `powch.descix.net` create the passkey.

## Client-Specific Authentication

### PWA (Web Users)

- **Powch Passkey Authentication** (sole auth method)
  - Passkey creation/login (biometric via OS)
  - Email verification (required to reach CONNECTED, added after passkey creation)
  - CloudKey derived from PRF + credentialId; master wallet derived from CloudKey
- Session stored in Firestore (`UserCache/{userId}/Sessions`, userId = credentialId for Powch)

### CLI/MCP

- Device login flow (powered by Powch wallet)
  1. CLI requests device code via `device_request_login`
  2. User visits PWA with device code
  3. User authenticates via Powch (passkey + wallet)
  4. PWA completes login, saves credentials to `.descix/wallet.json`
  5. CLI uses wallet signature for authenticated API calls via `authenticate_by_signature`

### Discord Bot

- The bot authenticates to Discord with its bot token; it is not a user sign-in
- Reaction-based interactions (no explicit login required)

## Progressive Onboarding

DeSciX uses a **progressive onboarding model** where account existence begins at passkey creation, but capabilities unlock as the user completes additional steps. The account is independent of any email address.

### Stage 0: Passkey + Wallet Created (NOT_AUTHENTICATED)

At passkey allocation (`powch_register_finish` or first `powch_login_finish`), the backend get-or-creates a user document keyed by credentialId. User has:
- A user identity (User ID = credentialId, sanitized)
- Optional master wallet address on backend (from `powch_register_finish` with wallet signature)
- A valid DeSciX session token (low trust)
- No verified email, no TOS

### Stage 1: Email + TOS (CONNECTED for passkey users)

`descix_accept_tos` records verified email and TOS acceptance. Since wallet is already on record from Stage 0, passkey users jump directly to CONNECTED. User can:
- Browse communities, view apps
- Make purchases if funded
- Participate in airdrops and token-gated features

### Entitlement acquisition (post-CONNECTED)

CONNECTED is terminal. STAKED and custodial balances are removed (CEO-D-2026-06-14-DROP-CUSTODIAL-ELIMINATE-STAKED). After CONNECTED, a user acquires entitlements via co-equal branches — fiat purchase (Powch `create_checkout_session`, priced by Cloud `price_catalogue_purchase`); crypto purchase has no rail yet (the Buy with Crypto screen of the first-run walkthrough says so and calls nothing). Feature access is then an entitlement query (`verify_community_membership` / `verify_subscription`), never a login state.

```mermaid
flowchart LR
    subgraph Stage0["Stage 0: Passkey + Wallet"]
        Passkey["powch_register_finish(attestation, wallet)"]
    end

    subgraph Stage1["Stage 1: Email + TOS"]
        EmailTOS["descix_accept_tos(email, version)"]
    end

    subgraph Stage2["Stage 2: Full Functionality"]
        Drive["Drive Folder Registered"]
    end

    subgraph Status[Login Status]
        NA["NOT_AUTHENTICATED"]
        Conn["CONNECTED (terminal)"]
    end

    Passkey -->|"userId = credentialId + optional wallet"| NA
    NA --> EmailTOS
    EmailTOS -->|"email + TOS + wallet = CONNECTED"| Conn
    Conn --> Drive
```

## API Signature Authentication

DeSciX uses **crypto-native API signatures** as persistent API keys for external clients (MCP servers, ChatGPT plugins, automation scripts). This provides a secure, decentralized alternative to traditional API keys.

### Concept

Wallet signatures serve as persistent API keys:
- **Signature as API Key**: The `signature` field in `wallet.json` doubles as the API key for that client context
- **One-to-One Mapping**: Each `wallet.json` file is assumed to be one-to-one with a client context
- **Crypto-Native**: Uses blockchain wallet signatures instead of server-generated tokens
- **Revocable**: Users can revoke signatures via `revoke_api_signature` command

### SignatureIndex Collection

For efficient authentication, DeSciX maintains a `SignatureIndex` Firestore collection that provides O(1) lookup:

- **Key**: SHA-256 hash of the signature (first 32 characters)
- **Value**: `user_id`, `signature_id`, `wallet_address`, `created_at`, `expires_at`
- **Purpose**: Fast signature-to-user lookup without scanning user documents

### API Commands

- **`generate_api_signature`**: Create a new API signature for MCP/external client access
- **`list_api_signatures`**: List all API signatures for authenticated user
- **`revoke_api_signature`**: Revoke an API signature
- **`authenticate_by_signature`**: Authenticate using an API signature (guest-allowed, O(1) lookup)

### Authentication Flow

```mermaid
sequenceDiagram
    participant Client as External Client
    participant Backend as /mcp or /apifront/
    participant SignatureIndex as SignatureIndex Collection
    participant User as User Document

    Client->>Backend: Request with X-DeSciX-Signature header
    Backend->>SignatureIndex: Hash signature, lookup
    SignatureIndex-->>Backend: user_id, signature_id
    Backend->>User: Load user, validate signature
    User-->>Backend: Signature valid, user loaded
    Backend-->>Client: Authenticated response
```

### wallet.json Signature Field

The `signature` field in `.descix/wallet.json` serves dual purposes:

1. **Wallet Verification**: Proves ownership of the wallet address
2. **API Key**: Acts as persistent API key for client authentication (used in `authenticate_by_signature`)

## Firestore Collections for Auth

| Collection | Key | Purpose |
|-----------|-----|---------|
| `UserCache` | credentialId (sanitized) or `descix_{uuid}` | User documents (Powch: credentialId; `descix_` uuid: accounts made by the removed OAuth sign-ins) |
| `UserCache/{id}/Sessions` | `access_token` | Active sessions |
| `WalletIndex` | lowercased wallet address | Wallet address to user lookup |
| `ProviderIndex` | `{provider}_{id}` | OAuth provider to user lookup |
| `SignatureIndex` | SHA-256 hash (32 chars) | API signature to user lookup |
| `PowchVaults` | userId (credentialId sanitized) | Encrypted cloud vault storage |

## Related Documentation

- [prf-derived-master-wallet.md](./detailed/prf-derived-master-wallet.md) - PRF → CloudKey → master wallet: full walkthrough, one-touch registration
- [Powch Documentation](/architecture/powch/) - Complete Powch authentication and wallet architecture
- [Platform Architecture](/architecture/) - Overall platform architecture
- [Economy & Tokenomics](/architecture/economy) - Token economics and IP-IPO
- [Data Models](/architecture/data-models) - User, Community, App, KB models
- [CLI Authentication](/sdk/cli/authentication) - Device login for CLI/MCP
