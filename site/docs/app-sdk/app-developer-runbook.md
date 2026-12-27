# App Developer Runbook

This is the one page an app developer follows from a cloned repository to a locally served,
deployed DeSciX app. You need only two published npm packages — `@descix/cli` and
`@descix/app-sdk` — and this page. You never need platform source, a local backend, or any
platform checkout.

**The wall rule:** when this runbook and `descix tell-me-how` do not answer a question, stop,
write the question down with its evidence (the command you ran, its output, and the `env:` line
it printed), and hand it to the platform team. Do not read platform source to answer it.

Every command here targets the production platform, `https://descix.net`, as an external
developer. Other environments exist for platform development and are out of scope for this page.

Every quoted output below is what the CLI printed on a real run against the reference app
`egpt-frqtl` (community `egpt`). Substitute your own `<app_id>` and `<community>`.

## 1. Prerequisites

| | |
|---|---|
| Node | `>= 24` |
| git | your app lives in a git repository — the knowledge-base sync walks **committed** files at a git ref, never the working tree |
| Browser | any; sign-in opens one and the passkey ceremony runs in it |
| a community | apps are created inside an existing community. Creating a community is a platform act; you do not need one of your own |

## 2. Run the CLI

Run the published CLI with the package name spelled out and the version pinned:

```bash
npx -y -p @descix/cli@6.0.0 descix <command>
```

- Plain `npx descix` fails — the package is `@descix/cli`, not `descix`.
- Bare `npx @descix/cli` stops with `could not determine executable to run`, because the
  package ships two executables (`descix` and `descix-mcp`).
- To shorten every later command, pin the CLI in your repo's `package.json`
  (`"devDependencies": { "@descix/cli": "6.0.0" }`), run `npm install` once, and then
  `npx descix <command>` runs the pinned copy. The long form is used throughout this page so
  that every command works in a bare clone.
- Read a command's flags from the CLI itself: `descix <group> <command> --help` prints that
  command's own options at any depth. A command that does not exist exits 1, naming it, and the
  nearest command when one is close: `descix site uplod` prints `error: unknown command 'uplod'`
  then `(Did you mean upload?)`. Help works offline and needs no wallet. `descix site --help`
  lists `init`, `upload`, `list` and `status`. It lists `delete` too while the command-surface
  cache has no entry for that API origin; with the cache that `descix login` or `descix whoami` writes, `delete`
  is listed only with `--admin` or `DESCIX_ADMIN=1` (§2.1, §8.2).

**Verify:** `npx -y -p @descix/cli@6.0.0 descix --version` prints `6.0.0`.

`@descix/app-sdk` 0.10.3 is the library your site code imports. Its entry points are
`@descix/app-sdk` (the React components, among them `AppShell`, `AppProvider`, `PowchClient`,
`VIEW_MODES` and `requestView`), `@descix/app-sdk/AppShell`, `@descix/app-sdk/AppData`,
`@descix/app-sdk/powch-client`, `@descix/app-sdk/powch-origin`, `@descix/app-sdk/share` (§7.3), `@descix/app-sdk/share-link` (§5.5), `@descix/app-sdk/chat-context`,
`@descix/app-sdk/app-invite`, `@descix/app-sdk/approval-pages`,
`@descix/app-sdk/pending-intent`, `@descix/app-sdk/dev` and `@descix/app-sdk/scaffold`; its peer dependencies are `react` and `react-dom` `^18.0.0 || ^19.0.0`.
A plain HTML site uses the `DeSciXAppSDK.js` script that `descix site init` copies in (§5.2)
instead.

### 2.1 Upgrading the CLI and app-sdk

To move to `@descix/cli` 6.0.0 and `@descix/app-sdk` 0.10.3, change the version in every
`npx -y -p @descix/cli@…` line, in `package.json` and in any `npm install @descix/app-sdk@…`
line, then check your code against the changes below. From 5.1.0 and 0.10.1 the first list
applies; from 5.0.0 and 0.10.0, the first two lists do; from 4.4.0 and 0.9.0, all three do.

**From `@descix/cli` 5.1.0 and `@descix/app-sdk` 0.10.1:**

- **Sign in again with 6.0.0, once per workspace.** 6.0.0 keeps one login per environment in
  `.descix/wallet.json`, and a command uses only the login of the environment it targets. It never
  adopts a login an older CLI wrote: until you run `npx -y -p @descix/cli@6.0.0 descix login`, the
  workspace has no login. An older CLI cannot read a 6.0.0 wallet: its signed commands answer
  `Authentication required`. Never run an older CLI's `descix login` or `descix logout` against a
  6.0.0 wallet (its `login` rewrites the file and drops every environment's login without revoking
  it; its `logout` deletes the whole file and revokes nothing), stop long-running processes of an
  older CLI (a stdio MCP server) when you upgrade, and never share one `.descix/wallet.json`
  between 6.x and an older CLI, symbolic links included. The older CLI's refusal is stated in the
  `@descix/cli` 6.0.0 README; 6.0.0's `whoami`, `site status`, `kb corpus status` and
  `tell-me-how` were run against PROD on 2026-12-23 with a 6.0.0 login and succeeded.
- **The session renews without a browser.** `descix login` stores an OAuth login next to the
  24-hour session; when the platform refuses the session or it nears its end, the CLI exchanges
  the OAuth login for a new session and retries the request once. `descix reconnect` renews now.
  When the OAuth login itself has ended, the command stops naming `descix login`; the CLI never
  opens a browser by itself. `descix login --no-oauth` is refused unless `--accept-no-renewal` is
  also given, and that session cannot renew. Read from the CLI 6.0.0 code (`lib/session-renewal.js`)
  and its `login --help`.
- **`descix logout` signs out of the current environment only.** It revokes that environment's
  OAuth login and removes that environment's block from `.descix/wallet.json`; another
  environment's login stays. The file is deleted when no login remains. A revocation that cannot
  be confirmed is reported and exits 1, and the local removal still happens. Read from the CLI
  6.0.0 code, not run.
- **Invite-only apps.** New verbs: `descix app set-invite-only <true|false> -a <app_id>` and
  `descix app access grant|revoke|list|me -a <app_id>` (`grant --email <addr> [--resend]`,
  `revoke --email <addr>` or `--grant-id <id>`, `list [--json]`). `descix app invite` on an
  invite-only app is refused `409 APP_INVITE_ONLY`. Listed by `descix app --help` in 6.0.0.
- **`descix microservice init` writes no developer signature from a new login.** It writes
  `CORE_API_URL` into `defaults-config-prod.json` (`https://descix.net/apifront`),
  `defaults-config-demo.json` and `defaults-config-dev.json`, and no longer into
  `defaults-config.json`. A 6.0.0 login carries no wallet signature, so the command writes the
  scaffold, does not write `OWNER_WALLET_ADDRESS`, `OWNER_SIGNATURE` or `OWNER_USER_ID` into
  `dev-overrides.json`, names why, and exits 1. A service scaffolded by an older CLI: move
  `CORE_API_URL` into each per-environment file and delete it from `defaults-config.json`
  (`@descix/app-sdk` README, "Records your hosted service owns"). Read from the CLI 6.0.0 code
  and its scaffold, not run. §9 is the path for an app's own service.
- **Every shell sign-in names your app's community.** Inside an AppShell showing your app on its
  own host or under `descix serve`, `DeSciX.powch.login`, `bridge.login` and the other sign-ins the
  shell sends carry `communityId`, your app's community; Powch's first-run walkthrough shows it.
  A sign-in whose options name `communityId` rejects with
  `PowchBridgeClient: a sign-in may not name communityId; the shell sends its bound app's community itself`
  and no `err.code`. A relative `brand.logo` passed to `PowchBridgeClient` is resolved against
  your page's origin, and a logo that is not a string throws. Read from `@descix/app-sdk` 0.10.3;
  the sign-in refusal's text is in the shell served at `https://descix.net` on 2026-12-23.
- **A shell bound to one app takes no approval link.** `/device`, `/connect`, `/approve` and a
  `?code=` on `<app_id>.descix.net` are not handled there; the shell logs
  `This shell is bound to the app '<app_id>' … Open /device on the platform's main site instead …`.
  Approve a CLI login or a connector on `https://descix.net/device` or `https://descix.net/connect`.
  An `?app_invite=<token>` on the shell's URL is taken off the URL and handed to your app's frame.
  Read from `@descix/app-sdk` 0.10.3, not run.

**From `@descix/cli` 5.0.0 and `@descix/app-sdk` 0.10.0, also:**

- **`descix site upload` refuses a manifest entry that names nothing.** Before it asks for a
  deploy token or sends anything, it exits 1 on a source path that does not exist, a literal
  `include` entry that matches no file, a source path that is a symbolic link, a symbolic link
  inside a source that no `exclude` matches, and an upload of zero files. 5.0.0 and older skip
  the first two without a word and the upload removes the files they supplied before. The
  messages are in §7.1.
- **`descix app sync-assets` without `-k` writes to the app's default KB** (read from the
  platform source, not run; §6.1). 5.1.0 and 6.0.0 send no KB name when `-k` is absent; 5.0.0 and older
  send `General`, whatever the app's default is.
- **`descix --help` and `descix <group> --help` work offline and need no wallet.** With an empty
  home folder and the network blocked, `descix --help`, `descix site --help` and
  `descix app --help` each exit 0.
- **Help hides admin-only verbs, read from a cache that `descix login` and `descix whoami`
  write.** The cache, `~/.descix/command-surface-cache.json`, holds the platform's class,
  `public` or `admin`, of every command, kept per API origin. Help reads it offline and hides a
  verb when every platform command it calls is classed `admin`. The listing is the same for
  every account, signed in or not: the classes do not depend on the caller (read from the
  platform code; only the answer to a caller that is not signed in was measured), and
  `descix logout` does not clear the cache (run with no wallet; a signed-in logout was read
  from the CLI code, not run). Measured on PROD: `get_command_surface` classes `delete_site_files`
  as `admin`, and with that class in the cache `descix site --help` does not list `delete`.
  That `login` and `whoami` write the cache was read from the CLI 6.0.0 code, not run with a
  signed-in account. With no entry for the origin (a new machine, or before the first `login` or
  `whoami`), help lists every verb except `drive`. `--admin` or `DESCIX_ADMIN=1` also lists the
  admin-only verbs and `drive`; removed verbs such as `admin-login` stay unlisted, and running
  one prints that it was removed. Hiding changes the listing only: a hidden verb still runs, and
  the platform decides whether you may.
- **The shell shows the store only on HTTP 404 from `/__descix/app-binding.json`.** Any other answer shows an error screen, `This page could not
  load`, with the binding's cause and a **Try again** button, and logs
  `[SdkInitializer] The app binding could not be read: <cause>. Not booting the store in its place.`
  The other answers are another status, a body that is not a binding, and no answer within
  10000 ms. A second request starts at 2000 ms, or at once after a network error, 502, 503
  or 504, and the first definite answer wins. This is the shell in `@descix/app-sdk` 0.10.1 and 0.10.3,
  the one served at `https://descix.net` and under `descix serve`. It was confirmed in the
  served bundle by its text on 2026-12-23, and has not been seen in a browser, because seeing it needs a
  failing binding.

**From `@descix/cli` 4.4.0 and `@descix/app-sdk` 0.9.0, also:**

- **The media verbs need 5.0.0 or later.** The platform refuses `app media-upload`, `app media-list` and
  `app media-delete` from `@descix/cli` 4.4.0 and older with 400 `VISIBILITY_REQUIRED`, because
  those releases send no `visibility` (§10.1). The refusal was read from the platform code deployed
  on PROD, not run with a signed-in account.
- **`descix admin-login` is removed**, and so is the server command behind it. Running it exits 1
  with `` ❌ `descix admin-login` has been REMOVED, and so has the server command behind it. No API command issues admin credentials. ``
  Sign in with `descix login` (§3).
- **Sign-in is Powch only in `@descix/app-sdk`.** `Api` no longer has `checkAuthenticationStatus`,
  `checkDiscordAuthenticationStatus`, `checkGoogleAuthenticationStatus`, `getDiscordOAuthConfig`,
  `getGoogleOAuthConfig`, `initiateDiscordOAuth` or `initiateGoogleOAuth`, and `useAppContext()`
  no longer carries `verifyAuthenticationStatus` or `isDebugWallet`. Read sign-in state as §5.4
  describes.
- **`submitTransaction` resolves only when the transaction is confirmed.** A `PowchBridgeClient`'s
  `networkAPI.submitTransaction(params)` and `networkAPI.submitMetaTransaction(params)` resolve
  only for a mined transaction with receipt status 1, with
  `{ status: 'OK', message: { status: 'confirmed', txHash, gasUsed, blockNumber } }`. Every other
  outcome rejects:

  | Outcome | Rejection | The hash |
  |---|---|---|
  | mined and reverted | `err.code === 'TX_FAILED'` | `err.data.tx_hash` |
  | accepted, not mined before Powch answered | `err.code === 'TX_PENDING'`: poll the hash with `get_transaction_receipt` | `err.data.tx_hash` |
  | any other status in Powch's answer | `err.code === 'TX_ANSWER_UNRECOGNIZED'` | `err.data.tx_hash` |
  | 500, outcome unknown or replaced | `err.status === 500`, `err.code === 'UPSTREAM_SERVICE_ERROR'`, `err.data` is Powch's body | `err.data.data.tx_hash` |
  | 422 "nonce too low" | `err.status === 422`, as above | `err.data.data.tx_hash` |
  | any other 4xx: nothing was sent | `err.status`, `err.code`, `err.data` | none |

  Look a hash up before signing again; never re-sign a transaction whose outcome is unknown.
- **`resolveServeBinding` (`@descix/app-sdk/dev`) returns `{ appId, source, defaultView }`.** The
  app's URL is no longer part of it, and passing `gatewayPort` throws
  `[serve binding] resolveServeBinding no longer takes gatewayPort: …`. Build the binding for one
  request with `servedBinding(session, req)`, or the app's URL alone with
  `bindingAppUrl(req, appId)`: both use the origin the request came in on (§5). Only tooling that
  imports `@descix/app-sdk/dev` meets this; `descix serve` already does it.

## 3. Pin production, then sign in

The CLI resolves its API origin in this precedence: a `--env`/`--api-url` flag on the
invocation, then the `DESCIX_API_URL` environment variable, then `.descix/workspace.json`
`env.apiUrl`, then global config, and only then the shipped default — which is production.

Production is the default, but pin it explicitly anyway, so every command's first line names the
workspace as the source instead of a default:

```bash
cd <your app repo>
npx -y -p @descix/cli@6.0.0 descix config init --env prod
```

```
✅ Configuration initialized!

   Environment: PROD
   API URL:     https://descix.net
   Saved to:    <your app repo>/.descix/workspace.json
   (new workspace created here — this directory is now the workspace root)
```

**Never export `DESCIX_API_URL` from any settings file, shell profile or hook.** It silently
outranks the workspace pin for every command in every repo on the machine. If a command ever
prints `env: … (DESCIX_API_URL environment variable) …`, find the export and delete it at its
source; `descix config show` also prints a ⚠ line when the variable overrides the pin.

Now sign in:

```bash
npx -y -p @descix/cli@6.0.0 descix login
```

`descix login` is a device-code flow: the CLI requests a code, opens your browser at
`https://descix.net/device?code=<code>` and polls until the browser confirms. In the browser you
see **Complete CLI Login**, then one button, **Sign In with Powch**; clicking it opens the Powch
panel on the right edge of the window, the passkey ceremony runs in that panel, and the page
ends with **CLI Login Complete — You can return to your terminal.** The credentials are saved to
`.descix/wallet.json` in your workspace root.

**A first-time account** starts from **New User** in the same panel. The panel is a frame from
another origin, so that tap opens Powch's own page, `https://powch.descix.net/`, in a new window.
The user creates the passkey in that window and then, before the window closes, completes three
more steps: a **Print your wallet** sheet (a tick box, then **Continue**), the account's email
with the 6-digit code sent to it (below), and the Terms of Service checkbox. The email is verified
before the sign-in completes. The window then closes and hands the account to the panel, which
asks for one **Unlock your wallet** tap (the same passkey) and then shows a welcome step:
**Buy with Card**, **Buy with Crypto** and **No thanks**. While the panel already holds an
account, **New User** first asks to sign that account out
("This signs you out of the current account on this panel."). An app does nothing for this: the
shell's Powch panel and the standalone frame `PowchClient` creates both allow the window. Signing
in with an existing passkey runs inside the panel. The window's steps were run with disposable
accounts on 2026-11-15 UTC. The unlock tap, the welcome step and the sign-out question were read
from the Powch code served on PROD since 2026-11-18 UTC and have not been run with a new account.

