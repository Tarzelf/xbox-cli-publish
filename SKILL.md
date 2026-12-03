---
name: xbox-cli-publish
description: >-
  Walk an agent through publishing or playtesting an Xbox game with the official
  Xbox CLI (technical preview on GitHub). Use when the task is to install or
  sign in to the Xbox CLI, create a Partner Center game or sandbox, upload a
  build, run a private playtest, or figure out what still has to happen in
  Partner Center for Store certification and release.
---
# Xbox CLI end-to-end publish

The Xbox CLI (`xbox`) is a **technical preview**. Commands, flags, and output can change before version 1.0. Do not invent commands or flags. If a step is not in the current official docs or in `xbox help` / `xbox --skill` for the installed version, treat it as **NOT SUPPORTED BY DOCS** and stop.

Official sources (verify these if this skill may be stale):

- Repo: https://github.com/xbox/cli (MIT; public technical preview)
- Docs: https://docs.xbox.com/tools/xbox-cli
- Install: https://docs.xbox.com/tools/xbox-cli/installation
- Auth: https://docs.xbox.com/tools/xbox-cli/authentication
- First playtest: https://docs.xbox.com/tools/xbox-cli/first-playtest
- Command reference: https://docs.xbox.com/tools/xbox-cli/commands
- Known issues: https://docs.xbox.com/tools/xbox-cli/known-issues
- Safety: https://docs.xbox.com/tools/xbox-cli/safety (repo: `docs/safety.md`)
- Partner onboarding: https://docs.xbox.com/home/onboarding
- Store certification / submit: Partner Center, not the CLI — https://docs.xbox.com/publishing/game-publishing/concepts/certification/certification-overview

## 0. Hard gates

1. **Never publish, submit, sign, enroll, or spend without the owner's explicit yes** for that exact action. This includes `xbox playtest publish`, `xbox game create`, `xbox sandbox create`, `xbox xbl config publish` (especially to RETAIL), `makepkg upload`, Partner Center Certify, Review and publish to the Microsoft Store, signing or encrypting a shipping package, signing legal agreements, and any fee or paid certification service.
2. Do not pass `--confirm` / `--yes` / `-y` unless the owner has approved that specific command line. `--no-input` never confirms a change; it only makes a command fail instead of prompting.
3. Do not force-push, revert, rotate keys, or change account settings as part of this skill.
4. If the CLI is installed, run `xbox --skill` and `xbox help <command>` and prefer those over memorized flags from this document.
5. For any command whose output you will parse, pass `--output json` or `--output json-compact` (or set `XBOX_OUTPUT`). The default terminal format can change in any release.

## 1. Confirm what "publish" means

The CLI can automate many Partner Center setup and **playtest** steps. It cannot take a game all the way to a Microsoft Store release.

- A **playtest** shares a private build with up to 10,000 invited players, without certification or a Store product page. That path is documented for the CLI.
- A **Store release** still goes through Partner Center: age ratings, listings, pricing, Certify, then Review and publish. **NOT SUPPORTED BY DOCS** as CLI commands.

If the user asked for a Store release, use the CLI only for the steps it documents, and hand the rest back as human Partner Center work.

## 2. Prerequisites the CLI cannot do

**NOT SUPPORTED BY DOCS** — no `xbox` command was found for these. A human must already have, or must complete in a browser:

