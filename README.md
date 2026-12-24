# Publish to Edge Add-ons

[![CI](https://github.com/hamzahamidi/publish-to-edge-add-ons/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/hamzahamidi/publish-to-edge-add-ons/actions/workflows/ci.yml)
[![CodeQL](https://github.com/hamzahamidi/publish-to-edge-add-ons/actions/workflows/codeql.yml/badge.svg?branch=main)](https://github.com/hamzahamidi/publish-to-edge-add-ons/actions/workflows/codeql.yml)
[![GitHub Marketplace](https://img.shields.io/github/v/release/hamzahamidi/publish-to-edge-add-ons?label=Marketplace&logo=github)](https://github.com/marketplace/actions/publish-to-edge-add-ons)
[![runtime deps](https://img.shields.io/badge/runtime%20deps-0-2ea44f)](package.json)
[![license](https://img.shields.io/github/license/hamzahamidi/publish-to-edge-add-ons)](LICENSE)

Publish updates to a Microsoft Edge extension from GitHub Actions through the Edge Add-ons API.

- **Two secrets, one of which expires.** Edge accepts only an API key and a client ID, and Microsoft expires the key 72 days after it is created. [Rotating the API key](docs/credentials.md#rotating-the-api-key) replaces it before a release fails. No secretless route exists today.
- **Reports only what Microsoft answered.** The API has no endpoint that reads the product or its review, so the action decides from the answers to its own requests and says what it could not check.
- **Safe to re-run.** It never repeats a POST within a run and never cancels or replaces a submission in review. A re-run during a review fails with `InProgressSubmission` and a message that says which case means nothing is wrong, or ends `skipped` with a warning if Microsoft answers `NoModulesUpdated`.
- **Auditable.** About 680 lines of TypeScript with no runtime dependencies and no build step, sending credentials to one Microsoft host.
- **Same shape as the Chrome action.** The inputs `zip`, `publish` and `dry-run` and the outputs `result` and `version` have the same names as in [publish-to-chrome-web-store](https://github.com/hamzahamidi/publish-to-chrome-web-store), so the two jobs sit side by side. A dry run here checks less, as [the table](docs/with-chrome.md) shows.

Full guides are in [docs/](docs/README.md) and on the [documentation site](https://hamidihamza.com/extension-publishing/edge/).

## Quick start

After [creating the API credentials](docs/credentials.md) in Partner Center and storing them in an `edge-add-ons` environment, add this job to a workflow that runs when you push a release tag:

```yaml
edge:
  needs: build
  runs-on: ubuntu-latest
  environment: edge-add-ons
  permissions: {}
  timeout-minutes: 40
  concurrency:
    group: edge-add-ons
    cancel-in-progress: false
  steps:
    - uses: actions/download-artifact@v8
      with:
        name: extension
    - uses: hamzahamidi/publish-to-edge-add-ons@v1
      with:
        api-key: ${{ secrets.EDGE_API_KEY }}
        client-id: ${{ secrets.EDGE_CLIENT_ID }}
        product-id: d34f98f5-f9b7-42b1-bebb-98707202b21d
        zip: extension.zip
```

The ZIP comes from a `build` job without secrets, shown in full [next to the Chrome job](docs/with-chrome.md). Add `dry-run: true` to the last step for a first run that checks the inputs and the ZIP and sends nothing to Microsoft.

## Why this action

- **Errors keep Microsoft's reason phrase.** Some failures carry their only detail in the HTTP status line and arrive with an empty body, such as `403 Client ID is Invalid`. Every failed request is reported with its reason phrase, and each error code Microsoft documents gets its own hint.
- **The API leaves the checks to you.** The publish call submits whatever the draft holds and returns nothing to read back. The action always uploads first, waits until Microsoft has processed each step, and handles `InProgressSubmission` and `NoModulesUpdated` explicitly. See [Re-running a release](docs/re-running-a-release.md).
- **Narrow by construction.** One fixed host, redirects refused, the operation ID in `Location` accepted only as a bare GUID and never requested as a URL, no runtime packages, and the code Node runs is the code in `src/`.

Not affiliated with or endorsed by Microsoft. Microsoft Edge is a trademark of Microsoft Corporation.

## Before you start

The extension must already be published once through Partner Center, you need its product ID (a GUID, not the store's 32-letter ID), and nothing else should change the draft during a run. See the [full checklist](docs/publish.md#before-you-start).

## Credentials

Edge accepts only an API key plus a client ID, and Microsoft offers no OIDC route. The key expires after 72 days. Keep both values as secrets of an `edge-add-ons` environment.

- <a id="creating-them"></a>[Creating them](docs/credentials.md#creating-them): the Publish API page in Partner Center
- <a id="storing-them"></a>[Storing them](docs/credentials.md#storing-them): environment secrets, and what they can reach
- <a id="rotating-the-api-key"></a>[Rotating the API key](docs/credentials.md#rotating-the-api-key): replace the key before it expires, with an overlap

## Usage

- <a id="next-to-the-chrome-action"></a>[Next to the Chrome action](docs/with-chrome.md): the full build and publish workflow, and how the inputs map
- <a id="uploading-a-draft-publishing-by-hand"></a>[Uploading a draft, publishing by hand](docs/publish.md#uploading-a-draft-publishing-by-hand): the only way to hold a version
- <a id="notes-for-the-certification-testers"></a>[Notes for the certification testers](docs/publish.md#notes-for-the-certification-testers): test accounts and steps
- <a id="trying-it-first"></a>[Trying it first](docs/publish.md#trying-it-first): what a dry run checks and what it cannot
- <a id="moving-from-wdzengedge-addon"></a>[Moving from wdzeng/edge-addon](docs/migrate-from-wdzeng.md): three inputs to rename
- <a id="other-stores"></a>[Other stores](docs/publish.md#other-stores): the matching actions

## Re-running a release

Re-running a failed Edge job is safe: the action never cancels or replaces a submission in review. A re-run during a review fails with `InProgressSubmission`, even when nothing is wrong. See [each case, and how to keep it green](docs/re-running-a-release.md).

## Inputs

| Input | Required | Default | Description |
| --- | --- | --- | --- |
| `api-key` | yes | | API key from Partner Center, Microsoft Edge, Publish API. It expires 72 days after it is created. Pass it from a secret |
| `client-id` | yes | | Client ID from the same Publish API page, not an OAuth client ID. Pass it from a secret |
| `product-id` | yes | | Product ID: the GUID on the Extension overview page in Partner Center, not the extension ID in the store address |
| `zip` | yes | | Path to the extension ZIP, with `manifest.json` at its root |
| `publish` | no | `true` | `false` uploads into the draft only |
| `certification-notes` | no | | Notes for the certification testers, sent as a form field named `notes`. See [Notes](docs/publish.md#notes-for-the-certification-testers). Needs `publish: true` |
| `dry-run` | no | `false` | `true` checks the inputs and the ZIP, prints what would happen and sends nothing |

Every input is checked before the first request. The action refuses an API key that starts with `ApiKey ` (it adds the scheme itself), credentials that look like JSON or contain a space, a control character or a character outside printable ASCII, an API key equal to the client ID, a product ID that is not a GUID or is the 32-letter store ID, `certification-notes` with `publish: false`, a `zip` path that is not a regular file (a folder, a device or a named pipe), a CRX passed as `zip`, a ZIP over 2 GiB, a ZIP64 archive, and a ZIP without a valid `manifest.json` version at its root.

## Outputs

| Output | Description |
| --- | --- |
| `result` | `submitted` (the submission is in certification; Microsoft publishes it once approved), `uploaded` (`publish` was `false`), `skipped` (Microsoft answered `NoModulesUpdated`) or `dry-run`. Empty when the run fails |
| `version` | The version read from `manifest.json` in the ZIP. Set before the first request, so a failed run has it too |
| `error-code` | The `errorCode` of a failed Microsoft operation, such as `InProgressSubmission` or `NoModulesUpdated`. Set also when the step fails. Empty otherwise |

There is no `state` output: the API has nothing to read back, and printing "In review" after `submitted` would claim a read that never happened.

## What it does

It checks the inputs and the ZIP, uploads into the draft, waits for Microsoft to process it, submits the draft and waits for that answer. See [every step and answer](docs/how-it-works.md#what-it-does).

## How it compares

A [comparison of three tools](docs/comparison.md) by credentials, waiting and certification notes.

## Trust and security

Credentials go only to `api.addons.microsoftedge.microsoft.com`. They are masked before the first log line and never returned as outputs. The action has no runtime dependencies, and Node runs the TypeScript in `src/` as it is.

- <a id="every-request-the-action-makes"></a>[Every request the action makes](docs/trust-and-security.md#every-request-the-action-makes): each request, its body and its timeout
- <a id="what-it-does-not-do"></a>[What it does not do](docs/trust-and-security.md#what-it-does-not-do): credentials, notes, files, processes and telemetry
- <a id="the-code"></a>[The code](docs/trust-and-security.md#the-code): every file and its role
- <a id="how-it-is-checked"></a>[How it is checked](docs/trust-and-security.md#how-it-is-checked): tests, CodeQL, Scorecard and immutable releases
- <a id="your-side"></a>[Your side](docs/trust-and-security.md#your-side): what the credentials can reach

Report a vulnerability as described in [SECURITY.md](SECURITY.md).

## Limits

The API cannot create a product, read a review or cancel a submission. Certification can take up to 7 business days, and an approved version goes live without a hold. See [all limits](docs/how-it-works.md#limits).

## FAQ

- <a id="can-it-publish-a-new-extension"></a>[Can it publish a new extension?](docs/faq.md#can-it-publish-a-new-extension)
- <a id="does-it-need-a-stored-secret"></a>[Does it need a stored secret?](docs/faq.md#does-it-need-a-stored-secret)
- <a id="why-does-my-release-fail-after-two-months"></a>[Why does my release fail after two months?](docs/faq.md#why-does-my-release-fail-after-two-months)
- <a id="why-did-a-re-run-fail-with-inprogresssubmission"></a>[Why did a re-run fail with `InProgressSubmission`?](docs/faq.md#why-did-a-re-run-fail-with-inprogresssubmission)
- <a id="can-i-hold-a-version-until-i-choose-to-publish-it"></a>[Can I hold a version until I choose to publish it?](docs/faq.md#can-i-hold-a-version-until-i-choose-to-publish-it)
- <a id="can-i-try-it-without-publishing"></a>[Can I try it without publishing?](docs/faq.md#can-i-try-it-without-publishing)
- <a id="is-it-made-by-microsoft"></a>[Is it made by Microsoft?](docs/faq.md#is-it-made-by-microsoft)

## Development

Node.js 24 or later:

```bash
npm ci
npm run typecheck
npm test
```

The tests run the action against a local mock of the Edge Add-ons API. `EDGE_API_BASE` points the action at that mock, and it refuses the setting unless it is a loopback `http` address. `EDGE_POLL_INTERVAL_MS` shortens the 10-second wait between checks for the tests, and works only together with `EDGE_API_BASE`.

## License

[MIT](LICENSE)