**One email, one account.** The account's email is verified with a 6-digit code inside the
signed-in Powch session: `powch_send_verification_code` and `powch_verify_code` refuse a caller
without a session (401) and are not guest commands, and `powch_check_verification_proof` does not
exist. A code verifies only for the account that requested it, and an email that another account
holds cannot be attached. Each refusal is a 403 whose `error_code` names it, and Powch shows each
as its own message on the email step:

| `error_code` | Meaning | What the user does |
|---|---|---|
| `EMAIL_ALREADY_REGISTERED` | another passkey account holds the email | sign in with that account's passkey, or use a different email |
| `EMAIL_ALREADY_REGISTERED_LEGACY` | the email belongs to an account created before passkeys | use a different email |
| `EMAIL_VERIFICATION_NOT_YOURS` | another account requested the code for this email | request a new code and verify it |
| `EMAIL_NOT_VERIFIED` | no verified code for this email | request a code and enter it |
| `EMAIL_VERIFICATION_EXPIRED` | the code was sent more than 15 minutes ago | request a new code |
| `EMAIL_VERIFICATION_UNBOUND` | the code was issued before codes were bound to accounts | request a new code |

**The passkey trap:** `descix login` signs in with whichever passkey the browser offers first.
If the account is wrong, run `descix logout`, then `descix login` again and pick the right
passkey in the browser's chooser.

**Verify** — the first line and the `Email:` line are the gate, and re-check them in every new
shell before any command that changes anything:

```bash
npx -y -p @descix/cli@6.0.0 descix whoami
```

```
env: prod (.descix/workspace.json env.apiUrl) https://descix.net
```

followed by your User ID, Email, Wallet, `Session: Valid` and the hours remaining.
`descix doctor` runs the full environment check and ends with
`✨ All checks passed! Your environment is ready.`

## 4. Connect the repository to its app

One repo, one app: the workspace is **single-app** (v3) and your repo's root IS its workspace
root. Run `app init` **from the repo root**, in a checkout that is not inside another workspace
(see **Repository hygiene** below).

### An app that already exists (the usual clone path)

```bash
npx -y -p @descix/cli@6.0.0 descix app init -a <app_id>
```

Omit `-c`: without it, `app init` initializes an app that already exists on the platform, and
the command is idempotent. Exactly what it touches:

- writes `.descix/workspace.json` `env.app` (appId, communityId, kbId) — THE app this
  repo holds; a repo that already holds a different app is refused loudly. `kbId` is the KB this
  repo syncs; it does not choose the KB the shell's chat answers from (§6.1);
- creates `site/`, `microservice/`, `assets/` — a no-op for any directory that already exists;
- writes `assets/system_instructions.md` and `assets/app_description.md` **only if absent** —
  existing files are never overwritten;
- copies **no** site scaffold into an existing `site/`;
- creates **no** knowledge base: an app with one KB gets it as `kbId`; an app with several
  refuses until `--kb <kb_name>` names one of them; a `--kb` the app does not have is refused;
- agent-instruction files (`CLAUDE.md` and editor-rules files): a file that does not carry the
  CLI's own BOOTSTRAP marker is left alone.

If the repo did not previously have `assets/` or `microservice/` and you do not want the
placeholders, delete them and check `git status --short` is clean.

### A new app

```bash
npx -y -p @descix/cli@6.0.0 descix app init -a <name> -c <community>
```

With `-c`, `-a` is the app **name** and the platform composes the id as `<community>-<name>`
(`-s <short>` overrides the suffix; no hyphens in the short name). This creates the platform
record with its default KB `General`, writes `env.app`, and scaffolds the three directories.
`--kb <kb_name>` names the KB this repo syncs (default `General`); a name other than `General`
creates that KB beside `General`, and the app's default stays `General` until you repoint it
(§6.1). `descix app list` then shows the app, and
`descix purchases` shows everything you own.

### Repository hygiene

