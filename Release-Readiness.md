# Release readiness (latest nightly)

_Overwritten by the nightly workflow; do not edit by hand._

- Run: [179](https://github.com/ROCm/rocm-cli/actions/runs/43815703148)
- Commit: [`0aad1d286ee1`](https://github.com/ROCm/rocm-cli/commit/0aad1d286ee1c4171c6aab8cf55508605ecb2161)
- Date: 2026-11-17 06:23 UTC

## Release Readiness — ❌ NO-GO

Commits considered: since `v0.2.0`

| Area | Evidence | Status |
|---|---|:--:|
| Build (Linux + Windows nightly) | nightly / windows-nightly jobs | ✅ |
| E2E | 4 failure(s) across all platforms | ❌ |

Failing gates:
- E2E (4 failure(s))
- E2E (lane report check: failure)

### New Features (24)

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

> Summary of changes since v0.2.0 follows.
> 
> **New Features.** Doctor reporting gained several pieces: a review-first Doctor report on the Diagnose screen (#647), a note that the report mail carries the sender's address (#758), counts of received reports from a mailbox export (#751), and a weekly trend that flags a sharp rise (#775). The doctor skill now stops when the CLI predates the catalog contract (#641), and symptoms can be read from a file or stdin with `--symptom-file` (#1048). On Windows, the CLI shows the AMD driver version and flags old drivers (#680), and it collects GPU and memory metrics in-process (#715). Serving gained these changes:
> - a quit confirmation while a model is still serving (#595)
> - an exemption from the no-GPU refusal when reusing a running service (#703)
> - richer OOM guidance in the serve summary (#284)
> - recent throughput in the instance detail modal (#721)
> - GGUF context and memory estimates (#826)
> - VRAM and power attribution to managed services by process ancestry (#1026)
> - a shared node-efficiency implementation with a held flag (#1017)
> 
> An Anthropic-compatible `/v1/messages` endpoint was added (#883), with tool-use (#986) and streaming (#987) translation, and callers can withhold an inherited endpoint key file (#1034). Installs are announced, show progress and appear in storage reports (#853). Progress output and the completion banner were polished (#207). The ROCm 10 SDK install can choose its Python via `--python-version` (#989). TheRock stable and nightly hosts are now read by default, with earlier pins staying on the old ones (#1033). The nightly release-readiness wiki summary was introduced (#655).
> 
> **Bug Fixes.** Many fixes make destructive operations safer:
> - Uninstall and reinstall paths no longer empty a symlink's target or touch user files (#562, #546).
> - An unreadable `config.json` is never replaced with defaults (#541).
> - Stopping a service verifies process identity first (#499), and unconfirmed stops are no longer reported as stopped (#799).
> - Stopping now goes through one shared routine, with Windows hardening (#960).
> - The Windows User PATH is no longer wiped on a failed read (#691), and the installer's PATH change is undone (#636).
> - Dry runs no longer create folders (#907), and an SDK install can be previewed without preparing Python or fetching uv (#906, #954).
> 
> Reliability work covers concurrent managed-uv bootstraps (#609), JSONL records lost to concurrent writers (#738, #822), child-pipe draining (#526), collision-safe serving ports (#243), truncated local streams (#527) and a 2-minute default chat wait (#1021). Install and runtime fixes cover ROCm 10 torch and torchaudio pinning (#630, #995, #1031), flash-attn and amd-aiter pins (#755), PEP 440 ordering so `rocm update` never offers a downgrade (#566), fish configuration (#816) and the release tag reported instead of 0.1.0 (#818). The rest are diagnostics, output and UI fixes, plus Windows and WSL detection and formatting.
> 
> **Breaking Changes.** None.
> 
> ## Known Issues
> 
> - #533: `install sdk` can delete the whole `--prefix` when `bin/python` fails, even if the CLI does not own the prefix. That is data loss.
> - #537: `runtimes uninstall` deletes ComfyUI models, workflows and outputs stored inside the runtime without listing them. That is data loss.
> - #539: `engines install lemonade --reinstall` deletes the runtime directory before extraction, so a failed extraction leaves a broken install.
> - #515 and #536: a corrupt or unreadable config can be overwritten with defaults.
> - #1082: ROCm 10.2/10.3 nightly runtimes segfault on GPU init on WSL2, and `rocm examine` gives no warning.
> - #1083: vLLM fails at startup on ROCm 10.1.0 because of a tensorizer `KeyError` under Python 3.14.
> - #808: `rocm install sdk --version 10.1` searches the 7.x index and fails.
> - #516: `rocm chat` drops an in-stream error and shows the answer as complete.
> - #947: the startup update check can download uv and a managed Python and print progress ahead of an unrelated command.
> 
> ## Considerations for Next Release
> 
> Two gates show failures: E2E reports 4 failure(s), and the E2E lane report check reports failure. Build was not skipped. There are no breaking changes, so no migration notes are needed from the commit list. The end-user-relevant open issues are the data-loss and destructive-reinstall cases (#533, #537, #539), the config-overwrite cases (#515, #536), the GPU and engine startup failures (#1082, #1083), the install failure on `--version 10.1` (#808), the dropped chat stream error (#516) and the unexpected startup update download (#947). A release manager may want to weigh these alongside the E2E evidence.
