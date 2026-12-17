# Release readiness (latest nightly)

_Overwritten by the nightly workflow; do not edit by hand._

- Run: [210](https://github.com/ROCm/rocm-cli/actions/runs/49989643491)
- Commit: [`7065832f914c`](https://github.com/ROCm/rocm-cli/commit/7065832f914c9b4c745466be8cdbe7014975f3de)
- Date: 2026-12-17 07:26 UTC

## Release Readiness — ❌ NO-GO

Commits considered: since `v0.2.0`

| Area | Evidence | Status |
|---|---|:--:|
| Build (Linux + Windows nightly) | nightly / windows-nightly jobs | ✅ |
| E2E | 1 failure(s) across all platforms | ❌ |

Failing gates:
- E2E (1 failure(s))

### New Features (45)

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
- measure an APU on the pool its engine allocates from (#1054)
- report real GPU/backend support instead of a static ROCm claim (#678)
- build the rocm-cli Python wheel with publishing off, keep uninstall off pip-owned binaries (#1203)
- name the connected model in the chat tab (ROCMAI-1545) (#1240)
- report a CUDA device list that reaches ROCm programs on a machine with AMD and NVIDIA GPUs (ROCMAI-1333) (#1309)
- smoke-test the flash-attn wheel after a ROCm 10.x install (#1324)
- read a project's own Python environment (ROCMAI-915) (#1307)
- ask before stopping or restarting a server at a terminal (ROCMAI-116) (#1303)
- size an APU GTT aperture and detect SVM mapping failures (#1201)
- quote what \`rocm diagnose\` ranks first when no GPU is detected (ROCMAI-1850) (#1337)
- print a short result by default, the full report with --verbose (ROCMAI-774) (#1334)
- refuse new copies of helper functions and prompt for reuse (#1322)
- name the ROCm version of the backend a server runs on (ROCMAI-790) (#1286)
- confine the automatic port scan to a window a test lane can own (#1359)

### Bug Fixes (154)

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
- build the model summary from the recipe registry, not rendered prose (#1124)
- serve chat-labelled registered GGUFs directly (#1150)
- give the listing's classifier the aperture argument it now takes (#1170)
- validate session records before acting on them (#981)
- watch a Windows engine through its handle and keep a concurrent stop (ROCMAI-675) (#437)
- keep model output from rewriting the terminal or a pasted command line (#983)
- make rocm-doctor follow what the rocm CLI does, and grade it (#1029)
- stop retrying a failed backend alignment on every install (ROCMAI-437) (#1087)
- refuse protected roots, require ROCm CLI's marker elsewhere (ROCMAI-465) (#569)
- make the focused serve console honour its own Esc hint (ROCMAI-1215) (#1160)
- keep the quit prompt's stop command on a short terminal (ROCMAI-1050) (#1126)
- log and fail managed-serve crashes instead of exiting 0 (ROCMAI-541) (#854)
- let letter shortcuts fire with Caps Lock on (ROCMAI-1288) (#1174)
- stop claiming WSL2 gives /dev/shm a 64 MB default (ROCMAI-1268) (#1173)
- rank a missing GPU path first (ROCMAI-785) (#1196)
- size the Lemonade context window on integrated GPUs (ROCMAI-1334) (#1186)
- one render-group plan for diagnose and fix (ROCMAI-399) (#1199)
- chat with the served model, not the first one the server lists (ROCMAI-1437) (#1219)
- report the ROCm backend family in the device row (#1220)
- serve registered models directly when labelled chat (#1165)
- reword rollback hint that said "no history" (#1212)
- follow the newest output in streaming job dialogs (ROCMAI-1476) (#1242)
- offer only the models and engines this host can serve (ROCMAI-1546) (#1239)
- offer the managed ROCm SDK to Lemonade instead of a second runtime (#1221)
- install the managed Python under the data dir (#1178)
- skip the ROCm archive download when no llama.cpp build ships it (#1175)
- preserve SDK torch pins and strict companion recovery (#1210)
- keep the installed runtime until the reinstalled one is extracted (#1216)
- name a ready non-assistant server instead of saying none is running (#1213)
- stop the readiness wait on a fatal engine error and name it (#1181)
- follow a loading Lemonade server and warn about SDK 10.2.0 on WSL2 (#1166)
- recognise a vLLM GPU memory fault during the KV-cache fill (#1180)
- narrow the model listing on an integrated GPU shared memory pool (ROCMAI-916) (#1192)
- honour the standard proxy variables when downloading (#1214)
- read current vLLM KV-cache and TPOT metric names (#1215)
- step past a newer vLLM build for another ROCm line (#1310)
- resolve the managed interpreter folder through symlinks (ROCMAI-1591) (#1271)
- identify AMD GPUs by device id and one name table, and never downgrade an APU verdict (ROCMAI-534) (#521)
- fail an SDK dry run that a real install would refuse (ROCMAI-782) (#1268)
- reserve less memory for vLLM on an APU unless told otherwise (#1135) (#1182)
- judge fix-1 on the GPU torch serves and name its build (ROCMAI-1737) (#1311)
- class the Granite Ridge iGPU as integrated (#1304)
- derive and check the assistant verb lists against the clap tree (#1292)
- show progress while the Lemonade engine and backend install (ROCMAI-788) (#1284)
- wait out a removal Docker says is already in progress (#1277)
- show progress while the Lemonade engine downloads and extracts (ROCMAI-788) (#1328)
- stop telling users to retry while a backend fallback carries on (ROCMAI-789) (#1285)
- wrap long command descriptions with a hanging indent (ROCMAI-773) (#1338)
- exit 5 when declined; show sizes and permanence (#1283)
- check the model is still served when the Chat tab opens (ROCMAI-1395) (#1232)
- route a torch GPU failure with no vendor named to rocm-doctor (#1341)
- keep the triton a runtime holds when torch requires another (#1329)
- make rocm, rocmd and the dash report one labelled version (ROCMAI-772) (#1265)
- list backends from the server the engine started (#1339)
- explain a local context overflow in one-shot chat (ROCMAI-1407) (#1258)
- stop the optional capture at a spelling that timed out (ROCMAI-1853) (#1364)
- keep the startup update check off stdout so --json parses (ROCMAI-1863) (#1372)
- let a lingering socket clear before a restart refuses its port (#1357)
- tighten the port window follow-ups from review of #1359 (#1397)
- write runtime manifests atomically (#1396)

### Breaking Changes (0)

_None._

### Known Issues — raw list (47 open, `bug`-labeled)

_Unfiltered; see the narrative below for the issues judged relevant to end-user experience._

- #494 runtimes: the delete guard can be escaped by a symlink inside the user's home (👍 0)
- #495 runtimes: the Windows protected-root list omits the drive root, C:/Users and C:/ProgramData (👍 0)
- #504 vllm: which Python the engine uses depends on directory read order when manifests tie (👍 0)
- #506 diagnose: a line reading "blacklistamdgpu" is treated as blacklisting amdgpu (👍 0)
- #507 examine: lspci cannot name a GPU that pci.ids does not know, though the device id is on the line (👍 0)
- #508 examine: rocminfo agents are paired to lspci entries by index, which can mislabel both GPUs (👍 0)
- #509 therock: the release channel silently drops a two-component version such as 7.9 (👍 0)
- #513 A timestamp recorded while the clock was ahead suppresses retries until real time catches up (👍 0)
- #519 therock: Raven Ridge and Picasso APUs (gfx902, gfx909) are filed under a datacenter package family (👍 0)
- #520 examine: every pre-RDNA3 AMD APU is classified as a discrete GPU, so rocm serve warns about VRAM it does not use (👍 0)
- #522 Post-extraction steps follow symlinks out of the staging directory (ComfyUI source, uv bootstrap) (👍 0)
- #533 install sdk: a failing bin/python makes the wheel install delete the whole --prefix, rocm-owned or not (👍 0)
- #536 dash: accepting a detected chat endpoint overwrites an unreadable config.toml with defaults (👍 0)
- #537 runtimes uninstall: deletes ComfyUI models, workflows and outputs stored inside the runtime without listing them (👍 0)
- #538 comfyui: install --reinstall never fetches a newer ComfyUI once an archive is cached (👍 0)
- #547 comfyui: stop and the reinstall guard trust a bare PID (👍 0)
- #551 Windows: a --prefix ending in a space stores an install\_root and pip\_cache\_dir that disagree (👍 0)
- #560 uninstall: remove a directory symlink or junction root on Windows with remove\_dir (👍 0)
- #575 e2e: a Given's command\_env is lost on a scenario's second rocm run (👍 0)
- #805 Linux installer leaves fish unconfigured unless fish is the login shell (👍 0)
- #807 rocm version reports 0.1.0 for every build, including main and tagged releases (👍 0)
- #808 rocm install sdk --version 10.1 searches the 7.x index and fails (👍 0)
- #947 The startup update check can still download uv and print Python-lookup text ahead of an unrelated command (👍 0)
- #969 dashboard: bench-run overlay starts rocm bench load without approval and opens no job console (👍 0)
- #971 Hardware panel shows disk and network throughput that the host collector never collects (👍 0)
- #1083 vLLM fails at startup on ROCm 10.1.0: tensorizer KeyError under Python 3.14 (cp314 is the only published build) (👍 0)
- #1194 E2E: serve-07 fails on main since #678 (backend device now rocm-stable) (👍 0)
- #1248 dash: ROCm panel says "not detected" while an active runtime is listed beneath it (Windows) (👍 0)
- #1254 lemonade: on a stalled direct load, rocm serve says the server is still running just before the engine kills it (👍 0)
- #1255 serve: the SDK 10.2.0 warning checks the resolved runtime, but Lemonade runs on the active one (👍 0)
- #1256 test(e2e): serve-47 pins port 11436 after only probing it, so a concurrent bind fails the scenario (👍 0)
- #1260 E2E nightly channel: runtime-13, runtime-17 and runtime-33 fail with "runtime Python executable is missing" since #1178 (👍 0)
- #1261 rocm comfyui install fails on a runtime that has vLLM: uv finds no triton matching the pinned torch (comfyui-14, Instinct lanes) (👍 0)
- #1279 Flaky test: uv::tests::an\_installed\_managed\_uv\_is\_found\_where\_the\_install\_puts\_it (👍 0)
- #1280 rocmd supervise: an external kill of the supervisor leaves its engine child running (👍 0)
- #1288 xtask workflow contract: a self-hosted lane whose runs-on is an expression is silently left out of the lane checks (👍 0)
- #1290 Manual page follow-ups from the #1072 review: test isolation, hidden-verb lists, small installer-test and wording gaps (👍 0)
- #1314 uninstall: an entry behind a linked folder is matched by spelling, so some holders and spellings are missed (👍 0)
- #1343 rocm serve fails to load GGUFs that need a newer llama.cpp than the pinned Lemonade backend (qwen4 pre-tokenizer) (👍 0)
- #1344 rocmd MCP tools that shell out to rocm start rocmd itself (examine returns "unrecognized subcommand") (👍 0)
- #1345 e2e: the MI325X queue lane fails a different vLLM serve or chat scenario from run to run on heads that contain the install fix (👍 0)
- #1360 E2E: serve-01 and serve-02 serve a short name on vLLM with no managed runtime and fail on every lane (xfail EAI-7219) (👍 0)
- #1381 rocm services list --json: backend\_rocm\_version is omitted when unknown while most optional fields are null (👍 0)
- #1382 rocm install sdk: an invalid --channel value exits 1 and does not list the valid channels (👍 0)
- #1384 rocm install sdk: error wording explains neither "ROCm X" nor which install step failed (👍 0)
- #1385 examine: --json reports cpu\_vendor unknown and an empty cpu\_model next to a known summary.cpu (👍 0)
- #1387 examine: --framework is silently ignored without --json (👍 0)

## Narrative (drafted by an LLM from public issue and commit text; not the verdict)

> The release adds a lot of user-facing capability since v0.2.0. Serving gets an Anthropic-compatible `/v1/messages` endpoint, including tool use and streaming. Installs now announce themselves, show progress and appear in storage reports. A `pr-&lt;number&gt;` channel installs a pull request's CI build, and `--python-version` picks the Python for a ROCm 10 SDK install. The Doctor and diagnose flow is extended with a Doctor report on the Diagnose screen, weekly trend counts, `--symptom-file`, `--engine`, per-match symptom attribution, and a short result by default with `--verbose` for the full report. Hardware reporting improves: the Windows AMD driver version, in-process Windows GPU/memory metrics, APU memory sizing, real GPU/backend support reporting, and CUDA device lists on mixed AMD/NVIDIA machines. The dashboard and chat tabs gain confirmation before quitting or stopping a server, recent serving throughput, and the connected model name. `rocm runtimes list` gains `--json`, and runtime provenance appears in list and examine.
> 
> The bug-fix bucket is large. Safety and data-handling fixes include:
> - Symlinked roots, protected roots and uninstall paths are handled more carefully.
> - JSONL stores, `config.json`, service state and runtime manifests are written atomically or under locks.
> - An unreadable `config.json` is no longer replaced with defaults.
> - Reinstalling ComfyUI no longer touches the user's files.
> 
> Service and engine fixes include:
> - Process identity is verified before a managed service is stopped.
> - Lemonade and vLLM teardown escalates to SIGKILL.
> - Crashes in managed serving are logged and fail the run instead of exiting 0.
> - The engine stdio protocol is versioned.
> - The endpoint key is required on every server route.
> 
> Install and runtime fixes cover ROCm 10 SDK torch, torchvision, flash-attn and amd-aiter pinning, Lemonade backend pinning, progress output during installs, dry-run previews, proxy support for downloads, and the managed Python location. Many fixes tidy Windows behavior (PATH handling, link opening, PowerShell lines, ADLX initialization). Others improve diagnostics (GPU identification, rocminfo matching by PCI address, APU classification, missing-GPU ranking) and terminal/TUI behavior (Caps Lock shortcuts, the Esc hint on the serve console, following job output, keeping model output from rewriting the terminal).
> 
> Breaking Changes: none in this range.
> 
> ## Known Issues
> 
> These open issues look likely to affect an end user:
> 
> - #533: a failing `bin/python` makes the SDK wheel install delete the whole `--prefix`, whether or not rocm created it. This is a data-loss risk.
> - #537: `rocm runtimes uninstall` deletes ComfyUI models, workflows and outputs stored inside the runtime, without listing them.
> - #494: the runtime delete guard can be escaped through a symlink inside the user's home.
> - #536: accepting a detected chat endpoint in the dashboard overwrites an unreadable `config.toml` with defaults.
> - #808: `rocm install sdk --version 10.1` searches the 7.x index and fails.
> - #1083: vLLM fails at startup on ROCm 10.1.0 with a tensorizer `KeyError` under Python 3.14.
> - #1261: `rocm comfyui install` fails on a runtime that has vLLM, because uv finds no triton matching the pinned torch.
> - #1343: `rocm serve` cannot load GGUFs that need a newer llama.cpp than the pinned Lemonade backend, for example the qwen4 pre-tokenizer.
> - #1344: `rocmd` MCP tools that shell out to `rocm` start `rocmd` instead, so `examine` returns "unrecognized subcommand".
> 
> ## Considerations for Next Release
> 
> The mechanical gate evidence lists one failing gate, E2E, with a single failure. The release manager may want to check which scenario that is, since several open issues (#1194, #1260, #1345, #1360) describe E2E failures on specific lanes. The build was not skipped, and there are no breaking changes in this range. The feature and fix buckets are large and touch install, serving, Windows handling and state-file writes, so the release notes will carry a lot of detail. The user-relevant open issues above are mostly install, uninstall and serve paths: three describe possible data loss on delete or overwrite (#533, #537, #536), and several describe failed installs or engine startups on ROCm 10.x and newer GGUF models. Weigh these against the install and uninstall changes already in this release.
