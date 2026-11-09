# Release readiness (latest nightly)

_Overwritten by the nightly workflow; do not edit by hand._

- Run: [165](https://github.com/ROCm/rocm-cli/actions/runs/42453637261)
- Commit: [`3dc4a31aad07`](https://github.com/ROCm/rocm-cli/commit/3dc4a31aad079e1ee0e875c208f1c346a3032235)
- Date: 2026-11-09 06:13 UTC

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

> New Features: This cycle adds several Doctor-report capabilities: a review-first Doctor report on the Diagnose screen, counting received reports from a mailbox export, a note that report mail carries the sender's address, and a weekly trend that flags a sharp rise (#647, #751, #758, #775). The doctor skill now stops when the CLI predates the catalog contract (#641). Windows gains the AMD driver version with old-driver flags and in-process GPU/memory metrics (#680, #715). Serving gets a quit confirmation while a model is running, an exemption from the no-GPU refusal when reusing a running service, recent throughput in the instance detail modal, and better OOM guidance in the serve summary (#595, #703, #721, #284). Other additions are nicer progress output with a completion banner, GGUF context and memory estimates, and the nightly release-readiness wiki summary (#207, #826, #655).
> 
> Bug Fixes: The fixes concentrate on safe file handling and process control. Uninstall, reinstall and dry-run paths no longer empty a symlinked root, replace user ComfyUI files, or create folders a dry run lists for removal (#562, #546, #907, #906). Managed-service handling is stricter: process identity is verified before a stop, an unconfirmed stop is not reported as stopped, services are kept when the registry is unreadable, and serving ports are collision-safe (#499, #799, #927, #243). Windows PATH handling is corrected so a failed read cannot wipe the User PATH, and the installer's PATH change is undone on uninstall (#691, #636, #710, #677). Dependency pinning and runtime selection were improved: torchaudio, flash-attn and amd-aiter pins, PEP 440 ordering, and backend alignment on Windows (#630, #755, #566, #576, #754). Smaller fixes cover JSONL store concurrency and torn tails, truncated streams, pipe draining, signature verification, os-release parsing, WSL GPU reporting, unit labels, ASCII output, and various diagnostics and UI details.
> 
> Breaking Changes: None in this range.
> 
> Known Issues
> 
> Items that could affect an end user:
> 
> - #533: a failing `bin/python` makes the SDK wheel install delete the whole `--prefix`, which risks data loss.
> - #537: `runtimes uninstall` deletes ComfyUI models, workflows and outputs without listing them, which risks data loss.
> - #539: `engines install lemonade --reinstall` deletes `runtime/` before extraction, so a failed extraction can leave the engine broken.
> - #515 and #536: a corrupt or unreadable config can be silently overwritten with defaults.
> - #531: `rocm uninstall` has no protected-location guard on config, data and cache roots.
> - #516: an error sent inside the chat stream is dropped and the answer is shown as complete.
> - #523 and #806: `rocm serve` can report the service as ready after a failed smoke test, or end on "not ready yet" after 45s with no load progress.
> - #808: `rocm install sdk --version 10.1` searches the wrong index and fails.
> - #805: the Linux installer leaves fish unconfigured unless it is the login shell.
> - #947: the startup update check can download uv and a managed Python and print progress ahead of an unrelated command.
> 
> Considerations for Next Release: Two gates are failing in the data: E2E reports 6 failures, and the E2E lane report check reports failure. The build was not skipped. The commit range is large (14 features, 47 fixes, no breaking changes). Several fixes target the data-loss risks listed above, such as the symlinked-root, ComfyUI reinstall and dry-run changes, but #533, #537, #539, #531 and the config-overwrite issues (#515, #536) remain open. A release manager may want to weigh these together with the serve readiness reporting (#523, #806), the SDK version failure (#808), and the installer and startup-check behaviors (#805, #947).
