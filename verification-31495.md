# Verification of unpacked ASAR paths on Windows

Tested on Windows 11 x64. Baseline `b73f3a3c8cd309d36b6cb58fbf64bbc152147a93`. Candidate `474aeb4c883779c17b26d415fc079a04c19b9238`. The signed commit's tree matched the tested files. This is an independent driver-level reproduction. It does not establish the cause on the machines in #29647.

## Packaged Electron and SQLite

I exercised the repository's `openBetterSqlite3IndexDriver` in a minimal packaged Electron 45.2.2 x64 app. The SQLite modules came from the [Cherry Studio v2.2.9 Windows x64 installer](https://github.com/CherryHQ/cherry-studio/releases/tag/v2.2.9). I verified the installer and Electron zip against their GitHub release digests. The same `vec0.dll` was used throughout (SHA-256 `6b48d4d9ba457a4f7bdae96e7bfe427613af68f57df95d63a3999d4e9a092e2b`).

| Launch path | Baseline | Candidate |
| --- | --- | --- |
| Direct | v0.1.10-alpha.4.aiany.2 | v0.1.10-alpha.4.aiany.2 |
| Directory junction to the same app directory | SQLite module load error | v0.1.10-alpha.4.aiany.2 |
| Direct with path case changed | v0.1.10-alpha.4.aiany.2 | v0.1.10-alpha.4.aiany.2 |

The values are the result of `SELECT vec_version() AS version`. The baseline junction launch raised `SqliteError: 找不到指定的模块。` in `Database.loadExtension`. The candidate loaded the DLL from the physical unpacked directory. Both revisions were also checked with a smaller `node:sqlite` probe on packaged Electron 43.2.0 and 45.2.2. The same three paths gave the same pattern.

### Replay

1. Use a fresh Windows x64 Electron 45.2.2 distribution. Copy `electron.exe` to `PathProbe.exe`. Check that the packaged entry sees `app.isPackaged === true`. The default executable name yielded false in a preliminary setup check and does not exercise the packaged branch.
2. In a staging app, copy `node_modules/better-sqlite3` (13.0.3) and `node_modules/@aiany/sqlite-vec-windows-x64` from the installer's `resources/app.asar.unpacked`. Copy `node_modules/sqlite-vec` from its ASAR. Both sqlite-vec packages are 0.1.10-alpha.4.aiany.2.
3. Compile `src/main/features/knowledge/pipeline/vectorstore/indexStore/BetterSqlite3Driver.ts` and `src/main/utils/asar.ts` as CommonJS with TypeScript (ES2023, esModuleInterop), keeping them next to each other and resolving the driver's `@main/utils/asar` import to `./asar`. Use the same driver for both builds. Set up the app entry to run this check, log the result and exit. Give each launch a fresh database path and profile.

```js
const { app } = require('electron')
const { getLoadablePath } = require('sqlite-vec')
const { toAsarUnpackedPath } = require('./asar')
const { openBetterSqlite3IndexDriver } = require('./driver')
const resolved = getLoadablePath()
const load = toAsarUnpackedPath(resolved)
console.log(app.isPackaged, app.getAppPath(), resolved, load, require('original-fs').existsSync(load))
const db = openBetterSqlite3IndexDriver(process.env.PROBE_DB)
try {
  console.log(db.execute('SELECT vec_version() AS version').rows[0].version)
} finally {
  db.close()
}
```

4. Write `resources/app.asar` with `@electron/asar` 4.0.1 using `unpackDir: 'node_modules/{better-sqlite3,@aiany/sqlite-vec-windows-x64}'` and `unpack: '**/*.{node,dll}'`. Create a directory junction pointing to the runtime directory with `fs.symlinkSync(runtime, link, 'junction')`. Launch PathProbe directly, via the link and with the direct path lowercased. Repeat after swapping the ASAR helper from baseline to candidate.
5. On the junction launch, Electron reports the linked archive and module resolution returns the target archive. Before the change, the load path still includes `app.asar` and the physical file check returns false. After the change the same check returns true under `app.asar.unpacked`.

## Regression tests and scope

Node 26.15.1 and Vitest 5.1.2. The workspace install was incomplete, so I used an isolated source snapshot with cached dependencies linked by lockfile versions, built the agent runtime packages and ran the repository's main project configuration. The same test with the original helper failed the junction assertion (received the archived DLL path, expected the unpacked path). With the candidate restored, all four helper tests passed, including unrelated paths, already-unpacked files and an unavailable launch archive.

```sh
node node_modules/vitest/vitest.mjs run --project main src/main/utils/__tests__/asar.test.ts src/main/utils/__tests__/bundledGit.test.ts src/main/utils/__tests__/builtinSkills.test.ts src/main/ai/agents/builtin/__tests__/BuiltinAgentProvisioner.test.ts src/main/features/knowledge/pipeline/vectorstore/indexStore/__tests__/BetterSqlite3Driver.test.ts --reporter=verbose
```

Five files passed, 39 tests passed and the Linux-x64-only AVX test skipped on Windows. Scoped Oxlint with warnings denied and Oxfmt checks passed for both changed files. A standalone TypeScript strict no-emit check passed for the helper and its test. I inspected the change scope and affected architecture references. No documentation contract changed.

The full workspace test suite, full app UI and original reporters' setups were outside these checks. No knowledge-base creation result on an affected installation is claimed.
