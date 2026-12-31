# Stream diagnostics for Claude Code failures

[Cherry Studio PR #31551](https://github.com/CherryHQ/cherry-studio/pull/31551) implements [#31037](https://github.com/CherryHQ/cherry-studio/issues/31037), the stream integration step of [#31034](https://github.com/CherryHQ/cherry-studio/issues/31034).

| Input | Revision |
| --- | --- |
| Baseline | `28beaae2fd0fd45f0561f51ca9c21bb065e712c3` |
| Tested head | `aec269103210a6b1bd539d5fce306d33133b25e1` |
| Tested tree | `a498cfec5d44f906ad5d840d3eeaa905a070a94b` |

Windows 11 x64 build 26100, Node 26.15.1, pnpm 12.6.0, Vitest 5.1.2. I reused locally cached package versions and built runtime packages locally. The dependency cache was incomplete. The tests below ran headlessly using synthetic provider errors, the production error class, the existing service and logger fixtures, and real stream processing. No external provider, telemetry endpoint or Electron UI was used.

## Regression and fault check

The new cases exercise the two log operations in `AiStreamManager.send`. One rejects the service call before a stream exists. The second enqueues an error on a controlled Agent message stream through `pipeMessageStream`. In both cases the listener first receives one error with the original message, status code 429 and `reportingHandled: true`. Only the second sets `streamStage` to `response-stream`.

| Implementation | Start and consume results |
| --- | --- |
| Base production file with new tests | Both failed on the log assertion. The listener checks passed. Both reported `ai-sdk/application/unknown/execution_failed`. |
| Patched implementation | Both passed with `claude-code/provider/expected/rate_limit`. |
| Temporarily put back the two AI SDK calls and their import | Both failed again at the same log assertion. |
| Restored patch | Both passed in the final run. |

To repeat, use clean worktrees for the two revisions with the repo's test dependencies and workspace packages built. Copy just the head test file into the baseline worktree, leave the baseline manager intact, and run this in each tree.

```sh
pnpm exec vitest run --project main src/main/ai/streamManager/__tests__/AiStreamManager.test.ts -t 'preserves Claude Code'
```

## Additional local replay

I used the first patch, `466bcfc8`, for this supplementary check. I recreated the boundary described in the issue from its published examples. The original external repro script was unavailable. The extra cases below call the runtime logging helper, then submit **the same error instance** as a message stream event. This checks the existing reporting marker and avoids treating the two log operations as independent errors.

| Synthetic input | Stream failure before | Stream failure after, matching runtime | Listener on both revisions |
| --- | --- | --- | --- |
| HTTP 429 TPM rate limit | `ai-sdk/application/unknown/execution_failed` | `claude-code/provider/expected/rate_limit` | error, 429, original message |
| ECONNREFUSED from #31318 | Same fallback | `claude-code/provider/expected/network` | error, null HTTP status, original message |

Both failures kept `outcome: failed`. The listener kept `response-stream` and `reportingHandled: true`. Runtime and stream log ownership markers remained false and true respectively. For both inputs, `shouldReportFailure(stream.failure)` changed from true to false. `getSentryLogContext(stream)` already returned undefined on the baseline because the error had an owner, and still did after the patch. This experiment makes no claim about production event counts.

The separate Doctor scan matched `agent-claude-code-failed` and `chat-stream-error` on both revisions, plus `provider-rate-limited` or `network-connection-failed` respectively. These matches are left to [#31038](https://github.com/CherryHQ/cherry-studio/issues/31038). This change corrects the runtime and cause recorded in the stream log. It cannot resolve the underlying provider or network failure.

<details>
<summary>Replay code for the two supplementary cases</summary>

Temporarily insert the following block inside the existing `describe('AiStreamManager', ...)` in the head test file after `afterEach`. Use that same test file on each revision. The baseline is expected to fail the equality check. Remove the temporary block after replay. This code is outside the PR diff.

```ts
  it.each([
    ['rate_limit', 'API Error: Request rejected (429) · Your account org-demo / proj-demo reached organization (kimi-k3.1-pro) TPM rate limit, limit: 4000000', 429],
    ['network', 'API Error: Connection refused — a firewall or proxy may be blocking it (ECONNREFUSED)', undefined]
  ] as const)('local diagnostic replay %s', async (reason, message, statusCode) => {
    const { classifyClaudeFailure } = await import('@main/ai/runtime/claudeCode')
    const { logAiFailure } = await import('@main/ai/errorReporting')
    const { shouldReportFailure } = await import('@shared/utils/errorReporting')
    const { getSentryLogContext } = await import('@shared/utils/sentry')
    const failure = new ClaudeCodeResultError({
      message, errors: [message], subtype: 'success', terminalReason: 'api_error', statusCode
    })
    logAiFailure(mockMainLoggerService, 'Claude Code result failed', failure, 'agent.claude.prompt', classifyClaudeFailure(failure))
    const feed = controlledMessageSource()
    feed.enqueue({ type: 'error', error: failure })
    mockStreamText.mockResolvedValueOnce(feed.source)
    const listener = new FakeListener('agent')
    startSingle(mgr, { topicId: 'a', modelId: 'provider::model', request: req('a'), listeners: [listener] })
    await vi.waitFor(() => expect(listener.errorResults).toHaveLength(1))
    const [[, runtime], [msg, stream]] = mockMainLoggerService.error.mock.calls
    const terminal = listener.errorResults[0].error
    const record = parseErrorLogLine(JSON.stringify({ timestamp: '2026-12-31 00:00:00.000', level: 'error', module: 'AiStreamManager', message: msg, ...stream }))
    console.log('REPLAY', JSON.stringify({reason, runtime: runtime.failure, stream: stream.failure, owners: [runtime.reportingHandled, stream.reportingHandled],
      eligibleByFacts: shouldReportFailure(stream.failure), sentryContext: !!getSentryLogContext(stream),
      doctor: diagnose([record!]).map(d => d.ruleId), status: mgr.inspect('a')?.status, message: terminal.message, statusCode: terminal.statusCode, stage: terminal.streamStage, handled: terminal.reportingHandled}))
    expect(stream.operation).toBe('chat.stream.consume')
    expect(stream.reportingHandled).toBe(true)
    expect(terminal).toMatchObject({message, streamStage:'response-stream', reportingHandled:true})
    expect(terminal.statusCode).toBe(statusCode ?? null)
    expect(stream.failure).toEqual(runtime.failure)
    expect(stream.failure.reason).toBe(reason)
    expect(shouldReportFailure(stream.failure)).toBe(false)
    expect(getSentryLogContext(stream)).toBeUndefined()
  })
```

```sh
pnpm exec vitest run --project main src/main/ai/streamManager/__tests__/AiStreamManager.test.ts -t 'local diagnostic replay' --reporter=verbose --silent=false
```
</details>

## Delivery suite regression found in CI

The [first affected-test run](https://github.com/CherryHQ/cherry-studio/actions/runs/53020846494/job/164173656154) failed to collect `AgentSessionDeliveryService.test.ts`. The dispatcher imports the Claude Code entry point. Its settings builder reads `prepareAgentSessionWorkspaceDirectory`, which the test's whole-module mock hid.

I ran `pnpm exec vitest run --project main src/main/ai/agentSession/__tests__/AgentSessionDeliveryService.test.ts` locally with these results.

| Revision | Observed result |
| --- | --- |
| Base `28beaae2` | 47 passed |
| First patch `466bcfc8` | No tests collected, same missing export as CI |
| Final tree | 47 passed. The existing retry case uses a real retryable `AgentSessionWorkspaceError`. |

Removing that mock also lets the test use the real error predicate. The second commit changes just the delivery test. The stream implementation and new regression tests are byte-identical to the first patch.

## Checks on the final tree

Twelve files, 531 tests passed. I repeated this run on the signed head. Coverage includes cancellation and debug logging, ordinary AI SDK errors, provider errors, runtime dispatcher fallback, stream delivery, Sentry filters and diagnostic rule fixtures. The following commands use pnpm for convenience. I ran the local Vitest, Oxlint and Oxfmt entry points directly with Node.

```sh
pnpm exec vitest run --project main --maxWorkers=3 \
  src/main/ai/streamManager/__tests__/AiStreamManager.test.ts \
  src/main/ai/streamManager/__tests__/AiStreamManager.dispatch.test.ts \
  src/main/ai/streamManager/__tests__/AiStreamManager.pause.test.ts \
  src/main/ai/streamManager/__tests__/pipeMessageStream.test.ts \
  src/main/ai/streamManager/__tests__/pipeStreamLoop.test.ts \
  src/main/ai/runtime/__tests__/errorReporting.test.ts \
  src/main/ai/runtime/aiSdk/__tests__/failureFacts.test.ts \
  src/main/services/errorReporting/__tests__/sentryLog.test.ts \
  src/main/services/diagnostics/scan/__tests__/rules.fixtures.test.ts \
  src/main/services/errorReporting/__tests__/sentry.test.ts \
  src/main/ai/agentSession/__tests__/AgentSessionDeliveryService.test.ts \
  src/main/ai/streamManager/context/__tests__/dispatch.test.ts
pnpm exec oxlint --deny-warnings src/main/ai/streamManager/AiStreamManager.ts src/main/ai/streamManager/__tests__/AiStreamManager.test.ts src/main/ai/agentSession/__tests__/AgentSessionDeliveryService.test.ts
pnpm exec oxfmt --check src/main/ai/streamManager/AiStreamManager.ts src/main/ai/streamManager/__tests__/AiStreamManager.test.ts src/main/ai/agentSession/__tests__/AgentSessionDeliveryService.test.ts
git diff --check 28beaae2fd0fd45f0561f51ca9c21bb065e712c3...HEAD
pnpm change:scope --base origin/main
pnpm docs:affected --base origin/main
pnpm check --plan --base origin/main
```

Scoped lint, formatting and diff checks passed. Scope showed one production file and two test files. I found no changes to documented stream behavior. The plan command only enumerates the wider validation tasks.

## Type-check limits

- I ran `tsrs --noEmit --fast -p tsconfig.node.json --composite false` with tsrs 7.1.0. The first attempt exhausted memory. With `RAYON_NUM_THREADS=2` and `TSRS_THREADS=2`, both revisions returned 97 diagnostics each. Sorted output was identical (125 lines on each side), with no matches for any of the three files affected by this PR. This local checkout relied on a partial package cache, including missing `onnxruntime-node`, `dingtalk-stream`, `tla` and `@microsoft/mxc-sdk`. I did not attribute all errors to a specific cause.
- I also used the TypeScript 5.9.3 compiler API with `tsconfig.node.json` and compared syntactic and semantic diagnostics for the two stream manager files (unchanged since the first patch). For the baseline I substituted both original source files from Git. Both versions had zero manager diagnostics and the same two TS2322 errors on existing `persistAssistant` test callbacks (base lines 4611 and 4835, candidate 4612 and 4836). The patch leaves those tests alone.
- No full application build, full repository suite or live provider calls. The tests verify diagnostic classification and terminal delivery, without measuring production incidence.
