# Release readiness (latest nightly)

_Overwritten by the nightly workflow; do not edit by hand._

- Run: [182](https://github.com/ROCm/rocm-cli/actions/runs/44470411627)
- Commit: [`3829cd14d86e`](https://github.com/ROCm/rocm-cli/commit/3829cd14d86ea70e2d426d7226637066cfef0329)
- Date: 2026-11-19 07:48 UTC

## Release Readiness — ❌ NO-GO

Commits considered: since `v0.2.0`

| Area | Evidence | Status |
|---|---|:--:|
| Build (Linux + Windows nightly) | nightly / windows-nightly jobs | ✅ |
| E2E | 8 failure(s) across all platforms | ❌ |

Failing gates:
- E2E (8 failure(s))
- E2E (lane report check: failure)

### New Features (31)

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
- name the engine a symptom came from with --engine (#1052)
- install a pull request's CI build with the pr-\<number\> channel (#1055)

### Bug Fixes (94)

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
- stage the WSL ROCDXG package in a root-only directory (#975)
- match rocminfo GPU readings by PCI address (ROCMAI-40) (#1037)
- serialise config.json read-modify-write across processes (#1123)
- require the endpoint key on every server route (#1007)
- recover from a truncated running.json (ROCMAI-481) (#1061)
- fail an OpenAI-compatible stream on an in-band error payload (#1056)
- let a surviving dashboard take over the telemetry daemon (ROCMAI-456) (#1040)
- keep startup progress until the server is ready or stalled (#817)
- detect vLLM extension load failures (ROCMAI-1058) (#1111)

### Breaking Changes (0)

_None._

### Known Issues — raw list (41 open, `bug`-labeled)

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
- #1143 ROCm SDK 10.2.0 on WSL2: pageable host/GPU copies ~20 MiB/s, so rocm serve (Lemonade) times out and fails (👍 0)

## Narrative (drafted by an LLM from public issue and commit text; not the verdict)

> The New Features bucket groups into several themes.
> 
> - **Doctor reporting:** Doctor reports can be offered on the Diagnose screen, counted from a mailbox export, trended weekly, and explained as carrying the sender's address (#647, #751, #758, #775). The doctor skill now stops when the CLI predates the catalog contract (#641). `rocm fix` accepts `--symptom-file`, `--engine`, and per-match symptom attribution, and published exit codes are described (#1048, #1052, #1051, #1067).
> - **Anthropic-compatible endpoint:** A `/v1/messages` endpoint was added, with tool-use and streaming translation (#883, #986, #987). Callers can also withhold an inherited endpoint key file (#1034).
> - **Runtimes and SDK installs:**
>   - Runtime provenance is shown in `list` and `examine` (#1090).
>   - `rocm runtimes list` gains `--json` (#1098).
>   - A ROCm 10.2 discover row was added (#1109).
>   - `--python-version` selects the Python for a ROCm 10 SDK install (#989).
>   - Installs are announced and reported in storage (#853).
>   - A pull request's CI build can be installed through the `pr-&lt;number&gt;` channel (#1055).
>   - Current stable and nightly TheRock hosts are read by default (#1033).
> - **Telemetry and serving:**
>   - Windows gets in-process GPU/memory metrics and AMD driver version display (#715, #680).
>   - VRAM and power are attributed to managed `rocm serve` services (#1026).
>   - Node efficiency has a single shared implementation (#1017).
>   - Recent serving throughput appears in the instance detail modal (#721).
>   - GGUF context and memory can be estimated (#826).
>   - Other additions: quit confirmation while serving (#595), a no-GPU refusal exemption for reusing a running service (#703), prettier progress output (#207), OOM guidance in the serve summary (#284), and the nightly readiness summary (#655).
> 
> The Bug Fixes bucket is large. The main areas are below.
> 
> - **Process and state safety:**
>   - Process identity is verified before stopping services, and teardown escalates to SIGKILL (#499, #1088).
>   - A shared stop routine now serves `rocm` and `rocmd` (#960).
>   - Service state, `config.json`, and JSONL stores are written atomically or under locks, with recovery from truncated files (#1045, #1123, #738, #822, #1061).
>   - An unreadable `config.json` is never replaced with defaults (#541).
>   - Managed services are kept when the registry cannot be read (#927).
> - **Install, uninstall, and PATH handling:**
>   - Reinstall replaces only ComfyUI's code, and symlinked roots are unlinked rather than emptied (#546, #562).
>   - Windows PATH handling is corrected (#636, #691, #710).
>   - Fish is configured even when it is not the login shell (#816).
>   - Dry runs no longer create folders or fetch tools (#907, #906, #954).
>   - The WSL ROCDXG package is staged in a root-only directory (#975).
> - **Runtime and engine dependencies:**
>   - Dependency pins are corrected for torch, flash-attn, amd-aiter, vLLM, and Lemonade (#630, #755, #1080, #995, #1031, #855).
>   - vLLM extension and tensorizer import failures are detected (#695, #1092, #1111).
>   - Runtime versions are ordered by PEP 440 (#566).
>   - A second amd-smi library is kept out of the runtime's torch (#1064), and a managed runtime loads its own librocdxg (#1091).
> - **Security and correctness:**
>   - `--require-signatures` now verifies rather than just locating a signature (#550).
>   - The endpoint key is required on every server route (#974, #1007).
>   - Tool calls run exactly as the approval card shows (#980).
>   - The engine stdio protocol is versioned and incompatible engines are refused (#1073).
>   - Streams ending early or carrying in-band errors are handled (#527, #1056).
> - **Diagnostics, output, and UI:**
>   - Hardware detection is more accurate, including `rocminfo` matching by PCI address, WSL AMD GPU reporting, kernel-built-in driver modules, and `os-release` parsing (#1037, #870, #694, #544, #675).
>   - Release tags are reported instead of the frozen `0.1.0` (#818).
>   - Timeouts, `\[y/N\]` prompts, and startup progress are clearer (#1062, #982, #817, #1050).
>   - Many smaller output, TUI, and doctor-skill wording fixes also landed.
> 
> Breaking Changes: none in this range.
> 
> ## Known Issues
> 
> - #1083: vLLM on ROCm 10.1.0 fails at startup with a tensorizer `KeyError` under Python 3.14, so the engine core never starts.
> - #1129: Since the Lemonade pin moved to 2026.44.1, registered models are no longer served by the direct route. Every `rocm serve &lt;registered-name&gt;` goes through the Lemonade router instead.
> - #1132: vLLM on gfx1151/WSL2 with the ROCm 10.2 nightly can intermittently crash the engine during KV-cache initialisation. It served reliably with `--gpu-memory-utilization 0.3`.
> - #1143: On WSL2 with ROCm SDK 10.2.0, pageable host/GPU copies run at about 20 MiB/s. `rocm serve` via Lemonade then hits the 2-minute readiness timeout and fails.
> - #1134: A fatal vLLM engine-core error during startup takes 5-6 minutes to report and gives no cause.
> - #808: `rocm install sdk --version 10.1` searches the 7.x index and fails.
> - #533: A failing `bin/python` makes the wheel install delete the entire `--prefix`, whether or not rocm owns it.
> - #537: `rocm runtimes uninstall` deletes ComfyUI models, workflows, and outputs stored inside the runtime without listing them.
> - #539: `engines install lemonade --reinstall` deletes `runtime/` before extraction, so a failed extraction leaves no runtime.
> - #494: A symlink inside the user's home can escape the runtime delete guard.
> - #515: A corrupt `config.json` is silently overwritten with defaults when the CLI records its managed Python.
> - #536: Accepting a detected chat endpoint in the dashboard overwrites an unreadable `config.toml` with defaults.
> - #947: The startup update check can download uv and a managed Python, printing progress ahead of an unrelated command.
> 
> ## Considerations for Next Release
> 
> The mechanical gates show two E2E entries: 8 E2E failures and a lane report check reporting failure. The build was not skipped. Known issues #1130, #1131, and #1140 describe E2E failures tied to a hardcoded port, the n-2 leg serving on ROCm 10.1.0, and MI300X serve scenarios failing every run. I did not tie any specific failure count to these issues, so the release manager should check the mapping.
> 
> There are no breaking changes in this range. The release is dominated by fixes, many of them safety hardening around state files, service stops, and uninstall paths. The user-facing known issues above are concentrated on:
> 
> - vLLM and Lemonade serving on ROCm 10.x and WSL2 (#1083, #1129, #1132, #1143, #1134)
> - destructive or overwrite paths (#533, #537, #539, #515, #536)
> 
> Several of these are listed against the newest SDK and nightly series.
