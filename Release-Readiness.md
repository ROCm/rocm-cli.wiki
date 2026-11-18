# Release readiness (latest nightly)

_Overwritten by the nightly workflow; do not edit by hand._

- Run: [181](https://github.com/ROCm/rocm-cli/actions/runs/44249566114)
- Commit: [`3a7cb1b03f7f`](https://github.com/ROCm/rocm-cli/commit/3a7cb1b03f7f0f7a58f48aed0e59e2b07846ad96)
- Date: 2026-11-18 15:25 UTC

## Release Readiness — ❌ NO-GO

Commits considered: since `v0.2.0`

| Area | Evidence | Status |
|---|---|:--:|
| Build (Linux + Windows nightly) | nightly / windows-nightly jobs | ✅ |
| E2E | 17 failure(s) across all platforms in the report (queue lanes missing, see below) | ❌ |

⚠️ **The shared queue's GPU lanes are not in tonight's report** (none of the newest queue runs of the last 24 hours tested main with a readable log and results). The E2E row above does not cover R9700, MI350P, W7900 or the queue's blocking lanes, and a queue that did not run is not a pass: the verdict is NO-GO.

Failing gates:
- E2E (17 failure(s))
- queue lanes absent: none of the newest queue runs of the last 24 hours tested main with a readable log and results

### New Features (29)

- confirm before quitting while a model is still serving (#595)
- offer a Doctor report on the Diagnose screen, review first (#647)
- show the AMD driver version on Windows and flag old drivers (#680)
- count received Doctor reports from a mailbox export (#751)
- say a Doctor report mail carries the sender's address (#758)
- stop the doctor skill when the CLI predates the catalog contract (#641)
- exempt reuse of a running service from the no-GPU refusal (#703)
- collect GPU/memory metrics in-process on Windows (#715)
- prettier progress output + completion banner (#207)
- enhance OOM diagnostics and guidance in serve summary (eai-8059) (#284)
- show the weekly trend of Doctor reports and flag a sharp rise (#775)
- nightly release-readiness summary (wiki page) (#655)
- show recent serving throughput in instance detail modal (#721)
- estimate context size and memory for a GGUF model (#826)
- expose an Anthropic-compatible /v1/messages endpoint (ROCMAI-597) (#883)
- announce installs, show their progress, and report them in storage (#853)
- translate tool use on the Anthropic /v1/messages endpoint (#986)
- choose the Python for a ROCm 10 SDK install with --python-version (#989)
- translate streaming requests on the Anthropic /v1/messages endpoint (#987)
- one node-efficiency implementation, with a held flag, shared by every surface (ROCMAI-62 follow-up, ROCMAI-938) (#1017)
- let a caller withhold an inherited endpoint key file (#1034)
- read the current stable and nightly TheRock hosts by default, keep earlier pins on the old ones (#1033)
- attribute VRAM and power to managed rocm serve services by process ancestry (ROCMAI-941) (#1026)
- take the symptom from a file or stdin with --symptom-file (#1048)
- describe each published exit code (#1067)
- say per match whether the symptom text contributed (#1051)
- show runtime provenance in list and examine (ROCMAI-189) (#1090)
- add --json to rocm runtimes list (ROCMAI-148) (#1098)
- add a ROCm 10.2 discover row and teach the local-version guard .rocmNNN (#1109)

### Bug Fixes (85)

- serialize concurrent managed-uv bootstraps (#609)
- unlink a symlinked root instead of emptying its target (#562)
- report the ComfyUI source folder consistently in status and install (#600)
- end a local stream cut off before its final chunk (#527)
- print copy-pasteable --yes on the remaining service stop hints (#604)
- make --require-signatures verify, not just find a .sig (#550)
- unify tail\_lines in rocm-core, fix lemonade's boundary bug (#634)
- reinstall replaces only ComfyUI's code, never the user's files (#546)
- verify process identity before stopping a managed service (#499)
- read /etc/os-release with one parser that matches sh (#544)
- give the automations proposal line real KiB/MiB/GiB units (#671)
- enforce ScrollTarget sync across its match sites (#674)
- flag a Visual C++ runtime that is too old (#679)
- fall back to platform home dir when HOME is unset (#681)
- undo the installer's PATH change and remove the running exe (#636)
- stop fix-6-path from wiping Windows User PATH on a failed read (ROCMAI-449) (#691)
- drain child pipes concurrently so output size stops faking timeouts (#526)
- enable backend version alignment on Windows (#576)
- fall back to /usr/lib/os-release when /etc/os-release is absent (#675)
- stop ranking fix-13-hip-sdk-missing first with no HIP-based setup (#676)
- replace non-ASCII punctuation with ASCII in CLI output text (#683)
- label gpu\_compact\_line VRAM as GiB, not GB (#699)
- warn when ChatGPT backend drops sampling params (#704)
- stop advertising setx for the Windows PATH write (#710)
- pin torchaudio to the requested ROCm 10 build (#630)
- order runtime versions by PEP 440 so \`rocm update\` never offers a downgrade (#566)
- open links on Windows without cmd splitting them at '&' (#733)
- build the natural-language plan once per request (ROCMAI-725) (#741)
- pin flash-attn and amd-aiter to what the discovered vLLM depends on (#755)
- stop JSONL stores losing records to concurrent writers (#738)
- restore packaged backend pins when a kept alignment pin stops installing (#754)
- make the lines printed for Windows run in PowerShell (#677)
- show the text behind the header warning badge (#793)
- fall back to truncating a torn JSONL tail when the atomic replace fails (#822)
- share instance status colors and color service status by state (#850)
- drop a host version's - suffix only when it is all digits (ROCMAI-674) (#728)
- amd-smi timeout kill, fix.rs exit constants, thermal dedupe window, ETXTBSY test stubs, dead dash-tui helpers (#842)
- don't report an unconfirmed stop as stopped (#799)
- report an AMD GPU in --json on WSL when the Windows host has one (#870)
- run agent read tools off the async runtime (#801)
- make every command preview denote the argv it runs (POSIX quoting, follow-up to #500) (ROCMAI-530) (#563)
- run the KFD pre-flight at every amd-smi launch site (EAI-8457) (#447)
- keep managed services when the registry cannot be read, and retire the old Lemonade instance when its host or port changes (#927)
- state each doctor-skill rule once and rule an unnamed vendor (#909)
- do not create the folders a dry run then lists for removal (#907)
- preview an SDK install without preparing Python (#906)
- make model serving ports collision-safe (#243)
- preview a ROCm 10 SDK install without fetching uv (#954)
- run examine for an unnamed vendor and finish the vocabulary (#976)
- correct the dry-run footer and stop answering --force with --force-dev-binaries (#916)
- say when a \[y/N\] answer is not understood, and end the line on EOF (#982)
- read every log tail through one bounded, lossy routine and stop reporting a log with content as empty (#961)
- drop stale default paths from the gen\_cast and gen\_screenshots examples (#984)
- keep the whole SDK torch stack when torch alignment is disabled (#995)
- report amdkfd\_loaded and amdgpu\_loaded when built into the kernel (#694)
- report the release tag instead of the frozen 0.1.0 (#818)
- configure fish even when it is not the login shell (#816)
- never replace an unreadable config.json with defaults (ROCMAI-532) (#541)
- stop managed services through one rocm-core routine shared by rocm and rocmd, with Windows identity, liveness and tree-kill hardening; adds services remove --force, System32 tool resolution (incl. ComfyUI) and a stricter failed-launch cleanup (#960)
- render the CPU graphs continuously (ROCMAI-796) (#856)
- keep the runtime's torch when install sdk runs with the alignment opt-out (#1031)
- one throughput aggregate for both Observe heroes, and skip faulty power readings in node efficiency (ROCMAI-938 follow-up) (#1030)
- give a chat reply 2 minutes by default and make the wait configurable (#1021)
- initialise ADLX once on a resident thread (#1020)
- point Lemonade at the small assistant's GGUF build (#1044)
- resolve registered GGUF models and discover serving models in dash (#631)
- end the doctor reply on the GPU question (#1093)
- bound the ROCm 10 SDK's torch and torchvision to the series vLLM pairs (#1080)
- follow-ups to --symptom-file after #1048 merged (#1094)
- name fix-8's X.Y check and give fix-4 one verify line (#1053)
- bound chat tool output so a small-context model can answer (#1041)
- stop the engine child when the supervisor cannot record it (ROCMAI-454) (#1039)
- write service state atomically under a lock (ROCMAI-453) (#1045)
- make vLLM's pinned tensorizer import before an install is called usable (#1092)
- keep a second amd-smi library out of the runtime's torch (#1064)
- say so in the summary when the post-launch smoke test fails (ROCMAI-703) (#1050)
- make a managed runtime load its own librocdxg, and say when it does not (#1091)
- pin Lemonade 2026.44.1 so a ROCm 10.1 SDK gets a ROCm backend (#855)
- report a timed-out rocm fix step as such (ROCMAI-345) (#1062)
- keep download progress inside the terminal (ROCMAI-770) (#847)
- run exactly the tool call the approval card shows (#980)
- version the engine stdio protocol and refuse incompatible engines (ROCMAI-332) (#1073)
- require the endpoint key on every server route (#974)
- escalate Lemonade and vLLM teardown to SIGKILL (ROCMAI-452) (#1088)
- report an installed vLLM whose compiled extensions do not import (#695)

### Breaking Changes (0)

_None._

### Known Issues — raw list (40 open, `bug`-labeled)

_Unfiltered; see the narrative below for the issues judged relevant to end-user experience._

- #494 runtimes: the delete guard can be escaped by a symlink inside the user's home (👍 0)
- #495 runtimes: the Windows protected-root list omits the drive root, C:/Users and C:/ProgramData (👍 0)
- #504 vllm: which Python the engine uses depends on directory read order when manifests tie (👍 0)
- #506 diagnose: a line reading "blacklistamdgpu" is treated as blacklisting amdgpu (👍 0)
- #507 examine: lspci cannot name a GPU that pci.ids does not know, though the device id is on the line (👍 0)
- #508 examine: rocminfo agents are paired to lspci entries by index, which can mislabel both GPUs (👍 0)
- #509 therock: the release channel silently drops a two-component version such as 7.9 (👍 0)
- #513 A timestamp recorded while the clock was ahead suppresses retries until real time catches up (👍 0)
- #515 config: a corrupt config.json is silently overwritten with defaults when the CLI records its managed Python (👍 0)
- #519 therock: Raven Ridge and Picasso APUs (gfx902, gfx909) are filed under a datacenter package family (👍 0)
- #520 examine: every pre-RDNA3 AMD APU is classified as a discrete GPU, so rocm serve warns about VRAM it does not use (👍 0)
- #522 Post-extraction steps follow symlinks out of the staging directory (ComfyUI source, uv bootstrap) (👍 0)
- #531 uninstall: no protected-location guard on config/data/cache roots, and the shared-cache warning disappears when a root contains it (👍 0)
- #533 install sdk: a failing bin/python makes the wheel install delete the whole --prefix, rocm-owned or not (👍 0)
- #536 dash: accepting a detected chat endpoint overwrites an unreadable config.toml with defaults (👍 0)
- #537 runtimes uninstall: deletes ComfyUI models, workflows and outputs stored inside the runtime without listing them (👍 0)
- #538 comfyui: install --reinstall never fetches a newer ComfyUI once an archive is cached (👍 0)
- #539 lemonade: engines install --reinstall deletes runtime/ before the new archive is extracted (👍 0)
- #547 comfyui: stop and the reinstall guard trust a bare PID (👍 0)
- #551 Windows: a --prefix ending in a space stores an install\_root and pip\_cache\_dir that disagree (👍 0)
- #560 uninstall: remove a directory symlink or junction root on Windows with remove\_dir (👍 0)
- #575 e2e: a Given's command\_env is lost on a scenario's second rocm run (👍 0)
- #805 Linux installer leaves fish unconfigured unless fish is the login shell (👍 0)
- #806 rocm serve ends on "not ready yet" after 45s with no load progress (👍 0)
- #807 rocm version reports 0.1.0 for every build, including main and tagged releases (👍 0)
- #808 rocm install sdk --version 10.1 searches the 7.x index and fails (👍 0)
- #947 The startup update check can download uv and a managed Python and print its progress ahead of an unrelated command (👍 0)
- #969 dashboard: bench-run overlay starts rocm bench load without approval and opens no job console (👍 0)
- #971 Hardware panel shows disk and network throughput that the host collector never collects (👍 0)
- #1083 vLLM fails at startup on ROCm 10.1.0: tensorizer KeyError under Python 3.14 (cp314 is the only published build) (👍 0)
- #1129 fix(lemonade): registered models never serve directly since the 2026.44.1 pin (labels allow-list rejects "chat") (👍 0)
- #1130 E2E: serve steps probe a hardcoded port 11435 although \`rocm serve\` picks the port automatically (serve-55, chat-06) (👍 0)
- #1131 E2E: the n-2 release leg serves on ROCm 10.1.0 instead of its pinned 7.14.1 (👍 0)
- #1132 vLLM on gfx1151/WSL2: ~98 GiB KV-cache fill faults with MEMORY\_APERTURE\_VIOLATION on ROCm 10.2 nightly (👍 0)
- #1133 chat: --provider local without --model says no server is running when a ready non-assistant server exists (👍 0)
- #1134 vllm: a fatal engine-core error during startup takes 5-6 minutes to report and gives no cause (👍 0)
- #1137 install sdk: the managed Python is installed outside ROCM\_CLI\_DATA\_DIR and uninstall does not report it (👍 0)
- #1138 runtimes: rollback hint says "no history" next to "run rollback" (👍 0)
- #1140 E2E (MI300X): serve-08 and serve-49 fail every run; 11435 cannot be bound though nothing accepts connections (👍 0)
- #1141 verify-commits pre-push hook checks release branches against origin/main (👍 0)

## Narrative (drafted by an LLM from public issue and commit text; not the verdict)

> **New Features.** This release adds a Doctor workflow: a review-first report on the Diagnose screen, a weekly trend of received reports that flags a sharp rise, mailbox-export counting, and a note that report mail carries the sender's address. Doctor also gains `--symptom-file`, per-match notes on whether the symptom text contributed, and documented exit codes. Serving gains a confirmation before quitting while a model is running, recent throughput in the instance detail modal, a GGUF context and memory estimate, and an Anthropic-compatible `/v1/messages` endpoint with tool-use and streaming translation. Windows gains the AMD driver version with an old-driver flag and in-process GPU and memory metrics. Installs and runtimes gain announced and tracked installs, a `--python-version` option for ROCm 10 SDK installs, runtime provenance in `list` and `examine`, `--json` for `rocm runtimes list`, a ROCm 10.2 discover row, and updated TheRock host defaults. Other additions include VRAM and power attribution for managed `rocm serve` services, a shared node-efficiency implementation, and the nightly release-readiness wiki page.
> 
> **Bug Fixes.** Fixes cluster in several areas:
> - **Safe removal and uninstall:** symlinked roots, ComfyUI reinstall, dry-run previews and installer PATH changes no longer harm user files, including a Windows User PATH wipe on a failed read.
> - **Process and service lifecycle:** managed-service stop now verifies identity, escalates to SIGKILL, shares one routine between `rocm` and `rocmd`, and no longer reports an unconfirmed stop as stopped. Service state is written atomically under a lock, and serving ports are collision-safe.
> - **Data integrity:** JSONL stores no longer lose records to concurrent writers, and an unreadable `config.json` is never replaced with defaults.
> - **SDK and runtime pinning:** torch, torchvision, torchaudio, flash-attn and amd-aiter pins are aligned for ROCm 10, a Lemonade pin gives ROCm 10.1 a ROCm backend, and runtime versions are ordered by PEP 440 so `rocm update` never offers a downgrade.
> - **Diagnostics and Windows:** `examine` and `diagnose` now handle unnamed vendors and WSL AMD GPU reporting, and amdkfd/amdgpu are detected when built into the kernel. Windows fixes cover the PATH, link opening, ADLX initialisation and runtime checks.
> - **Security and engine protocol:** the endpoint key is now required on every server route, and the engine stdio protocol is versioned with incompatible engines refused.
> - **Output and prompts:** `rocm version` reports the release tag, fish is configured even when it is not the login shell, and an unrecognised `\[y/N\]` answer is now reported.
> 
> **Breaking Changes.** None in this range.
> 
> ## Known Issues
> 
> - #1083: vLLM fails at startup on ROCm 10.1.0 with a tensorizer `KeyError` under Python 3.14, so the engine never starts.
> - #1129: since the Lemonade 2026.44.1 pin, registered models no longer serve directly and all go through the Lemonade router.
> - #1132: vLLM on gfx1151/WSL2 can crash with a memory aperture violation while filling a large KV cache on the ROCm 10.2 nightly; lowering `--gpu-memory-utilization` avoided it.
> - #1134: a fatal vLLM engine-core error during startup takes 5-6 minutes to report and gives no cause.
> - #808: `rocm install sdk --version 10.1` searches the 7.x index and fails.
> - #533: a failing `bin/python` makes the SDK wheel install delete the whole `--prefix`.
> - #537: `rocm runtimes uninstall` deletes ComfyUI models, workflows and outputs stored inside the runtime without listing them.
> - #539: `rocm engines install lemonade --reinstall` deletes the runtime directory before extraction, so a failed extraction leaves no engine.
> - #515: a corrupt `config.json` is silently overwritten with defaults when the CLI records its managed Python.
> - #536: accepting a detected chat endpoint in the dashboard overwrites an unreadable `config.toml` with defaults.
> 
> ## Considerations for Next Release
> 
> The E2E gate shows 17 failures, and the queue-lane gate found no queue run in the last 24 hours that tested main with a readable log and results, so there is no queue evidence for this window. No breaking changes are listed since v0.2.0. The release manager may want to weigh the large volume of Windows, service-lifecycle and SDK-pinning changes against the missing queue evidence. They should also weigh the user-facing issues above: the vLLM startup failures on ROCm 10.x, the Lemonade routing regression, and the several install and uninstall paths that can delete or overwrite user data or configuration.
