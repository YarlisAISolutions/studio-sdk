# @yarlisai/studio-sdk

## 0.6.6

### Patch Changes

- [#4117](https://github.com/YarlisAISolutions/mybotbox-platform/pull/4117) [`5bcd5c0`](https://github.com/YarlisAISolutions/mybotbox-platform/commit/5bcd5c0bfa83d6751fca14b50291924451fd4fc7) Thanks [@siri1410](https://github.com/siri1410)! - Republish `@yarlisai/*` packages with complete npm metadata (`repository`, `homepage`, `bugs`, `exports`/`types`, `files`, LICENSE) pointing at `YarlisAISolutions/mybotbox-platform`. Replace deprecated `@react-email/components` and `@opentelemetry/sdk-trace-base` with `react-email` and `@opentelemetry/sdk-trace`, drop unused deprecated `@types/*` stubs, and take safe patch/minor dependency updates.

## 0.6.5

### Patch Changes

- [#3987](https://github.com/YarlisAISolutions/mybotbox-platform/pull/3987) [`cc493bf`](https://github.com/YarlisAISolutions/mybotbox-platform/commit/cc493bfb785c2892a6797bc1e147cbc3fa2ed869) Thanks [@dependabot](https://github.com/apps/dependabot)! - Dependency refresh: minor and patch updates of runtime and development dependencies (openai, ioredis, jose, undici, the AWS SDK clients and others). No API changes.

## 0.6.4

### Patch Changes

- [#3804](https://github.com/YarlisAISolutions/mybotbox-platform/pull/3804) [`b278b79`](https://github.com/YarlisAISolutions/mybotbox-platform/commit/b278b7952fc418a2521f0760a111626485657a2c) Thanks [@siri1410](https://github.com/siri1410)! - Mark the `YStudioClient`, `YStudioError` and `YStudioConfig` exports `@deprecated` in favour of `MyBotBoxClient`, `MyBotBoxError` and `MyBotBoxConfig`. They stay exported and are the same objects as the new names, so existing code keeps working; editors now strike them through. They go in the next major (MBB-682).

## 0.6.3

### Patch Changes

- [#3711](https://github.com/YarlisAISolutions/mybotbox-platform/pull/3711) [`79e32f5`](https://github.com/YarlisAISolutions/mybotbox-platform/commit/79e32f59cb391e8a605dc726a4979624dc689055) Thanks [@siri1410](https://github.com/siri1410)! - Regenerate the vendored Copilot model lineup from `@yarlisai/ai` so it carries the Claude 5 family entries and the current deprecation markers.

## 0.6.2

### Patch Changes

- [#3602](https://github.com/YarlisAISolutions/mybotbox-platform/pull/3602) [`7a2e382`](https://github.com/YarlisAISolutions/mybotbox-platform/commit/7a2e382b7db257c7e4321e197d206c8931eb3cd0) Thanks [@siri1410](https://github.com/siri1410)! - Dependency refresh 2026-10: minor and patch updates of dependencies and devDependencies (0.x packages patch-only). No API changes.

## 0.6.1

### Patch Changes

- [#3522](https://github.com/YarlisAISolutions/mybotbox-platform/pull/3522) [`e1da401`](https://github.com/YarlisAISolutions/mybotbox-platform/commit/e1da401da3606eee72b1d26c8854a95c0c874e27) Thanks [@siri1410](https://github.com/siri1410)! - Open the device-login URL on Windows with `rundll32 url.dll,FileProtocolHandler` instead of `start` through a shell, so `&` or `|` in the URL can never run as a command. macOS and Linux are unchanged.

## 0.6.0

### Minor Changes

- [#3291](https://github.com/YarlisAISolutions/mybotbox-platform/pull/3291) [`ca6990a`](https://github.com/YarlisAISolutions/mybotbox-platform/commit/ca6990ac8c9b4f3d002cad560bd101a89cd53ad3) Thanks [@siri1410](https://github.com/siri1410)! - Add the `client.agents` namespace (`create`, `list`, `get`, `run`, `getRun`) over the public `/api/v1/agents` API. `agents.run` asks the server to wait for the reply and, on a 202, polls the run until it finishes or `timeoutMs` (default 120000) passes, then throws a `MyBotBoxError` with code `TIMEOUT`. `create` and `run` send an `Idempotency-Key` header when you pass `idempotencyKey`.

  Add `getRunStatus(workflowId, runId)` and `waitForRun(workflowId, runId, { timeoutMs })` (backoff 500ms → 2s) for workflow runs.

  Fix `executeWorkflow`: it now sends the input as `{ input }`, where the server reads it. Before, the input was spread at the body root and dropped, so every SDK (and `mybotbox workflow run -i`) execution ran with no input. `executeWorkflow` and `executeWithRetry` are now typed as the real queued response `QueuedExecutionResult` (`{ success, executionId, status: 'queued' }`); `AsyncExecutionResult` stays exported but is deprecated. Error bodies in the HTTP-port envelope now surface `details.code` as `error.code`.

- [#3295](https://github.com/YarlisAISolutions/mybotbox-platform/pull/3295) [`b1d1a2b`](https://github.com/YarlisAISolutions/mybotbox-platform/commit/b1d1a2b7a80936af580dce98c611a12371416370) Thanks [@siri1410](https://github.com/siri1410)! - Require Node.js 20 or later (`engines.node` was `>=16`). Node 16 and 18 are end-of-life and no longer receive security fixes.

## 0.5.4

### Patch Changes

- [#3166](https://github.com/YarlisAISolutions/mybotbox-platform/pull/3166) [`090d5ca`](https://github.com/YarlisAISolutions/mybotbox-platform/commit/090d5caf54431b16e1489decf328e9d049c9ef8b) Thanks [@siri1410](https://github.com/siri1410)! - Publish the TypeScript SDK publicly on npm. It had been published with
  `access: restricted` like the internal `@yarlisai/*` packages, so
  `npm install @yarlisai/studio-sdk` — the command the SDK docs give customers —
  returned E404 for anyone outside the organisation.

## 0.5.3

### Patch Changes

- [#2459](https://github.com/YarlisAISolutions/mybotbox-platform/pull/2459) [`f6763b1`](https://github.com/YarlisAISolutions/mybotbox-platform/commit/f6763b1febac64ca94bec81a402e454ce0375777) Thanks [@github-actions](https://github.com/apps/github-actions)! - Fix default `baseUrl` — was `https://api.mybotbox.com` (NXDOMAIN, host
  splitting is deferred), now `https://mybotbox.com` (the actual deployed
  origin). Consumers who omitted `baseUrl` got connection failures on every
  call.

## 0.5.2

### Patch Changes

- [#1828](https://github.com/YarlisAISolutions/mybotbox-platform/pull/1828) [`6e4a408`](https://github.com/YarlisAISolutions/mybotbox-platform/commit/6e4a4080770a15835a6f462ecf44410b8cdf320b) Thanks [@siri1410](https://github.com/siri1410)! - Remove the unused `@vitest/coverage-v8` devDependency. The package's `vitest.config.ts` declares no `coverage` block and none of its scripts pass `--coverage`, so nothing ever loaded the provider. Test-only change with no effect on the published output.

## 0.5.1

### Patch Changes

- [#1495](https://github.com/YarlisAISolutions/mybotbox-platform/pull/1495) [`ef4312b`](https://github.com/YarlisAISolutions/mybotbox-platform/commit/ef4312b020cfe18ef8944ffd92768b05fe564785) Thanks [@siri1410](https://github.com/siri1410)! - Sync the vendored Copilot model lineup with the `@yarlisai/ai` source of truth. The catalog gained models (now 27) without the SDK copies being regenerated, tripping the drift gate; regenerated via `scripts/sync-sdk-copilot-models.mjs`.

## 0.5.0

### Minor Changes

- [#1115](https://github.com/YarlisAISolutions/mybotbox-platform/pull/1115) [`eccced5`](https://github.com/YarlisAISolutions/mybotbox-platform/commit/eccced58348cafc65fdc3e624b4db0d6db3ed088) Thanks [@siri1410](https://github.com/siri1410)! - Add browser device-login so the SDK can authenticate itself (gh-style), no
  hand-pasted key required:
  - `MyBotBoxClient.login({ host?, scope? })` — runs the OAuth device flow (prints a
    one-time code, opens the browser, polls for the token) and returns a ready
    client. Credentials are stored in `~/.mybotbox/hosts.json`, shared with the
    `mybotbox` CLI.
  - `deviceLogin()` / `loadStoredToken()` exported for lower-level use;
    `MyBotBoxClient.fromStoredCredentials()` builds a client from a saved token.
  - `apiKey` is now optional — the client auto-loads `MYBOTBOX_TOKEN` (any env) or a
    stored device token.
  - New `AuthExpiredError` + `isAuthExpired()` — a 401 now signals re-authentication
    (device tokens expire after 90 days).

## 0.4.0

### Minor Changes

- [#1081](https://github.com/YarlisAISolutions/mybotbox-platform/pull/1081) [`01ef812`](https://github.com/YarlisAISolutions/mybotbox-platform/commit/01ef812f18f7384f821966e17d7a3bf0f9caed52) Thanks [@siri1410](https://github.com/siri1410)! - Expose the Copilot model lineup (`COPILOT_MODELS`, `ACTIVE_COPILOT_MODELS`, `DEFAULT_COPILOT_MODEL`, provider order/labels) as generated data synced from `@yarlisai/ai/copilot` — external agents no longer hardcode model ids. Regenerate with `bun scripts/sync-sdk-copilot-models.mjs`; drift is CI-gated by `copilot-models.sync.test.ts`.

## 0.3.2

### Patch Changes

- [#929](https://github.com/YarlisAISolutions/mybotbox-platform/pull/929) [`2de9e8a`](https://github.com/YarlisAISolutions/mybotbox-platform/commit/2de9e8ae8414dcd0708087986da6ba345b8a4238) Thanks [@siri1410](https://github.com/siri1410)! - Fix `getJobStatus` to call the live `/api/workflows/{id}/status` endpoint instead of the non-existent `/api/jobs/{taskId}` route (TypeScript + Python SDKs).

## 0.3.1

### Patch Changes

- [#850](https://github.com/YarlisAISolutions/mybotbox-platform/pull/850) [`0603d4f`](https://github.com/YarlisAISolutions/mybotbox-platform/commit/0603d4fadc4d449e81a73d8f8da241cdac39a569) Thanks [@siri1410](https://github.com/siri1410)! - Correct package metadata for clean `publint` and a resolvable repository link. The `repository.url` now uses the full `git+https://…` form and points at the package's real public source home (`github.com/YarlisAISolutions/studio-sdk`), the matching `bugs.url` is updated, and `"sideEffects": false` is declared so bundlers can tree-shake the SDK. No runtime or API changes.

## 0.3.0

### Minor Changes

- [#639](https://github.com/YarlisAISolutions/mybotbox-platform/pull/639) [`e07524a`](https://github.com/YarlisAISolutions/mybotbox-platform/commit/e07524a20f0e8a077f796cdfc7c41fa04f3d0130) Thanks [@siri1410](https://github.com/siri1410)! - Add workspace management methods to `MyBotBoxClient`: `listWorkspaces`, `getWorkspace`, `createWorkspace`, `updateWorkspace`, `deleteWorkspace`. These call the now hybrid-authed workspace routes (session OR X-API-Key) — completing the SDK's management surface alongside workflows and projects/folders.

## 0.2.0

### Minor Changes

- [#635](https://github.com/YarlisAISolutions/mybotbox-platform/pull/635) [`57f1f8e`](https://github.com/YarlisAISolutions/mybotbox-platform/commit/57f1f8e2272442819604960f76ab4365395489ba) Thanks [@siri1410](https://github.com/siri1410)! - Add management (CRUD) methods to `MyBotBoxClient`: workflows (list/get/create/update/delete/duplicate/deploy/restore + moveWorkflow) and projects/folders (listProjects/listFolders/createFolder/updateFolder/deleteFolder). These call the now hybrid-authed management routes using the existing `X-API-Key` auth, bringing the SDK toward HTTP-API parity beyond execution-only.
