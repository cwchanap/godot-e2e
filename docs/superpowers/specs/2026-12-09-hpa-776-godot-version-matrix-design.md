# Godot 4.7.2 .NET CI compatibility — design specification

- Linear: [HPA-776](https://linear.app/cwchanap/issue/HPA-776/godot-e2e-add-godot-472-net-coverage-without-dropping-451)
- Status: implemented and CI-verified, revised after [design review](https://github.com/cwchanap/godot-e2e/pull/10#pullrequestreview-6274989789) and [follow-up review](https://github.com/cwchanap/godot-e2e/pull/10#pullrequestreview-6275253185)
- Baseline: main at `7433475f4f13f80020867e096aad794716ab048e`; [successful existing CI run](https://github.com/cwchanap/godot-e2e/actions/runs/39106446376)
- Companion: [implementation plan](../plans/2026-12-09-hpa-776-godot-version-matrix.md)

## 1. Goal

Prove the existing out-of-process GDScript/GdUnit4 and C#/gdUnit4Net harness works on Godot 4.7.2 .NET without dropping 4.5.1 .NET coverage or raising the shipped addon's minimum API/runtime requirements. The current Linux and Windows gates run 4.5.1 .NET with .NET 8 and GdUnit4 6.2.1. The existing real gameplay, lifecycle, and artifact tests already cover launch, action/click, state and exit; reuse them.

## 2. Design

### 2.1 Matrix and release

| Hosted CI | 4.5.1 .NET | 4.7.2 .NET |
| --- | --- | --- |
| Linux (Xvfb) | Existing full gate + package contract | Same full gate |
| Windows | Existing full gate | Same full gate |

Add a two-value matrix to each existing job (`linux`, `windows`), with explicit OS/version job names, `fail-fast: false`, no allowed failure, and no reusable-workflow abstraction. Keep `release.needs: [linux, windows]` unchanged; both entire matrices must succeed before publishing. Run the engine-independent packaging contract only on Linux 4.5.1. Existing release archive contents and tag handling stay unchanged. Review reports no branch protection; rulesets were independently confirmed empty, but branch protection API returned 403 to this integration. No branch protection changes are part of this work.

Retain setup-godot v2.4.1, setup-dotnet v4, .NET 8, GdUnit4 6.2.1 and existing gdUnit4Net pins. [Official Godot 4.7.2 release](https://github.com/godotengine/godot-builds/releases/tag/4.7.2-stable) has Linux/Windows mono assets. Both [4.5.1](https://github.com/godotengine/godot/blob/4.5.1-stable/modules/mono/editor/GodotTools/GodotTools.ProjectEditor/ProjectGenerator.cs#L15) and [4.7.2](https://github.com/godotengine/godot/blob/4.7.2-stable/modules/mono/editor/GodotTools/GodotTools.ProjectEditor/ProjectGenerator.cs#L15) use net8.0 as their minimum target. Compatibility is proved by the four-lane CI matrix.

### 2.2 Isolation and the editor-managed SDK

Hosted matrix cells each get an independent fresh runner and checkout. This is the version-specific import/build-cache boundary: no `.godot`, `.godot/mono/temp`, bin/obj, reports or generated UIDs are shared/restored. Keep existing checkout, installer and working-directory paths. setup-godot's [v2.4.1 cache key](https://github.com/chickensoft-games/setup-godot/blob/v2.4.1/src/main.ts#L125-L132) is the download URL (including version/platform/mono variant and template suffix), so keep installer caching enabled. Local developers use one worktree per engine instead of reusing an imported project.

Extend the existing Resolve Godot executable step in each OS job: resolve and export the same GODOT_BIN used for bootstrap and both child launch paths (retain Windows cygpath conversion), run that executable with --version and log the raw result. Require the exact selected patch and stable mono build, using a literal prefix including the dot after mono. Assign the resolved path to a shell variable before writing GITHUB_ENV; the new env value is only available to subsequent steps. Abort on missing executable, failed version command or mismatch. No separate guard script or new expectation environment variable.

Keep the source-controlled fixture Godot.NET.Sdk/4.5.1 pin and net8.0, project feature baseline and shipped net8.0 BCL-only client unchanged. The fixture SDK is not part of the distributed client API. Build the root fixture before bootstrap as today. During headless editor import the C# plugin calls ApplyNecessaryChangesToSolution, which [upgrades the project SDK to the editor's own version](https://github.com/godotengine/godot/blob/4.7.2-stable/modules/mono/editor/GodotTools/GodotTools.ProjectEditor/ProjectUtils.cs#L60-L94) and [saves the csproj](https://github.com/godotengine/godot/blob/4.7.2-stable/modules/mono/editor/GodotTools/GodotTools/GodotSharpEditor.cs#L433-L451). Do not introduce custom SDK substitution. Immediately after Bootstrap GdUnit4, log `git diff -- GodotE2E.csproj`, enforce the exact matrix SDK attribute and `net8.0` target framework in the existing fixture with two fail-fast `grep -Fq` assertions (see companion plan), and only then rebuild `dotnet build GodotE2E.csproj` in both lanes before running suites. A missing or mismatched SDK/TFM fails the job before the rebuild; log inspection alone is not acceptance. This ensures the assembly corresponds to the editor-upgraded fixture, not an ambiguous pre-import build. Verify the actual rewrite and runtime on the first CI run; if it does not occur or build/import fails, investigate the concrete error before claiming support. Never commit generated project upgrades or silently change minimum requirements.

### 2.3 Tests and diagnostics

Keep both OS workflows' existing order and real tests: initial root build, bootstrap/editor import, post-bootstrap rebuild, isolated clean GDScript-only consumer import, normal unit/integration suites, full C# suite, intentional failure harness (exit 100 and all five files), and always-run survivor scan. Linux continues using Xvfb and Windows native invocation. No new harness, duplicated assertions or engine-version fixture methods. Both game launch paths already use the same validated GODOT_BIN in CI. The GDScript launch result also contains the child's existing hello `godot_version` if useful in diagnostics; no new protocol field.

The real gameplay tests already assert GDScript press/release counts, button click state and process death, and C# scene, Echo, action count/state, click and disposal. Require those cases to execute successfully. For rendered screenshot acceptance, strengthen the existing `tests/integration/failure_artifact_test.gd` assertion to load screenshot.png with Godot Image and assert a valid nonempty decoded image with positive dimensions. Both language clients use the same server screenshot command; no duplicate C# parser or separate UI/visual approval gate. Existing C# screenshot artifact assertions remain. This is a harness compatibility change, not new UI; screenshot capture/decoding and fixture state checks provide automated visual evidence.

Use normal Actions step logs for setup/build/import diagnostics; no custom tee/log plumbing. Qualify existing artifact names by OS and matrix version (TRX always when available; reports/test_output on failure). Keep the expected-failure artifact checks and survivor scan. The intentional harness is already a reproducible diagnostic exercise; no throwaway branch to force failure.

### 2.4 Separate packaged Godot MCP smoke

Defer the supplementary packaged MCP smoke as expressly permitted by HPA-776. It belongs in godot-mcp's existing Node/packed-CLI test setup, not in this addon CI. Tracked in [HPA-1083](https://linear.app/cwchanap/issue/HPA-1083/godot-mcp-add-packaged-godot-472-net-runtime-compatibility-smoke), a non-blocking follow-up with explicit GODOT_PATH, get_godot_version, real launch, button action/state, screenshot and exit on Linux 4.7.2 .NET. This avoids a cross-repository gating dependency. Neither install a Node toolchain here nor upgrade the MCP package. The four harness lanes remain required, independently of the MCP follow-up.

## 3. Non-goals

No new public API/protocol, package minimum or dependency upgrade, language pairing, extra platform, export-template coverage, visual UI changes, or unrelated workflow abstraction. No MCP implementation in this repository.

## 4. Acceptance

All four matrix jobs passed with the actual exact stable mono patch logged, fresh import, passing fail-fast SDK/TFM assertions and deterministic matching fixture rebuild, both real gameplay suites running without skips, decoded rendered screenshot evidence, expected-failure diagnostics, and no surviving child. Artifacts use unique OS/version names, source pins remain unchanged, package contract passes, and release still depends on both whole matrices. The implementation agent retrieves CI results/reports using GitHub MCP; no human acceptance. See the companion plan for concrete checks. Packaged MCP runtime acceptance is in HPA-1083.
