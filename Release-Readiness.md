# Release readiness (latest nightly)

_Overwritten by the nightly workflow; do not edit by hand._

- Run: [180](https://github.com/ROCm/rocm-cli/actions/runs/44029433287)
- Commit: [`9101286acfe1`](https://github.com/ROCm/rocm-cli/commit/9101286acfe1d071b2d1ae43739f937593589ad7)
- Date: 2026-11-17 07:33 UTC

## Release Readiness — ❌ NO-GO

Commits considered: since `v0.2.0`

| Area | Evidence | Status |
|---|---|:--:|
| Build (Linux + Windows nightly) | nightly / windows-nightly jobs | ✅ |
| E2E | 5 failure(s) across all platforms in the report (queue lanes missing, see below) | ❌ |

⚠️ **The shared queue's GPU lanes are not in tonight's report** (none of the newest queue runs of the last 24 hours tested main with a readable log and results). The E2E row above does not cover R9700, MI350P, W7900 or the queue's blocking lanes, and a queue that did not run is not a pass: the verdict is NO-GO.

Failing gates:
- E2E (5 failure(s))
- E2E (lane report check: failure)
- queue lanes absent: none of the newest queue runs of the last 24 hours tested main with a readable log and results

### New Features (26)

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

### Bug Fixes (75)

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

### Breaking Changes (0)

_None._

### Known Issues — raw list (33 open, `bug`-labeled)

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
- #516 chat: an error sent inside the stream is dropped and the answer is shown as complete (👍 0)
- #519 therock: Raven Ridge and Picasso APUs (gfx902, gfx909) are filed under a datacenter package family (👍 0)
- #520 examine: every pre-RDNA3 AMD APU is classified as a discrete GPU, so rocm serve warns about VRAM it does not use (👍 0)
- #522 Post-extraction steps follow symlinks out of the staging directory (ComfyUI source, uv bootstrap) (👍 0)
- #523 serve: the launch summary says the service is ready even when the post-launch smoke test failed (👍 0)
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
- #1082 ROCm 10.2/10.3 nightly runtimes segfault on GPU init on WSL2 with librocdxg 1.2.2 (undefined symbol hsaKmtSetPersistingCacheSize) (👍 0)
- #1083 vLLM fails at startup on ROCm 10.1.0: tensorizer KeyError under Python 3.14 (cp314 is the only published build) (👍 0)

## Narrative (drafted by an LLM from public issue and commit text; not the verdict)

> New Features: This release adds a wider Anthropic-compatible surface, with a `/v1/messages` endpoint plus tool-use and streaming translation (#883, #986, #987). Doctor reporting is extended with an offer on the Diagnose screen, a mailbox-export count, a sender-address notice, a weekly trend, and `--symptom-file` input with per-match symptom attribution (#647, #751, #758, #775, #1048, #1051). On the dashboard and serving side, there is a quit confirmation while a model is serving, recent throughput in the instance detail modal, shared node-efficiency and VRAM/power attribution for managed services, and GGUF context and memory estimates (#595, #721, #1017, #1026, #826). Windows and install support gains driver-version display with old-driver flags, in-process GPU/memory metrics, install progress announcements and storage reporting, and a `--python-version` choice for ROCm 10 SDK installs (#680, #715, #853, #989). Smaller additions include the nightly release-readiness wiki page (#655), updated TheRock host defaults (#1033), and documented exit codes (#1067).
> 
> Bug Fixes: Many fixes harden file and process safety. These cover symlinked roots, ComfyUI reinstalls that no longer touch user files, process identity checks before stopping services, atomic and locked service-state writes, JSONL store concurrency, and refusing to replace an unreadable `config.json` with defaults (#562, #546, #499, #1045, #738, #822, #541). Install and runtime fixes cover SDK and torch/vLLM pin alignment, PEP 440 version ordering so `rocm update` does not offer downgrades, preview and dry-run installs that no longer fetch `uv` or create folders, and PATH handling on Windows and fish (#630, #755, #995, #1031, #1080, #566, #906, #954, #907, #691, #636, #816). Serving and chat fixes include collision-safe ports, bounded chat tool output, a configurable 2-minute reply wait, and unconfirmed stops no longer reported as stopped (#243, #1041, #1021, #799). There are also many diagnostics, doctor-skill, and CLI-output corrections, such as the release tag now reported instead of `0.1.0` (#818).
> 
> Breaking Changes: None in this range.
> 
> Known Issues
> 
> - #533: a failing `bin/python` makes the SDK wheel install delete the whole `--prefix`, whether or not rocm owns it (data loss).
> - #537: `runtimes uninstall` deletes ComfyUI models, workflows and outputs stored inside the runtime without listing them (data loss).
> - #539: `engines install lemonade --reinstall` deletes `runtime/` before the new archive is extracted, so a failed extraction leaves no engine.
> - #531: `rocm uninstall` has no protected-location guard on config, data and cache roots.
> - #494: the runtime delete guard can be escaped by a symlink inside the user's home.
> - #1082: ROCm 10.2/10.3 nightly runtimes segfault on GPU init on WSL2, and `rocm examine` gives no warning.
> - #1083: vLLM fails at startup on ROCm 10.1.0 because of a tensorizer `KeyError` under Python 3.14.
> - #808: `rocm install sdk --version 10.1` searches the wrong index and fails.
> - #516: an error sent inside a chat stream is dropped and the answer is shown as complete.
> - #947: the startup update check can download `uv` and a managed Python and print progress ahead of an unrelated command.
> - #969: the dashboard bench-run overlay starts `rocm bench load` without approval.
> 
> Considerations for Next Release: The E2E gate shows 5 failures, and its lane report check reports a failure. The queue-lane gate reports no usable evidence, because none of the newest queue runs in the last 24 hours tested main with a readable log and results. The build was not skipped. The commit range since v0.2.0 has 26 feature commits and 77 fix commits, with no breaking changes. The user-relevant known issues above centre on destructive delete paths (#533, #537, #539, #531, #494), install and engine startup failures on newer ROCm 10 runtimes (#1082, #1083, #808), and a swallowed chat stream error (#516). A release manager may want to weigh these alongside the E2E and queue-lane evidence.
