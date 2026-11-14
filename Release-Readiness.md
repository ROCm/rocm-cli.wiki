# Release readiness (latest nightly)

_Overwritten by the nightly workflow; do not edit by hand._

- Run: [175](https://github.com/ROCm/rocm-cli/actions/runs/43376987418)
- Commit: [`691834a04540`](https://github.com/ROCm/rocm-cli/commit/691834a04540743d0dced173bd2ef70c1244b351)
- Date: 2026-11-14 09:48 UTC

## Release Readiness — ❌ NO-GO

Commits considered: since `v0.2.0`

| Area | Evidence | Status |
|---|---|:--:|
| Build (Linux + Windows nightly) | nightly / windows-nightly jobs | ✅ |
| E2E | 3 failure(s) across all platforms | ❌ |

Failing gates:
- E2E (3 failure(s))
- E2E (lane report check: failure)

### New Features (23)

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

### Bug Fixes (65)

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

> The release adds Doctor reporting, Windows support, and an Anthropic-compatible serving endpoint. Doctor reporting now lets the Diagnose screen offer a report for review first, counts received reports from a mailbox export (#751), says the report mail carries the sender's address (#758), and shows a weekly trend that flags a sharp rise (#775). The doctor skill also stops when the CLI predates the catalog contract (#641). On Windows, the CLI shows the AMD driver version and flags old drivers (#680), and collects GPU and memory metrics in-process (#715). Serving gains an Anthropic-compatible /v1/messages endpoint (#883), with tool-use translation (#986) and streaming translation (#987). Serving also gains recent throughput in the instance detail modal (#721), VRAM and power attribution to managed services (#1026), and one shared node-efficiency implementation (#1017). Install and SDK work adds install announcements and progress with storage reporting (#853), a `--python-version` choice for ROCm 10 SDK installs (#989), and current stable and nightly TheRock hosts by default (#1033). Other additions include a quit confirmation while a model is serving (#595), GGUF context and memory estimates (#826), improved OOM guidance (#284), prettier progress output (#207), reuse of a running service despite the no-GPU refusal (#703), the ability to withhold an inherited endpoint key file (#1034), and the nightly release-readiness summary (#655).
> 
> Bug fixes mostly concentrate on safer destructive operations, install and SDK correctness, Windows behavior, and diagnostics. Safety fixes include unlinking a symlinked root instead of emptying its target (#562), ComfyUI reinstall replacing only its code (#546), verifying process identity before stopping a managed service (#499), a shared service-stop routine with Windows hardening (#960), never replacing an unreadable config.json with defaults (#541), and not wiping the Windows User PATH on a failed read (#691). Concurrency and robustness fixes cover serialized managed-uv bootstraps (#609), JSONL stores losing records to concurrent writers (#738), torn JSONL tails (#822), collision-safe serving ports (#243), concurrent child-pipe draining (#526), and a stream cut off before its final chunk (#527). Install and SDK fixes cover torch, torchaudio, flash-attn and amd-aiter pinning and alignment (#630, #755, #995, #1031, #754), PEP 440 runtime ordering so updates never offer a downgrade (#566), dry-run previews that no longer create folders or fetch uv (#907, #906, #954), fish configuration (#816), and the release tag in version output (#818). The remainder covers Windows output and link handling, diagnostics and examine accuracy, and dashboard and chat refinements, such as a longer default chat reply wait (#1021) and the Lemonade GGUF fix (#1044).
> 
> Breaking Changes: none in this range.
> 
> ## Known Issues
> 
> These open issues would plausibly affect end users:
> 
> - #533: a failing `bin/python` makes the SDK wheel install delete the whole `--prefix`, whether or not rocm owns it. This is potential data loss.
> - #537: `runtimes uninstall` deletes ComfyUI models, workflows and outputs stored inside the runtime without listing them. This is potential data loss.
> - #539: `engines install lemonade --reinstall` deletes the runtime before extraction, so a failed extraction leaves no working install.
> - #531: `rocm uninstall` lacks a protected-location guard on config, data and cache roots.
> - #494: the runtime delete guard can be escaped through a symlink inside the user's home.
> - #515 and #536: a corrupt `config.toml` or `config.json` can be silently overwritten with defaults.
> - #1082: ROCm 10.2 and 10.3 nightly runtimes segfault on GPU init on WSL2, and `rocm examine` gives no warning.
> - #1083: vLLM fails at startup on ROCm 10.1.0 under Python 3.14.
> - #808: `rocm install sdk --version 10.1` searches the 7.x index and fails.
> - #516: an error sent inside a chat stream is dropped and the answer is shown as complete.
> - #523: the serve launch summary says the service is ready even when the smoke test failed.
> 
> ## Considerations for Next Release
> 
> The mechanical gates list two failing entries: E2E with 3 failure(s), and the E2E lane report check, which reports failure. The build was not skipped. The release is measured since v0.2.0 and carries 23 feature commits and 64 fix commits. The fix bucket includes several changes to destructive-path and process-stopping behavior (#562, #546, #499, #960), and these deserve attention given the open data-loss issues #533, #537 and #539. Several open issues cover install and runtime paths that fixes in this range do not address, notably #1082, #1083 and #808. No breaking changes are recorded.
