# HPA-776 — implementation plan: add Godot 4.7.2 .NET CI coverage

- Issue: [HPA-776](https://linear.app/cwchanap/issue/HPA-776/godot-e2e-add-godot-472-net-coverage-without-dropping-451)
- Design: [Godot version matrix](../specs/2026-12-09-hpa-776-godot-version-matrix-design.md)
- Scope: implement, verify and merge in this **single PR** (currently documentation-only draft); no dependency on another PR for the harness matrix.

## 1. Establish baseline and version guard

Files: `.github/workflows/ci.yml`, `tests/scripts/assert_godot_version.sh` (new, if useful for sharing the guard across OS jobs).

- [ ] Run or inspect a fresh successful 4.5.1 baseline on main for both OSes; record existing check names, runner commands, package contract, test counts, and current failures if any.
- [ ] Add the small shared Bash version guard: resolve GODOT_BIN, reject absent/invalid executable and unexpected version, print raw Godot --version (stable mono for the expected patch), expected patch, executable path, and dotnet --info. Normalize Windows path for Bash invocation as needed, preserve native path for .NET subprocesses. Use exact numeric patch comparison (4.7.20 is not 4.7.2). Capture stdout/stderr and propagate command failure.
- [ ] Verify guard succeeds for actual 4.5.1 and 4.7.2 .NET installations and fails for a mismatching expected version, non-.NET version text, absent executable or failed invocation; include a small shell regression test with a fake version command if helpful, but real binaries are mandatory in CI.

## 2. Add the engine matrix without losing coverage

File: `.github/workflows/ci.yml`.

- [ ] Add strategy.matrix.include entries for Godot 4.5.1 and 4.7.2 in each of the existing linux/windows jobs, with baseline check names Linux and Windows and explicit names for newer lanes. Set fail-fast: false. Keep both job IDs in release.needs; no continue-on-error or conditional bypass of required test steps. Verify required status checks are not invalidated.
- [ ] Use actions/checkout path per engine (engine-4.5.1 / engine-4.7.2); set defaults.run.working-directory accordingly. Configure setup-godot inputs version, use-dotnet: true, version-specific install/download/bin paths outside the checkout. Verify installer cache key scopes OS, version and mono, or turn off installer caching. Do not cache .godot or build outputs; separate workspace is the import/build-cache boundary.
- [ ] Set GODOT_E2E_EXPECTED_VERSION from the matrix, preserve explicit GODOT_BIN and Windows cygpath handling. Validate the executable before root build, bootstrap or tests. Keep .NET 8 and all dependency pins initially.
- [ ] Build GodotE2E.csproj before the first main-project editor invocation. Start with committed 4.5.1 SDK; only if 4.7.2 runtime/build fails due to SDK compatibility, document reproducer and use matching Godot.NET.Sdk/4.7.2 inside that lane's isolated fixture checkout before build/import (validate replacement, log effective SDK/TFM, never commit a changed minimum). Side-by-side host SDK installation only if demonstrated necessary; preserve net8.0. If an actual addon API/package baseline change is needed, stop and surface it for separately reviewed scope.
- [ ] Keep bootstrap, clean GDScript-only import, full unit/integration suites, full C# suites, expected-failure artifact harness and always-run survivor scan in every lane. Retain Xvfb on Linux, native invocation on Windows, and package contract on the baseline Linux lane. Preserve exact status-100 and five-artifact checks.
- [ ] Write lane-local diagnostics (version, build and import output) and retain exit status when using tee. Use OS/version-qualified artifact names and workspace-qualified upload paths; upload TRX always where present and logs/reports/test_output on failure. Ensure early setup/build/import failure has useful logs (initialize diagnostic directory before validation and avoid assuming test output exists).
- [ ] Validate workflow YAML (actionlint where available) and inspect a four-lane run; confirm that release still depends on both entire matrices and only publishes stable SemVer tags. Do not push a real release tag to test gating.

## 3. Make the existing real tests prove the child engine version

Files: `tests/fixtures/minimal/main.gd`, `tests/fixtures/csharp/Main.cs`, `tests/integration/gameplay_smoke_test.gd`, `tests/csharp/GameplaySmokeTest.cs`; optionally existing screenshot assertion test file.

- [ ] Add test-only remote callable helpers returning numeric engine major/minor/patch from Engine.get_version_info()/Engine.GetVersionInfo(). Do not add product protocol commands. Use existing remote call_method / CallMethodAsync wrappers in the real gameplay tests; log returned child version, assert exact CI expected version. Local runs without expected version may assert valid version shape rather than fail on an unset variable; CI always supplies it and fails if missing.
- [ ] Preserve/assert GDScript ui_accept press/release and click state, and C# ActionCount, ActionPressed, ClickStatus, scene and Echo method state. Keep existing disposal and OS/PID survivor checks. The C# fixture must execute actual C# methods in the real .NET game; a fake protocol server or RunnerSmokeTest is insufficient.
- [ ] Strengthen one existing rendered screenshot assertion per language, if needed, to validate a readable nonempty PNG (e.g. Godot Image load for GDScript, PNG signature/IHDR nonzero dimensions or existing decoder for C#). Avoid adding a graphics dependency just for this. Preserve all diagnostic capture and intentional failure regression tests.
- [ ] Run focused gameplay tests using each explicit engine in distinct worktrees (or the corresponding CI lanes), then the full suites; confirm relevant test cases appear in reports/TRX and were not skipped. Compare baseline counts/coverage with main, accounting for any newly added assertions.

## 4. Supplement with a packaged MCP smoke (one platform)

Files if practical: `tests/mcp/package.json`, lockfile, `tests/mcp/smoke.mjs` (or equivalent small isolated script), `.github/workflows/ci.yml`.

- [ ] Check npm availability of the existing pinned `@cwchanap/godot-plugin@0.1.5` and compatible `@modelcontextprotocol/sdk@0.6.0`; no package upgrade or build from source masquerading as packaged coverage. Use Node 20 and locked installation in an isolated test directory. Use official SDK Client and StdioClientTransport. Do not introduce a generalized test framework.
- [ ] Create a scratch GL Compatibility GDScript project with one scene (root Main, Button, status Label); pressing the button changes label text and creates a marker node. Use an explicit main scene and run a real editor import on the scratch project if required. Keep scratch project/imports outside the tracked addon checkout. Supply GODOT_PATH=GODOT_BIN to the server and use a rendered Xvfb session.
- [ ] MCP tool sequence (assert every result; expected missing node is explicitly handled):
  1. Connect to installed godot-plugin CLI over stdio; verify server name/version and tool listing; call get_godot_version and assert 4.7.2 mono.
  2. Call run_project with projectPath and runtimeControl: true; bounded poll get_runtime_state until connected and correct scene; find_node /root/Main/Button; confirm /root/Main/ClickedMarker absent.
  3. capture_screenshot before input, assert valid nonempty PNG; invoke_node_action with nodePath /root/Main/Button and action press. Poll find_node for /root/Main/ClickedMarker; require present, correct type/path. Do not invent a get_property MCP tool. Capture after screenshot and verify visible status label change; use deterministic fixture visuals and image evidence, not exact whole-screen equality.
  4. In finally, call stop_project, confirm disconnected, close stdio client, check scratch-project Godot process exited (not covered by --gdunit-e2e scan). If cleanup fails, terminate only owned children, report the failure and retain diagnostic output.
- [ ] Run smoke only in Linux 4.7.2 lane, after harness tests, retaining screenshots and tool results for verification (and on failure). Bound all waits/overall test time. Verify failure exits nonzero and cleanup occurs.
- [ ] If packaged installation or bridge compatibility blocks this small integration, record the specific version/command/error and create/link a follow-up Linear task with the exact same acceptance flow. Do not add a silent skip, use an unpublished build as a substitute, or block all four harness jobs on an unplanned MCP package change.

## 5. Documentation and scope check

Files: `README.md` and companion spec/plan.

- [ ] Update support wording and CI table: minimum Godot 4.5 / 4.5.1 .NET baseline, tested Godot .NET 4.5.1 and 4.7.2 on Linux and Windows; .NET 8 and GdUnit4 6.2.1 baseline retained. Describe engine-specific worktrees, GODOT_BIN, optional GODOT_E2E_EXPECTED_VERSION, and separate packaged MCP smoke using GODOT_PATH.
- [ ] Document effective fixture SDK per lane and any verified exception; do not claim all versions/platforms tested. Describe log/artifact lookup and expected failure harness. If MCP smoke deferred, include linked ticket and exact reason.
- [ ] Check diff for unrelated changes, generated imports/build artifacts, dependency/API minimum bump, or modifications to release package contents. No new art/SFX or UI changes.

## 6. End-to-end acceptance checklist

All evidence must be obtained by the implementation agent via automated CI and MCP, with links to the relevant runs/artifacts or MCP transcript in the PR. No human acceptance gate. The four CI combinations are required because the ticket is compatibility coverage across the existing platform gate; a single Linux MCP run is sufficient, with no additional native-platform MCP acceptance.

| ID | Required verification | Evidence |
| --- | --- | --- |
| AC1 | Linux 4.5.1 and Windows 4.5.1 pass the pre-existing full gate | GitHub Actions job results and GDScript/C# reports showing real gameplay cases |
| AC2 | Linux 4.7.2 and Windows 4.7.2 pass the same full gate, fresh import and clean consumer import, with no skipped real gameplay | CI job links, editor/build logs, test reports/TRX |
| AC3 | Every lane logs actual stable mono patch, validates selected path, and child engine reports match; intentionally wrong version fails | Raw version output, strict guard regression, real child version assertions in both test paths |
| AC4 | Real GDScript and C# launch, action/click, remote state/method assertions, readable rendered screenshot, clean shutdown, no orphan child | Existing strengthened integration cases and survivor scan; no mock-only proof |
| AC5 | Expected failure harness exits 100 and writes screenshot.png, scene_tree.json, engine_logs.json, stdout.log, stderr.log; ordinary test suite succeeds | Harness output; uniquely named failure-artifact configuration and actual upload evidence on a controlled failure (e.g. temporary test branch/run or existing failure run), no intentional red test committed |
| AC6 | Version-specific checkout/import/build isolation, unique OS/version artifact names, no shared generated cache, 4.5.1/net8.0 baseline pins retained, package contract passes | Workflow and source diff, CI output, baseline Linux package test |
| AC7 | Release depends on all four required matrix cells; failing cell cannot release; no actual publication | Workflow dependency/static validation and CI statuses |
| AC8 | Linux 4.7.2 packaged MCP server validates engine, launches real scratch game, presses button, verifies marker state, captures before/after screenshots, stops and reaps child | Automated MCP stdio transcript and screenshots via CI/MCP; or linked explicit follow-up with reproducible blocker as permitted by ticket |
| AC9 | MCP visual acceptance on one Linux fixture: expected button/label layout and state transition visible in before/after screenshot; no UI mockup exists | Agent inspects screenshots via MCP capture_screenshot (or retrieved MCP-generated screenshot evidence); no pixel-perfect cross-engine comparison or manual approval. If packaged smoke is deferred, use available Godot MCP for a representative fixture screenshot check where possible; document unavailable tool and use harness-rendered PNG via GitHub MCP as evidence, with follow-up retaining packaged visual check |

Run the existing commands in the version-specific checkout (Linux prepend the existing xvfb-run options to non-headless test runners):

```bash
export GODOT_BIN=/absolute/path/to/selected/godot
export GODOT_E2E_EXPECTED_VERSION=4.7.2 # 4.5.1 in baseline worktree
dotnet build GodotE2E.csproj
./scripts/bootstrap_gdunit4.sh
bash tests/scripts/bootstrap_gdunit4_import_test.sh
./addons/gdUnit4/runtest.sh -a tests/unit -a tests/integration -c
dotnet test tests/csharp/GodotE2E.Tests.csproj --logger trx
# Separate expected-failure step with exit 100 and all five files verified.
bash tests/scripts/assert_no_e2e_children.sh
bash tests/scripts/package_release_test.sh
```

Follow the actual workflow for Windows native-path handling, Linux display setup, exact failure harness and any proved lane-only fixture SDK override. Test only the requested versions; avoid unrelated hardening.

## 7. Risk and contingency

- Godot .NET binary/SDK version coupling: prove with actual root build + C# fixture, keep consumer baseline intact, use a narrow isolated CI override only if required.
- Import cache contamination: new version-scoped checkout, no generated cache restoration; retain clean GDScript-only consumer test.
- New Windows/runtime differences: keep existing platform coverage, capture logs; do not mask failures with increased timeouts or skips without evidence.
- Matrix cost: four parallel jobs rather than two, reuse existing suites and installer cache if safe; no additional OS or duplicate broad MCP matrix.
- Package availability: v0.1.5 release manifest is verified; registry installation and real runtime behavior have not been tested at planning time. Follow-up allowed only for supplementary smoke.
- Branch protection may not be readable using current GitHub access: preserve baseline display names and verify required check settings/status if possible; never relax rules to get a green merge.

Planning evidence: repo main tree, CI workflow, bootstrap scripts, C# projects, gameplay tests, failure capture and process scan were inspected; no runtime tests were executed and no implementation changes are included in this draft.