`.descix/workspace.json` carries repo facts (the app's id, community, site and service config)
and belongs IN git — every clone then serves the same app with no re-init. `.descix/wallet.json`
is your credential and `.descix/sync-state/` is machine-local; neither is ever committed, and
`.descix/wallet.json` is git-ignored in every repository where it exists. The manifests and
provenance files are deployable config and stay tracked.

- **Every checkout is a sibling, never nested.** A checkout inside another DeSciX workspace is
  not a supported layout. `app init` refuses to run there (`This directory is nested inside
  another DeSciX workspace.`); `init`, `set-site` and `serve` run there without refusing.
- **A clone or a git worktree of your app's repo is its own workspace for the same app.** Its
  root is the directory that holds its `.descix/workspace.json`, wherever the checkout sits, so
  it needs no `app init`. It needs its own `descix login`: the credential is read from that
  root's `.descix/wallet.json`, which git never carries.
- **Never copy `.descix/workspace.json` or `.descix/wallet.json` into a different checkout** — a
  directory that is not a checkout of this repo. A copied workspace file is accepted silently:
  that directory becomes a second workspace for the same app id, it shadows any workspace above
  it for every command run inside it, and it bypasses the `app init` refusal. To preview another
  directory's files, use §5.1.
- **Never commit a rewritten `workspaceRoot`.** Every command that writes `workspace.json`
  (`app init`, `app set-site`, `app set-port`, `config` setters) also writes `workspaceRoot` as
  the absolute path of the checkout it ran in. Commands take the root from where the file sits,
  never from that field, so in a clone or worktree the write shows as
  ` M .descix/workspace.json` with only that line changed; restore it with
  `git checkout -- .descix/workspace.json` instead of committing it. When the same write also
  carries a change you mean to keep (a `set-site` in a clone), put the `workspaceRoot` line back
  to its committed value by hand and commit the rest.

```bash
cat >> .gitignore <<'EOF'
.descix/wallet.json
.descix/sync-state/
EOF
```

**Verify:** `git check-ignore -v .descix/wallet.json` prints the rule that ignores it
(`.gitignore:<line>:.descix/wallet.json` followed by the path) — no output means the wallet is
not ignored; `git check-ignore .descix/workspace.json` prints nothing and exits 1.

### The app's Claude plugin

`app init` writes `.claude-plugin/plugin.json` only if it is absent: `name` is the app id, and
`description` reads `<app_id>, an app of the <community> community on DeSciX.` You edit it from
there, and add skills under `skills/<skill_name>/SKILL.md`. claude.ai (Cowork and chat) syncs an
installed plugin under two limits that `claude plugin validate` does not check, and it reports a
breach only as a warning while dropping or trimming the item:

- the plugin `description` is at most 500 characters, in `plugin.json` and in the marketplace
  entry that lists the plugin;
- a skill's `description` in its `SKILL.md` front matter carries no `<` or `>`; claude.ai reads
  them as an XML tag and stores the text with the brackets removed. Write a placeholder as plain
  words (`owner/repo`), never in angle brackets.

**Verify** from the repo root: the first command prints a number no greater than 500, and the
second prints nothing:

```bash
jq '.description | length' .claude-plugin/plugin.json
grep -n '^description:.*[<>]' skills/*/SKILL.md
```

#### The marketplace that lists it

A user installs a plugin from a marketplace: a git repository with
`.claude-plugin/marketplace.json` at its root. A community's marketplace is its community
repository; `DeSciX/DAITA` lists two plugins, one vendored and one from another repository:

```json
{
  "name": "daita",
  "owner": { "name": "DeSciX", "url": "https://github.com/DeSciX" },
  "metadata": { "description": "<the marketplace's description>", "version": "0.1.0" },
  "plugins": [
    {
      "name": "daita",
      "source": "./plugins/daita",
      "description": "<the plugin's description, at most 500 characters>",
      "category": "science"
    },
    {
      "name": "daita-beast",
      "source": {
        "source": "git-subdir",
        "url": "https://github.com/DeSciX/daita-beast.git",
        "path": "plugin",
        "ref": "1.6.2"
      },
      "description": "<the plugin's description, at most 500 characters>",
      "version": "1.6.2"
    }
  ]
}
```

What `claude plugin validate` (Claude Code 2.1.269) accepts and refuses:

- `name`, `owner` (an object) and `plugins` are required, and every plugin entry needs `name`
  and `source`. A missing `owner` fails with `owner: Invalid input`. The marketplace's
  `description` and `version` go under `metadata`.
- A source inside the repository starts with `./` and resolves from the marketplace root (the
  directory that holds `.claude-plugin/`). A bare name fails: `Bare source name "p1" requires
  metadata.pluginRoot. Use "./relative/path", or set metadata.pluginRoot (e.g. "./plugins") to
  allow bare names.` A path containing `..` fails.
- In `plugin.json`, `agents` is an array of agent files (`["./agents/<name>.md"]`), or absent for
  the default `agents/` folder. A folder string (`"agents": "./agents"`) fails with
  `agents: Invalid input`.

Install copies only the plugin's own directory, into
`~/.claude/plugins/cache/<marketplace>/<plugin>/<version>/`, so a file a skill or agent names
outside its plugin is not there after install. A user holds one marketplace per name: adding a second marketplace with
the same `name` replaces the first without a warning, so a local test marketplace takes a name of
its own.

**Verify:** `claude plugin validate <marketplace directory>` prints `✔ Validation passed` and
exits 0; a manifest error exits 1, and `--strict` also exits 1 on a warning. It checks neither
the two claude.ai limits above nor whether a source can be fetched.

#### Vendored or `git-subdir`

A vendored plugin lives inside the marketplace repository (`"source": "./plugins/daita"`). A
`git-subdir` source names a folder of another repository by `url` and `path`, pinned by `ref`,
and install clones it. A repository the installer's git cannot read passes `claude plugin
validate` and `claude plugin marketplace add`, then fails the install with exit 1:
`Failed to clone repository for git-subdir source` followed by git's `remote: Repository not
found.` A public marketplace therefore takes a `git-subdir` source only from a public
repository; a plugin whose repository is private is vendored into the marketplace.

#### Installing it in Claude Code

```bash
claude plugin marketplace add <owner>/<repo>      # a GitHub repo, a git URL or a local path
claude plugin install <plugin>@<marketplace>
claude plugin list
```

- `marketplace add <owner>/<repo>` clones from GitHub, over HTTPS when SSH is not configured
  (`SSH not configured, cloning via HTTPS`).
- `install` defaults to `--scope user` and writes `"enabledPlugins": { "<plugin>@<marketplace>":
  true }` into `~/.claude/settings.json`.
- An HTTP server in the plugin's `.mcp.json` registers with the plugin: after
  `claude plugin install daita@daita`, `claude mcp list` prints
  `plugin:daita:descix: https://descix.net/mcp (HTTP) - ! Needs authentication` until the user
  signs in (`claude mcp login <name>`).
- `claude --plugin-dir <path>` loads a plugin from a directory or a `.zip` for that session only,
  with no marketplace; a folder of plugins loads each child.

#### Updating an installed plugin: a reload is not an update

A session loads the version recorded for the plugin in `~/.claude/plugins/installed_plugins.json`.
Refreshing the marketplace does not move that record; `claude plugin update` does:

```bash
claude plugin marketplace update <marketplace>    # refreshes the catalog; the installed version stays
claude plugin update <plugin>@<marketplace>       # moves the installed version
```

```
✔ Plugin "<plugin>" updated from 0.1.0 to 0.2.0 for scope user. Restart to apply changes.
```

The new version loads in the next session or reload; a reload alone loads the recorded version
and never updates it. A second `update` prints `✔ <plugin> is already at the latest version
(0.2.0).` `update` acts on one scope, `user` by default: a plugin installed with
`--scope project` needs `claude plugin update <plugin>@<marketplace> -s project`, and without it
the update fails with `Plugin "<plugin>" is not installed at scope user` (exit 1).

**Verify:** `claude plugin list` shows `Version: <new version>` under `<plugin>@<marketplace>`.

#### Enabling it for one repository

Install with `--scope project` from the repository root:

```bash
claude plugin marketplace add DeSciX/DAITA --scope project
claude plugin install daita@daita --scope project
```

Both commands write the repository's `.claude/settings.json`; `extraKnownMarketplaces` says
where the marketplace is and `enabledPlugins` turns the plugin on. Commit the file so every clone
carries both keys:

```json
{
  "extraKnownMarketplaces": {
    "daita": { "source": { "source": "github", "repo": "DeSciX/DAITA" } }
  },
  "enabledPlugins": { "daita@daita": true }
}
```

#### The connector, for claude.ai and any MCP client

A plugin's DeSciX tools come from the DeSciX connector, `https://descix.net/mcp`, a remote HTTP
MCP server that signs the user in with OAuth: an unauthenticated request answers `401` with
`www-authenticate: Bearer resource_metadata="https://descix.net/.well-known/oauth-protected-resource"`.
Without a plugin, Claude Code registers it with
`claude mcp add --transport http descix https://descix.net/mcp`, after which `claude mcp list`
prints `descix: https://descix.net/mcp (HTTP) - ! Needs authentication` until sign-in.
`https://descix.net/connect` is the sign-in page the browser opens, not an MCP server; a
connector pointed at it does not work.

## 5. Run it locally: `descix serve`

First declare how your site is served. One write sets one mode, and each write clears the other
mode's fields:

```bash
npx -y -p @descix/cli@6.0.0 descix app set-site -a <app_id> --static site
```

```
✓ site config set for egpt-frqtl
  site is now:   {"static":"site"}
  site.port and site.protocol cleared (one active mode per write) — /p/egpt-frqtl/ now serves the static dir.
  Written to env.app.site in workspace.json; `descix serve` picks it up.
```

- `--static <dir>` serves a directory of built files from disk. `<dir>` is a path **relative to
  the workspace root** (the repo root), whichever directory you run `set-site` from; `../` is
  allowed and serves normally (§5.1). An absolute path is refused and nothing is written:
  `--static takes a path relative to the workspace root (the repo root), e.g. site or ../scratch; got "/abs/x" (it is absolute). Nothing was written for <app_id>.`
- `--port <n>` routes to a framework dev server (Vite, VitePress, Next) instead; `site.protocol`
  (`http` or `https`) names the scheme the gateway uses to reach it, for dev servers that insist
  on one. Set the framework's base path to `/p/<app_id>/` — the gateway does not rewrite paths.
- `--static` and `--port` in one call keep both, and the gateway serves the dev server.
  `--unset` clears `site.static`, `site.port` and `site.protocol`.
- A configured route whose backend is not answering fails loud with a 502 that names the target,
  not a silent blank page.

Then, from the repo root or any directory below it:

```bash
npx -y -p @descix/cli@6.0.0 descix serve
```

`descix serve` walks up from the current directory to the nearest `.descix/workspace.json`, reads
its `env.app` — `site.static` / `site.port` / `site.protocol` — and serves THE app this repo
holds. From outside the checkout, name both the workspace and the app:
`descix serve -w <repo root> -a <app_id>`. With `-w` and no `-a`, serve exits 1 with
`[serve binding] cannot tell which app to serve from <current directory>` and lists the apps in
the workspace. The port resolves in order: `--port` flag,
then `env.gateway.port` in `workspace.json` (written by `descix config set-gateway-port <port>`),
then the built-in default `5173`. Read the banner —
every line names its source:

```
  descix-serve — Unified Local Gateway

  Workspace: <your app repo>
  API:       https://descix.net   [workspace env.apiUrl]
  Shell:     https://descix.net   [same origin as API (workspace env.apiUrl)]
  Port:      5173   [env.gateway.port]
  App:       egpt-frqtl   [cwd]   mode: standalone
  Open:      https://localhost:5173/   → App Shell; reads /__descix/app-binding.json and boots egpt-frqtl standalone
  App route: https://localhost:5173/p/egpt-frqtl   → this app's route on the gateway (the shell loads it from this route on the origin it was opened on)
  First view: SplitView (shell default; the site declares no default_view)   [share.json: /home/you/egpt-frqtl/site/share.json]
```

**Open the root, `https://localhost:<Port>/`.** That is your app inside the App Shell with Powch
sign-in. `/p/<app_id>` — despite the banner printing it — is the bare iframe target the shell
loads, with no shell and no sign-in around it; it is not a second way to run your app, and it
exists only on your local gateway, never on the deployed platform.

**Opening it from another device.** The gateway listens on every interface, over HTTPS with the
local development certificate, and it frames your app on the origin the shell was opened on:
`/__descix/app-binding.json` answers `appUrl` as `https://<that host>/p/<app_id>`, read from the
request's `:authority` (HTTP/2) or `Host` (HTTP/1.1) header. To try your app on a phone, give the
gateway a tunnel: a public HTTPS hostname that forwards to `https://localhost:<Port>`. Opened at
`https://<tunnel host>/`, the shell frames your app at `https://<tunnel host>/p/<app_id>`,
same-origin with the shell, as on the deployed host. A host the URL parser does not accept, such as
`999.999.999.999`, is answered 400, and the serve terminal prints the same line once:

```
[vite] /__descix/app-binding.json answered 400: [gateway] the request's Host header "999.999.999.999" is not hostname[:port] (not a host the URL parser accepts). …
```

The shell shows the store only when the binding answers 404; on this 400, or any other failure,
it shows `This page could not load` with **Try again** (§2.1), so read the terminal when a device
shows that screen instead of your app. Sign-in through a tunnel hostname has not been
run against production.

Static serving is a **live, per-request disk read**: rebuild your bundle into the static
directory and refresh the browser — no gateway restart.

The gateway decodes a static path once, so a file named `Science Computers And People.md` is
served at `/p/<app_id>/Science%20Computers%20And%20People.md`. A malformed escape (`%E0%A4%A`)
or a NUL byte in the decoded path answers 400, a `..` segment in the decoded path answers 403,
and a missing file answers 404.

Passkey sign-in in the shell needs the gateway's certificate trusted:
`descix dev-certs check` exits 0 when it is (`Status: trusted`); if not, run
`descix dev-certs trust` once, then quit and reopen the browser. A `User cancelled` on sign-in
is this.

**Verify:**

```bash
curl -sk https://localhost:5173/__descix/app-binding.json
# {"mode":"standalone","appId":"egpt-frqtl","appUrl":"https://localhost:5173/p/egpt-frqtl","source":"cwd"}
curl -sk -o /dev/null -w "%{http_code}\n" https://localhost:5173/      # 200
```

and in the browser the root URL shows your app inside the shell. The banner's `Static sites:`
line prints the absolute directory the app route reads from.

### 5.1 Preview a scratch directory in the shell

To see files that live outside `site/` — a build output, a prototype, another branch's export —
inside the shell with sign-in, point THIS app's static route at them for the session, then put
the tracked config back. From the app's own checkout, with the scratch directory beside it:

```bash
npx -y -p @descix/cli@6.0.0 descix app set-site -a <app_id> --static ../<dir>
npx -y -p @descix/cli@6.0.0 descix serve
```

Open the root, `https://localhost:<Port>/`. Verify the route reads the scratch directory:

```bash
curl -sk https://localhost:<Port>/__descix/app-binding.json
# {"mode":"standalone","appId":"<app_id>","appUrl":"https://localhost:<Port>/p/<app_id>","source":"cwd"}
curl -sk https://localhost:<Port>/p/<app_id>/      # the scratch directory's index.html
```

and the banner's `Static sites:` line names the scratch directory. When you are done, stop the
gateway (Ctrl-C) and restore the tracked file — `git status --short` shows
` M .descix/workspace.json` until you do:

```bash
git checkout -- .descix/workspace.json
```

**Verify:** `git status --short` prints nothing for `.descix/`. Never commit the scratch path.

This is the only preview form. Not a preview: copying `workspace.json` or `wallet.json` into the
scratch directory or another checkout (§4, **Repository hygiene**), a second app id, or
`app init` run for the preview.

### 5.2 Views: NoChrome and browser full screen

Your app picks its layout in the shell with `DeSciX.view.set(mode)`. There are four views,
owned by `VIEW_MODES` in `@descix/app-sdk`: `CodeSite` (your app gets the whole frame, inside
the shell chrome), `SplitView` (your app beside chat, the default), `Chat` (chat only) and
`NoChrome`. `DeSciX.view.set('NoChrome')` is the chromeless phone view: the shell renders no
top bar, no padding and no chat, and your app fills the viewport inside the browser tab.
`NoChrome` needs `@descix/app-sdk` 0.3.4 or later; 0.3.3 throws on it. The view your app's face
paints first is declared in `share.json` `default_view` — see
[§7.3, Starting view](#_7-3-share-json-—-the-link-preview-card).

Browser full screen is a different thing: the browser's Fullscreen API, which the shell's app
iframe delegates (`allow="fullscreen"`). Your app calls `element.requestFullscreen()` from a
user tap, on top of any view. Android and desktop browsers support it; iPhone Safari does not,
and there `document.fullscreenEnabled` is `false`.

The shell's app iframe is sandboxed with exactly these tokens:
`allow-scripts allow-forms allow-popups allow-popups-to-escape-sandbox allow-downloads allow-same-origin`.
`allow-downloads` lets your app hand the visitor a file (a `Blob` behind `<a download>`); a
capability outside the list (`allow-modals`, `allow-top-navigation`, …) is blocked in the frame.

```js
DeSciX.view.set('NoChrome');
if (document.fullscreenEnabled) {
  fsButton.hidden = false;
  fsButton.onclick = () => document.documentElement.requestFullscreen();
}
```

`DeSciX.view.set()` returns the mode you asked for even when no shell is listening, so its return
value never tells you the layout moved. `requestView(mode, { fallback })` does: it finds the shell
that hosts your page at any frame depth, asks it for `mode` (or for `fallback` when the shell does
not offer `mode`), and returns `{ outcome, mode, requested, bridge, reason }`. `requestView` needs
`@descix/app-sdk` 0.5.0 or later.

From the npm module:

```js
import { requestView, VIEW_OUTCOMES } from '@descix/app-sdk';

const r = requestView('NoChrome', { fallback: 'CodeSite' });
if (r.outcome !== VIEW_OUTCOMES.REQUESTED) console.info(r.outcome, r.bridge, r.reason);
```

From the plain script, the `DeSciXAppSDK.js` that `descix site init` copies into your site:

```html
<script src="DeSciXAppSDK.js"></script>
<script>
  const r = DeSciX.requestView('NoChrome', { fallback: 'CodeSite' });
  if (r.outcome !== DeSciX.VIEW_OUTCOMES.REQUESTED) console.info(r.outcome, r.bridge, r.reason);
</script>
```

`DeSciX.VIEW_MODES` and `DeSciX.VIEW_OUTCOMES` are the same lists the npm module exports.

| `outcome` | `mode` | What happened |
|---|---|---|
| `requested` | the asked mode | a listening shell set it |
| `fallback` | your fallback | the shell's `view.MODES` lacks the asked mode; it set your fallback |
| `unoffered` | `null` | nothing was set: no shell (`bridge: 'standalone'`); a framed page with no readable shell bus, a cross-origin shell included (`bridge: 'embedded-no-bridge'`); a shell with no view member or no listening host; or a shell that offers neither the mode nor the fallback |
| `view-no-modes` | `null` | you gave a fallback and the shell publishes no `view.MODES` to choose by |
| `set-threw` | `null` | the shell's `view.set()` threw; `reason` carries its message |

`requestView` never throws because of where your page runs. It throws for a mode or fallback that
is not one of the four views (`requestView('FullScreen')` is "not a view"), for a fallback equal
to the mode, and, with `err.code === 'VIEW_CONTRACT_VIOLATED'`, for a shell that breaks the view
contract.

**The view belongs to the shell, not to a page.** The shell does not see your site navigate
inside its frame: the view your face started in (`default_view`) or the last view your site
asked for stays in effect on every page of your site, and goes back to the starting view only
when the user switches to another app. So a page that must be chat-free asks on
load, and a page that wants the chat beside it asks for that:

```js
// a reading page: the whole frame, no chat panel
requestView('CodeSite');
// a page that wants the chat beside it
requestView('SplitView');
```

**Verify** from the root, `https://localhost:<Port>/`, signed in: the shell's top bar and chat
are gone and your app fills the tab; a tap on the button takes the page full screen on Android
or desktop. Never verify views or full screen at `/p/<app_id>`: that frame has no shell, so
there is no chrome to drop.

**The Powch panel in `NoChrome`.** The shell keeps its Powch panel mounted in every view. In
`NoChrome` the top bar and its wallet button are gone, so the panel opens only when your page
makes a `DeSciX.powch` request (§5.7). It slides in over the right edge of your page, and the view
stays `NoChrome` while it is open. Measured on 2026-11-18 UTC under `descix serve`, signed out:
after `login()`, `logout()`, `signMessage()` and `open()`, the panel (374 px wide) covered the
right edge of a 1280 px page and the shell drew no top bar. The view also stays `NoChrome` after
a sign-in on your app's own face and under `descix serve`; that was read from the shell code
served on PROD on 2026-11-18 UTC and has not been run with a signed-in account.

### 5.3 Your page and the shell's chat

The shell's chat panel (in `SplitView` and `Chat`) sends each turn with your app's id, the
user's words, its own conversation thread and any staged attachment. On its own it names no
knowledge base, so it answers from your app's default KB (§6.1) under that KB's system
instructions, and it sends nothing about your page. Your page changes that with
`DeSciX.setChatContext` (the page → chat context row below): it names the page, the KBs each turn
searches and a document added to each turn.

**Your page and the shell share one origin, by contract.** Your app's host serves the shell at
`/` and frames your site from `/prod/<app_id>/site/` on that same origin; `descix serve` does the
same on the gateway, framing `/p/<app_id>`. The CodeSite frame's sandbox carries
`allow-same-origin` (§5.2). Same-origin is a hard precondition: it is what makes the `DeSciX` bus
and `DeSciX_Actions` reachable at all (`APP_SHELL_API.md` in `@descix/app-sdk`, section "Why
same-origin matters to you"). Check it on any deployed app:

```bash
curl -s https://egpt.descix.net/ | grep -o 'src="/prod/daita/site/assets/index-[^"]*"'   # the shell
curl -s -o /dev/null -w '%{http_code} %{content_type}\n' https://egpt.descix.net/prod/egpt/site/index.html   # 200 text/html
```

What crosses between your page and the shell, as built in `@descix/app-sdk` 0.10.3:

| Direction | Surface | What it carries |
|---|---|---|
| chat → page | `window.DeSciX_Actions` in your page | in `SplitView`, a reply that ends with a fenced block tagged `json:call:<name>` whose body is a JSON object shows a Run button; on the user's click the shell calls `DeSciX_Actions.<name>(args)` and sends the return value (or the error) back into the conversation as the next turn, one metered turn. A body that is not valid JSON shows no button |
| page → chat context | `DeSciX.setChatContext({ sourceUrl, data: { title, kbNames, docId }, script })` and `DeSciX.clearChatContext()` | what the page has open: `sourceUrl` names the page to the model, `title` shows in the pane as `Reading: <title>`, `kbNames` become each turn's `knowledgebase_names` (the first one's instructions shape the reply), `docId` adds that document's whole text to each turn, other `data` keys reach the model as page data, and `script` runs in the chat pane with `(chat, data)`. It returns `{ outcome, reason }`, `outcome` one of `attached`, `cleared`, `unavailable` (no readable shell, or a shell older than `@descix/app-sdk` 0.7.0) and `refused`; a malformed argument throws `CHAT_CONTEXT_INVALID`. The shell drops the context when the app or its site changes and when the page that set it unloads. Field limits and the script's `chat` members: `APP_SHELL_API.md` in `@descix/app-sdk`, section `DeSciX.setChatContext` |
| page → chat | `DeSciX.chat.sendMedia(media, { note, disposition })` | one image or video, with `note` as text beside it; `disposition: 'stage'` (default) rides the user's next turn, `'send'` submits a turn now. Text alone cannot be sent |
| page → model, its own thread | `DeSciX.call('ask_question_to_app', params)` | a question your page asks itself, answered on a thread your page holds; it is not the chat panel's thread and the answer does not appear in the panel |

The model writes a `json:call:<name>` block only when your KB's system instructions teach it the
names and arguments. `egpt-godsworld` (public, `DeSciX/egpt-godsworld`) is a worked example of
that app's own code: `site/app-assets/maxi-hands.js` assigns `window.DeSciX_Actions` from one
table and renders the same table into the KB's instructions, and `site/app-assets/maxi-ask.js`
asks its own questions with `DeSciX.call`.

**Links in a chat reply.** The pane renders each reply as Markdown with `marked`, in the shell's
own document. A link becomes a plain `<a href>` with no `target`, and the shell intercepts no
click on it. A link to another origin navigates the whole tab, shell and your app with it. A
`#…` link changes only the shell's address bar; your page's frame does not see it.

**The chat pane's DOM is not a supported surface.** A rendered reply has no stable id or data
attribute, and no event fires when a reply renders. Your page works with the chat through the
surfaces in the table above and the bus members `APP_SHELL_API.md` documents: `DeSciX.call`,
`DeSciX.view`, `DeSciX.chat.setContext` (through `DeSciX.setChatContext`) with its `script`,
which runs each time a context arrives and each time the pane opens with one,
`DeSciX.chat.sendMedia`, and `DeSciX.powch.on('auth')`.

**Your page's own questions.** `DeSciX.call` comes from the `DeSciXAppSDK.js` in your site
(§5.2). It needs a signed-in user, throws when no shell is above the page, and each call is one
metered turn on the reader's AI credits.

`DeSciX.call` resolves with the platform's whole reply, `{ status: 'OK', auth_status, message }`;
the command's result is `message`. A refusal does not resolve: it throws an `Error` whose `message`
is the server's text, with the server's code on `error.code` when the reply carries one.

```js
const r = await DeSciX.call('ask_question_to_app', {
  app_id: '<app_id>',
  user_input: 'Which sources does this chapter cite for its second claim?',
  knowledgebase_names: ['<kb_name>', '<second_kb_name>'],   // ['*'] searches every KB of the app
  // previous_interaction_id: r.message.interaction_id from the last answer, to continue the thread
});
// r.message.response (the answer), r.message.sources (its citations), r.message.interaction_id (the thread)
```

The first name in `knowledgebase_names` is the primary KB, whose system instructions shape the
answer; omit the field to search only the app's default KB. `file_id` and `doc_ids` add a whole
document to the turn, and a source synced by `kb corpus sync` has no whole document, so neither
pins a corpus source: `doc_ids` naming one refuses the turn with
`No whole-document object for 'corpus:<sha>' (chunk-only corpus source)`.

`knowledgebase_names` selects among the KBs of `app_id` only; a name is never looked up in another
app. The first name must be a KB the app has: an unknown first name refuses the turn with
`KB_NOT_FOUND`, and its message lists the KBs the app has (`Available: <kb_name>, …`). A later name
the app does not have adds nothing to the search and is not reported, so check every name against
`descix kb list -a <app_id>`. `kbNames` in `DeSciX.setChatContext` is sent as
`knowledgebase_names` for the mounted app, under the same rules.

**One question across several apps.** `ask_multiple_apps` answers one question from the KBs of
several apps in one reply, on one thread:

```js
const r = await DeSciX.call('ask_multiple_apps', {
  apps: ['<app_id>', { app_id: '<second_app_id>' }],   // each entry: an app id, or { app_id }
  user_input: 'How do these two apps treat the same claim?',
  // previous_interaction_id: r.message.interaction_id from the last answer, to continue the thread
});
// r.message.response, r.message.sources, r.message.interaction_id, r.message.apps_queried
```

The first app's default KB (§6.1) supplies the system instructions that shape the reply. The
signed-in user must hold, for EVERY listed app, an entitlement to that app or to its community;
the first app without one refuses the whole call with
`Access denied to app <app_id>: no community entitlement for <community_id>`. The same call from
the terminal: `npx -y -p @descix/cli@6.0.0 descix chat --apps <app_id>,<second_app_id> "<question>"`.

**What each ask needs.**

| Command | Needs | Spends |
|---|---|---|
| `ask_question_to_app` | a signed-in user | one metered turn on the user's AI credits |
| `ask_multiple_apps` | a signed-in user with an app or community entitlement for each listed app | one metered turn on the user's AI credits |

A signed-in user who has accepted the Terms of Service holds the platform's base apps: `daita`,
`powch`, `egpt`, `egpt-frqtl`, `egpt-godsworld`, one further EGPT community app, `daita-beast`
and `daita-docs` on PROD. `npx -y -p @descix/cli@6.0.0 descix purchases` lists the communities and
apps you hold. When the user has no credits to draw, either command is refused with
`CREDITS_REQUIRED` before any answer is generated; top up with `descix credits buy` (§6).

### 5.4 Sign-in state: the "Log in with Powch" button

`DeSciX.powch.on('auth', cb)` tells your page when the user is signed in. It calls `cb` once
immediately with `{ signedIn, address }`, then each time either value changes, in every view,
`NoChrome` included (measured on 2026-11-18 UTC under `descix serve`: subscribed in `NoChrome`,
signed out, `cb` ran once with `{"signedIn":false,"address":null}`). It returns a
function that unsubscribes, and `DeSciX.powch.off('auth', cb)` does the same. The method needs a
shell on `@descix/app-sdk` 0.8.0 or later; under an older shell, `DeSciX.powch.on` is
`undefined`. The same example sits in the doc comment on `DeSciX.powch` in the `DeSciXAppSDK.js`
that `descix site init` copies into your site; the scaffold's `index.html` has no login button,
so add the button yourself.

```html
<button id="powch-login">Log in with Powch</button>
<script src="./DeSciXAppSDK.js"></script>
<script>
  (async () => {
    await DeSciX.ready();
    const button = document.getElementById('powch-login');
    if (!DeSciX.powch) { button.hidden = true; return; }   // no shell above this page
    const unsubscribe = DeSciX.powch.on('auth', ({ signedIn }) => {
      button.textContent = signedIn ? 'Logged In' : 'Log in with Powch';
      button.disabled = signedIn;
    });
    button.onclick = () => DeSciX.powch.login();
    addEventListener('pagehide', unsubscribe);
  })();
</script>
```

- `signedIn` is whether the shell holds a DeSciX session. Every sign-in the shell sees sets it to
  `true`: your page's `login()`, the shell's own Sign In, a sign-in inside the Powch sidebar, and
  a session restored when the page loads. It becomes `false` when the shell's session ends.
- `address` is the wallet address Powch released to the shell with a sign-in it asked for, and
  `null` when Powch released none. Only `login({ require: ['wallet_address'], purpose })` with
  the user's consent releases it (below). The shell's own sign-in asks for the session only, so
  for that sign-in `address` is `null`. The shell holds the address in memory only: after a
  reload the session is restored and `address` is `null` until your page asks again.
- `DeSciX.powch.isAuthenticated()` and `DeSciX.powch.getAddress()` return the same two values.
- `DeSciX.powch.logout()` signs the user out of Powch, and every Powch sign-out ends the shell's
  session too: Powch tells the shell it signed out, and the shell ends its session the way it
  ends an expired one, so `signedIn` becomes `false`. A sign-out the user makes inside the Powch
  panel does the same. This was read from the shell and Powch code served on PROD on
  2026-11-18 UTC (the `PowchBridgeClient` in `@descix/app-sdk` 0.10.3 carries the same handling) and has not been
  run with a signed-in account.
- The user also ends the shell's session from the shell's header: the round avatar button,
  labelled `Account: <name>`, opens a menu whose last item is **Logout**. Logout ends the shell's
  session, and `cb` is called with `signedIn: false`. While the Powch panel is open it covers that
  button, so the user closes the panel first. In `NoChrome` the shell renders no header (§5.2), so
  a page in `NoChrome` that offers sign-out calls `DeSciX.powch.logout()`.
- The shell calls `cb` directly, because your page and the shell share an origin. No
  `postMessage` is involved. Unsubscribe on `pagehide` so that the shell does not call into a page
  that has unloaded.
- `'auth'` is the only event. Any other event name throws, and so does a `cb` that is not a
  function.
- Code that holds a `PowchBridgeClient` (the shell's side of the bridge) reads sign-in state from
  its one owner, `bridge.auth`: `bridge.auth.current.signedIn`, `bridge.auth.current.address`,
  and `bridge.auth.on('auth', cb)`. The members `isAuthenticated`, `displayAddress` and `wallet`
  are removed; reading one throws
  `PowchBridgeClient.<member> is removed: read bridge.auth.current.… (or subscribe with bridge.auth.on('auth', cb))`.

**Signing in from your page: `DeSciX.powch.login(options)`.** Call it from a tap and drive the
page from `on('auth')`, never from the promise:

```js
button.onclick = async () => {
  try {
    await DeSciX.powch.login();   // opens the Powch panel on the sign-in choice
  } catch (err) {
    if (err.code !== 'USER_CANCELLED') console.info(err.code ?? '(no code)', err.message);
  }
};
```

- **What it resolves with.** `{ success: true, sessionInfo, auth_status, credentialId }`, plus
  `email` and `walletAddress` only when the user consented to release them.
- **When.** It resolves before `on('auth')` reports `signedIn: true`: the shell adopts the
  session after the answer arrives, and the event follows. Wait for the event before you act as
  signed in.
- **Releasing the wallet address.**
  `DeSciX.powch.login({ require: ['wallet_address'], purpose: 'Show your holdings' })` asks the
  user to release the address; Powch shows `purpose` on its consent screen. With the user's
  consent, `login()` resolves with `walletAddress` and `on('auth')` reports it as `address`.
- **A sign-in can outlast the request.** The shell rejects any Powch request that has had no
  answer after 120 s with `Timeout waiting for POWCH_LOGIN response` and no `err.code`. A new
  account's steps (§3) can take longer than that. The panel's sign-in carries on after the
  timeout, and if the user finishes it the shell still signs in and `on('auth')` reports it.
- **The panel's header X does not cancel it.** The header X (`Close Powch`) hides the panel and
  leaves the sign-in where it was; the promise stays pending until the timeout. While the
  sign-in choice is on screen, the backdrop of its dialog covers the whole panel: a click anywhere
  outside the dialog, at the header X's position included, cancels the request with
  `USER_CANCELLED`.

Measured on 2026-11-18 UTC under `descix serve`, signed out: a click delivered to the header X
hid the panel, the promise rejected after 120,031 ms with that message and no code, and
`DeSciX.powch.open()` then showed the same sign-in choice; a mouse click at the header X's
position, and the dialog's own close, each rejected with `USER_CANCELLED` after about 4 s; a
second `login()` 4 s after the first rejected the first with `FLOW_REPLACED`. What it resolves
with, the event's timing, the address release, the reload and a sign-in finished after the
timeout were read from `@descix/app-sdk`
0.10.3 and the Powch code served on PROD on 2026-11-18 UTC, and have not been run with a
signed-in account.

**Refusals.** A refused request rejects with an `Error` whose `message` says what happened and,
when Powch names it, an `err.code`. `@descix/app-sdk` 0.10.3 defines none of these names as
constants: its clients copy Powch's `code` onto `err.code`, so compare against the strings. Treat
any other rejection as a refusal too.

| `err.code` | When | How it was checked |
|---|---|---|
| `USER_CANCELLED` | the user closed or cancelled the request's dialog | measured |
| `FLOW_REPLACED` | a newer request replaced yours before the user finished it, a second `login()` included (`Another flow is already active`) | measured |
| `FLOW_STILL_RUNNING` | the panel is busy and your request is refused: a signature request is on screen, another flow's action is in progress, or, for a sign-in, the user is in another Powch screen (the first-run welcome, a send, a buy, the wallet manager); that screen stays | measured for a signature request on screen (`Signature request is still in progress, so this was not started…`, within 31 ms); the other cases read from code |
| `FLOW_RESULT_UNSEEN` | the panel holds an outcome the user has not seen yet; it is shown again and your request is refused | read from code |
| `FLOW_DETACHED` | the user signed out of Powch while your request was open | read from code |
| `POWCH_UI_NOT_VISIBLE` | the browser tab was hidden when the request arrived; nothing was shown. Call Powch from a tap. `logout()` is never refused for it | read from code |
| `SESSION_SUPERSEDED` | a sign-out, a lock or a newer sign-in overtook the attempt, and its result was not used | read from code |
| `VAULT_SAVE_UNCONFIRMED` | Powch could not confirm a save of the user's wallet vault and locked it; the user signs in again | read from code |
| (none) | `Timeout waiting for <request> response`: 120 s passed with no answer | measured |

`signMessage` adds its own codes (§5.6).

A page that uses `PowchClient` (`@descix/app-sdk/powch-client`) inside the shell gets the same
state from `client.on('auth', user => …)` / `client.on('logout', …)` and `client.getUser()`. On a
host with no shell, `PowchClient` hears only of the sign-ins its own `auth()` requested. Powch
reports a sign-in only to the host whose request started it, so a sign-in the user starts inside
that sidebar is not reported to the host.

### 5.5 Share links and the Share button

A share link is `<page>?ref=<custom_id>`. A user who opens it and signs in becomes the referral of
the user who minted it, if they have no referrer yet; a user has one referrer, ever. Your page
mints the link for the signed-in reader with `DeSciX.call`:

```js
const res = await DeSciX.call('generate_referral_code', {
  target_type: 'WEB_PAGE',
  target_identifier: 'https://<app_id>.descix.net/#<section>',   // your app's address, never location.href
  channel: 'web_share',
  target_community_id: '<community>',
});
const link = res.message.share_url;   // https://<app_id>.descix.net/?ref=shr_<32 hex>#<section>
```

- `res.message` is `{ custom_id, created, share_url, target_type, target_identifier, channel, status }`
  (§5.3: `DeSciX.call` resolves with the whole reply).
- `?ref=` sits before the fragment. A query in `target_identifier` is dropped; the fragment is kept.
- `target_identifier` is your app's address on the platform domain. Your frame's
  `location.href` is the raw site file under `/prod/<app_id>/site/`; a link there opens without
  the shell, and the referral is never claimed.
- `channel` says how the link travels: `web_share`, `email` for a link in an email, `bot_post`
  for a bot's post. The server owns the accepted values and names them when it refuses one.
- The same page, channel and community return the same link, with `created: false`.
- It needs a signed-in reader. A refusal throws an `Error` whose `code` names it, for example
  `PROMOTION_TARGET_HOST` for a page off the platform domain.
- Your page writes no claim code. The shell reads `?ref=` when it loads, removes it from the
  address bar, holds it in the tab's `sessionStorage` across sign-in, and claims it
  (`process_deep_link { custom_id }`) once the reader is signed in.
- The link shows your host's one preview card (§7.3).
- From the terminal, `npx -y -p @descix/cli@6.0.0 descix referral create --url <page> --channel <channel> -c <community>`
  prints the same link for the signed-in CLI user.
- Build tooling and React code import the contract from `@descix/app-sdk/share-link`:
  `REF_PARAM`, `webPageMintParams`, `requireShareUrl` and the shell's capture and claim functions.

**The Share button.** `navigator.share` and `navigator.clipboard.writeText` work from your framed
page with no iframe permission, because your page and the shell share an origin (measured on
PROD in Chrome and in desktop WebKit; iPhone Safari and Firefox are not measured). The shell has no
share or clipboard method of its own.

```js
// mint once the reader is signed in (DeSciX.powch.on('auth'), §5.4), before any click
btn.onclick = async () => {
  if (navigator.share) {
    try { await navigator.share({ url: link, title: document.title }); return; }
    catch (e) { if (e.name === 'AbortError') return; }
  }
  try { await navigator.clipboard.writeText(link); showCopied(); }
  catch { showLinkForManualCopy(link); }   // a selectable text field
};
```

Mint the link before the click, not inside the handler: an `await` before `navigator.share` loses
the user gesture. `document.execCommand('copy')` returns `false` in WebKit; do not rely on it.

### 5.6 Signing a message: `DeSciX.powch.signMessage`

Your page asks the user's Powch wallet to sign a text message through the shell. The sample
imports `ethers`, so it runs in a page your bundler builds, not in a plain script tag:

```js
import { verifyMessage } from 'ethers';

const message = `Confirm your entry on ${location.host}\nNonce: ${nonce}`;   // nonce: from your service
if (DeSciX.powch) {                                    // no shell above this page: no signing
  try {
    const { signature } = await DeSciX.powch.signMessage(message);
    const signer = verifyMessage(message, signature);   // the wallet address that signed
  } catch (err) {
    console.info(err.code, err.message);   // any rejection: nothing was signed
  }
}
```

- **The call is positional:** `signMessage(message, address)`. (`PowchClient` on a host with no
  shell takes one object instead: `signMessage({ message, address })`, per the `@descix/app-sdk`
  README.)

The rest of this section is Powch's behaviour, not code in `@descix/cli` 6.0.0 or
`@descix/app-sdk` 0.10.3. The refusals `MESSAGE_NOT_TEXT`, `MESSAGE_TOO_LARGE`,
`SIGN_IN_DOMAIN_MISMATCH` and `WALLET_REQUIRED` were measured on 2026-11-18 UTC under
`descix serve` with no account. The rest (which wallet signs, what the user sees, the signature
scheme, the result's fields, `USER_CANCELLED` and `SIGN_COOLDOWN`) was read from the Powch and
shell code served on PROD on 2026-11-18 UTC and has not been run with a signed-in account.
`err.code` is set when Powch sends a code: in `@descix/app-sdk` 0.10.3, `PowchBridgeClient` and
`PowchClient` both reject with Powch's text as `err.message` and its code as `err.code`, and a
refusal that carries no code has only the message. Treat any rejection as a refusal: nothing was
signed.

- **Which wallet signs.** `address` picks the wallet: when it is one of the user's wallets in
  Powch, that wallet signs; when it is omitted or Powch holds no such wallet, Powch asks the user
  which wallet to sign with.
- **What the user sees.** Powch shows the exact text, the site that asked and the wallet, and
  signs only when the user approves. It warns on the same screen when the text holds invisible
  or direction-changing characters, is or starts with hex data, looks like a 32-byte hash, or
  looks like a transaction.
- **The signature is EIP-191** (`personal_sign`): a wallet held in Powch signs with ethers'
  `signMessage`, and an external wallet connected to Powch signs through its own `personal_sign`.
  Read `signature` from the result and recover the signer with `verifyMessage(message, signature)`.
  A wallet held in Powch resolves `{ signature, from }`, `from` being the address that signed; an
  external wallet connected to Powch resolves `{ signature }` only. So read `signature` and
  recover the signer; never depend on `from`.
- **Refusals.** The promise rejects with an `Error` whose `message` says what to do, and, where
  the shell passes it on, a `code` that names the refusal; nothing is signed.

| `err.code` | When |
|---|---|
| `MESSAGE_NOT_TEXT` | `message` is not a non-empty string; bytes and objects are refused, and so is `''` |
| `MESSAGE_TOO_LARGE` | `message` is more than 65,536 bytes of UTF-8 (65,536 is accepted) |
| `SIGN_IN_DOMAIN_MISMATCH` | the text is a sign-in message for another host (below) |
| `USER_CANCELLED` | the user declined, at the wallet choice or at the message |
| `SIGN_COOLDOWN` | the user declined (`USER_CANCELLED`) a request from the same site less than 3 seconds ago; nothing was shown |
| `WALLET_REQUIRED` | the user has no wallet in Powch and added none when asked; a signed-out user sees **Select Wallet to Sign**, and closing it gives this code |
| `FLOW_STILL_RUNNING` | another Powch screen is open; a signature request never replaces it, and is never replaced while it is on screen. Measured: while a first `signMessage` held **Select Wallet to Sign** open, later calls were refused with it, a 65,537-byte message and a sign-in message for another host included |

The first three are checked at once, before anything is shown, and after the busy check: while
the panel is busy, a message they would refuse gets `FLOW_STILL_RUNNING` instead.
The codes every Powch request can reject with (§5.4) apply here too, and the timeout message is
`Timeout waiting for POWCH_SIGN_MESSAGE response`.

- **Sign-in messages are bound to the host that asks.** Powch reads every line of the form
  `<host> wants you to sign in with your <chain> account:` (the first line of an EIP-4361 "Sign-In
  with Ethereum" message) and refuses with `SIGN_IN_DOMAIN_MISMATCH` unless `<host>` is the host of
  the page that asked, compared without case. That host is the shell's, which is your page's
  (§5.3): `<app_id>.descix.net` on your app's face, the custom domain's host on a custom domain
  mapped to the app, and `localhost:<Port>` under `descix serve`. Build the host from
  `location.host` when you make the call; a sign-in message written with a fixed
  `<app_id>.descix.net` is refused under `descix serve` and on a custom domain. A message with no such line is not checked for a host.

### 5.7 The Powch panel over your page

- **Every request opens it.** `login()`, `logout()`, `signMessage()`, the other signing calls
  (`sign`, `signTransaction`, `signTypedData`), `send()` and `receive()` each open the shell's
  Powch panel over the right edge of your page, in every view (§5.2). Apart from a request, the
  panel opens only through `DeSciX.powch.open(tab)`, which resolves `{ success: true }` at once;
  signed out, the panel shows the sign-in choice. `open()` is refused with `SIGN_SCREEN_SHOWING`
  while a signature request is on screen.
- **No page API closes it.** `DeSciX.powch` has these members and no other: `login`, `logout`,
  `sign`, `signTransaction`, `signMessage`, `signTypedData`, `receive`, `send`, `open`,
  `isAuthenticated`, `getAddress`, `on`, `off`. The user closes the panel with its header X, and
  Powch closes it itself after a sign-in (below).
- **A returning user's sign-in.** After a sign-in your page asked for, the panel shows
  `Signed in.` for 1.5 s and closes. A tap on that notice closes it at once; a tap elsewhere on
  the panel keeps it open.
- **A new account's sign-in.** `login()` resolves when the account's sign-in completes, before
  the panel's first-run steps (§3: the **Unlock your wallet** tap, then the welcome step). When
  the user leaves the welcome step (a buy, **No thanks**, or a close), the panel shows
  `Signed in.` and closes. A new account the user makes in the panel with no request from your
  page leaves the panel open on **Portfolio**.

Measured on 2026-11-18 UTC under `descix serve`, signed out: `login()`, `logout()`,
`signMessage()` and `open()` opening the panel, `open()` resolving `{"success":true}` in 32 ms on
the sign-in choice, and the member list. The other calls opening it, the `SIGN_SCREEN_SHOWING`
refusal and both sign-in endings were read from the Powch code served on
PROD on 2026-11-18 UTC and have not been run with a signed-in account.

## 6. Knowledge bases

Each KB is fed from **git**, by a manifest at `.descix/manifests/<kb_name>.json`. `path` is
relative to the repository root; `ref` is the git ref each file's blob sha is read from
(default `main`):

```json
{
  "kb_name": "General",
  "sync_mode": "local",
  "sources": [
    { "path": "kb/General", "ref": "main", "tier": 1, "doc_type": "documentation" }
  ]
}
```

Three rules that save you an afternoon:

- **Sync from a clean checkout of the ref itself.** The sync reads the manifest, the list of
  files and their text from your working tree; only each file's blob sha comes from the `ref`
  (`git rev-parse <ref>:<path>`), and that sha is the chunk's id. A file the `ref` does not track
  refuses the whole sync, naming it. A file whose sha this checkout's last sync recorded (in
  `.descix/sync-state/`) is skipped as unchanged, so an uncommitted edit to it is not sent; any
  other file is sent with its working-tree text under the `ref`'s sha. `--ref <branch>` changes
  only where the shas come from, never which text is read. So check out the ref you sync
  (`git switch main && git pull`), confirm `git status --short` is empty, and pass
  `--ref <branch>` only when that branch is the one checked out.
- **A manifest for a KB the platform does not know is refused**, dry run included. The refusal
  names the fix on a `Fix: run` line: `descix kb create -a <app_id> --kb <kb_name>`.
- **`--dry-run` exits 1 when there is drift. That is normal before a sync** — read the `Drift:`
  line, it is the plan, not an error.

```bash
npx -y -p @descix/cli@6.0.0 descix kb corpus sync -a <app_id> -k General --dry-run
npx -y -p @descix/cli@6.0.0 descix kb corpus sync -a <app_id> -k General
npx -y -p @descix/cli@6.0.0 descix kb corpus status -a <app_id> -k General
```

The dry-run prints `[source-gate] PASS — all <n> file(s) tracked by git at their manifest ref.`
and the plan (`Would-upsert chunks: <n>`, `Would-delete refs: <n>`). The real sync upserts what
changed and purges what you deleted; a plain re-run is always safe. `descix kb list -a <app_id>`
shows every KB with its live vector count (`Source` column `live`); `--cached` shows a counter
that only the CLI and PWA sync write, so it reads 0 for a KB filled any other way.

- `--show-walk` prints the resolved ref and the first 50 files the manifest selects before
  anything syncs; run it before a first sync or a new `--ref`.
- After uploading, the sync checks that one synced passage is searchable before it reports
  success: one credit-metered `query_knowledge_base` read, waiting up to about 25 seconds.
  `--skip-retrieval-canary` skips it, and the sync then reports success on the upload alone.
- `--rebuild` deletes everything in the KB and re-syncs the whole corpus, prompting first unless
  `--yes` is given. A deleted or changed file never needs it, since an ordinary sync removes
  those; use it only for content an ordinary sync cannot see.
- `descix kb doctor -a <app_id> -k <kb_name>` checks the KB against this checkout's last sync by
  file: live files the walk did not select (orphans) and walked files that are not live
  (missing).

**What a source skips: `syncignore`.** Each source may carry `"syncignore": [<glob>, …]`. Every
entry the walk meets is tested with `minimatch` (`dot: true`, case-sensitive) twice: against
its path relative to the source folder and against its bare name. A folder that matches is not
entered, so its whole subtree is skipped. Under the source `08_LEAN`, `"Archive/**"` skips
`08_LEAN/Archive/` and everything in it, but not `08_LEAN/Sub/Archive/`; the bare name
`"Archive"` skips an `Archive` folder at any depth, and `"*.test.js"` skips that file name at any
depth. The walk reads only text files whose extension is in `PROCESSABLE_EXTENSIONS`
(`lib/core/CorpusWalker.js` in `@descix/cli`, the one owner of that list); `syncignore` narrows
those.

**Publishing a KB (Tier-P).** The manifest's `publish_tier` is `"P"`, `"I"` or `"U"`; absent
means `"I"`. A `"P"` manifest is a publishing act, and before any walk or upload the sync checks
it:

- every source must carry a `doc_class` from the publishable set; a missing one, a deny-class or
  an unknown one refuses the manifest by name;
- the deny check tests each source's own `path` against the deny path patterns
  (`DENY_PATH_PATTERNS` in the CLI's `lib/core/CorpusDenyLint.js`), and for a source that is a
  single file it also checks the file is not empty and reads its text for active-draft markers
  and a debate-context header. A source that is a folder is checked by its `path` only: the files
  inside it are not checked one by one, so list files as sources in a Tier-P manifest;
- a `primary-source` source needs a `license_basis`;
- `lint_exempt: ["<class>"]` with `exempt_reason` exempts a source from a named deny pattern; the
  sync prints every exemption and warning, then refuses on any violation, naming each, before
  anything is uploaded.

```json
{
  "kb_name": "<kb_name>",
  "publish_tier": "P",
  "sources": [
    { "path": "docs/guide.md", "ref": "main", "doc_class": "guide" }
  ]
}
```

Each chunk carries its source's `doc_class`. The full field reference is
[corpus-manifest-schema.md](../architecture/corpus-manifest-schema.md).

**A second KB on an existing app** is created with `descix kb create`, which needs
`@descix/cli` 4.1.0 or later:

```bash
npx -y -p @descix/cli@6.0.0 descix kb create -a <app_id> --kb <kb_name> [--system-instructions <text>]
```

It needs the app's owner, or an app, community or platform admin. A KB that already exists is a
refusal (`KB_EXISTS`, exit 1), never a success; `descix kb list -a <app_id>` shows the app's KBs.
On success it prints the next step: add `.descix/manifests/<kb_name>.json`, then
`descix kb corpus sync -a <app_id> -k <kb_name>`.

`app init --kb` never creates a KB on an existing app. There, `--kb` names the existing KB this
repo syncs, and a name the app does not have is refused with the `descix kb create` command that
would make it. Only `app init -c`, which creates the app, creates its first KB.

**Verify** — an answer from your own documents, with the source pinned to the committed blob:

```bash
npx -y -p @descix/cli@6.0.0 descix chat -a <app_id> "<a question only your docs answer>"
git rev-parse main:kb/General/<file>
```

The reply's `📚 Sources:` line reads `<file> [ID: corpus:<sha>]`, and `<sha>` equals the
`git rev-parse` output. Measured on the reference app: the answer cited
`getting-started.md [ID: corpus:255bc8befe4c8b9ec83412931e4034705aa30b9d]`, equal to
`git rev-parse main:kb/General/getting-started.md`. An answer can read well over thin sources;
to see the raw chunks instead, query the KB:

```bash
npx -y -p @descix/cli@6.0.0 descix mcp execute --tool query_knowledge_base --params '{"app_id":"<app_id>","kb_id":"<kb_name>","query":"<a phrase from your docs>","limit":5}' --json
```

`.message.results` holds the matching chunks; each row's `metadata.blob_sha` is the committed
blob sha the `git rev-parse` above prints, and `metadata.chunk_idx` is the chunk's place in that
file. The tool takes `kb_id`, where `ask_question_to_app` takes `knowledgebase_names`, and each
query is one metered read. (Chat draws on your AI-credit balance; `descix credits buy --usd <10|25|100|200>` prints a Stripe Checkout URL to top it up, and patronage from $20 is in the Powch Buy menu.)

### 6.1 The app's default knowledge base

The shell's chat panel and `descix chat` without `--kb` answer from ONE knowledge base: the app's
default, a pointer the platform holds on the app record (`knowledgebase_name`). It is not
`env.app.kbId` in your workspace. A new app points at `General`. Read every app's pointer in a
community:

```bash
npx -y -p @descix/cli@6.0.0 descix mcp execute --tool list_apps_for_community --params '{"community_id":"<community>"}' --json
```

Each app's entry carries `"knowledgebase_name": "<kb_name>"`; `descix kb list -a <app_id>` lists
the KBs the app has. When the pointer names a KB the app does not have, every turn of the chat
panel and every `descix chat` without `--kb` is refused with `KB_NOT_FOUND`, naming the pointer and
the KBs the app has.

The app's owner, or an app, community or platform admin, repoints it to a KB the app already has:

```bash
npx -y -p @descix/cli@6.0.0 descix mcp execute --tool update_app --params '{"app_id":"<app_id>","knowledgebase_name":"<kb_name>"}'
```

A KB the app does not have is refused and nothing is written:
`Cannot repoint app '<app_id>' to knowledge base '<kb_name>': that knowledge base does not exist on this app.`
Create it first with `descix kb create` (§6).

**Verify:** the `list_apps_for_community` read above shows `"knowledgebase_name": "<kb_name>"` for
your app.

The chat's voice is the default KB's system instructions; the app has no persona apart from
them. Read them with:

```bash
npx -y -p @descix/cli@6.0.0 descix mcp execute --tool get_app --params '{"community_id":"<community>","app_id":"<app_id>"}' --json
```

`.message.app.default_prompt` is the default KB's system instructions, and
`.message.app.agent_instructions.source` names that KB (`"kb:<kb_name>"`). When the pointer
names a KB the app does not have, `default_prompt` is `null` and `source` is `null`.

`descix app sync-assets` writes `assets/system_instructions.md` to the KB named by `-k`. Without
`-k`, `@descix/cli` 6.0.0 names no KB (as 5.1.0 did) and the platform writes it to the KB the app's default-KB
pointer names (above); `@descix/cli` 5.0.0 and older send `General` instead, whatever the app's
default is. The platform side was read from the platform source, not run with a signed-in account.

```bash
npx -y -p @descix/cli@6.0.0 descix app sync-assets -a <app_id>               # the app's default KB
npx -y -p @descix/cli@6.0.0 descix app sync-assets -a <app_id> -k <kb_name>  # a named KB
```

The same command writes `assets/app_description.md` and `assets/icon.png` to the app record.

## 7. The site bundle: allowlist, base path, share card

### 7.1 The site manifest is an allowlist

`.descix/manifests/site.json` names exactly what `descix site upload` ships, and while it exists
the upload ignores `-p <dir>`:

```json
{
  "sources": [
    {
      "path": "site",
      "include": [
        "index.html",
        "share.json",
        "images/**",
        "app-assets/**"
      ]
    }
  ],
  "buildCommand": null
}
```

- **A source is the site folder, never `.`** — `.` walks the whole repo, including `kb/` and
  `scripts/`, onto a public, unsigned, never-expiring URL.
- **A newly added file MUST be added to `include`, or the upload silently skips it.** This is
  the single most common "I deployed it but it is not there": you add `share.json` to `site/`,
  forget the manifest line, and the upload ships everything except it.
- An **empty** `include` matches everything under the source; once `include` is non-empty, it is
  the complete list.
- `exclude` is tested **before** `include`, and a bare directory name in `exclude` matches that
  name at **any depth** — so never exclude repo directories by bare name (`assets` would drop
  any `assets/` folder inside your bundle too).
- A source's files deploy relative to that source: `"path": "web/dist"` puts
  `web/dist/index.html` at the top of the site. A source may sit outside the repo root
  (`"path": "../shared"`).

**What the upload reads, and what it does not.** `descix site upload` reads the manifest when it
exists, and an explicit `-p <dir>` is then ignored; the run prints
`-p <dir> ignored: the site manifest names the files`. With no manifest it uploads the `-p`
directory, by default `./site` resolved from the directory you run the command in, not from the
repo root: run from a subfolder, it fails with `Upload failed: Directory not found: <subfolder>/site`.
`descix app set-site --static <dir>` does not change what is uploaded. It writes `env.app.site` in
`.descix/workspace.json`, which only `descix serve` reads (§5).

`descix app init` writes `.descix/manifests/site.json`, when the repo has none, with
`"sources": [{ "path": "site" }]` and `"buildCommand": null`, so an app made by `app init` always
ignores `-p`. To ship a build folder, set the source `path` to it, relative to the app root
(`"path": "web/dist"`). `buildCommand` runs in the app root before a real upload, and not on
`--dry-run`: build first, then dry-run (§8).

**A manifest entry that names nothing stops the upload.** A deploy replaces the site, so
`@descix/cli` 6.0.0 exits 1 (as 5.1.0 did), before it asks for a deploy token or sends anything, when a source
path does not exist, a literal `include` entry (no `*`, `?`, `[...]`, `{a,b}` or extglob) matches
no file, a source path is a symbolic link, a symbolic link inside a source is not matched by an
`exclude`, or the manifest supplies no file at all. On a dry run these checks come before
sign-in. Each refusal names every entry with the path it resolved to; `<app root>` below is the
app's folder. A missing source prints:

```
  Upload failed: Site upload refused: the site manifest <app root>/.descix/manifests/site.json names 1 entry that cannot be uploaded. A deploy replaces the site, so uploading without them would remove every server file they supplied.
  missing source: sources[1].path "web/dist" -> <app root>/web/dist (does not exist)
Fix the manifest or create the missing files, then re-run. No deploy token was requested and nothing was uploaded.
```

The other entries print their own line in its place, one per entry:

| The manifest | The entry's line |
|---|---|
| a literal `include` that matches no file | `missing include: sources[0].include[1] "share.json" (source "site") -> no file matches <app root>/site/share.json` |
| the same, written with `./` | `missing include: sources[0].include[2] "./assets/a.js" (source "site") -> no file matches <app root>/site/assets/a.js; drop the leading "./": "assets/a.js"` |
| a source path that is a symbolic link | `source refused: sources[0].path "sitelink" -> <app root>/sitelink is a symbolic link to site; name the real directory or file as the source instead (a source may sit outside the app root), so what is published is what the source names` |
| a symbolic link inside a source | `symlink refused: sources[0] "site" entry "assets/link.html" (<app root>/site/assets/link.html -> ../index.html): a site source may not contain a symbolic link (what it reaches would be published under the link's name); copy the files into the source, or add the target directory as its own manifest source (a source may sit outside the app root)` |

A manifest whose sources supply no file prints instead:

```
  Upload failed: No files to deploy: the site manifest <app root>/.descix/manifests/site.json supplies no file. A deploy of zero files would remove every file of the site, so the upload stops here; the site on the server was not changed.
  Source sources[0].path "empty" (<app root>/empty) is empty: it supplies no files to this deploy.
```

With a `buildCommand`, a dry run that meets a source the build would produce adds
``A dry run does not run the manifest's buildCommand (<buildCommand>), and a source the build produces exists only after it runs: build first (run `<buildCommand>` in <app root>), then re-run the dry run.``
before the last line. These were measured with `--dry-run` on 2026-11-18, each exiting 1. With
`"exclude": ["link.html"]` added, the symbolic link no longer stops the run. A glob `include`
that matches nothing (`images/**`) and a source that exists but holds no file, beside sources
that do supply files, are allowed, and the upload removes the files they supplied before: read
the dry run's **Would remove** list (§8) before every real upload. For `-p <dir>` with no
manifest, a symbolic-link `-p` and a `-p` directory with no files are refused after sign-in
(read from the CLI 6.0.0 code, not run with a signed-in account).

`@descix/cli` 5.0.0 and older skip a missing source or an unmatched `include` without a word,
exit 0, and the upload removes the files that entry supplied before.

### 7.2 Every URL in the bundle is page-relative

Deployed, the App Shell at `https://<app_id>.descix.net/` loads your site from its storage path,
`https://<app_id>.descix.net/prod/<app_id>/site/index.html`. Locally, `descix serve` serves the
same bundle under `/p/<app_id>/`. One hard-coded root-absolute base cannot serve both, so every
URL your build emits must be relative to the page: `./images/logo.png`, never `/images/logo.png`.
A root-absolute path renders the chrome and 404s the payload.

The shell forwards your site's query string and hash (open
`https://<app_id>.descix.net/?x=1#y` and your app receives `?x=1#y`) but not a path — put deep
state in the query or hash. The shell reads them once, when it loads: a later change to the
query or hash in the address bar, or a click on a same-origin `#…` link outside your frame, does
not reach your app until the page is reloaded.

### 7.3 `share.json` — the link-preview card

An optional `share.json` at the top of your site bundle controls how links to your app's host
render in chat apps and social cards. The platform edge injects it into the served page's
`<head>`; when the file is absent, the app serves with the platform's generic head — absence
never breaks the app.

```json
{
  "title": "FRQTL — Impossible things, running",
  "description": "The physics engine that knows no physics equations: interference, gravity and atoms emerge from integer rules, live in your browser.",
  "icon": "images/share/favicon.ico",
  "og_image": "images/share/share-1200x630.png",
  "twitter_card": "summary_large_image",
  "apple_touch_icon": "images/share/icon-180.png"
}
```

| Field | Required | Value |
|---|---|---|
| `title` | yes | a non-empty string |
| `description` | yes | a non-empty string |
| `icon` | no | the favicon path; a non-empty string when present |
| `og_image` | no | the share image path; a non-empty string when present |
| `twitter_card` | no | a non-empty string when present; absent means `summary_large_image` |
| `apple_touch_icon` | no | the home-screen icon path; a non-empty string when present |
| `default_view` | no | the view your app starts in, exactly one of `CodeSite`, `SplitView`, `Chat`, `NoChrome` (case-sensitive); any other value is refused by name at upload from `@descix/cli` 4.2.0 |

The top level must be a JSON object. Values are trimmed, so a value of only spaces is empty. Keys
outside the table are ignored, except `pages` (below). For these fields neither the CLI nor the edge
checks a length, an image size or a path shape; card renderers show a 1200×630 `og_image` best.

**The root card.** The fields above are the card of the host root, `https://<app_id>.descix.net/`
(and of a custom domain mapped to the app), and its `og:url` is always that root. A query or a
fragment does not change it: `/?ref=<id>` and `/?ref=<id>#letter` get the same card as `/` (crawlers
never send the fragment).

**A card per view: `pages`.** To give one view of your app its own card, add it to `pages` and link
to `https://<app_id>.descix.net/<slug>`:

```json
{
  "title": "EGPT",
  "description": "…",
  "og_image": "images/share/share-1200x630.png",
  "pages": {
    "letter": {
      "title": "A letter from the founder",
      "description": "Why EGPT, and why now.",
      "image": "images/letter/card.png",
      "to": "#letter"
    }
  }
}
```

A crawler fetching `/letter` reads that entry's card, with `og:url` `https://<app_id>.descix.net/letter`.
A browser is sent on at once to `to` on the same host with the link's query kept, so
`/letter?ref=<id>` opens `/?ref=<id>#letter` and the referral is captured as for any link.

| Entry field | Required | Value |
|---|---|---|
| slug (the key) | yes | `^[a-z0-9][a-z0-9-]{0,63}$`; not `api`, `apifront`, `mcp`, `oauth`, `assets`, `site`, or an env name (`prod`, `dev`, `demo`, `preview`) |
| `title` | yes | a non-empty string, at most 200 characters |
| `description` | yes | a non-empty string, at most 500 characters |
| `image` | no | a bundle-relative path like `og_image`, at most 512 characters; absent means the root `og_image` |
| `to` | yes | where the link opens on your host, at most 512 characters: a fragment (`#letter`) or a path starting with one `/` (`/#letter`, `/?view=x#y`); a query in `to` comes first, the link's query after it |

At most 200 entries. Refused: a `to` that is a full URL, starts with `//`, contains a backslash,
whitespace or a control character, has a `.` or `..` path segment (`/x/../y`, also `%2e`), resolves
to a path starting with `//`, or points at another page slug (`/letter#x`); an `image` with a
scheme, `//`, `?`, `#`, a backslash, whitespace, or an empty, `.` or `..` segment. The card's
`twitter:card` is the root `twitter_card`. **A refused entry is skipped and its path is served as
if it were not there** (the shell, with the generic head); the other entries and the root card are
unaffected, and nothing tells the crawler. Check each page after upload (below). A path that is not a
slug in `pages`, such as `/letter` before you add it, gets the platform's generic head (title `DeSciX`,
no `og:` tags).

Mint the share link for the page address, so its counts are per view:
`target_identifier: 'https://<app_id>.descix.net/letter'` gives
`share_url: 'https://<app_id>.descix.net/letter?ref=<id>'`.

Check a page after upload (the edge reads `share.json` at most 300 seconds old):
`curl -s https://<app_id>.descix.net/letter?ref=test | grep -E 'og:url|og:title|descix-share-target'` shows
`content="https://<app_id>.descix.net/letter"`, your title, and `href="https://<app_id>.descix.net/?ref=test#letter"`.

**Starting view.** `default_view` needs `@descix/app-sdk` 0.6.0 / `@descix/cli` 4.2.0 or later.
On your app's own face, `https://<app_id>.descix.net/`, the shell paints that view first, with no
`SplitView` frame before it; when the field is absent the shell starts in `SplitView`. Your app
can still change the view at any time with `requestView` or `DeSciX.view.set` (§5.2).

```json
{ "title": "My App", "description": "What my app does.", "default_view": "CodeSite" }
```

A wrong value refuses the upload like any other field:
`share.json: default_view 'FullScreen' is not a view; one of CodeSite, SplitView, Chat, NoChrome`.

Check it after upload: the edge copies the field into the app binding as `defaultView`, so
`curl -s https://<app_id>.descix.net/__descix/app-binding.json` ends in
`"source":"edge","defaultView":"CodeSite"}`. The edge caches `share.json` for up to
**300 seconds**, so a new or changed value can take 5 minutes to appear. No `defaultView` key
means the edge read no valid `share.json` (absent, or invalid: the edge never refuses; it serves
the binding without `defaultView` and the platform's generic head) and the shell starts in
`SplitView`.

The store opens your app by navigating to its face (§8), so this is the view it starts in from the
store too. Under `descix serve` a static site's `share.json` is read into the
local binding the same way, and an invalid file stops the serve with the upload's field-named
error; a site served by its own dev server (`site.port`) carries no default view. The banner's
`First view:` line says which applied; for a dev-server site on port 5180 it reads
`First view: SplitView (shell default; the site declares no default_view)   [share.json: not read: /p/egpt-frqtl is a dev server (site.port 5180); the gateway reads share.json only from a static site]`.

All paths are **bundle-relative** (resolved against your site's storage path). Add `share.json`
**and** its image paths to the `site.json` `include` list, or they do not deploy.

**The upload gate.** From `@descix/cli` 4.1.0, `descix site upload` checks a `share.json` at the
top of the upload set against this table before it asks for a deploy token, so `--dry-run`
refuses too. A file that fails refuses the whole upload, nothing is uploaded, and the command
exits 1, naming the file and the field:

```
  Upload failed: site upload REFUSED: /home/you/my-app/site/share.json does not meet the share.json contract (@descix/app-sdk/share):
  share.json: icon must be a string; got a number
Nothing was uploaded. Fix share.json, or leave it out of the site, then upload again.
```

A missing required field reads `share.json: title is required (a non-empty string)`; a present
optional field that is empty reads `share.json: og_image is empty; it must be a non-empty string`.
The upload gate checks the fields in the table above; it does not check `pages`, which the edge
checks entry by entry when it serves a page.

**Build tooling imports the contract.** `@descix/app-sdk/share` (app-sdk 0.5.0) exports
`SHARE_CONTRACT` (the field table above), `parseShareJson(text)`, `validateShareJson(obj)` and
`SHARE_JSON_FILE`. Both functions return the full bag (absent optional fields `null`,
`twitter_card` defaulted) or throw the same field-named error the upload prints. A theme or
generator that writes `share.json` imports them instead of restating these rules.

**Timing on a first upload:** a missing `share.json` is cached at the edge for **300 seconds**.
If the first request to your host arrived before your first upload of the file, links keep the
generic head for up to 5 minutes — wait it out; nothing is wrong.

**Verify locally:** `curl -sk https://localhost:<Port>/p/<app_id>/share.json` returns your JSON.

### 7.4 `DeSciXAppSDK.js` in a site that is not `<app>/site/`

A plain-script page loads `DeSciXAppSDK.js` from its own site (`<script src="./DeSciXAppSDK.js">`,
§5.2). `descix site init` copies it into `site/` only. Nothing else supplies it: the edge serves no
copy, and a site that does not upload one gets the storage's 404 (`NoSuchKey`) for
`https://<app_id>.descix.net/prod/<app_id>/site/DeSciXAppSDK.js`. When your site is built
elsewhere (a framework's output folder, a folder outside the repo), copy the file from the
installed `@descix/app-sdk` into the folder your manifest uploads, and list it in `include`:

```bash
npm install @descix/app-sdk@0.10.3
cp node_modules/@descix/app-sdk/scaffold/site/DeSciXAppSDK.js web/dist/
```

```json
{ "sources": [ { "path": "web/dist", "include": ["index.html", "DeSciXAppSDK.js", "assets/**"] } ], "buildCommand": null }
```

The dry run then lists `+ DeSciXAppSDK.js (36.9KB)`. A build that empties its output folder
deletes the copy, so copy it after the build, or keep it in the folder the build copies verbatim
(Vite's `public/`). The file is generated for one `@descix/app-sdk` version: copy it again when
you upgrade. Build tooling reads its path from the package,
`import { SITE_SCAFFOLD_BRIDGE } from '@descix/app-sdk/scaffold'`.

## 8. Deploy the site

Always dry-run first and read both lists:

```bash
npx -y -p @descix/cli@6.0.0 descix site upload -a <app_id> --dry-run
```

A run against the test app `powch-sdktest` printed:

```
env: prod (.descix/workspace.json env.apiUrl) https://descix.net

  App repo: <your app repo> (this workspace's app)
  Site manifest: <your app repo>/.descix/manifests/site.json
  Build env: base=/prod/powch-sdktest/site/, gtm=GTM-5NT5X5WK


  Site Upload: powch-sdktest → GCS

  Source: manifest (<your app repo>/.descix/manifests/site.json)
  Target: {env}/powch-sdktest/site/ (flat; community resolved server-side)
  Git: main @ c347ce6

  Found 9 files


  Dry run - would upload:
  + DeSciXAppSDK.js (36.9KB)
  + assets/index-BKyLtyTL.css (3.1KB)
  + assets/index-CFLAYZhA.js (191.1KB)
  + assets/probe-gYJRZvH3.js (21.5KB)
  + assets/probe-kLS-m58l.js (2.3KB)
  + assets/secp256k1-DchZ8dIa.js (30.3KB)
  + index.html (0.6KB)
  + probe.html (2.9KB)
  + share.json (0.3KB)

  Would remove from the server (in the last deploy, not in this build):
  - assets/index-BlTav8T5.css
  - assets/index-D3-jQEKu.js
  - assets/secp256k1-g0DEOCdQ.js

  Site URL: /prod/powch-sdktest/site/index.html
```

`Target:` names the storage prefix with `{env}` written literally; the server fills in the
environment and finds the community from the app id. The upload list is your whole allowlisted
build. Once it lists files, the dry run prints one of three remove lines:

| Line | Meaning |
|---|---|
| `Would remove from the server (in the last deploy, not in this build):` then one `- <path>` per file | after the real upload these files are no longer served |
| `Would remove: none (every file of the last deploy is in this build)` | nothing is removed |
| `Would remove: unknown — the server returned no previous deploy manifest (first deploy, or manifest unreadable)` | the dry run cannot say; on a first deploy there is nothing to remove |

Read the remove list for files you still need: a glob `include` that matches nothing is allowed
and its old files are removed (§7.1). A manifest that passes the §7.1 checks needs a login for the
dry run.

**The dry run does not build.** With a `buildCommand` in the manifest, the dry run prints
`Dry run - skipping build (<buildCommand>, cwd <your app repo>); files are listed from what is on disk now`
and lists the build output already on disk. The real upload runs the build first. So when you
changed a page since the last build, the files listed are the old build's: a bundler's renamed
chunks (`assets/index-<hash>.js`) are uploaded and the old ones removed by the real upload,
though neither shows in the dry run. A source that only the build creates is refused by the dry
run until it exists (§7.1). Run the build yourself before the dry run when you want the lists to
match the upload.

```bash
npx -y -p @descix/cli@6.0.0 descix site upload -a <app_id>
```

The receipt ends with `Site uploaded successfully!`, the file count, the removed paths, and
`Site URL:`. The deploy records your git branch and commit.

**Order guarantee:** every file of the new build is uploaded FIRST; removals happen only at the
confirm step after all uploads succeed, and if any upload fails the deploy is not confirmed and
nothing is removed from the server. So a build-stamped directory (`pub/<build>/…`) is fully
present before the previous build's directory is pruned — only same-path files (like
`index.html`) are overwritten in place during the upload window. Then:

```bash
npx -y -p @descix/cli@6.0.0 descix site status -c <community> -a <app_id>
```

```
📊 Site Status: egpt/egpt-frqtl

  URL: /prod/egpt-frqtl/site/index.html
  Deployed: 2026-10-03T19:47:43.803Z
  By: pMMQNik5xfgC-gj-xmoQpQ1_AYY
  Git: main @ 4c2b1dd
  Files: 790
```

`Git:` is your rollback target — check the sha belongs to this repo
(`git cat-file -e <sha>^{commit}` exits 0). Rollback is `git checkout <sha> -- site`, dry-run,
upload, then restore your branch's `site/`.

**Verify — served equals built.** A curl of the host root returns shell HTML for any host, even
a nonexistent app, so it proves nothing. Hash a served file against your local build instead:

```bash
shasum -a 256 site/index.html
curl -fsS https://<app_id>.descix.net/prod/<app_id>/site/index.html | shasum -a 256
```

The hash covers the plain `curl` request above (curl's default `Accept: */*`), or the stored
object at `https://storage.googleapis.com/descix-assets-public/prod/<app_id>/site/index.html`.
An HTML fetch with a browser `Accept: text/html` header returns the page plus one injected
`<script … static.cloudflareinsights.com/beacon.min.js …>` before `</body>` — never hash that
response raw. To prove served equals built for an HTML file, compare your file with the plain
`curl` response or with the stored object, never with what a browser receives.

The two hashes are equal. Then open
`https://<app_id>.descix.net/` in a browser — that URL is the app; the `/prod/...` path is only
its storage — and exercise its main function.

**The analytics script on every HTML page.** That injected script is Cloudflare Web Analytics,
added by Cloudflare at the edge to HTML responses on DeSciX hosts. It is not in your upload, not
in the stored object, and not part of `@descix/cli` or `@descix/app-sdk`; your app cannot turn it
off. In a browser it sends page-load reports to `https://<app_id>.descix.net/cdn-cgi/rum`. A
captured report carried the page URL without its query and fragment (a page opened with
`?probe=q1#frag` was reported without either), the navigation type, the browser engine and
version, the operating system version, JavaScript heap sizes, paint and network timings, a
page-load id and the site token. Not known: what else it sends on other pages or later in a
visit, what Cloudflare keeps, and who reads it. No DeSciX command or `@descix/app-sdk` surface
reports its data to you.

**Where your site runs.** Your app opens at its own face, `https://<app_id>.descix.net/`, or at
a custom domain mapped to the app. A copy of the App Shell bound to your app runs there and frames
`https://<app_id>.descix.net/prod/<app_id>/site/index.html` on that same origin. The store at
`https://descix.net/` opens your app by navigating the tab to its face; it does not frame it.
Your site's files are served only on your app's own host: the same path on `https://descix.net/`
or on another app's host answers `404` with the body `Not found on this host`. Only the
platform's own apps, listed in Cloud's `PLATFORM_APPS` config key, are framed on `descix.net`
itself (for example `daita` and `daita-docs`), and an app you publish is never one of them.
`https://daita.descix.net/` redirects to `https://descix.net/`. The shell renders the top bar, the chat (both dropped in `NoChrome`) and
the Powch panel around your frame, and Powch is always the shell's own frame at
`https://powch.descix.net/`, never a frame inside your site. Your site renders only itself and
reaches the shell through `DeSciXAppSDK.js` or `@descix/app-sdk` (§5.2). Measured on PROD on
2026-12-26 UTC with `curl -sI`:

```bash
curl -sI https://egpt.descix.net/prod/egpt/site/index.html             # HTTP/2 200, text/html
curl -sI https://descix.net/prod/egpt/site/index.html                  # HTTP/2 404, text/plain
curl -sI https://egpt-godsworld.descix.net/prod/egpt/site/index.html   # HTTP/2 404, text/plain
curl -sI https://daita.descix.net/                                     # HTTP/2 301, location: https://descix.net/
```

The store's choice between navigating and framing was read from the shell served at
`https://descix.net/` on 2026-12-26 UTC; it has not been watched in a browser.

**Sign-in is per host.** Powch issues a session to one origin, and it lives in that origin's
storage. A page on one app's host cannot read another host's session, so a member signed in on
`https://descix.net/` or on another app's face is not signed in on yours until they sign in
there. On a `descix.net` subdomain that sign-in is first-party and takes one approval on the Powch
panel; on a custom domain it takes the passkey. Read from the platform source, not run with a
signed-in account.

**What your page can call.** Your page reaches the platform through the shell on its own host
(`DeSciX.call`, §5.3), with the signed-in member's session. There is no per-app command
allow-list: your page can call any command its signed-in member can. Decide anything of value on
a server (your app's own service, §9), never from an answer read in the page.

### 8.1 How your files are cached — what the browser actually gets

Every uploaded file gets a cache policy from its NAME, bound at upload time, and the edge
passes it through to the browser unchanged (measured per class on the live host):

| File class | Cache-Control (bound at upload, served verbatim) | What a browser holds it for |
|---|---|---|
| `*.html` — by extension, at any depth (`index.html`, `pub/experiments/<id>/index.html`, …) | `no-cache, no-store, must-revalidate` | never cached — every visit refetches |
| Vite build output: a file directly in the site's top-level `assets/` folder named `<name>-<hash>.<ext>`, the hash exactly 8 characters of `[A-Za-z0-9_-]` (`assets/index-DDsCZauW.js`) | `public, max-age=31536000, immutable` | a year — a new build emits new names, nothing to bust |
| Any file under a `pub/<build>/` folder, `<build>` 8 to 40 hex characters (`pub/3f9c2a1b/engine.js`) | `public, max-age=31536000, immutable` | a year — a new build is a new folder |
| Everything else, including hashed-looking names anywhere else (`app-assets/index-DDsCZauW.js`, `lib/assets/…`, `frqtl-web-project.js`, `favicon.ico`, `manifest.webmanifest`, JSON, …) | `public, max-age=300, must-revalidate` | up to **5 minutes** stale |

Design for the third row:

- **Content-hash the WHOLE module graph.** A hashed file is immutable AND atomic per release —
  a browser can never mix two builds, because every URL changes. Bundlers (Vite) do this for
  you.
- **A `?v=<build>` stamp on your entry URLs is NOT enough** for an ES-module or import-map
  graph: the stamp busts only the files you stamp, and a module's own *relative imports* carry
  no stamp — so mid-release, a fresh entry can still import a stale dependency. If you
  cannot hash filenames, put the build id in a **directory** (`pub/<build>/...`, `<build>` 8 to 40
  hex characters, such as a git sha): relative imports inside the tree keep working, every URL in
  the graph changes together, and the folder is cached immutable.

Headers are per-object and set at upload, so re-uploading refreshes the stored policy — but the
browser TTL you must design for is the edge's, above.

`site upload` (not a preview upload) also purges the edge: it evicts every uploaded non-HTML file,
and every file the upload removed, from the Cloudflare cache. The upload response carries the result
as `purge {status, attempted, purged}`, plus `failed` naming each batch that did not purge. The CLI
prints it as one line, `edge purge: ok, 33/33 cache keys` (each stale path is purged once plain and
once per page origin, so the count is cache keys, not files). When the purge is not complete, or
the response carries no receipt, the command prints the failed batches and exits non-zero: the
deploy is confirmed, but the edge may serve stale copies until their cache TTL, and re-running the
same `site upload` re-purges every file. Two limits:

- A name in the 5-minute class (`manifest.json`, `favicon.ico`, `share.json`, …) can still be served
  stale from one Cloudflare location for up to 300 seconds after the purge. Vite build output in
  `assets/` and `pub/<build>/` files never are: a new build changes their URLs.
- A browser that already holds a file keeps its own copy for the file's TTL; the purge clears only
  the edge. A name you will ever change must not be in a year-long class.

### 8.2 Take a site down

To take a site down, upload a one-page site. Put the page in a folder of its own, point the
manifest at it, dry-run, then upload:

```bash
mkdir -p ended
printf '<!doctype html><meta charset="utf-8"><title>Ended</title><p>This app has ended.</p>\n' > ended/index.html
```

```json
{ "sources": [ { "path": "ended", "include": ["index.html"] } ], "buildCommand": null }
```

```bash
npx -y -p @descix/cli@6.0.0 descix site upload -a <app_id> --dry-run   # every other file is under Would remove
npx -y -p @descix/cli@6.0.0 descix site upload -a <app_id>
```

With no manifest, `-p ended` does the same. The upload removes every other file and purges each
from the edge (§8.1), and `index.html` is never cached, so the host shows the one page at once.
Leaving `share.json` out also returns links to the platform's generic card within 300 seconds
(§7.3).

`descix site delete -c <community> -a <app_id>` also exists. With the command-surface cache that
`descix login` or `descix whoami` writes, `descix site --help` does not list it (measured with
PROD's class for `delete_site_files`; the cache write itself was read from the CLI code, not run
with a signed-in account; §2.1). `descix --admin site --help` lists it, and the command runs
either way. It asks
`Delete site for <community>/<app_id>? (y/N)` (`--confirm` skips the question), deletes the
uploaded files and prints `Files removed: <n>`. It does not purge the edge: the shell at
`https://<app_id>.descix.net/` still renders, its frame gets the storage's raw 404, and copies the
edge holds of other files can be served until their cache time runs out (§8.1). Use the one-page
upload above unless you need the files gone from storage.

## 9. The app's own service

An app is expected to run its own service. The platform gives every app single sign-on (Powch),
entry control (invites, purchases), app records, knowledge bases, media, site hosting, the command
mesh that routes a call to the service that owns the command, and the connector that lets an MCP
client call it. The app owns the rest: a hosted service in `microservice/`, its users' data, the
rules about who may do what, and its own commands, which it declares in the service manifest, the
`manifest.json` of that folder. A page, the CLI and an MCP client all reach those commands the same
way they reach the platform's own. An app that is only pages and a knowledge base needs no service;
an app that keeps anything per user, or decides anything on a user's behalf, does.

**What the platform holds, and what your app owns.** The platform's capabilities are generic and
the same for every app: sign-in and payments through Powch, entitlements, AI credits, app records
as a simple store, media and knowledge bases. What is specific to your app is yours: its inventory
of in-app purchases, its user roles, and any data that needs a real database or a large scale.
Powch gives your users single sign-on and payments, not an inventory of what your app sells and
not roles per app. App records are a small generic store (§9.4), not a database for a
sophisticated or massively scaled app. Do not expect the platform to add a model specific to your
app, and do not ask for one: an app with these needs runs its own service (§9.1) and its own
database, and using cloud services outside the platform for what the platform lacks is by design.

The service uses a third published package, `@descix/cloud-core` (2.4.0 on npm): the config
bootstrap, the check of the platform's signature on each call, and the client the service calls
the platform with.

What belongs in the service: per-user data, who may do what inside the app, state rules (what may
follow what, limits, one use only), audit fields such as who wrote or decided something, and
secrets. The platform decides entry to the app, not acts inside it.

A statement below marked "measured" was run against production or the published packages. Every
other statement about the platform's side was read from the platform code, not run.

### 9.1 Scaffold the service

```bash
npx -y -p @descix/cli@6.0.0 descix app set-port -a <app_id> -p 3917
npx -y -p @descix/cli@6.0.0 descix microservice init -a <app_id>
```

`set-port` writes `env.app.microservice.port` in `.descix/workspace.json`. Without it
`microservice init` stops with `❌ App '<app_id>' has no microservice.port in workspace.json.`
and exits 1.

`microservice init` copies 19 files into `microservice/` (an empty `microservice/` from `app init`
is accepted) and writes your app id, community and port into `manifest.json`,
`defaults-config.json` and `package.json`. It then exits 1 on a 6.0.0 login, after the files are
written (§9.7). What you edit:

| File | What it is |
|---|---|
| `manifest.json` | the service manifest: the service's name and app, and every command it has (§9.2) |
| `apiFront.js`, in the service's `services` folder | the router; its `commandRegistry` maps each command name to a handler file |
| the files of `commandHandlers`, beside it | the handlers: each file exports `commands`, one `async (params) => reply` per command |
| `app.js` | the entry point; it mounts the router with `mountMeshApi(app, apiRouter)` |
| `defaults-config.json`, `defaults-config-prod.json` | non-secret config; the prod file carries `CORE_API_URL` |

Then `npm install` in `microservice/`. Add that folder's `node_modules/` and `dev-overrides.json`
to your `.gitignore`: the published scaffold carries no `.gitignore` of its own.

### 9.2 Declare the commands

A command exists when it is in three places under one name: an entry in `manifest.json`
`commands`, a line in `commandRegistry`, and a function in the handler file. The manifest entry is
what the platform reads:

```json
"notes_save": {
  "handler": "notesCommands.notes_save",
  "description": "Saves the signed-in caller's own note.",
  "guestAllowed": false,
  "mutating": true,
  "inputSchema": {
    "type": "object",
    "properties": { "text": { "type": "string", "description": "The note, at most 4000 characters." } },
    "required": ["text"],
    "additionalProperties": false
  }
}
```

- `inputSchema.properties` is the whole list of parameters your handler receives. The platform
  builds the body it sends you from that list, and a call with any other parameter is refused
  before it reaches you: `400 INVALID_PARAMS`, `unknown parameter 'extra'. Accepted parameters: …`
  (measured on PROD against the reference service of §9.6).
- `guestAllowed: false` refuses a caller with no session at the platform: `401`,
  `Missing user_id or access_token for PWA authentication.` (measured on PROD).
- `mutating` says whether the command changes anything. Only an explicit `false` is a read; a
  command that declares nothing counts as a write. It decides what an MCP client may call (§9.5).

Every other key an entry may carry, with its type, is in `MANIFEST_COMMAND_KEY_TABLE`, exported by
`@descix/cloud-core/manifest`; registration refuses a key of the wrong type with
`MANIFEST_INVALID`. A command name has one owner on the whole platform: a name the platform or
another service already has is refused `409 COMMAND_NAME_OWNED`, and a service name another app
registered `409 SERVICE_NAME_OWNED`. Prefix your commands with your app's name. The manifest
declares no domain: the platform derives `<app_id>.descix.net` and sends each call to
`https://<app_id>.descix.net/api/<command>`.

### 9.3 The caller: take identity only from the signed context

The user signs in once, to DeSciX, through Powch (§5.4). Your service never sees a password, a
passkey or a session. On every call the platform attaches `_descix` to the body and signs it:

- `_descix.user` is `{ id, email, wallet_address }` for a signed-in caller and `null` for a guest.
  `id` is the platform user id: key your own user table by it.
- `_descix.entitlements` holds your app's id only when the app is invite-only and the platform let
  this caller in; otherwise it is `[]`.
- `_descix.write_window` is present only when the call came through the connector inside an open
  write window over your app (§9.5).

`mountMeshApi` verifies the signature before any handler runs. A deployed service boots only with
`"MESH_CTX_VERIFY_MODE": "enforce"` (the scaffold's `defaults-config.json` sets it), and it answers
an unsigned call `401` with
`{"success":false,"error":"Mesh context verification failed: Missing _descix context","code":"MESH_CTX_MISSING"}`
(measured on the reference service). Do not mount `/api` yourself.

Read the caller from `params._descix.user.id` and from nowhere else. A parameter is chosen by the
caller: a `user_id` in the body proves nothing, and neither does a header. A handler that needs a
signed-in user checks for one itself and answers a refusal in the reply's own shape,
`{ status: 'ERROR', code, statusCode, message }`; a successful reply is
`{ status: 'OK', message: { … } }`.

### 9.4 Keep records behind the service

App records (`descix app records`, the `app_records_*` and `app_record_entry_*` commands) have no
per-user isolation, and a stored record carries no field that names who wrote it: `file_id` is
the caller's key, the platform stamps `community_id`, `app_id`, `kb_id` and `received_at`, and
everything else is what the writer sent. An app that needs per-user rows or a writer stamp
enforces both in its service:

1. **The service is the only writer.** It calls the record commands as its own account, with
   `createServicePrincipalClient` from `@descix/cloud-core/service-principal`, and builds every
   row itself: the key from `_descix.user.id`, and any `written_by` or `decided_by` field from the
   same signed id.
2. **The page cannot go around it.** An admin of the app turns the switch on once:

   ```bash
   npx -y -p @descix/cli@6.0.0 descix mcp execute --tool update_app --params '{"app_id":"<app_id>","records_service_only":true}'
   ```

   Not run from the CLI. What the switch refuses, and to whom, is in the sentence the record
   commands publish (measured on PROD through `tell-me-how`); the README below quotes it.

The `@descix/app-sdk` README section "Records your hosted service owns" owns this contract: who
may call the record commands, `CORE_API_URL` per environment, what `invoke` rejects with, and a
complete handler file. It ships in the package, at `node_modules/@descix/app-sdk/README.md`.

**Table names and record ids.** In every `app_records_*` and `app_record_entry_*` command, `kb_id`
and each record id (`file_id`, and every entry of `ids` and `file_ids`) is one plain name, never a
path: a non-empty string of at most 1500 bytes with no `/`, no whitespace at either end and no
control character, and not `.`, `..` or of the form `__x__`. A name that breaks this is refused
`400 APP_RECORDS_SELECTOR_INVALID`. Send the string `"42"`, never the number `42`: a number as
`kb_id`, or as an entry command's `file_id`, is refused `400 INVALID_PARAMS`. An empty `file_id` in
a put or an entry command is refused without the first code. A media path (§10.1) is not a record id
and keeps its `/`.

**Proposals: the exception.** The platform enforces who writes and reads the table `proposals` of
any app, which holds what visitors send with the shell's "Make a proposal" form. A signed-in user writes only their own proposal. Only
an admin of the app (its owner, an app group admin, the community's owner or manager, a platform
admin) reads, decides or deletes one; anyone else gets `403 PROPOSAL_ADMIN_ONLY`, even for their own.
The app's service account is refused `403 SERVICE_PRINCIPAL_TYPED_TABLE`, and `records_service_only`
also stops visitors' proposals (`403 RECORDS_SERVICE_ONLY`). An admin decides with `app_records_put`:

```json
{ "app_id": "<app_id>", "kb_id": "proposals", "records": [{ "file_id": "<file_id>", "type": "proposal",
  "status": "awarded", "award": { "amount": "250", "token": "EGPT", "for": "Lesson plan" } }] }
```

- `status` is `new`, `accepted`, `declined` or `awarded`; `note` is optional. `awarded` requires `award` in the same write, and no other status accepts it. The platform stamps `decided_by` and `decided_at`. Sending either, or using `app_record_entry_create`, `_update` or `_delete`, is refused `400 PROPOSAL_FIELD_INVALID`.
- `awarded` is final: another decision, or a delete, is refused `409 PROPOSAL_AWARDED_FINAL`. An exact repeat of any decision writes nothing and answers `unchanged: true`. The author can edit only while the status is `new` (`409 PROPOSAL_DECIDED_LOCKED`).
- Decide from a page inside the shell (`DeSciX.call`) or the CLI (`descix mcp execute`). A connector session on PROD is refused `403 SCOPE_DENIED`.
- Read with `app_records_query`, or `app_records_get` with `file_ids: ["<file_id>"]` and `fields: ["status","award","decided_by","decided_at"]`; an unknown id answers `records: []`. `get_proposal_form` returns the full contract under `decision`.

### 9.5 Register, deploy, and where the commands appear

**Write the service README.** Copy `templates/SERVICE_README_TEMPLATE.md` to
`SERVICE_README_<app_id>.md` in `microservice/` and describe each command as the template lays
out. The platform indexes this file for discovery (`tell-me-how`).

**Register the manifest**, as the app's owner, from `microservice/`:

```bash
npx -y -p @descix/cli@6.0.0 descix microservice register -r ./SERVICE_README_<app_id>.md
```

The platform admits the app's owner, a platform admin, or the service's own account for its own
app; it stores the manifest, sets the app's `api_base_url` to `https://<app_id>.descix.net` and
indexes the README. A deployed service can register itself at each start instead, with
`createServiceBootstrap` from `@descix/cloud-core/service-bootstrap`; the reference service does,
and its health reply carries the outcome.

**Deploy.** `descix microservice --help` lists `init`, `register`, `health` and `restart` with
PROD's entry in the command-surface cache (§2.1); with no entry for the origin, or with `--admin`,
it also lists `vectorize`, `list` and `reload`. There is no deploy verb, and `restart` is for a local service on the dev
environment. A deploy to production is a platform act: apply the wall rule at the top of this
page and hand the platform team the repository, the commit, and the names in `service.secrets`.
What that deploy does with your directory:

- it ships the git-tracked files of `microservice/` only, and never `app.yaml`, `.env*`,
  `dev-overrides*.json`, `wallet.json`, `*.pem` or `*.key`;
- it generates its own Dockerfile; the scaffold's `Dockerfile` is not used;
- the service runs on Cloud Run as an account the platform derives for your app, and that account
  is the one §9.4's client calls as;
- each name in `manifest.json` `service.secrets` is mounted as the file `/secrets/<name>/value`.
  The manifest carries names only, never a value.

**See it.** After the deploy, with the service name of your manifest (`service.name`, your app
id from the scaffold):

```bash
npx -y -p @descix/cli@6.0.0 descix microservice health <app_id>
```

Measured on PROD for the reference service of §9.6, `descix microservice health egpt-fatswarm`
prints `✅ Microservice 'egpt-fatswarm' is healthy`, `Status: 200` and
`Data: {"status":"OK","version":"1.0.0","registration":"ok"}`, the service's own health body.
`descix microservice list` (every registered service with its domain, command count and status)
is for platform admins: the platform classes its command, `list_services`, admin-only.

**Where the commands appear.** One registration serves all three callers:

| Caller | How it calls | What it gets |
|---|---|---|
| your page | `await DeSciX.call('notes_save', { text })` | the platform's whole reply, `{ status, auth_status, message }` (§5.3) |
| the CLI | `descix mcp execute --tool notes_mine --params '{}' --json` | the same reply |
| an MCP client on the connector (§4) | `tell_me_how` finds the command, `execute_remote_command({ command, params })` runs it | the same reply |

Measured on PROD as an admin of the reference app:
`descix mcp execute --tool fatswarm_cells_offer --params '{}' --json` printed `"status": "OK"`,
`"auth_status": "AUTHENTICATED"` and `"message": { "purchase": "off", "legs_open": [] }`.
`tell-me-how` answers each command it finds with `"invocation": { "method": "execute_remote_command", … }`
(measured on PROD through the CLI). On the connector a read (`mutating: false`) runs at once. A
write is refused `403 WRITE_WINDOW_REQUIRED` while no write window is open: a person approves one
with their wallet, for at most 10 minutes. A service write runs through the connector only when
the manifest marks it `ownerOperable: true` (valid only on a mutating command) and an admin of
the app calls it inside a window over the app; the platform then passes the window to your
handler as `_descix.write_window`. Your page and the CLI call with the user's own session and
need no window.

**A folder of content.** An app that offers files to MCP clients (§10.1, "A folder of content for
MCP clients") adds one command of its own that returns the index, for example `notes_pages`,
`mutating: false`. A client then finds the content through the app's commands, and the handler
decides which entries this caller sees.

### 9.6 Worked references

- **`daita-notes`**, in the `@descix/app-sdk` README section "Records your hosted service owns":
  one note per user in app records, two commands, the complete handler file and the page's calls.
  It is the smallest service that follows this section.
- **`egpt-fatswarm`** (community `egpt`), a service running on PROD: nine commands, a guest read,
  signed-in commands that check the caller from `_descix` alone, operator commands, a mounted
  secret, the service's own account calling the platform, and registration at start.
  Its health body is in §9.5. Its commands and their rules are
  described in its service README, `SERVICE_README_egpt-fatswarm.md`, in the `microservice/`
  folder of the app's repository.

### 9.7 Known limits

- **`descix microservice init` exits 1 on a 6.0.0 login.** The scaffold is written; the command
  then prints `❌ Microservice scaffold added (19 files) WITHOUT a developer credential:` and why:
  a 6.0.0 login carries no wallet signature. The scaffold is usable: a service calls the platform
  as its own account (§9.4). The message's last line, `per-app service accounts replace the
  developer signature and are not available yet`, is out of date: the reference service runs as
  one. Measured with no login in the workspace, where the reason printed is
  `there is no wallet.json in this workspace`.
- **The scaffold's `mcpClient.js` cannot call the platform from a 6.0.0 login.** It needs
  `DEVELOPER_WALLET_ADDRESS` and `DEVELOPER_SIGNATURE` and throws
  `Developer credential missing` without them, so the scaffold's `sample_analyze` fails. Replace
  it with `createServicePrincipalClient` (§9.4).
- **The service does not start on your machine in a production-pinned repository.**
  `node app.js` exits 1 with `[CloudConfig] FATAL: .descix/workspace.json env.environment is
  "PROD"`; measured with `@descix/cloud-core` 2.4.0. `descix serve` sends `/apifront` to
  production, which routes your commands to the deployed service, not to a local one. Test
  handlers as functions: call `commands.notes_save({ text, _descix: { user: { id: 'u1' } } })`
  from a unit test.
- **Only `/api/` reaches the service through `<app_id>.descix.net`.** On the reference service,
  `https://egpt-fatswarm.descix.net/api/health` answers 200 and
  `https://egpt-fatswarm.descix.net/health` answers 404 from the site (measured). The scaffold
  serves health at `/health` and declares `"healthEndpoint": "/health"`: serve it at `/api/health`,
  registered before `mountMeshApi`, and declare `"healthEndpoint": "/api/health"`.
- **`DEBUG_LOCAL: true` stops a deployed service.** The scaffold's `defaults-config.json` sets it,
  and `@descix/cloud-core` refuses to boot on Cloud Run with
  `[CloudConfig] FATAL: DEBUG_LOCAL=true on a managed cloud runtime`. Add `"DEBUG_LOCAL": false`
  to `defaults-config-prod.json`, as the reference service does.
- **A guest call to an invite-only app is refused whatever the command declares.** A
  `guestAllowed: true` command of the invite-only reference app answers a caller with no session
  `401 AUTH_REQUIRED`, `app 'egpt-fatswarm' is invite-only: sign in with the email address you
  were invited at.` (measured on PROD).

## 10. List it, and discover the rest

Your app exists and is yours the moment `app init` returns, but it is **unlisted**: visible to
you, invisible in the store. The owner lists it:

```bash
npx -y -p @descix/cli@6.0.0 descix app set-listed on -c <community> -a <app_id>
```

The receipt prints `listed: true` read back from the server. The store is rebuilt from a bundle
cached for five minutes, so the change appears within five minutes, not instantly. Your app
shows in the store only if its community is listed too — a platform act; ask if it is not.

`descix app --help` lists the other app verbs: `set-name` (the display name), `invite` (invite
links), `media-upload`, `media-list`, `media-delete` and `media-link` (media files, 200 MB per app, §10.1) and
`records` (structured records on the app data plane, apart from the KB; an app that keeps
per-user rows puts them behind its service, §9.4).

For everything this page does not cover — backend commands, payments, model tuning, anything —
ask the platform itself:

```bash
npx -y -p @descix/cli@6.0.0 descix tell-me-how "how do I deploy my site"
```

It answers with the callable tools for your entitlements and their usage. That verb, plus this
page, is the whole handbook; when neither answers, apply the wall rule at the top of this page.

### 10.1 Media files

Media files (images, audio, video, data, scripts your pages load at runtime) are not part of the
site bundle. Every media verb addresses one of the app's two media spaces: the public space by
default, or the private space with `--private` (below). `@descix/cli` 5.0.0 and later send that choice as
`visibility` on every call; the platform refuses a media call without it with 400
`VISIBILITY_REQUIRED` and the message
`visibility is required: send "public" or "private". Use the @descix/cli release that sends visibility to upload, list or delete app media.`,
which is what 4.4.0 and older get. The refusal and its message were read from the platform code
deployed on PROD, not run with a signed-in account. Upload with `app media-upload`:

```bash
npx -y -p @descix/cli@6.0.0 descix app media-upload -a <app_id> -f cover.png --prefix shows
# ✅ Uploaded 1 asset(s).
#     shows/cover.png
#       public_url: https://<app_id>.descix.net/assets/shows/cover.png
#
#   Storage: 0.0 MB / 200.0 MB used
```

- **Path.** In the public space each file goes to `{env}/<app_id>/assets/<--prefix/>basename`:
  its basename, under the `--prefix` folder if you give one. `--json` prints the same references
  for scripts.
- **Content type** comes from the file extension: `.png` → `image/png`, `.json` →
  `application/json`, `.js` and `.mjs` → `text/javascript`; an extension the CLI does not know
  goes up as `application/octet-stream`.
- **URL.** Use the `public_url` the receipt prints, `https://<app_id>.descix.net/assets/<path>`.
  The same file is also served in path form on `descix.net` and on your app's own host,
  `https://descix.net/prod/<app_id>/assets/<path>`; on another app's host the path form answers
  `404` with the body `Not found on this host`.
  A bare `/assets/<path>` resolves against the host's own app: on another app's host it is a 404,
  and on `descix.net`, which is `daita`'s host, it answers with `daita`'s media. Responses carry
  `access-control-allow-origin: *`, so a page on another origin loads the `public_url`
  cross-origin; your own site's pages, on your app's face, load it same-origin. The path form adds `Content-Security-Policy: sandbox` and
  `X-Content-Type-Options: nosniff`: an HTML or SVG file opened there as a page runs sandboxed,
  while images, scripts, fonts and `fetch()` loads are unaffected; the `public_url` adds neither.
  An `.html` file goes up as `text/html`, and at the `public_url` it is served with no
  `Content-Security-Policy`, `X-Frame-Options` or `Content-Disposition`: it runs as a page on the
  app's own origin, unsandboxed.
- **An HTML page that acts for the visitor.** A media page opened by itself has no shell above it,
  so `DeSciX.call` finds no bus and throws. A page that needs the visitor's session is a page of
  the app's site ([§8](#_8-deploy-the-site)): the shell frames only the site's `index.html`. A
  media page framed by a site page loads the bridge by its absolute path,
  `/prod/<app_id>/site/DeSciXAppSDK.js`; the code supports this, but no test or example exercises
  it, so a site page is the proven path. An app with no site shows the shell's frame around a
  missing page, because its site index is a 404: an app whose users act from a page needs a site,
  `descix site init` then `descix site upload`. `descix app set-site` writes only the local
  workspace file. A link to a page inside the app carries the page in its query or hash, or uses
  a share.json `pages` entry: the shell hands its frame those, never a path
  ([§7.2](#_7-2-every-url-in-the-bundle-is-page-relative),
  [§7.3](#_7-3-share-json-—-the-link-preview-card)).
- **Caching.** A media file is served `Cache-Control: public, no-cache`, so a replaced file is
  visible at once. A file last uploaded before 2026-11-11 20:27 UTC still carries
  `public, max-age=3600`: after its first re-upload, its old copy can show for up to an hour.
- **Listing.** `app media-list` prints each object's `path`, size, `content_type`, `updated` and
  `public_url`, then the app's total against its quota. `--prefix <folder>` lists only that
  folder, and its total is then the folder's, not set against the quota. `--json` prints the
  server's listing unchanged.

  ```bash
  npx -y -p @descix/cli@6.0.0 descix app media-list -a <app_id> [--prefix <folder>] [--json]
  ```

- **Deleting.** `app media-delete` takes one or more paths as `media-list` prints them, one server
  call per path. A path that does not exist is reported as not found and the rest still run; the
  exit code is 1 only when a call fails. It ends with
  `<N> deleted, <M> not found, <bytes> bytes freed (<MB> MB)`. `--dry-run` deletes nothing and
  reports what would be deleted and the bytes it would free. A delete
  purges the edge's copy; when the purge fails the object is still deleted and the CLI prints a
  warning that the edge may serve its copy until that copy expires.

  ```bash
  npx -y -p @descix/cli@6.0.0 descix app media-delete -a <app_id> shows/cover.png --dry-run
  npx -y -p @descix/cli@6.0.0 descix app media-delete -a <app_id> shows/cover.png
  ```

- **Quota.** Your app has 200 MB across both spaces. Every object you upload counts against it
  until you delete it; re-uploading a path replaces that path's size rather than adding to it.
- **The private space.** `--private` on `media-upload`, `media-list` and `media-delete` addresses
  the app's private space. A private object is never served at a public URL: the upload receipt and
  `media-list --private` print each object's `ref`, `asset:<app_id>/<path>`, where the public
  space prints `public_url`. Store the `ref`. `media-delete --private` prints
  `(private: no edge purge)` for each deleted object, because a private object is never on the
  edge. To read one object, ask for a link:

  ```bash
  npx -y -p @descix/cli@6.0.0 descix app media-link asset:<app_id>/shows/cover.png
  ```

  It prints a signed URL valid for 300 seconds, then `expires: <time>`; `--json` prints the
  server's `{ ref, url, expires_at }`. The CLI never stores the link: ask again when you need the
  object. The link is issued to the app's admins (its owner, or a community or platform admin) and
  to a user the app owner granted access to; buying or joining the app does not admit a caller,
  and a caller without access is refused 403 whether or not the object exists. A `ref` that does
  not start with `asset:` is refused before any call. That buying or joining does not admit a
  caller, and the 403, were read from the platform code deployed on PROD, not run with a
  signed-in account.
- **Locally.** `descix serve` has no `/assets` route. The absolute `public_url` works unchanged
  from `https://localhost:<Port>/` and reads the deployed objects.

#### A folder of content for MCP clients

An app that offers a set of files to MCP clients (page templates, worksheets, data files) keeps
them in one media folder, `pages/`, with an index the app writes itself, `pages/index.json`: a
JSON list with one entry per file.

```json
[
  {
    "id": "lesson-plan",
    "title": "Lesson plan",
    "kind": "html",
    "note": "A one-page plan a teacher fills in.",
    "path": "pages/lesson-plan.html",
    "sha256": "0b67d34cbe51d9ebad71001b6c18a0f7c6065b10d7822a03b95e8e303c7246fd"
  }
]
```

`path` is the file's media path, as `media-list` prints it. The app computes `sha256` itself
before the upload (`shasum -a 256 lesson-plan.html`), and a client computes it again after
pulling the file and compares. The platform's media listing returns `path`, `size`,
`content_type`, `updated` and `public_url` or `ref`, and no hash (measured on PROD), so the index
is what makes a pull checkable. Upload the file, then the index:

```bash
npx -y -p @descix/cli@6.0.0 descix app media-upload -a <app_id> -f lesson-plan.html --prefix pages
npx -y -p @descix/cli@6.0.0 descix app media-upload -a <app_id> -f index.json --prefix pages
```

- **Public content.** With the commands above, anyone reads
  `https://<app_id>.descix.net/assets/pages/index.json` and then each file at
  `https://<app_id>.descix.net/assets/<path>`, with no login.
- **Non-public content.** Add `--private` to both uploads: the same layout in the private space.
  A signed-in caller who is an admin of the app, or whom the app owner granted access, calls
  `get_private_asset_link` with `{ "ref": "asset:<app_id>/pages/index.json" }`, reads the index
  from the link, then asks for a link per file, `asset:<app_id>/<path>`. Who is admitted and how
  long a link lasts are as for `media-link` above. Listing media is for the app's admins only, so
  the index is also how a granted user learns what is there.
- **Updating.** Upload the changed file and the index again, with its new `sha256`. A media
  upload replaces single files and needs no site deploy.

An app with a service also returns the index from a command of its own (§9.5).

## 11. The whole path in eleven commands

```bash
cd <your app repo>                                                      # a git repo
npx -y -p @descix/cli@6.0.0 descix config init --env prod              # 1  pin the workspace
npx -y -p @descix/cli@6.0.0 descix login                               # 2  device code → browser → Powch passkey
npx -y -p @descix/cli@6.0.0 descix whoami                              # 3  gate: env line + Email
npx -y -p @descix/cli@6.0.0 descix app init -a <app_id>                # 4  this repo IS the app (add -c <community> to create)
npx -y -p @descix/cli@6.0.0 descix app set-site -a <app_id> --static site  # 5  one mode per write
npx -y -p @descix/cli@6.0.0 descix serve                               # 6  open https://localhost:<Port>/ — the ROOT (scratch dir: §5.1)
npx -y -p @descix/cli@6.0.0 descix kb corpus sync -a <app_id>          # 7  clean checkout of the ref → index (dry-run first)
npx -y -p @descix/cli@6.0.0 descix chat -a <app_id> "<your question>"  # 8  an answer citing corpus:<blob sha>
npx -y -p @descix/cli@6.0.0 descix site upload -a <app_id> --dry-run   # 9  read both lists
npx -y -p @descix/cli@6.0.0 descix site upload -a <app_id>             # 10 then: served==built hash check
npx -y -p @descix/cli@6.0.0 descix app set-listed on -c <community> -a <app_id>  # 11 in the store within 5 min
```
