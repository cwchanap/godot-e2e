# Godot 4.7.2 .NET CI compatibility — design specification

- Linear: [HPA-776](https://linear.app/cwchanap/issue/HPA-776/godot-e2e-add-godot-472-net-coverage-without-dropping-451)
- Status: proposed (implementation not yet started)
- Baseline: main at `7433475f4f13f80020867e096aad794716ab048e`
- Companion: [implementation plan](../plans/2026-12-09-hpa-776-godot-version-matrix.md)

## 1. Context and goal

The addon provides out-of-process GDScript/GdUnit4 and C#/gdUnit4Net testing. Currently `.github/workflows/ci.yml` runs a full Linux and Windows gate with Godot .NET 4.5.1, .NET 8 and GdUnit4 6.2.1. The release job depends on both jobs. The root game fixture uses Godot.NET.Sdk/4.5.1 and net8.0; the shipped BCL-only C# client and test project use net8.0/C# 12. `project.godot` declares the 4.5, C#, GL Compatibility features.

The existing suites already exercise real child processes: `tests/integration/gameplay_smoke_test.gd` checks input/click state and process death; `tests/csharp/GameplaySmokeTest.cs` checks C# state, method invocation, input, signals, screenshot/diagnostic capture, and teardown. `scripts/bootstrap_gdunit4.sh` performs a real editor import when GODOT_BIN is set; `tests/scripts/bootstrap_gdunit4_import_test.sh` checks an isolated GDScript-only consumer import. Do not replace these with mocked or version-only checks.

Goal: prove the same harness works on Godot **4.7.2 .NET** without dropping 4.5.1 .NET coverage or raising the published minimum API/SDK/runtime requirements.

## 2. Decisions

### 2.1 Test matrix and release gate

| CI job family | 4.5.1 .NET | 4.7.2 .NET |
| --- | --- | --- |
| Linux (ubuntu-latest, Xvfb) | existing full gate | same full gate + packaged MCP smoke where practical |
| Windows (windows-latest) | existing full gate | same full gate |

Add a two-value version matrix to each existing OS job; retain separate OS bodies rather than inventing a reusable-workflow abstraction. Use fail-fast: false and no continue-on-error on the harness lanes. Keep the existing Linux/Windows baseline check display names using matrix include entries; label new checks explicitly with engine version. Check repository rules before changing check names; no branch-protection relaxation. Both matrix job families remain in release.needs so a failure in any required version/OS lane prevents publishing. Keep the engine-independent package contract at least in the existing Linux 4.5.1 lane and keep release contents unchanged.

Retain existing setup-godot v2.4.1, setup-dotnet v4 and .NET 8 initially. Godot's official [4.7.2 .NET release assets](https://github.com/godotengine/godot-builds/releases/tag/4.7.2-stable) include Linux x86_64 and Windows x86_64; the [4.7.2 build script](https://github.com/godotengine/godot/blob/4.7.2-stable/modules/mono/build_scripts/build_assemblies.py) still refers to net8.0 GodotPlugins output. That is evidence to start with .NET 8, not proof the integration passes. No engine/action/package upgrade other than adding the engine lane.

### 2.2 Version isolation and import/build contract

Each job checks out the same commit into a version-specific workspace (e.g. `engine-4.5.1/` or `engine-4.7.2/`); run shell steps in that workspace and qualify upload-artifact paths from the outer workspace (actions do not inherit run working-directory). Place installer downloads/binaries under version-specific installer paths outside the checkout. Keep `.godot`, `.godot/mono/temp`, generated UIDs, bin/obj, reports and test_output private to that checkout. Do not restore or share generated Godot imports, build outputs, or test artifacts. If retaining setup-godot's installer download cache, verify its key includes OS, engine version and .NET variant; otherwise disable it. No new persistent cache service. Local users use separate git worktrees for each version, not a reused .godot directory.

Resolve the installed executable once to GODOT_BIN, preserving Windows native-path conversion; use it for the editor import and child processes. Log executable, raw --version, expected engine version and dotnet --info; fail early unless the executable reports the exact stable patch and mono/.NET build. For Windows shell invocation, preserve the already-working path convention and verify the actual binary is runnable. Set a CI-only expected-version env var (e.g. GODOT_E2E_EXPECTED_VERSION) from the matrix. Assert the exact engine version in the running GDScript and C# gameplay fixtures as well (section 2.4). No fallback to a PATH binary in CI when the explicit path is invalid.

The source-controlled root Godot.NET.Sdk/4.5.1 pin, net8.0, project.godot feature baseline, BCL-only client, test package pins and supported language pairings stay unchanged. First build the root fixture with its committed SDK on both engines, before bootstrap/editor import. If 4.7.2 demonstrably requires a matching GodotSharp/SDK assembly version, record the failure and use a matching SDK **only in the isolated CI fixture checkout** (validate exactly one expected SDK token before substituting, before build/import; report actual resolved SDK and target framework). This does not change the shipped client or checked-in default and keeps the 4.5.1 lane compiling its baseline. A required newer host .NET SDK can likewise be installed side-by-side only in the affected lane, with evidence; net8.0 and package minimum remain. If a product API/minimum requirement must change or existing GdUnit pins cannot work, surface concrete errors for separate review rather than silently broadening scope or marking the lane green.

### 2.3 Preserve the test flow and diagnostics

Both versions run the root build, real headless editor import through bootstrap, clean GDScript-only import check, normal unit/integration suites, full C# test suite, separate expected-failure harness (must exit 100 and produce all five named files), and always-run survivor scan. Linux keeps Xvfb for non-headless gameplay/screenshots; Windows keeps native runner invocation. Retain the existing Linux package contract. Do not run the intentionally failing fixture with the normal suite.

Record build/import logs and version metadata under a lane-local diagnostic directory before the first Godot invocation; pipe output through tee with pipefail so a failure is not swallowed. Upload C# TRX always when present and diagnostics, reports and test_output on failure, even for setup/build/import failures where suites never started. Name all artifacts with OS and exact engine version; avoid upload-artifact v4 name collisions. Keep the expected-failure harness's artifact verification and the survivor scan intact. Do not commit generated screenshots or reports.

### 2.4 End-to-end proof of actual engine/runtime

Reuse existing real gameplay tests; do not create a duplicate test harness. Add a test-only fixture method exposing Engine.get_version_info() / Engine.GetVersionInfo() (return numeric major/minor/patch or normalized string) on the existing minimal GDScript and C# fixtures, called via the existing real game remote method wrappers. In CI require the expected-version variable and assert the actual child version against it; local runs without the variable still assert a valid engine version and log it, or explicitly set the variable for strict verification. Assert actual .NET binary identity at CI setup; the C# fixture executing its exported members and methods is runtime proof, not merely a .NET installer label. Verify C# input ActionCount == 1, ActionPressed == false and ClickStatus == clicked; GDScript press/release counts and click result remain asserted. Preserve real child exit checks and after-test cleanup.

Use existing screenshot/diagnostic capture tests on both versions; require readable nonempty PNG evidence (decode or validate dimensions rather than only file existence) from at least one real rendered fixture on each lane. No new visual design or mockup; compare a representative fixture screenshot before/after input, ensuring labels/button and clicked state render as expected on one Linux lane via MCP (section 2.5), and do not require pixel equality across engines/OS.

### 2.5 Small packaged MCP compatibility check (Linux 4.7.2 only)

The user's separate [godot-mcp v0.1.5](https://github.com/cwchanap/godot-mcp/tree/v0.1.5) is distributed as `@cwchanap/godot-plugin@0.1.5` (binary godot-plugin; SDK 0.6.0). Its actual tool surface includes get_godot_version, run_project(runtimeControl: true), get_runtime_state, find_node, invoke_node_action(press), capture_screenshot, stop_project. The bridge's find_node returns existence/type, **not arbitrary properties**. The button action emits pressed; it is not physical input, which remains proven by the harness above.

Prefer a small automated stdio MCP client using the published pinned package (not the MCP source checkout or an in-memory mock) and its compatible SDK. Install in a scratch directory, explicitly set GODOT_PATH to the validated GODOT_BIN, run under Xvfb, and use a disposable GDScript project with one button and a visible state label; button press creates a uniquely named marker node. Assert 4.7.2 mono from get_godot_version; launch with runtimeControl, poll connected with a bounded deadline, find the button, assert marker absent before action and present after, capture/decode a rendered PNG before/after, and stop in finally. Assert disconnected and no scratch-project game process remains; the existing --gdunit-e2e survivor scan does not cover MCP children. Ensure logs/fixture screenshots are saved as lane artifacts. Use finite timeouts and terminate only the smoke's own child if needed. Package can modify the scratch project to install its bridge; never let it modify the tracked addon/test checkout. No MCP package changes, no npm latest, no second platform for this smoke.

If package retrieval or existing bridge behavior prevents the small smoke, do not fake a pass or make it a replacement for harness coverage: document the specific attempted command/error and open/link a separate Linear follow-up for the packaged smoke, with the same acceptance flow. The issue explicitly permits that deferral; the four harness lanes are never optional. Confirm registry availability during implementation; the release/tag manifest is verified, but installation/execution is not yet verified.

## 3. Non-goals

- Raising the Godot minimum, dropping 4.5.1, changing the public E2E protocol/client API, changing language pairings, or making a new package release.
- Upgrading GdUnit4, gdUnit4Net, the packaged MCP plugin, or unrelated workflow actions.
- macOS/mobile/export-template coverage, platform-specific UI work, performance benchmarking, new art/SFX, a general-purpose MCP test framework, or a workflow refactor beyond what the matrix requires.

## 4. Acceptance

All four required jobs pass on the implementation PR, independently report the exact selected .NET engine, perform fresh editor import and both real GDScript/C# gameplay tests without skips, validate input-to-state and clean shutdown, and maintain expected-failure diagnostics and survivor scan. A deliberately wrong expected version fails the version check; no failed lane can permit release. Package contract and source baseline remain unchanged. Artifacts are unique and discoverable by OS/version. The Linux 4.7.2 packaged MCP smoke proves real launch/action/state/screenshot/exit, or a concrete linked follow-up records why it cannot be done now; MCP is supplementary and never replaces the real C# and GDScript paths. See the companion plan for executable checks and evidence.
