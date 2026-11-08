# Release readiness (latest nightly)

_Overwritten by the nightly workflow; do not edit by hand._

- Run: [164](https://github.com/ROCm/rocm-cli/actions/runs/42345752023)
- Commit: [`3dc4a31aad07`](https://github.com/ROCm/rocm-cli/commit/3dc4a31aad079e1ee0e875c208f1c346a3032235)
- Date: 2026-11-08 06:15 UTC

## Release Readiness — ❌ NO-GO

Commits considered: since `v0.2.0`

| Area | Evidence | Status |
|---|---|:--:|
| Build (Linux + Windows nightly) | nightly / windows-nightly jobs | ✅ |
| E2E | 6 failure(s) across all platforms | ❌ |

Failing gates:
- E2E (6 failure(s))
- E2E (lane report check: failure)

### New Features (14)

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

### Bug Fixes (47)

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

### Breaking Changes (0)

_None._

### Known Issues — raw list (30 open, `bug`-labeled)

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
- #788 uninstall: --dry-run footer, --force tip and help text point users the wrong way (👍 0)
- #805 Linux installer leaves fish unconfigured unless fish is the login shell (👍 0)
- #806 rocm serve ends on "not ready yet" after 45s with no load progress (👍 0)
- #807 rocm version reports 0.1.0 for every build, including main and tagged releases (👍 0)
- #808 rocm install sdk --version 10.1 searches the 7.x index and fails (👍 0)
- #947 The startup update check can download uv and a managed Python and print its progress ahead of an unrelated command (👍 0)

## Narrative (drafted by an LLM from public issue and commit text; not the verdict)

> New Features: This release adds a set of Doctor-report capabilities. The Diagnose screen offers a review-first Doctor report (#647). Report mail now states that it carries the sender's address (#758). Received reports can be counted from a mailbox export (#751). A weekly trend is shown, with a flag on a sharp rise (#775). The doctor skill now stops when the CLI predates the catalog contract (#641). On Windows, the AMD driver version is shown and old drivers are flagged (#680), and GPU/memory metrics are collected in-process (#715). Serving gains a confirmation before quitting while a model is still serving (#595), recent throughput in the instance detail modal (#721), and an exemption from the no-GPU refusal when reusing a running service (#703). It also gains richer OOM diagnostics and guidance in the serve summary (#284) and a context-size and memory estimate for GGUF models (#826). Progress output and the completion banner were polished (#207), and a nightly release-readiness wiki summary was added (#655).
> 
> Bug Fixes: Many fixes harden destructive and lifecycle paths. ComfyUI reinstall now replaces only its code, never the user's files (#546). A symlinked root is unlinked instead of having its target emptied (#562). Dry runs no longer create folders they list for removal (#907). The installer's PATH change is undone on uninstall (#636), and a failed read no longer wipes the Windows User PATH (#691). Process identity is verified before stopping a managed service (#499), and an unconfirmed stop is no longer reported as stopped (#799). Managed services are kept when the registry cannot be read (#927). Serving ports are collision-safe (#243). Concurrency and reliability fixes cover managed-uv bootstraps (#609), JSONL stores losing records to concurrent writers (#738, #822), child-pipe draining that faked timeouts (#526), and a truncated local stream (#527). Signature and version handling was tightened: `--require-signatures` now verifies (#550), runtime versions follow PEP 440 so `rocm update` never offers a downgrade (#566), and torchaudio, flash-attn and amd-aiter pins were corrected (#630, #755). Other fixes improve platform behavior, Windows output and links, os-release parsing, the HOME fallback, GPU reporting on WSL (#870), and the KFD pre-flight at every amd-smi launch (#447), along with various output and diagnostics wording corrections.
> 
> Breaking Changes: None in this range.
> 
> ## Known Issues
> 
> These open issues could affect end users:
> 
> - #533: a failing `bin/python` makes the SDK wheel install delete the whole `--prefix`, whether or not rocm owns it.
> - #537: `runtimes uninstall` deletes ComfyUI models, workflows and outputs stored inside the runtime without listing them.
> - #539: `engines install lemonade --reinstall` deletes `runtime/` before the new archive is extracted, so a failed extraction leaves no runtime.
> - #494: the runtime delete guard can be escaped by a symlink inside the user's home.
> - #531: `rocm uninstall` has no protected-location guard on config, data and cache roots.
> - #515 and #536: a corrupt or unreadable config file is overwritten with defaults.
> - #516: in `rocm chat`, an error sent inside the stream is dropped and the answer is shown as complete.
> - #808: `rocm install sdk --version 10.1` searches the 7.x index and fails.
> - #523: the `rocm serve` launch summary says the service is ready even when the smoke test failed.
> - #806: `rocm serve` ends on "not ready yet" after 45s with no load progress.
> - #947: the startup update check can download uv and a managed Python, printing progress ahead of an unrelated command.
> - #805: the Linux installer leaves fish unconfigured unless fish is the login shell.
> 
> ## Considerations for Next Release
> 
> Two gate entries are recorded as failing: E2E with 6 failures, and the E2E lane report check. The build was not skipped. The release has no breaking changes, and its large fix bucket is mostly about safer deletion, uninstall and lifecycle handling. The known issues above, especially those about deleting user data or a prefix (#533, #537, #539), are still open and could matter to a release manager.
