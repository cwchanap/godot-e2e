# HPA-776 — implementation plan: Godot 4.7.2 .NET CI compatibility

- Issue: [HPA-776](https://linear.app/cwchanap/issue/HPA-776/godot-e2e-add-godot-472-net-coverage-without-dropping-451)
- Design: [Godot version matrix](../specs/2026-12-09-hpa-776-godot-version-matrix-design.md)
- Scope: one implementation PR (this documentation-only draft becomes the implementation PR).
- Baseline: [green CI run 39106446376](https://github.com/cwchanap/godot-e2e/actions/runs/39106446376) on main `7433475`. No repeat baseline run needed.

## 1. Prove the matrix early

File: `.github/workflows/ci.yml`.

- [x] Add a two-value `strategy.matrix.godot: ["4.5.1", "4.7.2"]` and `fail-fast: false` to the existing linux/windows jobs. Name jobs by OS and matrix version; set setup-godot version from the matrix, retain use-dotnet, .NET 8 and existing cache/default checkout paths. Hosted runner isolation is sufficient; do not restore generated project caches.
- [x] Change all four upload-artifact names to include matrix version, e.g. linux-4.7.2-csharp-testresults and linux-4.7.2-test-artifacts. Keep existing upload conditions/paths. Restrict the existing Linux package contract to 4.5.1 only. Preserve both release.needs entries and stable-tag gate.
- [x] Include the minimal inline version guard and post-bootstrap rebuild below in this first implementation commit so the first four-cell run has deterministic engine/SDK evidence (no separate guard/test infrastructure). Push and inspect the four cells before spending time on other changes; investigate actual setup/import/runtime failures rather than assuming compatibility.
- [x] In each Resolve Godot executable Bash step, resolve `godot_path`, preserve Windows native-path conversion, write GODOT_BIN to GITHUB_ENV and use the local shell variable in that same step (GITHUB_ENV is not immediately effective). Example guard, with the existing resolution preceding it:

```bash
version="$("$godot_path" --version)"
echo "Godot: $version"
case "$version" in "${{ matrix.godot }}.stable.mono."*) ;; *) echo "Expected ${{ matrix.godot }} .NET, got $version" >&2; exit 1 ;; esac
```

  Explicit bash shell failure handling must propagate an unsuccessful invocation. Exact patch and mono check, not substring or PATH fallback.
- [x] Preserve pre-bootstrap root C# build; after the existing Bootstrap GdUnit4 step, use one Bash rebuild step per OS with explicit fail-fast SDK and TFM checks. This is not a custom SDK override. For the current single-target fixture use fixed-string matching so dots in the version cannot be interpreted as regex wildcards:

```bash
git diff -- GodotE2E.csproj
grep -Fq 'Sdk="Godot.NET.Sdk/${{ matrix.godot }}"' GodotE2E.csproj || { echo "Expected fixture SDK Godot.NET.Sdk/${{ matrix.godot }}" >&2; exit 1; }
grep -Fq '<TargetFramework>net8.0</TargetFramework>' GodotE2E.csproj || { echo "Expected fixture target framework net8.0" >&2; exit 1; }
dotnet build GodotE2E.csproj
```

  Both assertions must pass before rebuilding; either mismatch fails CI, not merely logs a warning. Verify the 4.7.2 editor's rewrite and unchanged 4.5.1 baseline in the first matrix run. If editor fails to upgrade or import/build fails, investigate before marking green. Keep checked-in fixture pin and consumer client project unchanged.
- [x] Retain existing clean GDScript-only import check, GDScript unit/integration suites, C# suites, expected-failure status-100 harness with five file checks, always-run survivor scan, Linux Xvfb and Windows native execution. No continue-on-error or release bypass. Use Actions logs for build/import diagnostics.

## 2. Minimal screenshot check

File: `tests/integration/failure_artifact_test.gd`.

- [x] Next to the existing screenshot existence assertion, load the file with `Image.load_from_file` and assert that it is non-null/nonempty (positive dimensions); guard dereference if load fails. This exercises the same server PNG generation used by C#. Keep existing file-set assertions and C# tests unchanged. No C# PNG parser or new fixture methods.
- [x] Confirm existing `test_real_input_and_click_update_remote_fixture_state` and `FacadeDrivesRealFixtureGameplay` execute in every lane and pass, along with existing lifecycle and diagnostic tests. They already assert the requested state transitions and exit; do not rewrite them. The explicit validated GODOT_BIN proves executable selection; the existing hello version can be logged if needed for troubleshooting without new public API or env variable.

## 3. Documentation and final gate

File: `README.md`.

- [x] Document Linux/Windows 4.5.1 and 4.7.2 .NET CI, retained Godot 4.5 minimum/.NET 8 baseline and existing pins. Advise one local worktree per engine. Explain that the 4.7.2 editor rewrites the root fixture csproj SDK, that the fixture must be rebuilt after import, and that generated changes must not be committed. Explain version-qualified artifacts and link the separate MCP follow-up [HPA-1083](https://linear.app/cwchanap/issue/HPA-1083/godot-mcp-add-packaged-godot-472-net-runtime-compatibility-smoke).
- [x] Run final CI on the same PR; inspect four job results, logs and reports via GitHub MCP. Validate workflow syntax and release dependencies; no release tag or controlled-failure branch needed. Keep diff limited to workflow, screenshot assertion and README (plus planning docs). No engine/package minimum bump or generated files.

## 4. End-to-end acceptance

The implementation agent uses GitHub MCP to retrieve CI runs/jobs/logs/artifact metadata and confirms the evidence below; no human approval or separate platform-specific visual review. The four CI combinations are required because compatibility coverage is the ticket itself. This is not a new UI; use existing rendered fixture screenshot and state assertions as automated visual acceptance, not a pixel-perfect mockup comparison.

| ID | Required check | Evidence |
| --- | --- | --- |
| AC1 | Both 4.5.1 jobs preserve and pass the existing full gate | CI job logs and executed GDScript/C# cases |
| AC2 | Both 4.7.2 jobs pass the same full gate including real editor import and clean GDScript-only import | CI job logs and executed cases, no skips |
| AC3 | Actual selected executable reports exact stable mono patch; enforced SDK and TFM assertions pass after import before root fixture rebuild (mismatch fails CI) | Inline version guard, project diff, successful fixed-string SDK/TFM guards and post-import build logs |
| AC4 | Real GDScript and C# launch, action/click, state and clean shutdown; valid decoded rendered screenshot | Existing gameplay, lifecycle, and failure-artifact integration tests including strengthened PNG check and always-run survivor scan |
| AC5 | Intentional failure harness exits 100 and verifies screenshot.png, scene_tree.json, engine_logs.json, stdout.log and stderr.log | Expected-failure step success in all four cells; version-qualified TRX and failure-artifact configuration |
| AC6 | No shared generated project cache; existing baseline pins unchanged in git and package contract passes | Matrix/installer cache design, committed diff and Linux 4.5.1 package test |
| AC7 | Release depends on all four matrix cells; no allowed failure | Workflow dependencies and four successful statuses; no real release publication |

Packaged MCP acceptance is explicitly deferred to [HPA-1083](https://linear.app/cwchanap/issue/HPA-1083/godot-mcp-add-packaged-godot-472-net-runtime-compatibility-smoke) in godot-mcp; not an HPA-776 gate. That task owns packaged stdio launch, version, input/state, screenshot and exit verification.

Implementation status: complete. [PR CI run 48497109421](https://github.com/cwchanap/godot-e2e/actions/runs/48497109421) passed all four Linux/Windows 4.5.1/4.7.2 lanes. Logs showed exact stable mono versions, the 4.7.2 fixture SDK rewrite, successful SDK/TFM assertions and rebuilds, the strengthened screenshot test, gameplay/state tests, exit-100 failure harness checks, survivor scans, and version-qualified TRX artifacts. Branch protection API returned 403; rulesets are empty and reviewer reports no protection. Do not modify repository rules.