- A Microsoft account used for Xbox partner registration, Xbox Partner Dashboard signup, signed NDA, and applicable publishing agreements ([onboarding](https://docs.xbox.com/home/onboarding)).
- An existing **Partner Center seller** the signed-in account can access. `xbox seller list` only lists sellers; it does not enroll a new partner.
- Xbox Game Development Kit (GDK), October 2026 or later, if you will upload a playtest package (`makepkg`).
- IARC age ratings on the game's Age ratings page in Partner Center (required before a playtest can be published).
- Activating a retail Xbox console as a devkit (announced for ID@Xbox; no CLI command found).

The Dec 2, 2026 Xbox announcements disagree on concept approval (one day vs removed). The CLI's own Xbox-services-in-a-playtest guide still mentions concept approval plus an Xbox representative before Full Xbox services. Treat the exact current approval path as **UNVERIFIED** and follow the live [onboarding](https://docs.xbox.com/home/onboarding) / Partner Center UI rather than inventing a CLI step.

## 3. Install the CLI (only if the owner has approved installing it)

Documented methods only:

```powershell
winget install XBOX.cli
xbox --version
```

```bash
curl -fsSL https://raw.githubusercontent.com/xbox/cli/main/install.sh | sh
```

Or download the archive for the OS/CPU from [GitHub Releases](https://github.com/xbox/cli/releases) and put that directory on `PATH`. No separate .NET install is required.

Then:

```bash
xbox --help
xbox upgrade
xbox --skill
```

Official releases send limited anonymous telemetry. Opt out with `XBOX_TELEMETRY_OPTOUT=1` or `--disable-telemetry` if that is desired. See the repo README and docs telemetry page.

## 4. Sign in and choose a seller

```bash
xbox auth login
xbox auth status --output json-compact
xbox seller list --output table
xbox context set seller-id <SELLER_ID>
xbox game list --output table
xbox context set title-id <TITLE_ID>
xbox context get --output json-compact
```

- `auth login` opens a **browser** for Microsoft Entra ID. It fails with `--no-input`. A human must complete the login. The account must have access to the Partner Center seller.
- Saved seller/title are separate from sign-in. Later commands may still take `--seller-id` or `--title-id`.
- **Known issue:** `xbox game list`, `game get`, `game create`, and `store-listing get` ignore `--seller-id` and saved context and use the seller last selected in **Partner Center**. `game create` can create an **undeletable** game under the wrong seller. Workaround: have a human select the seller in Partner Center, wait up to 15 minutes, and confirm `xbox game list` shows the right games before creating anything.
- Service principals can sign in for CI (`XBOX_AUTHENTICATION__MODE=...`), but **known issue:** `game`, `package`, `playtest`, `sandbox`, `seller`, `store-listing`, `test-account`, `audience`, and `xbl` do not accept service principals yet. Those commands need a signed-in user.

## 5. Create a sandbox or game (optional, confirm-gated, undeletable)

Only with the owner's yes. Neither the CLI nor Partner Center can delete a game or a sandbox.

```bash
xbox sandbox list --owned --type shared --output table
xbox sandbox create <SANDBOX_ID> --seller-id <SELLER_ID>
# or: xbox sandbox create --free-number --seller-id <SELLER_ID>
```

`game create` requires `--name`, at least one `--supported-device` (`xbox` or `desktop`; repeat the option for both), and a **pre-existing Shared** sandbox:

```bash
xbox game create --name "Game Name" --supported-device xbox --supported-device desktop --sandbox-id <SHARED_SANDBOX>
xbox game job get <JOB_ID> --output json-compact
xbox game get --keyword "Game Name" --output table
```

If `game create` exits before the job is clearly done, check with the `game job get` / `game list` command printed on stderr. Do not create the game again until you know it was not created. Exit code `0` is not proof the game exists.

## 6. Build and package — GDK, not the Xbox CLI

**NOT SUPPORTED BY DOCS:** the Xbox CLI does not build, pack, sign, or encrypt a game.

Use `makepkg` from the GDK. Read the current [makepkg reference](https://docs.xbox.com/build/core-features/common/packaging/deployment/makepkg) and do not invent flags. Documented upload examples:

```text
makepkg upload /d layout /msixvc2 /pc /storeid <STORE_ID> /branch Main
makepkg upload /pd <package_directory> /branch <branch> /auth CacheableBrowser
```

`/auth CacheableBrowser` is a human browser sign-in. Uploading is **not** publishing to a sandbox or submitting for certification. Signing/encryption options live in the GDK docs, not in `xbox`.

## 7. Check the upload with the CLI

```bash
xbox package list --output table
xbox package list --output json
xbox package get <PACKAGE_ID> --output json
```

These commands are Experimental and need Partner Center Packages Read (Developer role). They **do not upload**.

A package is ready for a playtest only when all of these are true: `processingState` is `Processed`, `validationItems` has no severity `Error`, and `isAvailableForPlaytest` is `true` (terminal `PLAYTEST` column shows `Ready`).

## 8. Playtest (CLI-supported path)

Prerequisites the CLI does not perform: IARC age ratings; a ready package; if the build uses Xbox sign-in or other Xbox services, the steps in [Use Xbox services in a playtest](https://docs.xbox.com/tools/xbox-cli/xbox-services-in-a-playtest) (this can include `xbox xbl config publish` to **RETAIL**, which is live and can make achievements permanent — the owner's yes required).

Create or reuse a known-user audience (Partner Center Customer groups, or the Experimental CLI commands). `--members-file` on `audience update` **replaces the entire member list**.

```bash
xbox audience create --name "Testers" --members-file testers.txt
xbox audience list --output table
```

`audience list` can time out (known issue). If it does, create the playtest without `--audience-id` and attach the group in Partner Center without publishing.

Create a **draft**, then publish only with the owner's yes:

```bash
xbox playtest create --title-id <TITLE_ID> --name "Playtest name" --start <YYYY-MM-DD> --end <YYYY-MM-DD> --pc-package-id <PACKAGE_ID> --audience-id <AUDIENCE_ID>
xbox playtest publish "<Playtest name or ID>" --title-id <TITLE_ID>
xbox playtest get "<Playtest name or ID>" --output json
```

Use `--console-package-id` for a console package. `--duration 2w` may replace `--end`. `create`, `update`, `publish`, and `delete` are Experimental and ask before changing anything.

Publish exit codes from the first-playtest guide: `0` Scheduled or Live (or queued with `--no-wait`); `1` nothing published (checks failed, e.g. missing package, audience, or age ratings); `2` publish failed; `3` outcome unknown — get before retrying; `4` still publishing after the wait — get later.

**NOT SUPPORTED BY DOCS in the CLI:**

- Showing the share deep link. Copy `msxbox://playtest/...` from Partner Center → Playtest → Share. Testers must already be in the audience.
- Single-use Playtest review codes. Announced publicly; official playtest overview still said token-based access was coming soon, and no CLI command was documented. **UNVERIFIED** — do not invent a command.

Testers find a live playtest in the console Full Library (Playtest filter) or the Xbox PC app Library (Access → Playtest). Newly added testers must sign out and back in, except when using a deep link.

## 9. Store submission and certification — human / Partner Center only

**NOT SUPPORTED BY DOCS** as Xbox CLI commands:

- Edit Store listing text or art (`xbox store-listing get --language <code>` is read-only)
- Pricing and availability
- Certification questionnaire and Certify workflow
- Review and publish the product to the Microsoft Store / RETAIL sandbox
- Package signing for a shipping submission (GDK / certificates)

You may read listing text:

```bash
xbox store-listing get --store-id <STORE_ID> --language en-us --output json
```

Then stop and give the human the Partner Center path: complete modules → Certify → Review and publish. See the certification overview and the GDK publishing tutorial.

## 10. If a change might already have been sent

If a write command exits `3` (or, for many other commands, `1`) and stderr says the outcome is unknown, **read current state before retrying**. Do not immediately re-run `game create`, `sandbox create`, `playtest create`, or `playtest publish`. Use the read-only command the CLI prints. `game create` and `sandbox create` are undeletable if they succeeded.

## 11. What still needs a human

- Logins (Entra ID browser, `makepkg` CacheableBrowser, Partner Center, UAC for `xbox pc sandbox set`)
- Legal agreements (NDA, publishing agreements) and partner enrollment
- Selecting the seller in Partner Center (CLI seller-targeting bugs)
- GDK build, package, sign/encrypt, and upload
- Age ratings, Store listing authorship, pricing, certification, and Store publish
- Playtest share-link copy; review codes if/when they exist outside the CLI
- Money and fees
- Any `--confirm` on a command that creates, publishes, or deletes

Report blocked steps clearly as **NOT SUPPORTED BY DOCS** or **UNVERIFIED** instead of guessing a command.
