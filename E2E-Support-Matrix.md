# E2E support matrix (latest nightly)

_Overwritten by the nightly workflow; do not edit by hand._

- Run: [154](https://github.com/ROCm/rocm-cli/actions/runs/40642561487)
- Commit: [`79f6e08c42b9`](https://github.com/ROCm/rocm-cli/commit/79f6e08c42b9b2e6cf7f21edad059c96cb9983f1)
- Date: 2026-10-28 23:02 UTC

## E2E consolidated report

| Platform | OS | Total | Pass | Fail | Skip | Xfail | Status |
|---|---|--:|--:|--:|--:|--:|:--|
| MI300X (release)<br><sub>ROCm 7.14.1 · vLLM 0.26.0+rocm723 · lemonade 11.5.1</sub> | Linux<br><sub>Ubuntu 24.04.4 LTS</sub> | 310 | 250 | 2 | 53 | 5 | FAIL |
| MI300X (release)<br><sub>ROCm 7.14.1 · vLLM 0.26.0+rocm723 · lemonade 11.5.1</sub> | Linux<br><sub>Ubuntu 24.04.4 LTS</sub> | 310 | 250 | 2 | 53 | 5 | FAIL |
| MI350P (release)<br><sub>ROCm 7.14.1 · vLLM 0.26.0+rocm723 · lemonade 11.5.1</sub> | Linux<br><sub>Ubuntu 24.04.4 LTS</sub> | 310 | 250 | 2 | 53 | 5 | FAIL |
| R9700 (release)<br><sub>ROCm 7.14.1 · lemonade 11.5.1</sub> | Linux<br><sub>Ubuntu 24.04.4 LTS</sub> | 310 | 241 | 1 | 61 | 7 | FAIL |
| R9700 (release)<br><sub>ROCm 7.14.1 · lemonade 11.5.1</sub> | Linux<br><sub>Ubuntu 24.04.4 LTS</sub> | 310 | 241 | 1 | 61 | 7 | FAIL |
| Strix Halo (release)<br><sub>ROCm 7.14.1 · lemonade 11.5.1</sub> | Ubuntu<br><sub>Ubuntu 26.04.1 LTS</sub> | 310 | 240 | 1 | 62 | 7 | FAIL |
| Strix Halo (release)<br><sub>ROCm 7.14.1 · lemonade 11.5.1</sub> | Ubuntu<br><sub>Ubuntu 26.04.1 LTS</sub> | 310 | 240 | 1 | 62 | 7 | FAIL |
| Strix Halo (nightly)<br><sub>ROCm 10.1.0a20260822 · lemonade 11.5.1</sub> | WSL2<br><sub>Ubuntu 24.04.5 LTS</sub> | 310 | 226 | 0 | 81 | 3 | PASS |
| Strix Halo (release)<br><sub>ROCm 7.14.1 · lemonade 11.5.1</sub> | WSL2<br><sub>Ubuntu 24.04.5 LTS</sub> | 310 | 226 | 0 | 81 | 3 | PASS |
| Strix Halo (release)<br><sub>ROCm 7.14.1 · lemonade 11.5.1</sub> | Windows | 310 | 160 | 7 | 140 | 3 | FAIL |
| Strix Halo (release)<br><sub>ROCm 7.14.1 · lemonade 11.5.1</sub> | Windows | 310 | 165 | 2 | 140 | 3 | FAIL |
| W7900 (release)<br><sub>ROCm 7.14.1 · lemonade 11.5.1</sub> | Linux<br><sub>Ubuntu 24.04.4 LTS</sub> | 310 | 241 | 1 | 61 | 7 | FAIL |
| W7900 (release)<br><sub>ROCm 7.14.1 · lemonade 11.5.1</sub> | Linux<br><sub>Ubuntu 24.04.4 LTS</sub> | 310 | 241 | 1 | 61 | 7 | FAIL |
| **Total** | | 4030 | 2971 | 21 | 969 | 69 | |

**Mock** runs the real `rocm` CLI, but fakes the inference backend: instead of downloading a runtime and launching a real engine (vLLM/lemonade) on a GPU, a tiny in-process HTTP server stands in for the OpenAI-compatible endpoint that engine would expose (`/v1/models`, `/v1/chat/completions`). This exercises CLI behaviour — alias resolution, service discovery, chat forwarding — with no GPU, no model download, and no engine process, so it runs on a GitHub-hosted runner. It **gates the PR**: it runs on every push, and if it fails the PR's required check goes red and the PR cannot merge. **Every other platform** is a real self-hosted GPU host running real engines — the rows below are the list, so naming them here would only go stale as lanes are added. They are **non-blocking**: they still run and are reported here, but a failure does NOT block the PR from merging (the hardware/runners are still being proven out, so their results are informational rather than a merge gate).

Column meanings: **Pass** = scenarios that passed as expected; **Xfail** = known bugs that failed as expected (healthy — the bug still reproduces); **Skip** = not applicable on this platform (e.g. a GPU-only scenario on Mock); **Fail** = unexpected — a scenario that should pass but failed, or a known bug that unexpectedly passed (its tag is now stale). **Status** is PASS unless a platform has any Fail.

### Expectation grid (scenario × platform)

_✅ pass · ✗ known bug, failed as expected (xfail) · n/a not applicable here · ❌FAIL regression · ⚠️XPASS bug fixed here (stale entry) · ✅XPASS (flaky) known flaky bug passed this run · ⚠️n/a-ran ran despite being marked n/a · ⚠️no-result expected to run but no result recorded · · no data._

#### Artifact prefetch cleanup

| Scenario | MI350P Linux (release)<br><sub>vllm</sub> | MI300X Linux (release)<br><sub>vllm</sub> | R9700 Linux (release)<br><sub>lemonade</sub> | Strix Halo Ubuntu (release)<br><sub>lemonade</sub> | Strix Halo Windows (release)<br><sub>lemonade</sub> | Strix Halo WSL2 (nightly)<br><sub>lemonade</sub> | Strix Halo WSL2 (release)<br><sub>lemonade</sub> | W7900 Linux (release)<br><sub>lemonade</sub> |
|---|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
| artifact-prefetch-01 - A failed artifact cache write leaves no temporary marker<br>[`artifact-prefetch-failed-marker-leaves-no-temp`](#artifact-prefetch-failed-marker-leaves-no-temp) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |

#### Automation watchers

| Scenario | MI350P Linux (release)<br><sub>vllm</sub> | MI300X Linux (release)<br><sub>vllm</sub> | R9700 Linux (release)<br><sub>lemonade</sub> | Strix Halo Ubuntu (release)<br><sub>lemonade</sub> | Strix Halo Windows (release)<br><sub>lemonade</sub> | Strix Halo WSL2 (nightly)<br><sub>lemonade</sub> | Strix Halo WSL2 (release)<br><sub>lemonade</sub> | W7900 Linux (release)<br><sub>lemonade</sub> |
|---|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
| automations-01 - Enabling a watcher confirms its mode<br>[`automations-enable-confirms-mode`](#automations-enable-confirms-mode) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| automations-02 - Disabling a watcher is confirmed<br>[`automations-disable-confirmed`](#automations-disable-confirmed) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| automations-03 - Enabling an unknown watcher is refused<br>[`automations-enable-unknown-refused`](#automations-enable-unknown-refused) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| automations-04 - Enabling during an in-flight daemon spawn starts no second daemon<br>[`automations-autostart-defers-during-spawn-window`](#automations-autostart-defers-during-spawn-window) | ✅ | ✅ | ✅ | ✅ | n/a | ✅ | ✅ | ✅ |
| automations-05 - A pending artifact-download proposal shows its approved cap in binary units<br>[`automations-proposal-size-uses-binary-units`](#automations-proposal-size-uses-binary-units) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |

#### Benchmarking a served endpoint

| Scenario | MI350P Linux (release)<br><sub>vllm</sub> | MI300X Linux (release)<br><sub>vllm</sub> | R9700 Linux (release)<br><sub>lemonade</sub> | Strix Halo Ubuntu (release)<br><sub>lemonade</sub> | Strix Halo Windows (release)<br><sub>lemonade</sub> | Strix Halo WSL2 (nightly)<br><sub>lemonade</sub> | Strix Halo WSL2 (release)<br><sub>lemonade</sub> | W7900 Linux (release)<br><sub>lemonade</sub> |
|---|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
| bench-01 - Benchmarking a running server reports measured throughput<br>[`bench-load-reports-throughput`](#bench-load-reports-throughput) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| bench-02 - A plain host address is accepted and still reaches the server<br>[`bench-load-accepts-plain-address`](#bench-load-accepts-plain-address) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| bench-03 - A benchmark whose every request is rejected fails loudly<br>[`bench-load-surfaces-failures`](#bench-load-surfaces-failures) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| bench-04 - The recorded CSV row carries the engine and per-output-token latency<br>[`bench-load-records-engine-and-tpot`](#bench-load-records-engine-and-tpot) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| bench-05 - Appending over results that predate the engine column warns about the split<br>[`bench-load-warns-on-engine-split`](#bench-load-warns-on-engine-split) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| bench-06 - Benchmarking a really served model reports throughput<br>[`bench-load-real-serve`](#bench-load-real-serve) | ✅ | ✅ | ✗ | ✗ | ❌FAIL | n/a | n/a | ✗ |

#### Chat and endpoint detection

| Scenario | MI350P Linux (release)<br><sub>vllm</sub> | MI300X Linux (release)<br><sub>vllm</sub> | R9700 Linux (release)<br><sub>lemonade</sub> | Strix Halo Ubuntu (release)<br><sub>lemonade</sub> | Strix Halo Windows (release)<br><sub>lemonade</sub> | Strix Halo WSL2 (nightly)<br><sub>lemonade</sub> | Strix Halo WSL2 (release)<br><sub>lemonade</sub> | W7900 Linux (release)<br><sub>lemonade</sub> |
|---|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
| chat-01 - A served model is discoverable through the services list<br>[`chat-served-model-discoverable`](#chat-served-model-discoverable) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| chat-02 - The privacy notice is shown before using a local endpoint<br>[`chat-privacy-notice-accurate`](#chat-privacy-notice-accurate) | ✅ | ✅ | ✅ | ✅ | n/a | ✅ | ✅ | ✅ |
| chat-03 - Interactive chat uses a running managed model<br>[`chat-managed-model-interactive`](#chat-managed-model-interactive) | ✅ | ✅ | ✅ | ✅ | n/a | ✅ | ✅ | ✅ |
| chat-04 - The assistant is told what machine it is running on<br>[`chat-assistant-is-told-which-machine-it-is-on`](#chat-assistant-is-told-which-machine-it-is-on) | ✅ | ✅ | ✅ | ✅ | n/a | ✅ | ✅ | ✅ |
| chat-05 - A served model's endpoint is shown in the services list<br>[`chat-endpoint-shown-in-services`](#chat-endpoint-shown-in-services) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| chat-06 - Chat requests that include tool definitions are accepted<br>[`chat-tool-definitions-accepted`](#chat-tool-definitions-accepted) | ✗ | ✗ | ✗ | ✗ | ❌FAIL | ✅ | ✅ | ✗ |
| chat-07 - End-to-end chat through a locally served model<br>[`chat-end-to-end-local-model`](#chat-end-to-end-local-model) | ✅ | ✅ | ✗ | ✗ | ❌FAIL | ✅ | ✅ | ✗ |
| chat-08 - The chat CLI answers a one-shot prompt against a local server<br>[`chat-cli-oneshot-prompt`](#chat-cli-oneshot-prompt) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| chat-09 - The chat CLI reads a one-shot prompt from stdin<br>[`chat-cli-stdin-prompt`](#chat-cli-stdin-prompt) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |

#### ComfyUI install reports progress and makes failures actionable

| Scenario | MI350P Linux (release)<br><sub>vllm</sub> | MI300X Linux (release)<br><sub>vllm</sub> | R9700 Linux (release)<br><sub>lemonade</sub> | Strix Halo Ubuntu (release)<br><sub>lemonade</sub> | Strix Halo Windows (release)<br><sub>lemonade</sub> | Strix Halo WSL2 (nightly)<br><sub>lemonade</sub> | Strix Halo WSL2 (release)<br><sub>lemonade</sub> | W7900 Linux (release)<br><sub>lemonade</sub> |
|---|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
| comfyui-01 - A failed dependency install names the log it wrote<br>[`comfyui-uv-install-failure-names-log`](#comfyui-uv-install-failure-names-log) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| comfyui-02 - A dependency install streams progress output<br>[`comfyui-uv-install-progress-streamed`](#comfyui-uv-install-progress-streamed) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| comfyui-03 - ComfyUI install refuses an ambiguous runtime choice and names every remediation<br>[`comfyui-ambiguous-runtime-actionable`](#comfyui-ambiguous-runtime-actionable) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| comfyui-04 - The source-archive download spinner renders progress and clears on completion<br>[`comfyui-source-download-shows-live-progress`](#comfyui-source-download-shows-live-progress) | ✅ | ✅ | ✅ | ✅ | n/a | ✅ | ✅ | ✅ |
| comfyui-05 - Reinstalling ComfyUI replaces its code and keeps the user's own files<br>[`comfyui-reinstall-keeps-user-data`](#comfyui-reinstall-keeps-user-data) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| comfyui-06 - A ComfyUI reinstall whose download fails leaves the existing install untouched<br>[`comfyui-reinstall-failed-download-changes-nothing`](#comfyui-reinstall-failed-download-changes-nothing) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| comfyui-07 - A ComfyUI reinstall dry run says what it replaces and keeps<br>[`comfyui-reinstall-dry-run-names-kept-folders`](#comfyui-reinstall-dry-run-names-kept-folders) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| comfyui-08 - A ComfyUI reinstall waits until the running ComfyUI is stopped<br>[`comfyui-reinstall-refused-while-running`](#comfyui-reinstall-refused-while-running) | ✅ | ✅ | ✅ | ✅ | n/a | ✅ | ✅ | ✅ |
| comfyui-09 - ComfyUI will not start a half-replaced install until the reinstall is finished<br>[`comfyui-interrupted-reinstall-blocks-start`](#comfyui-interrupted-reinstall-blocks-start) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| comfyui-10 - Reinstalling ComfyUI renames a folder of the user's that the new release also ships<br>[`comfyui-reinstall-sets-aside-colliding-entry`](#comfyui-reinstall-sets-aside-colliding-entry) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| comfyui-11 - A ComfyUI reinstall that fails after replacing the code says what it replaced and how to finish<br>[`comfyui-reinstall-failing-after-swap-names-the-finish`](#comfyui-reinstall-failing-after-swap-names-the-finish) | ✅ | ✅ | ✅ | ✅ | n/a | ✅ | ✅ | ✅ |
| comfyui-12 - A ComfyUI started while a reinstall downloads stops the reinstall before it replaces any code<br>[`comfyui-reinstall-rechecks-running-before-swap`](#comfyui-reinstall-rechecks-running-before-swap) | ✅ | ✅ | ✅ | ✅ | n/a | ✅ | ✅ | ✅ |
| comfyui-13 - A ComfyUI reinstall whose download is not a ComfyUI release leaves the install untouched<br>[`comfyui-reinstall-rejects-download-without-main-py`](#comfyui-reinstall-rejects-download-without-main-py) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |

#### Configuration mutations

| Scenario | MI350P Linux (release)<br><sub>vllm</sub> | MI300X Linux (release)<br><sub>vllm</sub> | R9700 Linux (release)<br><sub>lemonade</sub> | Strix Halo Ubuntu (release)<br><sub>lemonade</sub> | Strix Halo Windows (release)<br><sub>lemonade</sub> | Strix Halo WSL2 (nightly)<br><sub>lemonade</sub> | Strix Halo WSL2 (release)<br><sub>lemonade</sub> | W7900 Linux (release)<br><sub>lemonade</sub> |
|---|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
| config-01 - Setting and clearing the default engine is confirmed<br>[`config-default-engine-set-and-cleared`](#config-default-engine-set-and-cleared) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| config-02 - Setting and clearing the default runtime is confirmed<br>[`config-default-runtime-set-and-cleared`](#config-default-runtime-set-and-cleared) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| config-03 - Choosing a telemetry mode is confirmed with its policy<br>[`config-telemetry-mode-confirmed`](#config-telemetry-mode-confirmed) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| config-04 - Choosing a permissions mode is confirmed<br>[`config-permissions-mode-confirmed`](#config-permissions-mode-confirmed) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| config-05 - Configuring an engine requires a target<br>[`config-set-engine-requires-target`](#config-set-engine-requires-target) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| config-06 - Enabling and disabling a cloud provider is confirmed<br>[`config-provider-enable-disable`](#config-provider-enable-disable) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| config-07 - The always-on local provider cannot be toggled as a cloud provider<br>[`config-local-provider-not-toggleable`](#config-local-provider-not-toggleable) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| config-08 - Saving a provider key without secure storage fails without leaking the key<br>[`config-provider-key-no-secret-storage`](#config-provider-key-no-secret-storage) | ✅ | ✅ | ✅ | ✅ | n/a | ✅ | ✅ | ✅ |

#### Diagnosing failures and listing fixes

| Scenario | MI350P Linux (release)<br><sub>vllm</sub> | MI300X Linux (release)<br><sub>vllm</sub> | R9700 Linux (release)<br><sub>lemonade</sub> | Strix Halo Ubuntu (release)<br><sub>lemonade</sub> | Strix Halo Windows (release)<br><sub>lemonade</sub> | Strix Halo WSL2 (nightly)<br><sub>lemonade</sub> | Strix Halo WSL2 (release)<br><sub>lemonade</sub> | W7900 Linux (release)<br><sub>lemonade</sub> |
|---|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
| diagnose-01 - Diagnosing a recognised failure reports a likely cause and a fix<br>[`diagnose-matches-known-symptom`](#diagnose-matches-known-symptom) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-02 - Diagnosing any failure always gives the user a way to escalate<br>[`diagnose-always-offers-a-way-forward`](#diagnose-always-offers-a-way-forward) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-03 - A diagnosis is available in machine-readable form for tooling<br>[`diagnose-json-has-match-flag`](#diagnose-json-has-match-flag) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-04 - The user can see every fix the CLI knows how to apply<br>[`diagnose-fix-lists-known-recipes`](#diagnose-fix-lists-known-recipes) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-05 - Previewing a fix explains the change without making it<br>[`diagnose-fix-dry-run-changes-nothing`](#diagnose-fix-dry-run-changes-nothing) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-06 - Asking for a fix the CLI does not know is refused clearly<br>[`diagnose-fix-unknown-id-rejected`](#diagnose-fix-unknown-id-rejected) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-07 - Asking for a fix by its position in the diagnosis is corrected<br>[`diagnose-fix-position-argument-rejected`](#diagnose-fix-position-argument-rejected) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-08 - A fix that changes the machine is not applied without agreement<br>[`diagnose-fix-requires-agreement-before-changing-anything`](#diagnose-fix-requires-agreement-before-changing-anything) | ✅ | ✅ | ✅ | ✅ | n/a | n/a | n/a | ✅ |
| diagnose-09 - A tool is told plainly when no cause was established<br>[`diagnose-json-states-when-nothing-matched`](#diagnose-json-states-when-nothing-matched) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-10 - A platform the catalog does not cover says so and routes onward<br>[`diagnose-states-whether-the-platform-is-covered`](#diagnose-states-whether-the-platform-is-covered) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-11 - A fix meant for another operating system is declined, not attempted<br>[`diagnose-fix-inapplicable-here-is-declined-not-attempted`](#diagnose-fix-inapplicable-here-is-declined-not-attempted) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-12 - The CLI offers every fix its catalog documents<br>[`diagnose-fix-catalog-is-complete`](#diagnose-fix-catalog-is-complete) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-13 - A vLLM engine-startup import failure is recognised from its error text<br>[`diagnose-recognises-the-engine-import-failure`](#diagnose-recognises-the-engine-import-failure) | ✅ | ✅ | ✅ | ✅ | n/a | ✅ | ✅ | ✅ |
| diagnose-14 - A fix whose steps span two shells says which shell each step runs in<br>[`diagnose-fix-says-which-shell-each-step-runs-in`](#diagnose-fix-says-which-shell-each-step-runs-in) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-15 - A fix whose helper command fails explains why, on stderr, with exit code 4<br>[`diagnose-fix-command-failure-reported-on-stderr`](#diagnose-fix-command-failure-reported-on-stderr) | ✅ | ✅ | ✅ | ✅ | n/a | n/a | n/a | ✅ |
| diagnose-16 - Declining the confirmation prompt on a real terminal is reported the same way<br>[`diagnose-fix-interactive-decline-reported`](#diagnose-fix-interactive-decline-reported) | ✅ | ✅ | ✅ | ✅ | n/a | n/a | n/a | ✅ |
| diagnose-17 - A WSL machine is never given a bare-metal cause<br>[`diagnose-wsl-never-reports-bare-metal-causes`](#diagnose-wsl-never-reports-bare-metal-causes) | n/a | n/a | n/a | n/a | n/a | ✅ | ✅ | n/a |
| diagnose-18 - A WSL remedy is explained rather than carried out<br>[`diagnose-wsl-fix-is-explained-not-attempted`](#diagnose-wsl-fix-is-explained-not-attempted) | n/a | n/a | n/a | n/a | n/a | ✅ | ✅ | n/a |
| diagnose-19 - Asking about a machine that cannot be reached is refused, not substituted<br>[`diagnose-unreachable-machine-is-refused-not-substituted`](#diagnose-unreachable-machine-is-refused-not-substituted) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-20 - Previewing a fix that needs sudo and a re-login says so, and that it's auto-applicable here<br>[`diagnose-fix-preview-states-required-flags`](#diagnose-fix-preview-states-required-flags) | ✅ | ✅ | ✅ | ✅ | n/a | n/a | n/a | ✅ |
| diagnose-21 - A model this machine cannot serve is refused before anything is downloaded<br>[`diagnose-model-too-large-is-refused-with-something-that-fits`](#diagnose-model-too-large-is-refused-with-something-that-fits) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-22 - A model this machine can serve is reported ready, with the engine that would serve it<br>[`diagnose-model-that-fits-is-ready-and-names-the-engine`](#diagnose-model-that-fits-is-ready-and-names-the-engine) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-23 - A recipe catalog that cannot be read is not reported as an incompatible model<br>[`diagnose-model-unreachable-catalog-is-not-an-incompatible-model`](#diagnose-model-unreachable-catalog-is-not-an-incompatible-model) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-24 - A model outside the curated catalog is undetermined, not blocked<br>[`diagnose-model-not-curated-is-undetermined-not-blocked`](#diagnose-model-not-curated-is-undetermined-not-blocked) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-25 - A model that runs below its recommended system RAM is degraded, not blocked<br>[`diagnose-model-below-recommended-ram-is-degraded-not-blocked`](#diagnose-model-below-recommended-ram-is-degraded-not-blocked) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-26 - Asking --model with --distro is refused before answering for the wrong machine<br>[`diagnose-model-with-distro-is-refused-not-answered-for-the-local-host`](#diagnose-model-with-distro-is-refused-not-answered-for-the-local-host) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-27 - A fix that only explains itself here is not advertised as one the CLI will run<br>[`diagnose-fix-applicability-is-per-machine`](#diagnose-fix-applicability-is-per-machine) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-28 - A fix that needs more information says what it needs and changes nothing<br>[`diagnose-fix-needing-an-argument-says-so`](#diagnose-fix-needing-an-argument-says-so) | ✅ | ✅ | ✅ | ✅ | ✅ | n/a | n/a | ✅ |
| diagnose-29 - Asking what a report would say shows it and sends nothing<br>[`diagnose-report-is-shown-and-not-sent`](#diagnose-report-is-shown-and-not-sent) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-30 - What a report would carry never identifies the machine<br>[`diagnose-report-carries-no-identifying-detail`](#diagnose-report-carries-no-identifying-detail) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-31 - Asking the CLI for a way to send a report, without asking to see it first, is refused<br>[`diagnose-send-without-report-is-refused`](#diagnose-send-without-report-is-refused) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-32 - Asking to send on a machine with no desktop prints the address and a link instead of starting a mail client<br>[`diagnose-send-on-a-headless-machine-prints-instead-of-opening`](#diagnose-send-on-a-headless-machine-prints-instead-of-opening) | ✅ | ✅ | ✅ | ✅ | n/a | ✅ | ✅ | ✅ |
| diagnose-33 - The fix for a shadowed compilation library changes nothing and recommends nothing<br>[`diagnose-fix-comgr-conflict-is-advisory-only`](#diagnose-fix-comgr-conflict-is-advisory-only) | ✅ | ✅ | ✅ | ✅ | n/a | ✅ | ✅ | ✅ |
| diagnose-34 - A tool can read the catalog without parsing prose<br>[`diagnose-fix-catalog-is-machine-readable`](#diagnose-fix-catalog-is-machine-readable) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-35 - Asking to apply one fix in machine-readable form is refused<br>[`diagnose-fix-catalog-json-rejects-a-fix-id`](#diagnose-fix-catalog-json-rejects-a-fix-id) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-36 - A vLLM startup OOM receives conditional remediation<br>[`diagnose-vllm-oom-is-conditional`](#diagnose-vllm-oom-is-conditional) | ✅ | ✅ | ✅ | ✅ | n/a | ✅ | ✅ | ✅ |
| diagnose-37 - Another engine's OOM is not blamed on a vLLM mention elsewhere in the paste<br>[`diagnose-vllm-oom-not-attributed-across-rendered-lines`](#diagnose-vllm-oom-not-attributed-across-rendered-lines) | ✅ | ✅ | ✅ | ✅ | n/a | ✅ | ✅ | ✅ |
| diagnose-38 - Fixing a missing PATH entry prepends it and survives an apostrophe already on the real PATH<br>[`diagnose-fix-path-prepends-with-apostrophe-intact`](#diagnose-fix-path-prepends-with-apostrophe-intact) | n/a | n/a | n/a | n/a | ✅ | n/a | n/a | n/a |
| diagnose-39 - A fix-6-path run that cannot read the real User PATH aborts instead of wiping it<br>[`diagnose-fix-path-aborts-on-unreadable-user-path`](#diagnose-fix-path-aborts-on-unreadable-user-path) | n/a | n/a | n/a | n/a | ✅ | n/a | n/a | n/a |
| diagnose-40 - A GPU with no ROCm build is explained, and nothing is offered to install<br>[`diagnose-unsupported-gpu-is-explained-not-fixed`](#diagnose-unsupported-gpu-is-explained-not-fixed) | ✅ | ✅ | ✅ | ✅ | n/a | ✅ | ✅ | ✅ |
| diagnose-41 - On Windows the diagnosis agrees with the inspection about the old display driver<br>[`diagnose-windows-display-driver-advice-follows-the-inspection`](#diagnose-windows-display-driver-advice-follows-the-inspection) | n/a | n/a | n/a | n/a | ✅ | n/a | n/a | n/a |

#### Download-progress spinner under a real terminal

| Scenario | MI350P Linux (release)<br><sub>vllm</sub> | MI300X Linux (release)<br><sub>vllm</sub> | R9700 Linux (release)<br><sub>lemonade</sub> | Strix Halo Ubuntu (release)<br><sub>lemonade</sub> | Strix Halo Windows (release)<br><sub>lemonade</sub> | Strix Halo WSL2 (nightly)<br><sub>lemonade</sub> | Strix Halo WSL2 (release)<br><sub>lemonade</sub> | W7900 Linux (release)<br><sub>lemonade</sub> |
|---|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
| download-progress-01 - The tarball download spinner renders progress and clears on completion<br>[`download-progress-linux-tarball-install-shows-live-progress`](#download-progress-linux-tarball-install-shows-live-progress) | ✅ | ✅ | ✅ | ✅ | n/a | ✅ | ✅ | ✅ |

#### Driver installation planning

| Scenario | MI350P Linux (release)<br><sub>vllm</sub> | MI300X Linux (release)<br><sub>vllm</sub> | R9700 Linux (release)<br><sub>lemonade</sub> | Strix Halo Ubuntu (release)<br><sub>lemonade</sub> | Strix Halo Windows (release)<br><sub>lemonade</sub> | Strix Halo WSL2 (nightly)<br><sub>lemonade</sub> | Strix Halo WSL2 (release)<br><sub>lemonade</sub> | W7900 Linux (release)<br><sub>lemonade</sub> |
|---|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
| driver-install-01 - Previewing the WSL driver install produces an actionable packaged plan<br>[`driver-install-wsl-dry-run-plan`](#driver-install-wsl-dry-run-plan) | n/a | n/a | n/a | n/a | n/a | ✅ | ✅ | n/a |
| driver-install-02 - Reviewing the WSL driver install requires approval before execution<br>[`driver-install-wsl-review-requires-approval`](#driver-install-wsl-review-requires-approval) | n/a | n/a | n/a | n/a | n/a | ✅ | ✅ | n/a |
| driver-install-03 - Installing a ROCDXG release with no known digest is refused<br>[`driver-install-wsl-unverified-release-refused`](#driver-install-wsl-unverified-release-refused) | n/a | n/a | n/a | n/a | n/a | ✅ | ✅ | n/a |
| driver-install-04 - On Windows the driver install reports the display driver and changes nothing<br>[`driver-install-windows-reports-and-changes-nothing`](#driver-install-windows-reports-and-changes-nothing) | n/a | n/a | n/a | n/a | ✅ | n/a | n/a | n/a |
| driver-install-05 - On Windows approving the driver install still changes nothing<br>[`driver-install-windows-approval-changes-nothing`](#driver-install-windows-approval-changes-nothing) | n/a | n/a | n/a | n/a | ✅ | n/a | n/a | n/a |

#### Engine shell

| Scenario | MI350P Linux (release)<br><sub>vllm</sub> | MI300X Linux (release)<br><sub>vllm</sub> | R9700 Linux (release)<br><sub>lemonade</sub> | Strix Halo Ubuntu (release)<br><sub>lemonade</sub> | Strix Halo Windows (release)<br><sub>lemonade</sub> | Strix Halo WSL2 (nightly)<br><sub>lemonade</sub> | Strix Halo WSL2 (release)<br><sub>lemonade</sub> | W7900 Linux (release)<br><sub>lemonade</sub> |
|---|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
| engine-shell-01 - Entering an engine shell is visibly different from the shell you left<br>[`engine-shell-marks-the-prompt`](#engine-shell-marks-the-prompt) | ✅ | ✅ | ✅ | ✅ | n/a | ✅ | ✅ | ✅ |

#### GPU detection and system inspection

| Scenario | MI350P Linux (release)<br><sub>vllm</sub> | MI300X Linux (release)<br><sub>vllm</sub> | R9700 Linux (release)<br><sub>lemonade</sub> | Strix Halo Ubuntu (release)<br><sub>lemonade</sub> | Strix Halo Windows (release)<br><sub>lemonade</sub> | Strix Halo WSL2 (nightly)<br><sub>lemonade</sub> | Strix Halo WSL2 (release)<br><sub>lemonade</sub> | W7900 Linux (release)<br><sub>lemonade</sub> |
|---|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
| examine-01 - The CLI reports its version<br>[`examine-version`](#examine-version) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| examine-02 - The CLI lists all supported engines<br>[`examine-engines-list`](#examine-engines-list) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| examine-03 - The help output lists subcommands in alphabetical order<br>[`examine-help-lists-subcommands-alphabetically`](#examine-help-lists-subcommands-alphabetically) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| examine-04 - System inspection detects the GPU and driver<br>[`examine-detects-gpu-and-driver`](#examine-detects-gpu-and-driver) | ✅ | ✅ | ✅ | ✅ | ✅ | n/a | n/a | ✅ |
| examine-05 - System inspection names the engine this machine serves on<br>[`examine-reports-host-default-engine`](#examine-reports-host-default-engine) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| examine-06 - System inspection distinguishes CLI-managed from pre-existing ROCm<br>[`examine-distinguishes-unmanaged-rocm`](#examine-distinguishes-unmanaged-rocm) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| examine-07 - What the inspection tells a tool matches what it tells a person<br>[`examine-machine-readable-report`](#examine-machine-readable-report) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| examine-08 - Both forms of the inspection agree about the GPU<br>[`examine-both-forms-agree-on-gpu`](#examine-both-forms-agree-on-gpu) | ✅ | ✅ | ✅ | ✅ | ✅ | ✗ | ✗ | ✅ |
| examine-09 - Inspecting a machine reports what it finds without failing<br>[`examine-reports-without-failing`](#examine-reports-without-failing) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| examine-10 - The user can leave the frameworks out of the inspection<br>[`examine-can-skip-framework-probing`](#examine-can-skip-framework-probing) | ✅ | ✅ | ✅ | ✅ | ✅ | n/a | n/a | ✅ |
| examine-11 - System inspection recognizes a WSL host<br>[`examine-detects-wsl`](#examine-detects-wsl) | n/a | n/a | n/a | n/a | n/a | ✅ | ✅ | n/a |
| examine-12 - The driver install dry-run shows the effective repo version<br>[`examine-install-driver-dry-run-resolves-repo-version`](#examine-install-driver-dry-run-resolves-repo-version) | ✅ | ✅ | ✅ | ✅ | n/a | ✅ | ✅ | ✅ |
| examine-13 - Listing engines explains the default-engine marker<br>[`examine-engines-list-shows-default-engine-legend`](#examine-engines-list-shows-default-engine-legend) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| examine-14 - Inspecting the system explains the default-engine marker<br>[`examine-shows-default-engine-legend`](#examine-shows-default-engine-legend) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| examine-15 - The framework report describes the runtime the engines will use<br>[`examine-framework-names-the-interpreter-that-answered`](#examine-framework-names-the-interpreter-that-answered) | ✅ | ✅ | ✅ | ✅ | ✅ | n/a | n/a | ✅ |
| examine-16 - The scripting form names the setup runtime folder unaided<br>[`examine-json-names-the-setup-runtime-folder`](#examine-json-names-the-setup-runtime-folder) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| examine-17 - The machine-readable report lists every GPU the kernel sees<br>[`examine-lists-every-gpu-with-its-address-and-target`](#examine-lists-every-gpu-with-its-address-and-target) | ✅ | ✅ | ✅ | ✅ | ✅ | n/a | n/a | ✅ |
| examine-18 - The inspection says which code object manager libraries the machine holds<br>[`examine-reports-code-object-manager-copies`](#examine-reports-code-object-manager-copies) | ✅ | ✅ | ✅ | ✅ | n/a | ✅ | ✅ | ✅ |
| examine-19 - The inspection finds the compilation library the CLI installed itself<br>[`examine-finds-the-managed-runtimes-own-compilation-library`](#examine-finds-the-managed-runtimes-own-compilation-library) | ✅ | ✅ | ✅ | ✅ | n/a | n/a | n/a | ✅ |
| examine-20 - The inspection names a distribution whose release file uses single quotes<br>[`examine-reads-single-quoted-os-release`](#examine-reads-single-quoted-os-release) | ✅ | ✅ | ✅ | ✅ | n/a | ✅ | ✅ | ✅ |
| examine-21 - The inspection names the distribution a repeated release-file entry ends on<br>[`examine-reads-last-os-release-assignment`](#examine-reads-last-os-release-assignment) | ✅ | ✅ | ✅ | ✅ | n/a | ✅ | ✅ | ✅ |
| examine-22 - The inspection says which line of an unreadable release file it could not read<br>[`examine-reports-unreadable-os-release`](#examine-reports-unreadable-os-release) | ✅ | ✅ | ✅ | ✅ | n/a | ✅ | ✅ | ✅ |
| examine-23 - An unreadable release file degrades the verdict on a machine with a GPU<br>[`examine-degrades-on-unreadable-os-release`](#examine-degrades-on-unreadable-os-release) | ✅ | ✅ | ✅ | ✅ | n/a | ✅ | ✅ | ✅ |
| examine-24 - GPU telemetry survives an amd-smi that outruns the pipe buffer<br>[`examine-telemetry-survives-large-amd-smi-output`](#examine-telemetry-survives-large-amd-smi-output) | ✅ | ✅ | ✅ | ✅ | n/a | ✅ | ✅ | ✅ |
| examine-25 - A stalled amd-smi leaves a bounded note that names the timeout<br>[`examine-telemetry-note-is-bounded-when-amd-smi-stalls`](#examine-telemetry-note-is-bounded-when-amd-smi-stalls) | ✅ | ✅ | ✅ | ✅ | n/a | ✅ | ✅ | ✅ |
| examine-26 - A stalled monitor probe keeps the static data and explains itself<br>[`examine-telemetry-note-names-the-stalled-monitor-probe`](#examine-telemetry-note-names-the-stalled-monitor-probe) | ✅ | ✅ | ✅ | ✅ | n/a | ✅ | ✅ | ✅ |
| examine-27 - The inspection falls back to /usr/lib/os-release when /etc/os-release is absent<br>[`examine-falls-back-to-usr-lib-os-release`](#examine-falls-back-to-usr-lib-os-release) | ✅ | ✅ | ✅ | ✅ | n/a | ✅ | ✅ | ✅ |
| examine-28 - An unreadable release file degrades the verdict on a machine with a GPU<br>[`examine-degrades-on-unreadable-release-file`](#examine-degrades-on-unreadable-release-file) | ✅ | ✅ | ✅ | ✅ | n/a | ✅ | ✅ | ✅ |
| examine-29 - On Windows the inspection reports the display driver and judges its age by its date<br>[`examine-windows-driver-version-date-and-age`](#examine-windows-driver-version-date-and-age) | n/a | n/a | n/a | n/a | ✅ | n/a | n/a | n/a |

#### Interactive dashboard

| Scenario | MI350P Linux (release)<br><sub>vllm</sub> | MI300X Linux (release)<br><sub>vllm</sub> | R9700 Linux (release)<br><sub>lemonade</sub> | Strix Halo Ubuntu (release)<br><sub>lemonade</sub> | Strix Halo Windows (release)<br><sub>lemonade</sub> | Strix Halo WSL2 (nightly)<br><sub>lemonade</sub> | Strix Halo WSL2 (release)<br><sub>lemonade</sub> | W7900 Linux (release)<br><sub>lemonade</sub> |
|---|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
| dash-01 - A user opens the dashboard and navigates to ROCm setup<br>[`dash-opens-and-navigates`](#dash-opens-and-navigates) | ✅ | ✅ | ✅ | ✅ | n/a | ✅ | ✅ | ✅ |
| dash-02 - A user receives a response in interactive chat<br>[`dash-chat-offline-reply`](#dash-chat-offline-reply) | ✅ | ✅ | ✅ | ✅ | n/a | ✅ | ✅ | ✅ |
| dash-03 - The dashboard reports a model that is still loading as loading<br>[`dash-loading-service-status`](#dash-loading-service-status) | ✅ | ✅ | ✅ | ✅ | n/a | ✅ | ✅ | ✅ |
| dash-04 - Observe displays metrics from a managed model<br>[`dash-managed-service-metrics`](#dash-managed-service-metrics) | ✅ | ✅ | ✅ | ✅ | n/a | ✅ | ✅ | ✅ |
| dash-05 - A user can discover dashboard help and next-step guidance<br>[`dash-help-guidance`](#dash-help-guidance) | ✅ | ✅ | ✅ | ✅ | n/a | ✅ | ✅ | ✅ |
| dash-06 - A user navigates to Serving through the command palette<br>[`dash-command-palette-navigation`](#dash-command-palette-navigation) | ✅ | ✅ | ✅ | ✅ | n/a | ✅ | ✅ | ✅ |
| dash-07 - A managed model is visible in the dashboard<br>[`dash-managed-service-visible`](#dash-managed-service-visible) | ✅ | ✅ | ✅ | ✅ | n/a | ✅ | ✅ | ✅ |
| dash-08 - Gen throughput stays visible for the validity window after a scrape failure<br>[`dash-gen-tps-held-after-scrape-failure`](#dash-gen-tps-held-after-scrape-failure) | ✅ | ✅ | ✅ | ✅ | n/a | ✅ | ✅ | ✅ |
| dash-09 - Gen throughput expires after the validity window following sustained failure<br>[`dash-gen-tps-expiry-boundary`](#dash-gen-tps-expiry-boundary) | ✅ | ✅ | ✅ | ✅ | n/a | ✅ | ✅ | ✅ |
| dash-10 - The launcher front door shows a live serving model rather than idle<br>[`dash-launcher-shows-live-serving-instance`](#dash-launcher-shows-live-serving-instance) | ✅ | ✅ | ✅ | ✅ | n/a | ✅ | ✅ | ✅ |
| dash-11 - Escape closes a manager overlay on any tab<br>[`dash-manager-escape-closes-on-any-tab`](#dash-manager-escape-closes-on-any-tab) | ✅ | ✅ | ✅ | ✅ | n/a | ✅ | ✅ | ✅ |
| dash-12 - A surfaced tool call defaults to Deny and confirming without moving denies it<br>[`dash-chat-approval-defaults-to-deny`](#dash-chat-approval-defaults-to-deny) | ✅ | ✅ | ✅ | ✅ | n/a | ✅ | ✅ | ✅ |
| dash-13 - Opening instance detail dims the screen behind the popup<br>[`dash-instance-detail-dims-backdrop`](#dash-instance-detail-dims-backdrop) | ✅ | ✅ | ✅ | ✅ | n/a | ✅ | ✅ | ✅ |
| dash-14 - Escape opens the menu when idle on the Chat tab<br>[`dash-chat-idle-escape-opens-menu`](#dash-chat-idle-escape-opens-menu) | ✅ | ✅ | ✅ | ✅ | n/a | ✅ | ✅ | ✅ |
| dash-15 - Opening the theme picker dims the screen behind it<br>[`dash-theme-picker-dims-backdrop`](#dash-theme-picker-dims-backdrop) | ✅ | ✅ | ✅ | ✅ | n/a | ✅ | ✅ | ✅ |
| dash-16 - Replaying a missing recording fails before entering the dashboard<br>[`dash-replay-missing-file-fails-fast`](#dash-replay-missing-file-fails-fast) | ✅ | ✅ | ✅ | ✅ | n/a | ✅ | ✅ | ✅ |
| dash-17 - A SIGTERM restores the terminal and exits 143<br>[`dash-sigterm-restores-terminal`](#dash-sigterm-restores-terminal) | ✅ | ✅ | ✅ | ✅ | n/a | ✅ | ✅ | ✅ |
| dash-18 - A SIGINT restores the terminal and exits 130<br>[`dash-sigint-restores-terminal`](#dash-sigint-restores-terminal) | ✅ | ✅ | ✅ | ✅ | n/a | ✅ | ✅ | ✅ |
| dash-19 - A SIGTERM to the launcher hub restores the terminal after a session<br>[`dash-launcher-sigterm-restores-terminal-across-a-session`](#dash-launcher-sigterm-restores-terminal-across-a-session) | ✅ | ✅ | ✅ | ✅ | n/a | ✅ | ✅ | ✅ |
| dash-20 - Typing Ctrl-C in the dashboard restores the terminal and exits 130<br>[`dash-ctrl-c-restores-terminal`](#dash-ctrl-c-restores-terminal) | ✅ | ✅ | ✅ | ✅ | n/a | ✅ | ✅ | ✅ |
| dash-21 - Typing Ctrl-C at the launcher front door restores the terminal and exits 130<br>[`dash-launcher-ctrl-c-restores-terminal`](#dash-launcher-ctrl-c-restores-terminal) | ✅ | ✅ | ✅ | ✅ | n/a | ✅ | ✅ | ✅ |
| dash-22 - Instance detail shows a scroll hint when content overflows<br>[`dash-instance-detail-scroll-hint`](#dash-instance-detail-scroll-hint) | ✅ | ✅ | ✅ | ✅ | n/a | ✅ | ✅ | ✅ |
| dash-23 - The onboarding Configure step opens the install-folder browser<br>[`dash-onboarding-configure-folder-browse`](#dash-onboarding-configure-folder-browse) | ✅ | ✅ | ✅ | ✅ | n/a | ✅ | ✅ | ✅ |
| dash-24 - Dashboard displays GPU telemetry through WSL<br>[`dash-reports-wsl-gpu-telemetry`](#dash-reports-wsl-gpu-telemetry) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| dash-25 - Adopt existing opens the folder browser rooted at the session's own working directory<br>[`dash-onboarding-adopt-honors-spawn-cwd`](#dash-onboarding-adopt-honors-spawn-cwd) | ✅ | ✅ | ✅ | ✅ | n/a | ✅ | ✅ | ✅ |
| dash-26 - Quitting while a model is being served asks for confirmation first<br>[`dash-quit-confirm-when-serving`](#dash-quit-confirm-when-serving) | ✅ | ✅ | ✅ | ✅ | n/a | ✅ | ✅ | ✅ |
| dash-27 - Quitting the launcher while a model is being served asks for confirmation first<br>[`dash-launcher-quit-confirm-when-serving`](#dash-launcher-quit-confirm-when-serving) | ✅ | ✅ | ✅ | ✅ | n/a | ✅ | ✅ | ✅ |
| dash-28 - Running the quit prompt's printed stop command actually stops the model<br>[`dash-quit-prompt-stop-command-actually-works`](#dash-quit-prompt-stop-command-actually-works) | ✅ | ✅ | ✅ | ✅ | n/a | ✅ | ✅ | ✅ |
| dash-29 - Quitting chat with /quit while a model is being served asks for confirmation first<br>[`dash-chat-quit-confirm-when-serving`](#dash-chat-quit-confirm-when-serving) | ✅ | ✅ | ✅ | ✅ | n/a | ✅ | ✅ | ✅ |
| dash-30 - Quitting a dashboard opened from the launcher does not ask twice<br>[`dash-launcher-hosted-dashboard-quit-is-not-asked-twice`](#dash-launcher-hosted-dashboard-quit-is-not-asked-twice) | ✅ | ✅ | ✅ | ✅ | n/a | ✅ | ✅ | ✅ |
| dash-31 - Quitting chat opened from the launcher does not ask twice<br>[`dash-launcher-hosted-chat-quit-is-not-asked-twice`](#dash-launcher-hosted-chat-quit-is-not-asked-twice) | ✅ | ✅ | ✅ | ✅ | n/a | ✅ | ✅ | ✅ |
| dash-32 - Ctrl-C quits immediately even while a model is being served<br>[`dash-ctrl-c-skips-the-quit-confirm-while-serving`](#dash-ctrl-c-skips-the-quit-confirm-while-serving) | ✅ | ✅ | ✅ | ✅ | n/a | ✅ | ✅ | ✅ |
| dash-33 - Quitting with nothing serving exits immediately, without asking<br>[`dash-quit-skips-confirm-with-nothing-serving`](#dash-quit-skips-confirm-with-nothing-serving) | ✅ | ✅ | ✅ | ✅ | n/a | ✅ | ✅ | ✅ |
| dash-34 - Choosing Quit from the Esc menu while a model is being served asks for confirmation first<br>[`dash-esc-menu-quit-row-confirms-when-serving`](#dash-esc-menu-quit-row-confirms-when-serving) | ✅ | ✅ | ✅ | ✅ | n/a | ✅ | ✅ | ✅ |
| dash-35 - The compact GPU row shows VRAM in binary units<br>[`dash-gpu-vram-uses-binary-units`](#dash-gpu-vram-uses-binary-units) | ✅ | ✅ | ✅ | ✅ | n/a | ✅ | ✅ | ✅ |
| dash-36 - Adopting a folder whose own path contains a space quotes it in the approval preview<br>[`dash-onboarding-adopt-whitespace-cwd-quotes-approval-preview`](#dash-onboarding-adopt-whitespace-cwd-quotes-approval-preview) | ✅ | ✅ | ✅ | ✅ | n/a | ✅ | ✅ | ✅ |
| dash-37 - A user reviews a Doctor report in the dashboard before anything is sent<br>[`dash-doctor-report-is-reviewed-before-sending`](#dash-doctor-report-is-reviewed-before-sending) | ❌FAIL | ❌FAIL | ❌FAIL | ❌FAIL | n/a | ✅ | ✅ | ❌FAIL |

#### Local server record cleanup

| Scenario | MI350P Linux (release)<br><sub>vllm</sub> | MI300X Linux (release)<br><sub>vllm</sub> | R9700 Linux (release)<br><sub>lemonade</sub> | Strix Halo Ubuntu (release)<br><sub>lemonade</sub> | Strix Halo Windows (release)<br><sub>lemonade</sub> | Strix Halo WSL2 (nightly)<br><sub>lemonade</sub> | Strix Halo WSL2 (release)<br><sub>lemonade</sub> | W7900 Linux (release)<br><sub>lemonade</sub> |
|---|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
| service-cleanup-01 - Removing a stopped record deletes every file it owns<br>[`service-cleanup-removes-every-file-a-record-owns`](#service-cleanup-removes-every-file-a-record-owns) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| service-cleanup-02 - Removing a running local server is refused<br>[`service-cleanup-refuses-a-running-server`](#service-cleanup-refuses-a-running-server) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| service-cleanup-03 - Pruning previews first, then sweeps leftover engine state<br>[`service-cleanup-prunes-previews-then-sweeps-leftovers`](#service-cleanup-prunes-previews-then-sweeps-leftovers) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| service-cleanup-04 - The default keeps a fresh record and --any-age takes it<br>[`service-cleanup-any-age-takes-what-the-default-kept`](#service-cleanup-any-age-takes-what-the-default-kept) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| service-cleanup-05 - A record whose server died long ago is pruned by default<br>[`service-cleanup-prunes-a-server-that-died-long-ago`](#service-cleanup-prunes-a-server-that-died-long-ago) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| service-cleanup-06 - A file prune cannot remove is named and fails the command<br>[`service-cleanup-names-a-file-it-could-not-remove`](#service-cleanup-names-a-file-it-could-not-remove) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| service-cleanup-07 - Prune waits for an in-flight launch instead of sweeping its key<br>[`service-cleanup-prune-waits-for-a-launch-to-publish`](#service-cleanup-prune-waits-for-a-launch-to-publish) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |

#### Local server records

| Scenario | MI350P Linux (release)<br><sub>vllm</sub> | MI300X Linux (release)<br><sub>vllm</sub> | R9700 Linux (release)<br><sub>lemonade</sub> | Strix Halo Ubuntu (release)<br><sub>lemonade</sub> | Strix Halo Windows (release)<br><sub>lemonade</sub> | Strix Halo WSL2 (nightly)<br><sub>lemonade</sub> | Strix Halo WSL2 (release)<br><sub>lemonade</sub> | W7900 Linux (release)<br><sub>lemonade</sub> |
|---|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
| server-records-01 - The disk report names the folder local server records are kept in<br>[`server-records-storage-report-names-the-folder`](#server-records-storage-report-names-the-folder) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| server-records-02 - The dashboard's services overlay counts records that are no longer running<br>[`server-records-dashboard-overlay-counts-them`](#server-records-dashboard-overlay-counts-them) | ✅ | ✅ | ✅ | ✅ | n/a | ✅ | ✅ | ✅ |

#### Log inspection

| Scenario | MI350P Linux (release)<br><sub>vllm</sub> | MI300X Linux (release)<br><sub>vllm</sub> | R9700 Linux (release)<br><sub>lemonade</sub> | Strix Halo Ubuntu (release)<br><sub>lemonade</sub> | Strix Halo Windows (release)<br><sub>lemonade</sub> | Strix Halo WSL2 (nightly)<br><sub>lemonade</sub> | Strix Halo WSL2 (release)<br><sub>lemonade</sub> | W7900 Linux (release)<br><sub>lemonade</sub> |
|---|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
| logs-01 - Searching logs reports how many recent lines match<br>[`logs-search-reports-match-count`](#logs-search-reports-match-count) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| logs-02 - Searching logs for an absent term reports no matches<br>[`logs-search-absent-term-no-matches`](#logs-search-absent-term-no-matches) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| logs-03 - Asking for a service and a search term at once is refused<br>[`logs-service-and-search-conflict`](#logs-service-and-search-conflict) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |

#### Model serving

| Scenario | MI350P Linux (release)<br><sub>vllm</sub> | MI300X Linux (release)<br><sub>vllm</sub> | R9700 Linux (release)<br><sub>lemonade</sub> | Strix Halo Ubuntu (release)<br><sub>lemonade</sub> | Strix Halo Windows (release)<br><sub>lemonade</sub> | Strix Halo WSL2 (nightly)<br><sub>lemonade</sub> | Strix Halo WSL2 (release)<br><sub>lemonade</sub> | W7900 Linux (release)<br><sub>lemonade</sub> |
|---|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
| serve-01 - Short model names are expanded to their full name<br>[`serve-short-name-expansion`](#serve-short-name-expansion) | ✗ | ✗ | ✗ | ✗ | ✗ | ✗ | ✗ | ✗ |
| serve-02 - Short name expansion is consistent across engines<br>[`serve-short-name-consistent-across-engines`](#serve-short-name-consistent-across-engines) | ✗ | ✗ | ✗ | ✗ | ✗ | ✗ | ✗ | ✗ |
| serve-03 - A running model server is discoverable by name<br>[`serve-discoverable-by-name`](#serve-discoverable-by-name) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| serve-04 - Running services show the correct connection details<br>[`serve-connection-details`](#serve-connection-details) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| serve-05 - A served model responds to inference requests on vLLM<br>[`serve-vllm-inference`](#serve-vllm-inference) | ✅ | ✅ | n/a | n/a | n/a | n/a | n/a | n/a |
| serve-06 - A large platform-specific model serves and responds to inference<br>[`serve-large-model-inference`](#serve-large-model-inference) | ✅ | ✅ | ✅ | ✅ | ❌FAIL | n/a | n/a | ✅ |
| serve-07 - A model served on lemonade responds to inference requests<br>[`serve-lemonade-inference`](#serve-lemonade-inference) | ✗ | ✗ | ✗ | ✗ | ❌FAIL | n/a | n/a | ✗ |
| serve-08 - A canonical Hugging Face checkpoint serves and responds to inference<br>[`serve-hf-checkpoint-inference`](#serve-hf-checkpoint-inference) | ✅ | ✅ | ✅ | ✅ | ❌FAIL | n/a | n/a | ✅ |
| serve-09 - Serving a model without specifying an engine produces a working endpoint<br>[`serve-default-engine-working-endpoint`](#serve-default-engine-working-endpoint) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| serve-10 - A default-engine served model responds to inference requests<br>[`serve-default-engine-inference`](#serve-default-engine-inference) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| serve-11 - vLLM is the default serving engine on Instinct<br>[`serve-vllm-default-on-instinct`](#serve-vllm-default-on-instinct) | ✅ | ✅ | n/a | n/a | n/a | n/a | n/a | n/a |
| serve-12 - A service reported ready can immediately serve inference<br>[`serve-readiness-contract`](#serve-readiness-contract) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| serve-13 - Serving is refused on a host with no AMD GPU<br>[`serve-no-gpu-fails-fast`](#serve-no-gpu-fails-fast) | n/a | n/a | n/a | n/a | n/a | ✅ | ✅ | n/a |
| serve-14 - Serving with a temperature below zero is refused with a clear reason<br>[`serve-negative-temperature-rejected`](#serve-negative-temperature-rejected) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| serve-15 - Serving is refused when every GPU is masked from view<br>[`serve-masked-devices-fail`](#serve-masked-devices-fail) | ✅ | ✅ | ✅ | ✅ | n/a | n/a | n/a | ✅ |
| serve-16 - Serving pinned to a GPU that does not exist is refused<br>[`serve-absent-gpu-index-rejected`](#serve-absent-gpu-index-rejected) | ✅ | ✅ | ✅ | ✅ | n/a | n/a | n/a | ✅ |
| serve-17 - Selecting both a runtime and an environment at once is refused<br>[`serve-runtime-and-env-selectors-conflict`](#serve-runtime-and-env-selectors-conflict) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| serve-18 - Repeated Lemonade preparation failure gives the user a recovery path<br>[`serve-lemonade-preparation-recovery`](#serve-lemonade-preparation-recovery) | n/a | n/a | n/a | n/a | n/a | ✅ | ✅ | n/a |
| serve-19 - Serving pinned to a GPU hidden by the visibility mask is refused<br>[`serve-masked-gpu-index-rejected`](#serve-masked-gpu-index-rejected) | ✅ | ✅ | ✅ | ✅ | n/a | n/a | n/a | ✅ |
| serve-20 - Serving pinned past the ROCR-reindexed visible set is refused<br>[`serve-rocr-reindexed-gpu-index-rejected`](#serve-rocr-reindexed-gpu-index-rejected) | ✅ | ✅ | ✅ | n/a | n/a | n/a | n/a | ✅ |
| serve-21 - Serving is refused when ROCR hides every GPU a HIP mask names<br>[`serve-rocr-empty-mask-beats-hip-mask`](#serve-rocr-empty-mask-beats-hip-mask) | ✅ | ✅ | ✅ | ✅ | n/a | n/a | n/a | ✅ |
| serve-22 - A failed local server is counted in the default list<br>[`serve-past-attempts-surfaced`](#serve-past-attempts-surfaced) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| serve-23 - A vLLM serve plan on a nearly-full GPU points at the memory knob<br>[`serve-vllm-low-vram-oom-guidance`](#serve-vllm-low-vram-oom-guidance) | ✅ | ✅ | n/a | n/a | n/a | n/a | n/a | n/a |
| serve-24 - Reusing a running server without a key refuses a --require-api-key request<br>[`serve-require-api-key-refuses-unauthenticated-reuse`](#serve-require-api-key-refuses-unauthenticated-reuse) | ✅ | ✅ | ✅ | ✅ | n/a | n/a | n/a | ✅ |
| serve-25 - The recommended model list prints ASCII-only text<br>[`serve-model-list-output-is-ascii`](#serve-model-list-output-is-ascii) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |

#### Native HTTP networking

| Scenario | MI350P Linux (release)<br><sub>vllm</sub> | MI300X Linux (release)<br><sub>vllm</sub> | R9700 Linux (release)<br><sub>lemonade</sub> | Strix Halo Ubuntu (release)<br><sub>lemonade</sub> | Strix Halo Windows (release)<br><sub>lemonade</sub> | Strix Halo WSL2 (nightly)<br><sub>lemonade</sub> | Strix Halo WSL2 (release)<br><sub>lemonade</sub> | W7900 Linux (release)<br><sub>lemonade</sub> |
|---|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
| networking-01 - The CLI reaches a served endpoint over the native HTTP stack<br>[`networking-native-http-endpoint-reachable`](#networking-native-http-endpoint-reachable) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| networking-02 - A chat round-trip over a local endpoint uses the native HTTP stack<br>[`networking-native-http-chat-round-trip`](#networking-native-http-chat-round-trip) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| networking-03 - Binding to a public interface without opt-in is refused up front<br>[`networking-public-bind-requires-opt-in`](#networking-public-bind-requires-opt-in) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |

#### Non-interactive bootstrap setup

| Scenario | MI350P Linux (release)<br><sub>vllm</sub> | MI300X Linux (release)<br><sub>vllm</sub> | R9700 Linux (release)<br><sub>lemonade</sub> | Strix Halo Ubuntu (release)<br><sub>lemonade</sub> | Strix Halo Windows (release)<br><sub>lemonade</sub> | Strix Halo WSL2 (nightly)<br><sub>lemonade</sub> | Strix Halo WSL2 (release)<br><sub>lemonade</sub> | W7900 Linux (release)<br><sub>lemonade</sub> |
|---|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
| bootstrap-01 - Running bootstrap setup without a terminal advertises the install-folder choice<br>[`bootstrap-setup-no-tty-advertises-install-folder`](#bootstrap-setup-no-tty-advertises-install-folder) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |

#### Release install lifecycle

| Scenario | MI350P Linux (release)<br><sub>vllm</sub> | MI300X Linux (release)<br><sub>vllm</sub> | R9700 Linux (release)<br><sub>lemonade</sub> | Strix Halo Ubuntu (release)<br><sub>lemonade</sub> | Strix Halo Windows (release)<br><sub>lemonade</sub> | Strix Halo WSL2 (nightly)<br><sub>lemonade</sub> | Strix Halo WSL2 (release)<br><sub>lemonade</sub> | W7900 Linux (release)<br><sub>lemonade</sub> |
|---|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
| lifecycle-01 - Linux - a bundle signed with a key file installs, verifies, and sets up the shell profile<br>[`lifecycle-linux-install-signed-keypath`](#lifecycle-linux-install-signed-keypath) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| lifecycle-02 - Linux - a bundle signed with an inline PEM installs and verifies<br>[`lifecycle-linux-install-signed-pem`](#lifecycle-linux-install-signed-pem) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| lifecycle-03 - Linux - an install with no public key falls back to the pinned trust root and rejects an untrusted signer<br>[`lifecycle-linux-reject-untrusted-key`](#lifecycle-linux-reject-untrusted-key) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| lifecycle-04 - Linux - a tampered checksum is rejected before activation<br>[`lifecycle-linux-reject-bad-checksum`](#lifecycle-linux-reject-bad-checksum) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| lifecycle-05 - Linux - a tampered signature is rejected before activation<br>[`lifecycle-linux-reject-bad-signature`](#lifecycle-linux-reject-bad-signature) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| lifecycle-06 - Linux - a missing signature is rejected when a signature is required<br>[`lifecycle-linux-reject-missing-signature`](#lifecycle-linux-reject-missing-signature) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| lifecycle-07 - Linux - reinstalling purges a stale prior entry and preserves config<br>[`lifecycle-linux-reinstall-purges-stale`](#lifecycle-linux-reinstall-purges-stale) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| lifecycle-08 - Linux - the installed binary opens and exits interactive chat through a pseudo-terminal<br>[`lifecycle-linux-installed-binary-pty`](#lifecycle-linux-installed-binary-pty) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| lifecycle-09 - Linux - uninstall removes binaries, manifest, XDG state, and the installer's PATH change<br>[`lifecycle-linux-uninstall-full-purge`](#lifecycle-linux-uninstall-full-purge) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| lifecycle-10 - Windows - a signed zip installs and verifies with native crypto<br>[`lifecycle-windows-install-signed`](#lifecycle-windows-install-signed) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| lifecycle-11 - Windows - a malformed current trust root falls through to the valid next key<br>[`lifecycle-windows-key-rotation-fallback`](#lifecycle-windows-key-rotation-fallback) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| lifecycle-12 - Windows - all malformed pinned trust roots fail deterministically<br>[`lifecycle-windows-all-pinned-keys-malformed`](#lifecycle-windows-all-pinned-keys-malformed) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| lifecycle-13 - Windows - a default install updates the user PATH and restores it afterwards<br>[`lifecycle-windows-updates-user-path`](#lifecycle-windows-updates-user-path) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| lifecycle-14 - Windows - the installer verifies with native crypto when openssl is absent from PATH<br>[`lifecycle-windows-verifies-without-openssl`](#lifecycle-windows-verifies-without-openssl) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| lifecycle-15 - Windows - a bad signature is rejected with native crypto when openssl is absent from PATH<br>[`lifecycle-windows-rejects-bad-signature-without-openssl`](#lifecycle-windows-rejects-bad-signature-without-openssl) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| lifecycle-16 - Windows - reinstalling purges a stale prior entry<br>[`lifecycle-windows-reinstall-purges-stale`](#lifecycle-windows-reinstall-purges-stale) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| lifecycle-17 - Windows - an install with no public key rejects an untrusted signer<br>[`lifecycle-windows-reject-untrusted-key`](#lifecycle-windows-reject-untrusted-key) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| lifecycle-18 - Windows - a tampered checksum is rejected before activation<br>[`lifecycle-windows-reject-bad-checksum`](#lifecycle-windows-reject-bad-checksum) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| lifecycle-19 - Windows - a tampered signature is rejected before activation<br>[`lifecycle-windows-reject-bad-signature`](#lifecycle-windows-reject-bad-signature) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| lifecycle-20 - Windows - a missing signature is rejected when a signature is required<br>[`lifecycle-windows-reject-missing-signature`](#lifecycle-windows-reject-missing-signature) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| lifecycle-21 - Windows - a signed bundle installs over a loopback HTTP download<br>[`lifecycle-windows-http-install`](#lifecycle-windows-http-install) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| lifecycle-22 - Windows - the installed binary honors isolated directories and removes itself on uninstall<br>[`lifecycle-windows-installed-binary-smoke`](#lifecycle-windows-installed-binary-smoke) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| lifecycle-23 - Linux - uninstall keeps the shell PATH change while another program shares the install directory<br>[`lifecycle-linux-uninstall-keeps-shared-path`](#lifecycle-linux-uninstall-keeps-shared-path) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| lifecycle-24 - Windows - uninstall takes the install directory back off the user PATH and keeps the rest of it<br>[`lifecycle-windows-uninstall-restores-user-path`](#lifecycle-windows-uninstall-restores-user-path) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| lifecycle-25 - Linux - uninstall that keeps the binaries keeps the shell PATH change<br>[`lifecycle-linux-uninstall-keep-binaries-keeps-path`](#lifecycle-linux-uninstall-keep-binaries-keeps-path) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| lifecycle-26 - Linux - uninstall that cannot undo the PATH change removes nothing, so it can be retried<br>[`lifecycle-linux-uninstall-path-failure-keeps-binaries`](#lifecycle-linux-uninstall-path-failure-keeps-binaries) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| lifecycle-27 - Linux - uninstall undoes the PATH change in a profile it finds only through the installer's record<br>[`lifecycle-linux-uninstall-follows-the-installer-record`](#lifecycle-linux-uninstall-follows-the-installer-record) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |

#### Runtime configuration

| Scenario | MI350P Linux (release)<br><sub>vllm</sub> | MI300X Linux (release)<br><sub>vllm</sub> | R9700 Linux (release)<br><sub>lemonade</sub> | Strix Halo Ubuntu (release)<br><sub>lemonade</sub> | Strix Halo Windows (release)<br><sub>lemonade</sub> | Strix Halo WSL2 (nightly)<br><sub>lemonade</sub> | Strix Halo WSL2 (release)<br><sub>lemonade</sub> | W7900 Linux (release)<br><sub>lemonade</sub> |
|---|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
| runtime-01 - Installing the SDK makes it the active runtime<br>[`runtime-install-sdk-active`](#runtime-install-sdk-active) | ✅ | ✅ | ✅ | ✅ | ✅ | n/a | n/a | ✅ |
| runtime-02 - The managed runtime path is not nested inside another runtime<br>[`runtime-path-not-nested`](#runtime-path-not-nested) | ✗ | ✗ | ✗ | ✗ | ✗ | n/a | n/a | ✗ |
| runtime-03 - Reinstalling the SDK leaves the installed engine able to use the GPU<br>[`runtime-sdk-reinstall-keeps-engine-consistent`](#runtime-sdk-reinstall-keeps-engine-consistent) | ✅ | ✅ | n/a | n/a | n/a | n/a | n/a | n/a |
| runtime-04 - Opting out of the torch alignment keeps the torch the user installed<br>[`runtime-torch-alignment-opt-out`](#runtime-torch-alignment-opt-out) | ❌FAIL | ❌FAIL | n/a | n/a | n/a | n/a | n/a | n/a |
| runtime-05 - The update check reports the active runtime's freshness<br>[`runtime-update-reports-freshness`](#runtime-update-reports-freshness) | ✅ | ✅ | ✅ | ✅ | ✅ | n/a | n/a | ✅ |
| runtime-06 - Previewing an install through a linked runtimes folder names the real folder<br>[`runtime-install-records-the-real-folder`](#runtime-install-records-the-real-folder) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| runtime-07 - Adopting a pre-existing ROCm install is rejected with guidance<br>[`runtime-adopt-preexisting-rejected`](#runtime-adopt-preexisting-rejected) | ✅ | ✅ | ✅ | ✅ | n/a | ✅ | ✅ | ✅ |
| runtime-08 - Previewing a nightly SDK install reports canonical provenance<br>[`runtime-resolve-canonical-nightly`](#runtime-resolve-canonical-nightly) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| runtime-09 - Previewing a release SDK install resolves the canonical aggregate for this GPU<br>[`runtime-resolve-canonical-release`](#runtime-resolve-canonical-release) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| runtime-10 - Stating rollback's single-level limit in --help<br>[`runtime-rollback-help-states-single-level-limit`](#runtime-rollback-help-states-single-level-limit) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| runtime-11 - Reinstalling the SDK over an existing runtime without consent is refused<br>[`runtime-install-sdk-overwrite-requires-yes`](#runtime-install-sdk-overwrite-requires-yes) | ✅ | ✅ | ✅ | ✅ | ✅ | n/a | n/a | ✅ |
| runtime-12 - Reinstalling the SDK over an existing runtime with --yes proceeds<br>[`runtime-install-sdk-overwrite-with-yes`](#runtime-install-sdk-overwrite-with-yes) | ✅ | ✅ | ✅ | ✅ | ✅ | n/a | n/a | ✅ |
| runtime-13 - Installing a different GPU family while a runtime is active is refused without consent<br>[`runtime-install-sdk-other-family-requires-yes`](#runtime-install-sdk-other-family-requires-yes) | ✅ | ✅ | ✅ | ✅ | n/a | n/a | n/a | ✅ |
| runtime-14 - Stating that the non-interactive consent flag does not approve sudo in --help<br>[`runtime-install-sdk-help-separates-consents`](#runtime-install-sdk-help-separates-consents) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| runtime-15 - Disclosing the consent added to a natural-language install approved with --yes<br>[`runtime-freeform-yes-discloses-injected-consent`](#runtime-freeform-yes-discloses-injected-consent) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| runtime-16 - Reinstalling Lemonade reports whether its ROCm backend was aligned<br>[`runtime-lemonade-backend-alignment-reported`](#runtime-lemonade-backend-alignment-reported) | n/a | n/a | n/a | n/a | ❌FAIL | n/a | n/a | n/a |
| runtime-17 - Opting out of the Lemonade backend alignment keeps the packaged pin<br>[`runtime-lemonade-backend-alignment-opt-out`](#runtime-lemonade-backend-alignment-opt-out) | ✅ | ✅ | ✅ | ✅ | ✅ | n/a | n/a | ✅ |
| runtime-18 - A runtime-only SDK install serves vLLM inference<br>[`runtime-install-sdk-serves-without-toolchain`](#runtime-install-sdk-serves-without-toolchain) | ✅ | ✅ | n/a | n/a | n/a | n/a | n/a | n/a |
| runtime-19 - Asking for a GPU target ROCm does not build is refused outright<br>[`runtime-install-sdk-refuses-unsupported-gpu-target`](#runtime-install-sdk-refuses-unsupported-gpu-target) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |

#### Runtime lifecycle state machine

| Scenario | MI350P Linux (release)<br><sub>vllm</sub> | MI300X Linux (release)<br><sub>vllm</sub> | R9700 Linux (release)<br><sub>lemonade</sub> | Strix Halo Ubuntu (release)<br><sub>lemonade</sub> | Strix Halo Windows (release)<br><sub>lemonade</sub> | Strix Halo WSL2 (nightly)<br><sub>lemonade</sub> | Strix Halo WSL2 (release)<br><sub>lemonade</sub> | W7900 Linux (release)<br><sub>lemonade</sub> |
|---|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
| runtime-lifecycle-01 - Activating a runtime records where it changed from<br>[`runtime-lifecycle-activate-records-previous`](#runtime-lifecycle-activate-records-previous) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| runtime-lifecycle-02 - Rolling back returns to the previously active runtime<br>[`runtime-lifecycle-rollback-returns-to-previous`](#runtime-lifecycle-rollback-returns-to-previous) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| runtime-lifecycle-03 - Uninstalling an externally-sourced runtime keeps its folder<br>[`runtime-lifecycle-uninstall-keeps-external-folder`](#runtime-lifecycle-uninstall-keeps-external-folder) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| runtime-lifecycle-04 - Uninstalling without --yes is refused outside a terminal<br>[`runtime-lifecycle-uninstall-requires-yes-noninteractive`](#runtime-lifecycle-uninstall-requires-yes-noninteractive) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| runtime-lifecycle-05 - Dry-running an uninstall makes no changes<br>[`runtime-lifecycle-uninstall-dry-run`](#runtime-lifecycle-uninstall-dry-run) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| runtime-lifecycle-06 - Importing a runtime, then rejecting a duplicate unless replacing<br>[`runtime-lifecycle-import-rejects-duplicate-unless-replacing`](#runtime-lifecycle-import-rejects-duplicate-unless-replacing) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| runtime-lifecycle-07 - Listing runtimes explains the active and rollback markers<br>[`runtime-lifecycle-list-shows-marker-legend`](#runtime-lifecycle-list-shows-marker-legend) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| runtime-lifecycle-08 - Re-selecting the runtime already in use keeps the rollback target<br>[`runtime-lifecycle-reactivating-keeps-rollback-target`](#runtime-lifecycle-reactivating-keeps-rollback-target) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| runtime-lifecycle-09 - A selector matching two runtimes only by letter case is refused with both named<br>[`runtime-lifecycle-case-twin-selector-refused`](#runtime-lifecycle-case-twin-selector-refused) | ✅ | ✅ | ✅ | ✅ | n/a | ✅ | ✅ | ✅ |
| runtime-lifecycle-10 - Activating names the local servers left on the previous runtime<br>[`runtime-lifecycle-activate-names-services-left-behind`](#runtime-lifecycle-activate-names-services-left-behind) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| runtime-lifecycle-11 - Activating with --restart-services is refused without --yes<br>[`runtime-lifecycle-activate-restart-services-requires-yes`](#runtime-lifecycle-activate-restart-services-requires-yes) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| runtime-lifecycle-12 - Activating with --restart-services --yes stops and respawns the running server<br>[`runtime-lifecycle-activate-restart-services-succeeds`](#runtime-lifecycle-activate-restart-services-succeeds) | ✅ | ✅ | n/a | n/a | n/a | n/a | n/a | n/a |
| runtime-lifecycle-13 - An unreadable service record refuses the activation and changes nothing<br>[`runtime-lifecycle-activate-refused-when-services-unreadable`](#runtime-lifecycle-activate-refused-when-services-unreadable) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| runtime-lifecycle-14 - Rolling back with --restart-services is refused without --yes<br>[`runtime-lifecycle-rollback-restart-services-requires-yes`](#runtime-lifecycle-rollback-restart-services-requires-yes) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| runtime-lifecycle-15 - A failed marker write rolls the activation back<br>[`runtime-lifecycle-failed-marker-write-rolls-back`](#runtime-lifecycle-failed-marker-write-rolls-back) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| runtime-lifecycle-16 - A server recording no runtime is counted apart<br>[`runtime-lifecycle-counts-unrecorded-runtime-services`](#runtime-lifecycle-counts-unrecorded-runtime-services) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| runtime-lifecycle-17 - --yes without --restart-services is refused on activate and rollback<br>[`runtime-lifecycle-yes-without-restart-services-refused`](#runtime-lifecycle-yes-without-restart-services-refused) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| runtime-lifecycle-18 - A refused server restart is reported and the server stays on its recorded runtime<br>[`runtime-lifecycle-failed-service-restart-is-reported`](#runtime-lifecycle-failed-service-restart-is-reported) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |

#### Stopping a managed service

| Scenario | MI350P Linux (release)<br><sub>vllm</sub> | MI300X Linux (release)<br><sub>vllm</sub> | R9700 Linux (release)<br><sub>lemonade</sub> | Strix Halo Ubuntu (release)<br><sub>lemonade</sub> | Strix Halo Windows (release)<br><sub>lemonade</sub> | Strix Halo WSL2 (nightly)<br><sub>lemonade</sub> | Strix Halo WSL2 (release)<br><sub>lemonade</sub> | W7900 Linux (release)<br><sub>lemonade</sub> |
|---|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
| service-stop-01 - `rocm services stop <id> --yes` stops a running managed service<br>[`service-stop-yes-stops-a-running-service`](#service-stop-yes-stops-a-running-service) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| service-stop-02 - Stopping a running managed server confirms the stop and cleans up after it<br>[`service-stop-confirms-a-stop-and-cleans-up`](#service-stop-confirms-a-stop-and-cleans-up) | ✅ | ✅ | ✅ | ✅ | n/a | ✅ | ✅ | ✅ |

#### System dependency installs preserve ROCm

| Scenario | MI350P Linux (release)<br><sub>vllm</sub> | MI300X Linux (release)<br><sub>vllm</sub> | R9700 Linux (release)<br><sub>lemonade</sub> | Strix Halo Ubuntu (release)<br><sub>lemonade</sub> | Strix Halo Windows (release)<br><sub>lemonade</sub> | Strix Halo WSL2 (nightly)<br><sub>lemonade</sub> | Strix Halo WSL2 (release)<br><sub>lemonade</sub> | W7900 Linux (release)<br><sub>lemonade</sub> |
|---|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
| deps-guard-01 - Installing a dependency never silently removes ROCm<br>[`deps-guard-refuses-rocm-removal`](#deps-guard-refuses-rocm-removal) | ✅ | ✅ | ✅ | ✅ | n/a | ✅ | ✅ | ✅ |

#### The ROCm Doctor skill's instructions match the CLI they drive

| Scenario | MI350P Linux (release)<br><sub>vllm</sub> | MI300X Linux (release)<br><sub>vllm</sub> | R9700 Linux (release)<br><sub>lemonade</sub> | Strix Halo Ubuntu (release)<br><sub>lemonade</sub> | Strix Halo Windows (release)<br><sub>lemonade</sub> | Strix Halo WSL2 (nightly)<br><sub>lemonade</sub> | Strix Halo WSL2 (release)<br><sub>lemonade</sub> | W7900 Linux (release)<br><sub>lemonade</sub> |
|---|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
| skill-01 - Every remediation the skill documents is one the CLI still offers<br>[`skill-catalog-ids-match-cli`](#skill-catalog-ids-match-cli) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| skill-02 - The skill agrees with the CLI about which remediations the CLI will run itself<br>[`skill-auto-fix-set-matches-cli`](#skill-auto-fix-set-matches-cli) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| skill-03 - The skill agrees with the CLI about which machines each remediation applies to<br>[`skill-os-scope-matches-cli`](#skill-os-scope-matches-cli) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| skill-04 - A diagnosis carries everything the skill tells an agent to read<br>[`skill-diagnosis-matches-what-the-skill-documents`](#skill-diagnosis-matches-what-the-skill-documents) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| skill-05 - Inspecting the machine returns a verdict the skill documents<br>[`skill-examine-verdicts-are-documented`](#skill-examine-verdicts-are-documented) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| skill-06 - The upstream tracker the CLI hands back is one the skill documents<br>[`skill-escalation-target-matches-cli`](#skill-escalation-target-matches-cli) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |

#### TheRock "next" ROCm 10 install layout

| Scenario | MI350P Linux (release)<br><sub>vllm</sub> | MI300X Linux (release)<br><sub>vllm</sub> | R9700 Linux (release)<br><sub>lemonade</sub> | Strix Halo Ubuntu (release)<br><sub>lemonade</sub> | Strix Halo Windows (release)<br><sub>lemonade</sub> | Strix Halo WSL2 (nightly)<br><sub>lemonade</sub> | Strix Halo WSL2 (release)<br><sub>lemonade</sub> | W7900 Linux (release)<br><sub>lemonade</sub> |
|---|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
| therock-next-01 - An unpinned release install stays on the canonical multi-arch source<br>[`therock-next-01-unpinned-release-stays-canonical`](#therock-next-01-unpinned-release-stays-canonical) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| therock-next-02 - A pinned ROCm 10 wheel install resolves the next index with raw device extras<br>[`therock-next-02-wheel-pins-raw-device-extras`](#therock-next-02-wheel-pins-raw-device-extras) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| therock-next-03 - A pinned ROCm 10 wheel install refuses a group family label<br>[`therock-next-03-wheel-group-family-refused`](#therock-next-03-wheel-group-family-refused) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| therock-next-04 - A pinned ROCm 10 tarball install skips the tests sibling<br>[`therock-next-04-tarball-skips-tests-sibling`](#therock-next-04-tarball-skips-tests-sibling) | ✅ | ✅ | ✅ | ✅ | n/a | ✅ | ✅ | ✅ |
| therock-next-05 - A pinned ROCm 10 tarball install refuses a group family label<br>[`therock-next-05-tarball-group-family-refused`](#therock-next-05-tarball-group-family-refused) | ✅ | ✅ | ✅ | ✅ | n/a | ✅ | ✅ | ✅ |
| therock-next-06 - A ROCm 10 source override is ignored without explicit trust<br>[`therock-next-06-base-override-requires-opt-in`](#therock-next-06-base-override-requires-opt-in) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| therock-next-07 - Installing the SDK from the live ROCm 10 preview source auto-detects the exact arch<br>[`therock-next-07-live-install-auto-detects-arch`](#therock-next-07-live-install-auto-detects-arch) | ✅ | ✅ | ✅ | ✅ | ✅ | n/a | n/a | ✅ |
| therock-next-08 - Updating a ROCm 10 wheel runtime resolves past its grouped family<br>[`therock-next-08-update-apply-recovers-exact-arch-from-grouped-family`](#therock-next-08-update-apply-recovers-exact-arch-from-grouped-family) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| therock-next-09 - Installing vLLM against a live ROCm 10 preview runtime reports the discovery pins<br>[`therock-next-09-live-install-reports-vllm-rocm10x-discovery-pins`](#therock-next-09-live-install-reports-vllm-rocm10x-discovery-pins) | ✅ | ✅ | n/a | n/a | n/a | n/a | n/a | n/a |
| therock-next-10 - A pinned ROCm 10 wheel install adds the toolchain when asked<br>[`therock-next-09-wheel-devel-adds-the-toolchain`](#therock-next-09-wheel-devel-adds-the-toolchain) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| therock-next-11 - A ROCm 10 wheel install pinned below the newest build installs only that build<br>[`therock-next-11-older-pin-keeps-one-rocm-build`](#therock-next-11-older-pin-keeps-one-rocm-build) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| therock-next-12 - A ROCm 10 wheel install refuses when the pinned build publishes no torchaudio<br>[`therock-next-12-missing-torchaudio-build-refused`](#therock-next-12-missing-torchaudio-build-refused) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| therock-next-13 - A ROCm 10 wheel install takes the hardware-verified torchaudio over a newer rebuild<br>[`therock-next-13-verified-torchaudio-over-newer-rebuild`](#therock-next-13-verified-torchaudio-over-newer-rebuild) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| therock-next-14 - A real ROCm 10 wheel install notes an unverified torchaudio in its install log<br>[`therock-next-14-real-install-notes-unverified-torchaudio`](#therock-next-14-real-install-notes-unverified-torchaudio) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |

#### Uninstall

| Scenario | MI350P Linux (release)<br><sub>vllm</sub> | MI300X Linux (release)<br><sub>vllm</sub> | R9700 Linux (release)<br><sub>lemonade</sub> | Strix Halo Ubuntu (release)<br><sub>lemonade</sub> | Strix Halo Windows (release)<br><sub>lemonade</sub> | Strix Halo WSL2 (nightly)<br><sub>lemonade</sub> | Strix Halo WSL2 (release)<br><sub>lemonade</sub> | W7900 Linux (release)<br><sub>lemonade</sub> |
|---|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
| uninstall-01 - A linked cache folder written with a trailing slash is unlinked, not emptied<br>[`uninstall-trailing-slash-link-unlinks-only`](#uninstall-trailing-slash-link-unlinks-only) | ✅ | ✅ | ✅ | ✅ | n/a | ✅ | ✅ | ✅ |
| uninstall-02 - A cache folder that is a broken link is listed and really removed<br>[`uninstall-dangling-link-is-removed`](#uninstall-dangling-link-is-removed) | ✅ | ✅ | ✅ | ✅ | n/a | ✅ | ✅ | ✅ |
| uninstall-03 - A cache folder that cannot be checked stops the uninstall before anything is removed<br>[`uninstall-unreadable-root-stops-before-removing`](#uninstall-unreadable-root-stops-before-removing) | ✅ | ✅ | ✅ | ✅ | n/a | ✅ | ✅ | ✅ |

#### Update report

| Scenario | MI350P Linux (release)<br><sub>vllm</sub> | MI300X Linux (release)<br><sub>vllm</sub> | R9700 Linux (release)<br><sub>lemonade</sub> | Strix Halo Ubuntu (release)<br><sub>lemonade</sub> | Strix Halo Windows (release)<br><sub>lemonade</sub> | Strix Halo WSL2 (nightly)<br><sub>lemonade</sub> | Strix Halo WSL2 (release)<br><sub>lemonade</sub> | W7900 Linux (release)<br><sub>lemonade</sub> |
|---|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
| update-01 - The update report distinguishes configured from not-configured feeds<br>[`update-report-distinguishes-feed-status`](#update-report-distinguishes-feed-status) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| update-02 - The machine-readable update check reports an empty runtimes array<br>[`update-json-reports-empty-runtimes`](#update-json-reports-empty-runtimes) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| update-03 - The machine-readable update check accepts a --timeout-secs flag<br>[`update-json-accepts-timeout-flag`](#update-json-accepts-timeout-flag) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| update-04 - Previewing an update with --dry-run does not require --apply<br>[`update-dry-run-reaches-preview-path-without-apply`](#update-dry-run-reaches-preview-path-without-apply) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| update-05 - --runtime or --activate without --apply or --dry-run is refused<br>[`update-runtime-or-activate-without-apply-or-dry-run-is-refused`](#update-runtime-or-activate-without-apply-or-dry-run-is-refused) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| update-06 - --dry-run and --json cannot be combined<br>[`update-dry-run-conflicts-with-json`](#update-dry-run-conflicts-with-json) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| update-07 - The update report compares catalog versions numerically, not as text<br>[`update-report-compares-versions-numerically-not-as-text`](#update-report-compares-versions-numerically-not-as-text) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| update-08 - The update report offers nothing when the catalog has no newer version<br>[`update-report-offers-nothing-when-the-catalog-is-not-newer`](#update-report-offers-nothing-when-the-catalog-is-not-newer) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |

#### Working with GPU machines over a private network

| Scenario | MI350P Linux (release)<br><sub>vllm</sub> | MI300X Linux (release)<br><sub>vllm</sub> | R9700 Linux (release)<br><sub>lemonade</sub> | Strix Halo Ubuntu (release)<br><sub>lemonade</sub> | Strix Halo Windows (release)<br><sub>lemonade</sub> | Strix Halo WSL2 (nightly)<br><sub>lemonade</sub> | Strix Halo WSL2 (release)<br><sub>lemonade</sub> | W7900 Linux (release)<br><sub>lemonade</sub> |
|---|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
| remote-01 - The user sees which machines could host a model<br>[`remote-targets-lists-machines`](#remote-targets-lists-machines) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| remote-02 - The list can be narrowed to machines marked as GPU nodes<br>[`remote-targets-tag-filter`](#remote-targets-tag-filter) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| remote-03 - A machine that is offline is still listed, marked offline<br>[`remote-targets-offline-shown`](#remote-targets-offline-shown) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| remote-04 - Discovery explains itself when the private network is not connected<br>[`remote-targets-not-connected`](#remote-targets-not-connected) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| remote-05 - Serving refuses a machine that is not on the private network<br>[`remote-serve-unknown-machine`](#remote-serve-unknown-machine) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| remote-06 - Serving refuses an offline machine instead of waiting for it<br>[`remote-serve-offline-machine`](#remote-serve-offline-machine) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| remote-07 - The user is told when they have no remote sessions<br>[`remote-status-no-sessions`](#remote-status-no-sessions) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| remote-08 - Stopping a session that does not exist is refused<br>[`remote-stop-unknown-session`](#remote-stop-unknown-session) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| remote-09 - Checking a machine's health never installs anything on it<br>[`remote-doctor-refuses-to-install`](#remote-doctor-refuses-to-install) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| remote-10 - Serving a model on another machine gives back a usable endpoint<br>[`remote-serve-publishes-endpoint`](#remote-serve-publishes-endpoint) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| remote-11 - Status reports the model and the endpoint separately<br>[`remote-status-reports-both-halves`](#remote-status-reports-both-halves) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| remote-12 - An endpoint withdrawn behind the user's back is repairable<br>[`remote-attach-restores-endpoint`](#remote-attach-restores-endpoint) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| remote-13 - Stopping a session leaves nothing running and nothing exposed<br>[`remote-stop-clears-both`](#remote-stop-clears-both) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| remote-14 - Checking a remote machine reports that machine's health<br>[`remote-doctor-reports-remote-health`](#remote-doctor-reports-remote-health) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| remote-15 - Serving again on an already-serving machine is refused with a working stop command<br>[`remote-serve-refuses-reusing-already-serving-session`](#remote-serve-refuses-reusing-already-serving-session) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |


### Needs attention

- **unexpected failure** on `MI350P Linux (release)`: `dash-doctor-report-is-reviewed-before-sending` [engine: vllm]
- **unexpected failure** on `MI350P Linux (release)`: `runtime-torch-alignment-opt-out` [engine: vllm]
- **unexpected failure** on `MI300X Linux (release)`: `dash-doctor-report-is-reviewed-before-sending` [engine: vllm]
- **unexpected failure** on `MI300X Linux (release)`: `runtime-torch-alignment-opt-out` [engine: vllm]
- **unexpected failure** on `R9700 Linux (release)`: `dash-doctor-report-is-reviewed-before-sending` [engine: lemonade]
- **unexpected failure** on `Strix Halo Ubuntu (release)`: `dash-doctor-report-is-reviewed-before-sending` [engine: lemonade]
- **unexpected failure** on `Strix Halo Windows (release)`: `bench-load-real-serve` [engine: lemonade]
- **unexpected failure** on `Strix Halo Windows (release)`: `chat-end-to-end-local-model` [engine: lemonade]
- **unexpected failure** on `Strix Halo Windows (release)`: `chat-tool-definitions-accepted` [engine: lemonade]
- **unexpected failure** on `Strix Halo Windows (release)`: `runtime-lemonade-backend-alignment-reported` [engine: lemonade]
- **unexpected failure** on `Strix Halo Windows (release)`: `serve-hf-checkpoint-inference` [engine: lemonade]
- **unexpected failure** on `Strix Halo Windows (release)`: `serve-large-model-inference` [engine: lemonade]
- **unexpected failure** on `Strix Halo Windows (release)`: `serve-lemonade-inference` [engine: lemonade]
- **unexpected failure** on `W7900 Linux (release)`: `dash-doctor-report-is-reviewed-before-sending` [engine: lemonade]

### Command coverage

**CLI surface coverage: 39/49 commands (79%)** exercised by at least one platform.

_Which `rocm` commands are exercised, with which engine, per platform. ✅ ran and worked here · ❌ ran but did not work here · `n/a` not run on this platform — this row is a specific model/engine invocation and this platform serves a different one, or the command is not applicable to its GPU/OS/engine._

| Command | Engine | MI300X Linux (release) | MI350P Linux (release) | R9700 Linux (release) | Strix Halo Ubuntu (release) | Strix Halo WSL2 (nightly) | Strix Halo WSL2 (release) | Strix Halo Windows (release) | W7900 Linux (release) |
|---|---|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
| `rocm ` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | ✅ |
| `rocm --version` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm --yes install the latest TheRock nightly for this GPU into /home/ubuntu/actions-runner/tmp/rocm-e2e-mbczfF/freeform-therock` | n/a | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm --yes install the latest TheRock nightly for this GPU into /home/ubuntu/actions-runner/tmp/rocm-e2e-yTNtuf/freeform-therock` | n/a | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm --yes install the latest TheRock nightly for this GPU into /tmp/rocm-e2e-0zQGhs/freeform-therock` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` |
| `rocm --yes install the latest TheRock nightly for this GPU into /tmp/rocm-e2e-6BOrlU/freeform-therock` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ |
| `rocm --yes install the latest TheRock nightly for this GPU into /tmp/rocm-e2e-OauvvE/freeform-therock` | n/a | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm --yes install the latest TheRock nightly for this GPU into /tmp/rocm-e2e-QY7lok/freeform-therock` | n/a | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm --yes install the latest TheRock nightly for this GPU into /tmp/rocm-e2e-WKDaq0/freeform-therock` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ |
| `rocm --yes install the latest TheRock nightly for this GPU into /tmp/rocm-e2e-ZjIwOU/freeform-therock` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` |
| `rocm --yes install the latest TheRock nightly for this GPU into /tmp/rocm-e2e-mV9GpQ/freeform-therock` | n/a | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm --yes install the latest TheRock nightly for this GPU into /tmp/rocm-e2e-naK533/freeform-therock` | n/a | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm --yes install the latest TheRock nightly for this GPU into /tmp/rocm-e2e-zpz4MV/freeform-therock` | n/a | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm --yes install the latest TheRock nightly for this GPU into C:\Users\ADMINI~1\AppData\Local\Temp\rocm-e2e-12xlCw\freeform-therock` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` |
| `rocm --yes install the latest TheRock nightly for this GPU into C:\Users\ADMINI~1\AppData\Local\Temp\rocm-e2e-nVvftC\freeform-therock` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` |
| `rocm -V` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm automations` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm automations disable therock-update` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm automations enable e2e-no-such-watcher --mode observe` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm automations enable therock-update --mode observe` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm automations enable therock-update --mode propose` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm bench load --endpoint http://127.0.0.1:11435/v1 --model Qwen/Qwen3.5-0.8B --concurrency 1 --isl 8 --osl 4 --requests 2` | n/a | ✅ | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:11435/v1 --model Qwen3-0.6B-GGUF --concurrency 1 --isl 8 --osl 4 --requests 2` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:32787/v1 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2 --out /tmp/rocm-e2e-qDMNZp/bench-results.csv` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ |
| `rocm bench load --endpoint http://127.0.0.1:32819/v1 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2 --out /tmp/rocm-e2e-CYxSDk/bench-results.csv` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:32867/v1 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2` | n/a | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:32899/v1 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2` | n/a | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:33015/v1 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2` | n/a | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:33145/v1 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2` | n/a | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:34173/v1 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2 --out /tmp/rocm-e2e-66S5tx/bench-results.csv` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:34209/v1 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2 --out /home/ubuntu/actions-runner/tmp/rocm-e2e-KVViwi/bench-results.csv` | n/a | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:35129/v1 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2` | n/a | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:35171/v1 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2 --out /tmp/rocm-e2e-2609J6/bench-results.csv` | n/a | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:35259/v1 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:35349/v1 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2 --out /tmp/rocm-e2e-dnCl8R/bench-results.csv` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ |
| `rocm bench load --endpoint http://127.0.0.1:35561/v1 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2` | n/a | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:36351/v1 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2` | n/a | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:36401 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2` | n/a | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:36409/v1 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2` | n/a | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:37293/v1 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2 --out /tmp/rocm-e2e-cGgyCg/bench-results.csv` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:37333/v1 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ |
| `rocm bench load --endpoint http://127.0.0.1:37481/v1 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2 --out /home/ubuntu/actions-runner/tmp/rocm-e2e-6SfAuB/bench-results.csv` | n/a | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:37525/v1 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2` | n/a | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:37703 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:38113/v1 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2 --out /tmp/rocm-e2e-8hEwK1/bench-results.csv` | n/a | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:38457 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2` | n/a | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:38511/v1 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2 --out /tmp/rocm-e2e-lhG5te/bench-results.csv` | n/a | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:38715/v1 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2 --out /tmp/rocm-e2e-e7b5XE/bench-results.csv` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:38721/v1 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ |
| `rocm bench load --endpoint http://127.0.0.1:39019/v1 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2` | n/a | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:39375/v1 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2 --out /tmp/rocm-e2e-32krFy/bench-results.csv` | n/a | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:39385/v1 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2 --out /tmp/rocm-e2e-oSaAPx/bench-results.csv` | n/a | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:39489/v1 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2 --out /tmp/rocm-e2e-k4no1V/bench-results.csv` | n/a | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:39507/v1 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2 --out /tmp/rocm-e2e-GCOyIX/bench-results.csv` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ |
| `rocm bench load --endpoint http://127.0.0.1:39559 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:39825/v1 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:39893/v1 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2 --out /tmp/rocm-e2e-23uqJn/bench-results.csv` | n/a | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:40087/v1 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2 --out /home/ubuntu/actions-runner/tmp/rocm-e2e-QQDdU7/bench-results.csv` | n/a | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:41125 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2` | n/a | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:41777 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2` | n/a | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:41933 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ |
| `rocm bench load --endpoint http://127.0.0.1:42021/v1 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2 --out /tmp/rocm-e2e-cyCuPa/bench-results.csv` | n/a | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:42543 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2` | n/a | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:42865/v1 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2 --out /tmp/rocm-e2e-hePbRT/bench-results.csv` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ |
| `rocm bench load --endpoint http://127.0.0.1:43281/v1 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2` | n/a | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:43633/v1 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2` | n/a | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:43959/v1 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:44131/v1 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:44765/v1 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2 --out /home/ubuntu/actions-runner/tmp/rocm-e2e-gAJ6fP/bench-results.csv` | n/a | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:45063/v1 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2` | n/a | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:45275/v1 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2 --out /tmp/rocm-e2e-FyCvpM/bench-results.csv` | n/a | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:45495 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ |
| `rocm bench load --endpoint http://127.0.0.1:46205 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2` | n/a | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:46213 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2` | n/a | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:46343/v1 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2 --out /tmp/rocm-e2e-YtbS9c/bench-results.csv` | n/a | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:46455/v1 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ |
| `rocm bench load --endpoint http://127.0.0.1:46509/v1 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2` | n/a | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:46695/v1 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ |
| `rocm bench load --endpoint http://127.0.0.1:58523/v1 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:58526 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:58529/v1 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:58532/v1 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2 --out C:\Users\ADMINI~1\AppData\Local\Temp\rocm-e2e-DcnOnP\bench-results.csv` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:58535/v1 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2 --out C:\Users\ADMINI~1\AppData\Local\Temp\rocm-e2e-WmlKSa\bench-results.csv` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:61117/v1 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:61120 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:61123/v1 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:61126/v1 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2 --out C:\Users\ADMINI~1\AppData\Local\Temp\rocm-e2e-e2HZRx\bench-results.csv` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:61129/v1 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2 --out C:\Users\ADMINI~1\AppData\Local\Temp\rocm-e2e-MugPjG\bench-results.csv` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` |
| `rocm bootstrap setup` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm chat` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | ✅ |
| `rocm chat --chat-mock` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | ✅ |
| `rocm chat --provider local --model TestModel/E2E-1B` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm chat --provider local --model TestModel/E2E-1B --prompt Hello` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm comfyui install` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm comfyui install --runtime-id e2e-comfyui-runtime` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm comfyui install --runtime-id e2e-comfyui-runtime --reinstall` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm comfyui install --runtime-id e2e-comfyui-runtime --reinstall --dry-run` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm comfyui start --no-open-browser --port 1` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm comfyui status` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm comfyui stop` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | ✅ |
| `rocm config clear-default-engine` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm config clear-default-runtime` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm config disable-provider openai` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm config enable-provider local` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm config enable-provider openai` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm config set-default-engine vllm` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm config set-default-runtime therock-release:gfx942` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm config set-engine vllm` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm config set-engine vllm --runtime-id therock-release:gfx942` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm config set-permissions ask` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm config set-provider-key openai` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | ✅ |
| `rocm config set-telemetry off` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm dash` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | ✅ |
| `rocm dash --demo` | n/a | ❌ | ❌ | ❌ | ❌ | ✅ | ✅ | `n/a` | ❌ |
| `rocm dash --replay /home/ubuntu/actions-runner/tmp/rocm-cli-e2e-no-such-recording-eai-8366-1099404.ndjson` | n/a | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm dash --replay /home/ubuntu/actions-runner/tmp/rocm-cli-e2e-no-such-recording-eai-8366-1113397.ndjson` | n/a | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm dash --replay /tmp/rocm-cli-e2e-no-such-recording-eai-8366-1826.ndjson` | n/a | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm dash --replay /tmp/rocm-cli-e2e-no-such-recording-eai-8366-2714.ndjson` | n/a | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm dash --replay /tmp/rocm-cli-e2e-no-such-recording-eai-8366-27317.ndjson` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` |
| `rocm dash --replay /tmp/rocm-cli-e2e-no-such-recording-eai-8366-27397.ndjson` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` |
| `rocm dash --replay /tmp/rocm-cli-e2e-no-such-recording-eai-8366-3102.ndjson` | n/a | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm dash --replay /tmp/rocm-cli-e2e-no-such-recording-eai-8366-3513745.ndjson` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ |
| `rocm dash --replay /tmp/rocm-cli-e2e-no-such-recording-eai-8366-3570499.ndjson` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ |
| `rocm dash --replay /tmp/rocm-cli-e2e-no-such-recording-eai-8366-3585910.ndjson` | n/a | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm dash --replay /tmp/rocm-cli-e2e-no-such-recording-eai-8366-3624496.ndjson` | n/a | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --distro rocm-cli-e2e-no-such-distro` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm diagnose --json` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` |
| `rocm diagnose --model e2e-fixtures/not-a-curated-model --json` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm diagnose --model e2e-fixtures/ram-degraded --json` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm diagnose --model glm5` | n/a | ✅ | ✅ | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | ✅ |
| `rocm diagnose --model glm5 --json` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm diagnose --model qwen-smoke --distro` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm diagnose --model qwen-smoke --json` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm diagnose --report` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm diagnose --report --json` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm diagnose --report --send` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | ✅ |
| `rocm diagnose --send` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm diagnose --symptom Downloading shards:  10%Evllm serve starting upEDownloading shards:  90%Ellama.cpp: torch.OutOfMemoryError: CUDA out of memory. Tried to allocate 7.21 GiB.E --json` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | ✅ |
| `rocm diagnose --symptom HSA_STATUS_ERROR_INVALID_ISA` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm diagnose --symptom HSA_STATUS_ERROR_INVALID_ISA --json` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm diagnose --symptom the office printer keeps jamming on page three --json` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm diagnose --symptom vllm engine fails to start: OSError: libtorch_cuda.so: cannot open shared object file --json` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | ✅ |
| `rocm diagnose --symptom vllm: torch.OutOfMemoryError: HIP out of memory. Tried to allocate 7.21 GiB. --json` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | ✅ |
| `rocm diagnose --symptom xyzzy totally unrelated gibberish --json` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm diagnose --top 20` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | ✅ |
| `rocm engines install lemonade --reinstall` | n/a | ✅ | ✅ | ✅ | ✅ | `n/a` | `n/a` | ❌ | ✅ |
| `rocm engines install vllm --reinstall --yes` | n/a | ✅ | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm engines install vllm --runtime-id therock-release-gfx94X-dcgpu-e2e-guard --yes` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | ✅ |
| `rocm engines list` | n/a | ❌ | ❌ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm engines shell vllm --env-id e2e-shell --shell /bin/bash` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | ✅ |
| `rocm examine` | n/a | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| `rocm examine --framework skip --json` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm examine --json` | n/a | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ | ✅ | ✅ |
| `rocm fix` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm fix #1` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm fix --json` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm fix fix-1-arch --dry-run` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm fix fix-1-arch --json` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm fix fix-13-hip-sdk-missing` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | ✅ |
| `rocm fix fix-16-vllm-oom` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | ✅ |
| `rocm fix fix-17-torch-dlpack` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | ✅ |
| `rocm fix fix-17-torch-dlpack --dry-run` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm fix fix-18-comgr-conflict` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | ✅ |
| `rocm fix fix-4-render-group --dry-run` | n/a | ✅ | ✅ | ✅ | ✅ | `n/a` | `n/a` | `n/a` | ✅ |
| `rocm fix fix-4-render-group --yes` | n/a | ✅ | ✅ | ✅ | ✅ | `n/a` | `n/a` | `n/a` | ✅ |
| `rocm fix fix-5-amdgpu-load` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` |
| `rocm fix fix-6-path --yes` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` |
| `rocm fix fix-9-igpu-dgpu` | n/a | ✅ | ✅ | ✅ | ✅ | `n/a` | `n/a` | ✅ | ✅ |
| `rocm fix fix-9-igpu-dgpu --device-index 1` | n/a | ✅ | ✅ | ✅ | ✅ | `n/a` | `n/a` | `n/a` | ✅ |
| `rocm fix fix-does-not-exist` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm fix fix-wsl-6-host-driver-too-old` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | ✅ | `n/a` | `n/a` |
| `rocm fix info-20-gpu-no-rocm-support --yes` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | ✅ |
| `rocm help` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm install driver` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | ✅ | ✅ | `n/a` |
| `rocm install driver --dry-run` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | ✅ |
| `rocm install driver --yes` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` |
| `rocm install sdk` | n/a | ✅ | ✅ | ✅ | ✅ | `n/a` | `n/a` | ✅ | ✅ |
| `rocm install sdk --channel nightly --family gfx120X-all --dry-run` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm install sdk --channel release --dry-run` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm install sdk --channel release --format tarball --family gfx1200 --version 10.0.0 --dry-run` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | ✅ |
| `rocm install sdk --channel release --format tarball --family gfx120X-all --version 10.0.0 --dry-run` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | ✅ |
| `rocm install sdk --channel release --format tarball --family gfx120X-all --yes` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | ✅ |
| `rocm install sdk --channel release --format wheel --family gfx1200 --dry-run` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm install sdk --channel release --format wheel --family gfx1200 --version 10.0.0` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm install sdk --channel release --format wheel --family gfx1200 --version 10.0.0 --devel --dry-run` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm install sdk --channel release --format wheel --family gfx1200 --version 10.0.0 --dry-run` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm install sdk --channel release --format wheel --family gfx1200 --version 10.1.0 --dry-run` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm install sdk --channel release --format wheel --family gfx120X-all --version 10.0.0 --dry-run` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm install sdk --channel release --format wheel --version 10.1.0` | n/a | ✅ | ✅ | ✅ | ✅ | `n/a` | `n/a` | ✅ | ✅ |
| `rocm install sdk --family gfx110X-all --dry-run` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm install sdk --family gfx90c --dry-run` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm install sdk --format tarball --family gfx110X-all` | n/a | ✅ | ✅ | ✅ | ✅ | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm install sdk --format tarball --family gfx120X-all` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ |
| `rocm install sdk --help` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm install sdk --yes` | n/a | ❌ | ❌ | ✅ | ✅ | `n/a` | `n/a` | ✅ | ✅ |
| `rocm logs --search E2ENEEDLE` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm logs --search e2e-no-such-term` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm logs --service some-service --search E2ENEEDLE` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm model` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm remote serve gpu-box some-model` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm remote serve not-a-machine some-model` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm remote status` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm remote stop no-such-session` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm remote targets` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm remote targets --tag gpu` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm runtimes activate RELEASE-TARBALL-GFX942` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | ✅ |
| `rocm runtimes activate Release-Tarball-Gfx942` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | ✅ |
| `rocm runtimes activate release-tarball-gfx1100` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm runtimes activate release-tarball-gfx1100 --restart-services --yes` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm runtimes activate release-tarball-gfx942` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm runtimes activate release-tarball-gfx942 --restart-services` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm runtimes activate release-tarball-gfx942 --yes` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm runtimes activate release-wheel-multi-arch-7-14-1-0b5cf9d493993efb` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ❌ |
| `rocm runtimes activate release-wheel-multi-arch-7-14-1-7219e4967df5fe32` | n/a | ❌ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm runtimes activate release-wheel-multi-arch-7-14-1-7219e4967df5fe32 --restart-services --yes` | n/a | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm runtimes activate release-wheel-multi-arch-7-14-1-b6d97739ec8402ce` | n/a | `n/a` | `n/a` | ❌ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm runtimes activate release-wheel-multi-arch-7-14-1-c5b320fc0dfcf233` | n/a | `n/a` | ❌ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm runtimes activate release-wheel-multi-arch-7-14-1-c5b320fc0dfcf233 --restart-services --yes` | n/a | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm runtimes activate release-wheel-multi-arch-7-14-1-f1ec7c6b4e815e9f` | n/a | `n/a` | `n/a` | `n/a` | ❌ | `n/a` | `n/a` | ❌ | `n/a` |
| `rocm runtimes adopt --python /usr/bin/python3 --root /opt/rocm` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | ✅ |
| `rocm runtimes import /home/ubuntu/actions-runner/tmp/rocm-e2e-HFyGCq/import-manifest.json` | n/a | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm runtimes import /home/ubuntu/actions-runner/tmp/rocm-e2e-HFyGCq/import-manifest.json --replace` | n/a | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm runtimes import /home/ubuntu/actions-runner/tmp/rocm-e2e-sAMG4q/import-manifest.json` | n/a | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm runtimes import /home/ubuntu/actions-runner/tmp/rocm-e2e-sAMG4q/import-manifest.json --replace` | n/a | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm runtimes import /tmp/rocm-e2e-BqnAsz/import-manifest.json` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ |
| `rocm runtimes import /tmp/rocm-e2e-BqnAsz/import-manifest.json --replace` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ |
| `rocm runtimes import /tmp/rocm-e2e-EOTC1l/import-manifest.json` | n/a | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm runtimes import /tmp/rocm-e2e-EOTC1l/import-manifest.json --replace` | n/a | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm runtimes import /tmp/rocm-e2e-Gft3pZ/import-manifest.json` | n/a | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm runtimes import /tmp/rocm-e2e-Gft3pZ/import-manifest.json --replace` | n/a | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm runtimes import /tmp/rocm-e2e-TdfP9X/import-manifest.json` | n/a | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm runtimes import /tmp/rocm-e2e-TdfP9X/import-manifest.json --replace` | n/a | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm runtimes import /tmp/rocm-e2e-b7Stnd/import-manifest.json` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ |
| `rocm runtimes import /tmp/rocm-e2e-b7Stnd/import-manifest.json --replace` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ |
| `rocm runtimes import /tmp/rocm-e2e-dPfQbS/import-manifest.json` | n/a | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm runtimes import /tmp/rocm-e2e-dPfQbS/import-manifest.json --replace` | n/a | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm runtimes import /tmp/rocm-e2e-kMgmrP/import-manifest.json` | n/a | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm runtimes import /tmp/rocm-e2e-kMgmrP/import-manifest.json --replace` | n/a | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm runtimes import /tmp/rocm-e2e-r3O5mm/import-manifest.json` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` |
| `rocm runtimes import /tmp/rocm-e2e-r3O5mm/import-manifest.json --replace` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` |
| `rocm runtimes import /tmp/rocm-e2e-uaoSRP/import-manifest.json` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` |
| `rocm runtimes import /tmp/rocm-e2e-uaoSRP/import-manifest.json --replace` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` |
| `rocm runtimes import C:\Users\ADMINI~1\AppData\Local\Temp\rocm-e2e-fxgYRP\import-manifest.json` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` |
| `rocm runtimes import C:\Users\ADMINI~1\AppData\Local\Temp\rocm-e2e-fxgYRP\import-manifest.json --replace` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` |
| `rocm runtimes import C:\Users\ADMINI~1\AppData\Local\Temp\rocm-e2e-g3N0yG\import-manifest.json` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` |
| `rocm runtimes import C:\Users\ADMINI~1\AppData\Local\Temp\rocm-e2e-g3N0yG\import-manifest.json --replace` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` |
| `rocm runtimes list` | n/a | ❌ | ❌ | ❌ | ❌ | ✅ | ✅ | ❌ | ❌ |
| `rocm runtimes rollback` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm runtimes rollback --help` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm runtimes rollback --restart-services` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm runtimes rollback --yes` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm runtimes uninstall release-tarball-gfx942` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm runtimes uninstall release-tarball-gfx942 --dry-run` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm runtimes uninstall release-tarball-gfx942 --yes` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm serve Qwen/Qwen2.5-0.5B-Instruct --engine vllm --gpu 0 --managed` | vllm | ✅ | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm serve Qwen/Qwen2.5-0.5B-Instruct --managed` | vllm (default) | ✅ | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm serve Qwen/Qwen3.5-0.8B --engine vllm` | vllm | ✅ | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm serve Qwen/Qwen3.5-0.8B --engine vllm --gpu 1` | vllm | ✅ | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm serve Qwen/Qwen3.5-0.8B --engine vllm --gpu 99` | vllm | ✅ | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm serve Qwen/Qwen3.5-0.8B --engine vllm --managed` | vllm | ❌ | ❌ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm serve Qwen/Qwen3.6-27B --engine vllm --managed` | vllm | ✅ | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm serve Qwen3-0.6B-GGUF --engine lemonade` | lemonade | `n/a` | `n/a` | ✅ | ✅ | ✅ | ✅ | `n/a` | ✅ |
| `rocm serve Qwen3-0.6B-GGUF --engine lemonade --gpu 1` | lemonade | `n/a` | `n/a` | ✅ | ✅ | `n/a` | `n/a` | `n/a` | ✅ |
| `rocm serve Qwen3-0.6B-GGUF --engine lemonade --gpu 99` | lemonade | `n/a` | `n/a` | ✅ | ✅ | `n/a` | `n/a` | `n/a` | ✅ |
| `rocm serve Qwen3-0.6B-GGUF --engine lemonade --managed` | lemonade | ❌ | ❌ | ❌ | ❌ | ✅ | ✅ | ❌ | ❌ |
| `rocm serve Qwen3-0.6B-GGUF --engine lemonade --managed --require-api-key` | lemonade | ✅ | ✅ | ✅ | ✅ | `n/a` | `n/a` | `n/a` | ✅ |
| `rocm serve qwen2.5 --engine lemonade` | lemonade | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| `rocm serve qwen2.5 --engine vllm` | vllm | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| `rocm serve sampling-check-model --temperature -1` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm serve some-model --host 0.0.0.0` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm serve some-model --runtime-id therock-release:gfx942 --env-id some-env` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm serve unsloth/Qwen3-0.6B-GGUF:Q4_0 --engine lemonade --managed` | lemonade | ✅ | ✅ | ✅ | ✅ | `n/a` | `n/a` | ❌ | ✅ |
| `rocm serve unsloth/Qwen3.6-35B-A3B-GGUF:UD-Q4_K_XL --engine lemonade --managed` | lemonade | `n/a` | `n/a` | ✅ | ✅ | `n/a` | `n/a` | ❌ | ✅ |
| `rocm services list` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm services list --all` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm services list --json` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | ✅ |
| `rocm services prune --any-age --yes` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm services prune --older-than-hours 0 --dry-run` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm services prune --older-than-hours 0 --yes` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm services prune --yes` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm services remove vllm-e2e-cleanup --yes` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm services stop e2e-mock --yes` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | ✅ |
| `rocm services stop lemonade-e2e-reuse --yes` | n/a | ✅ | ✅ | ✅ | ✅ | `n/a` | `n/a` | `n/a` | ✅ |
| `rocm services stop vllm-e2e-stop --yes` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm storage report` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm uninstall --yes --keep-binaries --keep-config --keep-data` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | ✅ |
| `rocm uninstall --yes --keep-binaries --keep-data` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | ✅ |
| `rocm update` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm update --apply --dry-run --runtime release-wheel-next-v1-gfx120x-all-9-0-0` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm update --dry-run` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm update --dry-run --json` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm update --json` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm update --json --timeout-secs 5` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm update --runtime some-runtime` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm version` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm what is the comfyui status` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |

<details><summary>Uncovered commands (10)</summary>

- `rocm remote doctor`
- `rocm remote attach`
- `rocm setup status`
- `rocm setup reset`
- `rocm comfyui logs`
- `rocm comfyui models-path`
- `rocm services logs`
- `rocm services restart`
- `rocm automations list`
- `rocm config show`

</details>

### Scenario reference

#### Artifact prefetch cleanup

##### artifact-prefetch-failed-marker-leaves-no-temp

_artifact-prefetch-01 - A failed artifact cache write leaves no temporary marker_

- Given a signed direct-download artifact fixture
- And its cache marker destination is occupied by a directory
- When the user approves the artifact prefetch
- Then the artifact download completes before marker publication fails
- And no temporary cache marker is left behind
- And the occupied cache marker destination remains unchanged

#### Automation watchers

##### automations-enable-confirms-mode

_automations-01 - Enabling a watcher confirms its mode_

- Given a fresh CLI configuration
- When the user enables an automation watcher in observe mode
- Then the CLI confirms the watcher is enabled in observe mode
- When the user re-enables the same watcher in propose mode
- Then the CLI confirms the watcher is enabled in propose mode

##### automations-disable-confirmed

_automations-02 - Disabling a watcher is confirmed_

- Given an enabled automation watcher
- When the user disables the watcher
- Then the CLI confirms the watcher is disabled

##### automations-enable-unknown-refused

_automations-03 - Enabling an unknown watcher is refused_

- Given a fresh CLI configuration
- When the user tries to enable a watcher that does not exist
- Then the CLI refuses and names it as unknown

##### automations-autostart-defers-during-spawn-window

_automations-04 - Enabling during an in-flight daemon spawn starts no second daemon_

- Given a daemon spawn is already in flight
- When the user enables an automation watcher in observe mode
- Then the CLI does not start a second background daemon

##### automations-proposal-size-uses-binary-units

_automations-05 - A pending artifact-download proposal shows its approved cap in binary units_

- Given a pending artifact-download proposal approved for a size just under 1 MiB
- When the user lists automations
- Then the CLI reports the approved size in binary units

#### Benchmarking a served endpoint

##### bench-load-reports-throughput

_bench-01 - Benchmarking a running server reports measured throughput_

- Given a model is being served
- When the user benchmarks the served endpoint
- Then the benchmark reports measured throughput
- And the benchmark requests reached the versioned chat route

##### bench-load-accepts-plain-address

_bench-02 - A plain host address is accepted and still reaches the server_

- Given a model is being served
- When the user benchmarks the server using its plain host address
- Then the benchmark reports measured throughput
- And the benchmark requests reached the versioned chat route

##### bench-load-surfaces-failures

_bench-03 - A benchmark whose every request is rejected fails loudly_

- Given an endpoint that rejects every request
- When the user benchmarks the served endpoint
- Then the benchmark reports that the requests failed
- And the benchmark does not report a successful run

##### bench-load-records-engine-and-tpot

_bench-04 - The recorded CSV row carries the engine and per-output-token latency_

- Given a model is being served with a metrics endpoint
- When the user benchmarks the served endpoint recording results to a file
- Then the recorded benchmark row is labelled the vLLM engine with a per-output-token latency

##### bench-load-warns-on-engine-split

_bench-05 - Appending over results that predate the engine column warns about the split_

- Given a model is being served with a metrics endpoint
- And earlier results for the same cell were recorded without an engine
- When the user benchmarks the served endpoint recording results to a file
- Then the benchmark warns that the earlier rows group separately

##### bench-load-real-serve

_bench-06 - Benchmarking a really served model reports throughput_

- Given a managed runtime is active
- And a model is being served on GPU
- When the user benchmarks the served endpoint
- Then the benchmark reports measured throughput

#### Chat and endpoint detection

##### chat-served-model-discoverable

_chat-01 - A served model is discoverable through the services list_

- Given a model is being served
- And the model is registered with the CLI
- When the user checks for running services
- Then the served model is listed

##### chat-privacy-notice-accurate

_chat-02 - The privacy notice is shown before using a local endpoint_

- Given a model is being served locally
- And the model is registered with the CLI
- When the user opens interactive chat
- Then the local endpoint is shown for confirmation
- And the privacy notice is shown before any message is sent
- When the user quits interactive chat
- Then interactive chat exits successfully

##### chat-managed-model-interactive

_chat-03 - Interactive chat uses a running managed model_

- Given a running managed model is available locally
- When the user opens interactive chat
- Then the local endpoint is shown for confirmation
- When the user accepts the local endpoint
- And the user sends a message to the managed model
- Then the managed model's response is displayed
- And the mock received the typed prompt
- When the user quits interactive chat
- Then interactive chat exits successfully

##### chat-assistant-is-told-which-machine-it-is-on

_chat-04 - The assistant is told what machine it is running on_

- Given a running managed model is available locally
- When the user opens interactive chat
- Then the local endpoint is shown for confirmation
- When the user accepts the local endpoint
- And the user sends a message to the managed model
- Then the assistant is told which operating system this machine runs
- And the assistant is told which GPU this machine has
- When the user quits interactive chat
- Then interactive chat exits successfully

##### chat-endpoint-shown-in-services

_chat-05 - A served model's endpoint is shown in the services list_

- Given a model is being served
- And the model is registered with the CLI
- When the user lists running services
- Then the served model endpoint is listed

##### chat-tool-definitions-accepted

_chat-06 - Chat requests that include tool definitions are accepted_

- Given a managed runtime is active
- And a model is served in the background
- When a chat request with tool definitions is sent
- Then the chat response is successful

##### chat-end-to-end-local-model

_chat-07 - End-to-end chat through a locally served model_

- Given a managed runtime is active
- And a model is served in the background
- And the served model has been detected
- When the user sends a chat message
- Then the chat response is successful
- And the response contains a model-generated reply

##### chat-cli-oneshot-prompt

_chat-08 - The chat CLI answers a one-shot prompt against a local server_

- Given a model is being served
- And the model is registered with the CLI
- When the user sends a one-shot chat prompt through the CLI
- Then the CLI prints the assistant's reply

##### chat-cli-stdin-prompt

_chat-09 - The chat CLI reads a one-shot prompt from stdin_

- Given a model is being served
- And the model is registered with the CLI
- When the user pipes a one-shot chat prompt through the CLI
- Then the CLI prints the assistant's reply
- And the model receives the piped prompt with its whitespace intact

#### ComfyUI install reports progress and makes failures actionable

##### comfyui-uv-install-failure-names-log

_comfyui-01 - A failed dependency install names the log it wrote_

- Given a ready ROCm runtime with a ComfyUI checkout pending dependencies
- And the ComfyUI dependency install with uv fails
- When the user installs ComfyUI
- Then the CLI fails and names the install log it wrote

##### comfyui-uv-install-progress-streamed

_comfyui-02 - A dependency install streams progress output_

- Given a ready ROCm runtime with a ComfyUI checkout pending dependencies
- And the ComfyUI dependency install with uv prints progress and succeeds
- When the user installs ComfyUI
- Then the CLI succeeds and shows the install progress
- And the install output's folder: line names the ComfyUI source checkout
- When the user checks ComfyUI status
- Then status names the same ComfyUI source folder as the install

##### comfyui-ambiguous-runtime-actionable

_comfyui-03 - ComfyUI install refuses an ambiguous runtime choice and names every remediation_

- Given two ready ROCm runtimes and no active default
- When the user installs ComfyUI without choosing a runtime
- Then ComfyUI install is refused as ambiguous
- And the refusal offers the /runtimes picker
- And the refusal names the --runtime-id flag
- And the refusal names rocm runtimes activate
- And the refusal lists both runtime keys

##### comfyui-source-download-shows-live-progress

_comfyui-04 - The source-archive download spinner renders progress and clears on completion_

- Given a paced ComfyUI source archive fixture
- When the user installs ComfyUI under a real terminal
- Then the terminal shows an intermediate ComfyUI download progress frame
- And the ComfyUI install exits cleanly
- And the final terminal screen shows no ComfyUI download spinner line

##### comfyui-reinstall-keeps-user-data

_comfyui-05 - Reinstalling ComfyUI replaces its code and keeps the user's own files_

- Given a ComfyUI install holding the user's models, workflows, images and custom nodes
- And a newer ComfyUI release is available to download
- And rocm-cli's saved record of the ComfyUI it started cannot be read
- When the user reinstalls ComfyUI
- Then the reinstall reports the user's folders as kept and they still hold the user's files
- And ComfyUI's code is the newer release
- And the reinstall lists the code it replaced
- And the reinstall says it could not tell whether ComfyUI was running

##### comfyui-reinstall-failed-download-changes-nothing

_comfyui-06 - A ComfyUI reinstall whose download fails leaves the existing install untouched_

- Given a ComfyUI install holding the user's models, workflows, images and custom nodes
- And the ComfyUI release download fails
- When the user reinstalls ComfyUI
- Then the reinstall fails
- And the existing ComfyUI code and the user's files are untouched

##### comfyui-reinstall-dry-run-names-kept-folders

_comfyui-07 - A ComfyUI reinstall dry run says what it replaces and keeps_

- Given a ComfyUI install holding the user's models, workflows, images and custom nodes
- When the user previews reinstalling ComfyUI
- Then the preview says the ComfyUI code is replaced and names the kept folders
- And the preview's install command includes --reinstall
- And the existing ComfyUI code and the user's files are untouched

##### comfyui-reinstall-refused-while-running

_comfyui-08 - A ComfyUI reinstall waits until the running ComfyUI is stopped_

- Given a ComfyUI install holding the user's models, workflows, images and custom nodes
- And a newer ComfyUI release is available to download
- And the ComfyUI that rocm-cli started is running from that install and answering on its port
- When the user previews reinstalling ComfyUI
- Then the preview says the reinstall is refused until ComfyUI is stopped
- And the existing ComfyUI code and the user's files are untouched
- When the user reinstalls ComfyUI
- Then the reinstall is refused and names rocm comfyui stop
- And the reinstall was refused before it downloaded anything
- And the existing ComfyUI code and the user's files are untouched
- When the user stops ComfyUI
- And the user reinstalls ComfyUI
- Then the reinstall reports the user's folders as kept and they still hold the user's files
- And ComfyUI's code is the newer release
- Given a ComfyUI started by rocm-cli is still loading from that install
- When the user asks in plain words for ComfyUI's status
- Then the answer says ComfyUI is installed and starting and does not advise starting it

##### comfyui-interrupted-reinstall-blocks-start

_comfyui-09 - ComfyUI will not start a half-replaced install until the reinstall is finished_

- Given a ComfyUI install holding the user's models, workflows, images and custom nodes
- And a newer ComfyUI release is available to download
- When the user reinstalls ComfyUI
- Then the reinstall reports the user's folders as kept and they still hold the user's files
- Given the reinstall was cut short while replacing ComfyUI's code
- When the user starts ComfyUI
- Then start refuses and names the command that finishes the reinstall
- And ComfyUI status reports the interrupted reinstall
- And the plain-words status answer names that command instead of start
- When the user runs the command start named
- Then ComfyUI status no longer reports an interrupted reinstall
- And the plain-words status answer no longer reports an interrupted reinstall
- And ComfyUI's code is the newer release
- And the user's own files are untouched

##### comfyui-reinstall-sets-aside-colliding-entry

_comfyui-10 - Reinstalling ComfyUI renames a folder of the user's that the new release also ships_

- Given a ComfyUI install holding the user's models, workflows, images and custom nodes
- And the user keeps an app folder there that the installed ComfyUI release did not ship
- And a newer ComfyUI release that ships an app folder is available to download
- When the user reinstalls ComfyUI
- Then the reinstall reports the user's folders as kept and they still hold the user's files
- And the reinstall reports the user's app folder as set aside and it still holds the user's files
- And ComfyUI's code is the newer release

##### comfyui-reinstall-failing-after-swap-names-the-finish

_comfyui-11 - A ComfyUI reinstall that fails after replacing the code says what it replaced and how to finish_

- Given a ComfyUI install holding the user's models, workflows, images and custom nodes
- And a newer ComfyUI release is available to download
- And the runtime's AMD GPU check fails
- When the user reinstalls ComfyUI
- Then the reinstall fails and names what it replaced and the command that finishes the install
- And ComfyUI's code is the newer release
- And the user's own files are untouched
- Given the runtime's AMD GPU check passes again
- When the user runs the command the reinstall named
- Then ComfyUI is installed and its AMD GPU check is ready
- And the user's own files are untouched

##### comfyui-reinstall-rechecks-running-before-swap

_comfyui-12 - A ComfyUI started while a reinstall downloads stops the reinstall before it replaces any code_

- Given a ComfyUI install holding the user's models, workflows, images and custom nodes
- And a newer ComfyUI release is available, and ComfyUI is started from that install while it downloads
- When the user reinstalls ComfyUI
- Then the reinstall is refused and names rocm comfyui stop
- And the newer release had downloaded before the reinstall was refused
- And the existing ComfyUI code and the user's files are untouched
- When the user stops ComfyUI
- And the user reinstalls ComfyUI
- Then the reinstall reports the user's folders as kept and they still hold the user's files
- And ComfyUI's code is the newer release

##### comfyui-reinstall-rejects-download-without-main-py

_comfyui-13 - A ComfyUI reinstall whose download is not a ComfyUI release leaves the install untouched_

- Given a ComfyUI install holding the user's models, workflows, images and custom nodes
- And the newer ComfyUI release offered for download has no main.py
- When the user reinstalls ComfyUI
- Then the reinstall fails saying the download is not a ComfyUI release, and does not keep it
- And the existing ComfyUI code and the user's files are untouched

#### Configuration mutations

##### config-default-engine-set-and-cleared

_config-01 - Setting and clearing the default engine is confirmed_

- Given a fresh CLI configuration
- When the user sets the default engine
- Then the CLI confirms the default engine was set
- When the user clears the default engine
- Then the CLI confirms the default engine was cleared

##### config-default-runtime-set-and-cleared

_config-02 - Setting and clearing the default runtime is confirmed_

- Given a fresh CLI configuration
- When the user sets the default runtime
- Then the CLI confirms the default runtime was set
- When the user clears the default runtime
- Then the CLI confirms the default runtime was cleared

##### config-telemetry-mode-confirmed

_config-03 - Choosing a telemetry mode is confirmed with its policy_

- Given a fresh CLI configuration
- When the user turns telemetry off
- Then the CLI confirms the telemetry mode and states the policy

##### config-permissions-mode-confirmed

_config-04 - Choosing a permissions mode is confirmed_

- Given a fresh CLI configuration
- When the user selects a permissions mode
- Then the CLI confirms the permissions mode

##### config-set-engine-requires-target

_config-05 - Configuring an engine requires a target_

- Given a fresh CLI configuration
- When the user configures an engine without saying what to change
- Then the CLI refuses and explains a target is required
- When the user configures an engine with a runtime to use
- Then the CLI confirms the engine configuration was updated

##### config-provider-enable-disable

_config-06 - Enabling and disabling a cloud provider is confirmed_

- Given a fresh CLI configuration
- When the user enables a cloud provider
- Then the CLI confirms the provider is enabled for prompt sending
- When the user disables that provider
- Then the CLI confirms the provider is disabled

##### config-local-provider-not-toggleable

_config-07 - The always-on local provider cannot be toggled as a cloud provider_

- Given a fresh CLI configuration
- When the user tries to enable the local provider
- Then the CLI refuses and explains the local provider is always enabled

##### config-provider-key-no-secret-storage

_config-08 - Saving a provider key without secure storage fails without leaking the key_

- Given a machine with no secure secret storage
- When the user saves a provider API key
- Then the CLI reports it could not save the key securely
- And the key value never appears in the output

#### Diagnosing failures and listing fixes

##### diagnose-matches-known-symptom

_diagnose-01 - Diagnosing a recognised failure reports a likely cause and a fix_

- Given a user who hit a known ROCm failure
- When the user asks the CLI to diagnose that symptom
- Then the CLI reports a likely cause with a suggested fix
- And every reported cause comes with a command that applies it
- And every reported cause states its remediation flags

##### diagnose-always-offers-a-way-forward

_diagnose-02 - Diagnosing any failure always gives the user a way to escalate_

- Given a user who hit a failure the CLI does not recognise
- When the user asks the CLI to diagnose that symptom in machine-readable form
- Then the CLI always points to somewhere the problem can be reported

##### diagnose-json-has-match-flag

_diagnose-03 - A diagnosis is available in machine-readable form for tooling_

- Given a user who hit a known ROCm failure
- When the user asks the CLI to diagnose that symptom in machine-readable form
- Then the result is machine-readable and identifies the matched cause

##### diagnose-fix-lists-known-recipes

_diagnose-04 - The user can see every fix the CLI knows how to apply_

- When the user asks the CLI which fixes it offers
- Then the CLI lists the fixes it can apply
- And each fix indicates whether the CLI can apply it automatically
- And the listing explains what those indicators mean

##### diagnose-fix-dry-run-changes-nothing

_diagnose-05 - Previewing a fix explains the change without making it_

- Given a user who has chosen a known fix
- When the user previews that fix without applying it
- Then the CLI describes what the fix would change
- And nothing on the machine is changed
- And the preview states plainly that this fix is manual only

##### diagnose-fix-unknown-id-rejected

_diagnose-06 - Asking for a fix the CLI does not know is refused clearly_

- Given a user who names a fix the CLI does not offer
- When the user asks the CLI to apply that fix
- Then the CLI refuses and explains that the fix is not recognised

##### diagnose-fix-position-argument-rejected

_diagnose-07 - Asking for a fix by its position in the diagnosis is corrected_

- Given a user who refers to a cause by its position in the diagnosis
- When the user asks the CLI to apply that fix
- Then the CLI refuses and explains that a position is not a fix-id

##### diagnose-fix-requires-agreement-before-changing-anything

_diagnose-08 - A fix that changes the machine is not applied without agreement_

- Given a user who has chosen a fix that would change the machine
- When the user asks the CLI to apply it without agreeing to the change
- Then the CLI refuses and explains that it needs agreement
- And the file the fix would have changed is untouched

##### diagnose-json-states-when-nothing-matched

_diagnose-09 - A tool is told plainly when no cause was established_

- Given a user who hit a failure the CLI does not recognise
- When the user asks the CLI to diagnose that symptom in machine-readable form
- Then the result states that no cause was established
- And the CLI always points to somewhere the problem can be reported

##### diagnose-states-whether-the-platform-is-covered

_diagnose-10 - A platform the catalog does not cover says so and routes onward_

- Given a user who hit a known ROCm failure
- When the user asks the CLI to diagnose that symptom in machine-readable form
- Then the result says whether this platform is covered
- And a platform that is not covered is given no diagnosis
- And a platform that is covered gets a verdict that follows the evidence
- And the CLI always points to somewhere the problem can be reported

##### diagnose-fix-inapplicable-here-is-declined-not-attempted

_diagnose-11 - A fix meant for another operating system is declined, not attempted_

- Given a user who has chosen a fix meant for a different operating system
- When the user asks the CLI to apply that fix
- Then the CLI declines because the fix does not apply to this machine
- And nothing on the machine is changed

##### diagnose-fix-catalog-is-complete

_diagnose-12 - The CLI offers every fix its catalog documents_

- When the user asks the CLI which fixes it offers
- Then every fix the catalog documents is listed
- And only the fixes the CLI can carry out itself are marked as such

##### diagnose-recognises-the-engine-import-failure

_diagnose-13 - A vLLM engine-startup import failure is recognised from its error text_

- Given a user who hit the vLLM engine-startup import failure
- When the user asks the CLI to diagnose that symptom in machine-readable form
- Then the CLI reports the engine-startup import failure as an established cause
- And the CLI can act on the fix named for the engine-startup import failure

##### diagnose-fix-says-which-shell-each-step-runs-in

_diagnose-14 - A fix whose steps span two shells says which shell each step runs in_

- Given a user who has chosen the fix for the engine-startup import failure
- When the user previews that fix without applying it
- Then the printed plan says which shell each step runs in

##### diagnose-fix-command-failure-reported-on-stderr

_diagnose-15 - A fix whose helper command fails explains why, on stderr, with exit code 4_

- Given a user who has approved a fix whose helper command will fail
- When the user asks the CLI to apply the approved fix
- Then the CLI reports the command failure on stderr with exit code 4

##### diagnose-fix-interactive-decline-reported

_diagnose-16 - Declining the confirmation prompt on a real terminal is reported the same way_

- Given a user who has chosen a fix that would change the machine
- When the user is asked interactively to apply it and types no
- Then the CLI declines on the terminal and explains that it needs agreement
- And the file the fix would have changed is untouched

##### diagnose-wsl-never-reports-bare-metal-causes

_diagnose-17 - A WSL machine is never given a bare-metal cause_

- Given a user who hit a known ROCm failure
- When the user asks the CLI to diagnose that symptom in machine-readable form
- Then no reported cause is one that only exists on bare-metal Linux
- And the result says this platform is covered

##### diagnose-wsl-fix-is-explained-not-attempted

_diagnose-18 - A WSL remedy is explained rather than carried out_

- Given a user who has chosen a WSL remedy that belongs on the Windows host
- When the user asks the CLI to apply that fix
- Then the CLI explains the remedy instead of carrying it out
- And nothing on the machine is changed

##### diagnose-unreachable-machine-is-refused-not-substituted

_diagnose-19 - Asking about a machine that cannot be reached is refused, not substituted_

- Given a user who asks to diagnose a machine that does not exist
- When the user asks the CLI to diagnose that machine
- Then the CLI refuses and explains that it could not reach that machine
- And no diagnosis of this machine is reported

##### diagnose-fix-preview-states-required-flags

_diagnose-20 - Previewing a fix that needs sudo and a re-login says so, and that it's auto-applicable here_

- Given a user who has chosen a fix that needs sudo and a re-login
- When the user previews that fix without applying it
- Then the preview states that the fix requires sudo and a re-login
- And the preview states that the CLI can run it automatically

##### diagnose-model-too-large-is-refused-with-something-that-fits

_diagnose-21 - A model this machine cannot serve is refused before anything is downloaded_

- Given a user asking about a model no single machine could serve
- When the user asks the CLI whether that model would run, in machine-readable form
- Then the model is never reported as ready
- And a machine that measured its GPU is told the model will not run, and what would
- And a machine that could not measure its GPU is told why, rather than that the model is incompatible
- And the human-readable answer names what would run instead
- And no model weights were fetched

##### diagnose-model-that-fits-is-ready-and-names-the-engine

_diagnose-22 - A model this machine can serve is reported ready, with the engine that would serve it_

- Given a user asking about the smallest curated model
- When the user asks the CLI whether that model would run, in machine-readable form
- Then a machine with enough measured GPU memory is told the model is ready
- And the answer names the engine that would serve it
- And a machine that could not measure its GPU is told why, rather than that the model is incompatible

##### diagnose-model-unreachable-catalog-is-not-an-incompatible-model

_diagnose-23 - A recipe catalog that cannot be read is not reported as an incompatible model_

- Given a machine that cannot reach the model recipe catalog
- When the user asks the CLI whether that model would run, in machine-readable form
- Then the CLI reports that it could not determine the answer
- And the reason given is the unreachable catalog, not the model
- And nothing is claimed about whether the model fits this machine

##### diagnose-model-not-curated-is-undetermined-not-blocked

_diagnose-24 - A model outside the curated catalog is undetermined, not blocked_

- Given a user asking about a model the curated catalog does not carry
- When the user asks the CLI whether that model would run, in machine-readable form
- Then the CLI reports that it could not determine the answer
- And the reason given is that the model is not curated, not that it does not fit
- And nothing is claimed about whether the model fits this machine

##### diagnose-model-below-recommended-ram-is-degraded-not-blocked

_diagnose-25 - A model that runs below its recommended system RAM is degraded, not blocked_

- Given a user asking about a model that recommends far more system RAM than this host has
- When the user asks the CLI whether that model would run, in machine-readable form
- Then a machine with enough measured GPU memory to run it is told the model is degraded
- And a machine that could not measure its GPU is told why, rather than that the model is incompatible

##### diagnose-model-with-distro-is-refused-not-answered-for-the-local-host

_diagnose-26 - Asking --model with --distro is refused before answering for the wrong machine_

- Given a user who asks --model together with --distro
- When the user asks the CLI to diagnose with both flags
- Then the CLI refuses and says --model answers for this machine, not the one --distro names
- And no model verdict is reported

##### diagnose-fix-applicability-is-per-machine

_diagnose-27 - A fix that only explains itself here is not advertised as one the CLI will run_

- Given a fix the CLI carries out on one kind of machine and only explains on another
- When the user asks the CLI which fixes it offers
- Then that fix is shown as what it does on this machine

##### diagnose-fix-needing-an-argument-says-so

_diagnose-28 - A fix that needs more information says what it needs and changes nothing_

- Given a user who has chosen a fix that cannot run until it is told what to act on
- When the user asks the CLI to apply it without saying what to act on
- Then the CLI names what it still needs and reports no change

##### diagnose-report-is-shown-and-not-sent

_diagnose-29 - Asking what a report would say shows it and sends nothing_

- When the user asks the CLI what a report would carry
- Then the CLI either shows the whole report or says why it will not prepare one
- And the CLI states that nothing has been sent

##### diagnose-report-carries-no-identifying-detail

_diagnose-30 - What a report would carry never identifies the machine_

- When the user asks the CLI what a report would carry in machine-readable form
- Then the answer names no user, no host, and no file path

##### diagnose-send-without-report-is-refused

_diagnose-31 - Asking the CLI for a way to send a report, without asking to see it first, is refused_

- When the user asks the CLI for a way to send a report, without asking to see the report first
- Then the CLI refuses and explains that the report must be requested too

##### diagnose-send-on-a-headless-machine-prints-instead-of-opening

_diagnose-32 - Asking to send on a machine with no desktop prints the address and a link instead of starting a mail client_

- When the user asks the CLI for a way to send a report, with no desktop available to open it on
- Then the CLI either shows the whole report or says why it will not prepare one
- And the CLI states that nothing has been sent
- And the CLI prints the address to mail and a link, and starts nothing
- And the CLI says the mail carries the user's own address, and the report names no user, host, or file path

##### diagnose-fix-comgr-conflict-is-advisory-only

_diagnose-33 - The fix for a shadowed compilation library changes nothing and recommends nothing_

- Given a user who has chosen the fix for a shadowed compilation library
- When the user asks the CLI to apply that fix
- Then the CLI explains that it will not make the change itself
- And the CLI offers both options without ranking them

##### diagnose-fix-catalog-is-machine-readable

_diagnose-34 - A tool can read the catalog without parsing prose_

- When a tool asks the CLI for its catalog in machine-readable form
- Then the catalog names every entry and what the CLI does with each
- And it gives the meaning of every exit code the CLI can return

##### diagnose-fix-catalog-json-rejects-a-fix-id

_diagnose-35 - Asking to apply one fix in machine-readable form is refused_

- Given a user who has chosen a known fix
- When the user asks the CLI to apply that fix in machine-readable form
- Then the CLI refuses and explains that the two cannot be combined

##### diagnose-vllm-oom-is-conditional

_diagnose-36 - A vLLM startup OOM receives conditional remediation_

- Given a user whose vLLM server ran out of GPU memory
- When the user asks the CLI to diagnose that symptom in machine-readable form
- Then the diagnosis identifies the vLLM startup OOM
- And the OOM remedy distinguishes a busy GPU from a model that does not fit
- And the CLI can act on the fix the diagnosis named

##### diagnose-vllm-oom-not-attributed-across-rendered-lines

_diagnose-37 - Another engine's OOM is not blamed on a vLLM mention elsewhere in the paste_

- Given a user who pasted a capture naming vLLM and another engine's OOM on separate rendered lines
- When the user asks the CLI to diagnose that symptom in machine-readable form
- Then no vLLM startup OOM is reported

##### diagnose-fix-path-prepends-with-apostrophe-intact

_diagnose-38 - Fixing a missing PATH entry prepends it and survives an apostrophe already on the real PATH_

- Given a Windows host with a HIP SDK install and an apostrophe already on the real User PATH
- When the user asks the CLI to apply the approved fix
- Then the CLI used PowerShell's SetEnvironmentVariable, not setx, to update the User PATH
- And the HIP SDK bin dir is prepended on the real User PATH, apostrophe intact

##### diagnose-fix-path-aborts-on-unreadable-user-path

_diagnose-39 - A fix-6-path run that cannot read the real User PATH aborts instead of wiping it_

- Given a Windows host with a HIP SDK install and no way to resolve PowerShell
- When the user asks the CLI to apply the approved fix
- Then the CLI aborts the PATH fix with exit code 4 and changes nothing

##### diagnose-unsupported-gpu-is-explained-not-fixed

_diagnose-40 - A GPU with no ROCm build is explained, and nothing is offered to install_

- Given a machine whose only GPU is one ROCm has no build for
- When the user asks the CLI to diagnose that machine's state
- Then the diagnosis names the architecture and says Vulkan still works
- And that cause offers no fix to apply, and says so
- And no cause tells this user to install the HIP SDK

##### diagnose-windows-display-driver-advice-follows-the-inspection

_diagnose-41 - On Windows the diagnosis agrees with the inspection about the old display driver_

- Given a machine with an AMD GPU
- When the user diagnoses this machine in machine-readable form, with no symptom
- Then the diagnosis offers the old display driver advice only when the inspection reports an old driver

#### Download-progress spinner under a real terminal

##### download-progress-linux-tarball-install-shows-live-progress

_download-progress-01 - The tarball download spinner renders progress and clears on completion_

- Given a paced canonical release tarball fixture
- When the user installs the tarball SDK for family gfx120X-all under a real terminal
- Then the terminal shows an intermediate download progress frame
- And the terminal shows the archive being extracted
- And the tarball install exits cleanly
- And the final terminal screen shows neither spinner line

#### Driver installation planning

##### driver-install-wsl-dry-run-plan

_driver-install-01 - Previewing the WSL driver install produces an actionable packaged plan_

- When the user previews driver installation on this WSL host
- Then the driver plan is supported and mutating
- And the dry-run driver plan requires no approval and previews no execution
- And the driver plan verifies the download before installing it
- And the driver plan does not direct the user to the removed WSL setup script

##### driver-install-wsl-review-requires-approval

_driver-install-02 - Reviewing the WSL driver install requires approval before execution_

- When the user reviews driver installation on this WSL host without approval
- Then the unapproved WSL driver plan is actionable but not executed
- And the driver plan does not direct the user to the removed WSL setup script

##### driver-install-wsl-unverified-release-refused

_driver-install-03 - Installing a ROCDXG release with no known digest is refused_

- When the user previews driver installation for a ROCDXG release with no known digest
- Then the driver plan refuses rather than installing an unverified package

##### driver-install-windows-reports-and-changes-nothing

_driver-install-04 - On Windows the driver install reports the display driver and changes nothing_

- When the user asks to install the driver on this Windows host
- Then the CLI says that no driver is installed or changed
- And no driver command is shown or run, and no installer state is written
- And it describes the display driver the inspection reports

##### driver-install-windows-approval-changes-nothing

_driver-install-05 - On Windows approving the driver install still changes nothing_

- When the user approves the driver install on this Windows host
- Then the CLI says that no driver is installed or changed
- And no driver command is shown or run, and no installer state is written

#### Engine shell

##### engine-shell-marks-the-prompt

_engine-shell-01 - Entering an engine shell is visibly different from the shell you left_

- Given a machine with an installed engine environment
- When the user opens a shell for that engine
- Then the shell is visibly marked as that engine's shell
- And the engine environment's interpreter is the one that runs
- When the user leaves the engine shell
- Then the engine shell exits successfully

#### GPU detection and system inspection

##### examine-version

_examine-01 - The CLI reports its version_

- When the user asks for the version through every CLI surface
- Then matching traceable version strings are returned

##### examine-engines-list

_examine-02 - The CLI lists all supported engines_

- When the user lists available engines
- Then all supported engines are listed

##### examine-help-lists-subcommands-alphabetically

_examine-03 - The help output lists subcommands in alphabetical order_

- When the user asks for help
- Then the subcommands are listed in alphabetical order

##### examine-detects-gpu-and-driver

_examine-04 - System inspection detects the GPU and driver_

- Given a machine with an AMD GPU
- When the user inspects the system
- Then the inspection reports which GPU is installed
- And the inspection names the GPU target that the kernel reports
- And the inspection reports that the driver is available

##### examine-reports-host-default-engine

_examine-05 - System inspection names the engine this machine serves on_

- When the user inspects the system
- Then the inspection names the engine this host serves on by default

##### examine-distinguishes-unmanaged-rocm

_examine-06 - System inspection distinguishes CLI-managed from pre-existing ROCm_

- Given a machine with a ROCm install that was not set up by the CLI
- When the user inspects the system
- Then the inspection reports the install as pre-existing
- And the inspection names that install's version
- And the inspection does not claim nothing is installed
- And the inspection suggests setting up a CLI-managed install

##### examine-machine-readable-report

_examine-07 - What the inspection tells a tool matches what it tells a person_

- When the user inspects the system both for reading and for scripting
- Then the machine-readable form states everything the readable one does

##### examine-both-forms-agree-on-gpu

_examine-08 - Both forms of the inspection agree about the GPU_

- When the user inspects the system both for reading and for scripting
- Then both reports agree on whether this machine has an AMD GPU
- And both reports agree on whether this platform is in scope

##### examine-reports-without-failing

_examine-09 - Inspecting a machine reports what it finds without failing_

- When the user inspects the system
- Then the inspection completes successfully
- And it states a verdict for this machine

##### examine-can-skip-framework-probing

_examine-10 - The user can leave the frameworks out of the inspection_

- When the user inspects the system without probing frameworks
- Then the inspection reports that it skipped the frameworks
- And it still states a verdict for this machine

##### examine-detects-wsl

_examine-11 - System inspection recognizes a WSL host_

- Given the CLI is running in WSL
- When the user inspects the system
- Then the inspection reports Linux as the operating system
- And the inspection reports that the host is WSL

##### examine-install-driver-dry-run-resolves-repo-version

_examine-12 - The driver install dry-run shows the effective repo version_

- When the user previews the driver install plan
- Then the plan's repo version is a concrete version, not a shell placeholder

##### examine-engines-list-shows-default-engine-legend

_examine-13 - Listing engines explains the default-engine marker_

- When the user lists available engines
- Then the engine listing explains the default-engine marker
- And the host's default engine is marked in the listing

##### examine-shows-default-engine-legend

_examine-14 - Inspecting the system explains the default-engine marker_

- When the user inspects the system
- Then the inspection explains the default-engine marker
- And the host's default engine is marked in the inspection's engine inventory

##### examine-framework-names-the-interpreter-that-answered

_examine-15 - The framework report describes the runtime the engines will use_

- Given a managed runtime is active
- When the user inspects the system both for reading and for scripting
- Then the framework report names the runtime's interpreter

##### examine-json-names-the-setup-runtime-folder

_examine-16 - The scripting form names the setup runtime folder unaided_

- Given setup names a runtime folder the registry has forgotten
- When the user inspects the system for scripting before reading
- Then the machine-readable form names the setup runtime folder
- And it does not pass that folder off as the active runtime's

##### examine-lists-every-gpu-with-its-address-and-target

_examine-17 - The machine-readable report lists every GPU the kernel sees_

- Given a machine with an AMD GPU
- When the user inspects the system both for reading and for scripting
- Then it lists one AMD GPU per kernel GPU node, each with its PCI address and gfx target

##### examine-reports-code-object-manager-copies

_examine-18 - The inspection says which code object manager libraries the machine holds_

- When the user inspects the system in machine-readable form
- Then the inspection lists the code object manager libraries it found
- And it names which of them would load, or says it found none
- And it lists the HIP runtime libraries the machine holds the same way
- And it names which HIP runtime copy would load, or says it found none

##### examine-finds-the-managed-runtimes-own-compilation-library

_examine-19 - The inspection finds the compilation library the CLI installed itself_

- Given a managed runtime is active
- When the user inspects the system in machine-readable form
- Then the inspection attributes a code object manager library to that runtime

##### examine-reads-single-quoted-os-release

_examine-20 - The inspection names a distribution whose release file uses single quotes_

- Given a machine whose release file quotes every value in single quotes
- When the user inspects that machine in machine-readable form
- Then the inspection reports the distribution "rhel" version "9.4" named "Red Hat Enterprise Linux 9.4 (Plow)"
- And the inspection reports no trouble reading the release file

##### examine-reads-last-os-release-assignment

_examine-21 - The inspection names the distribution a repeated release-file entry ends on_

- Given a machine whose release file names one distribution and then another
- When the user inspects that machine in machine-readable form
- Then the inspection reports the distribution "rocky" version "9.5" named "Rocky Linux 9.5 (Blue Onyx)"
- And the inspection reports no trouble reading the release file

##### examine-reports-unreadable-os-release

_examine-22 - The inspection says which line of an unreadable release file it could not read_

- Given a machine whose release file runs a command on line 3
- When the user inspects that machine in machine-readable form
- Then the inspection reports no distribution
- And the inspection says line 3 of the release file is not a plain assignment, in its failures and in the distribution name

##### examine-degrades-on-unreadable-os-release

_examine-23 - An unreadable release file degrades the verdict on a machine with a GPU_

- Given a GPU machine whose release file runs a command on line 3
- When the user inspects that machine in machine-readable form
- Then the inspection's verdict is degraded, and its only failure is line 3 of the release file

##### examine-telemetry-survives-large-amd-smi-output

_examine-24 - GPU telemetry survives an amd-smi that outruns the pipe buffer_

- Given amd-smi reports more output than a pipe buffer holds
- When the daemon gathers a bridge snapshot
- Then the snapshot reports amd-smi as available and carries every GPU it described

##### examine-telemetry-note-is-bounded-when-amd-smi-stalls

_examine-25 - A stalled amd-smi leaves a bounded note that names the timeout_

- Given amd-smi prints more than a pipe buffer holds and then stalls
- When the daemon gathers a bridge snapshot
- Then the snapshot reports amd-smi as unavailable with a bounded note naming the timeout

##### examine-telemetry-note-names-the-stalled-monitor-probe

_examine-26 - A stalled monitor probe keeps the static data and explains itself_

- Given amd-smi answers the first probe and then stalls on the second
- When the daemon gathers a bridge snapshot
- Then the snapshot keeps the first probe's GPUs and explains the second with a bounded note naming the timeout

##### examine-falls-back-to-usr-lib-os-release

_examine-27 - The inspection falls back to /usr/lib/os-release when /etc/os-release is absent_

- Given a machine whose release file exists only at /usr/lib/os-release
- When the user inspects that machine in machine-readable form
- Then the inspection reports the distribution "ubuntu" version "24.04" named "Ubuntu 24.04 LTS"
- And the inspection reports no trouble reading the release file

##### examine-degrades-on-unreadable-release-file

_examine-28 - An unreadable release file degrades the verdict on a machine with a GPU_

- Given a GPU machine whose release file cannot be read
- When the user inspects that machine in machine-readable form
- Then the inspection's verdict is degraded, and its only failure says the release file could not be read

##### examine-windows-driver-version-date-and-age

_examine-29 - On Windows the inspection reports the display driver and judges its age by its date_

- Given a machine with an AMD GPU
- When the user inspects the system both for reading and for scripting
- Then the inspection reports the display driver's version and date as the machine-readable form does
- And the inspection calls the driver old only when its date is before 27 July 2023

#### Interactive dashboard

##### dash-opens-and-navigates

_dash-01 - A user opens the dashboard and navigates to ROCm setup_

- When the user opens the dashboard with demo data
- Then the dashboard home view is displayed
- When the user opens the ROCm view
- Then ROCm setup actions are displayed
- When the user selects the ROCm diagnose action
- Then the diagnose action says it runs rocm examine
- When the user quits the dashboard
- Then the dashboard exits successfully

##### dash-chat-offline-reply

_dash-02 - A user receives a response in interactive chat_

- Given interactive chat uses an offline assistant
- When the user opens interactive chat
- And the user sends a message about GPU health
- Then the assistant's GPU status response is displayed
- When the user quits interactive chat
- Then interactive chat exits successfully

##### dash-loading-service-status

_dash-03 - The dashboard reports a model that is still loading as loading_

- Given a managed model is still loading
- When the user opens the dashboard
- And the user opens the Observe view
- Then the managed model is shown as loading rather than ready
- When the user quits the dashboard
- Then the dashboard exits successfully

##### dash-managed-service-metrics

_dash-04 - Observe displays metrics from a managed model_

- Given a managed model exposes serving metrics
- When the user opens the dashboard
- And the user opens the Observe view
- Then live serving metrics are displayed for the managed model
- When the user quits the dashboard
- Then the dashboard exits successfully

##### dash-help-guidance

_dash-05 - A user can discover dashboard help and next-step guidance_

- When the user opens the dashboard with demo data
- And the user opens dashboard help
- Then navigation and next-step guidance are displayed
- And the backdrop behind the popup is dimmed
- When the user closes dashboard help
- And the user quits the dashboard
- Then the dashboard exits successfully

##### dash-command-palette-navigation

_dash-06 - A user navigates to Serving through the command palette_

- When the user opens the dashboard with demo data
- And the user opens the command palette
- Then dashboard destinations are displayed
- When the user chooses Serving
- Then Serving actions are displayed
- When the user quits the dashboard
- Then the dashboard exits successfully

##### dash-managed-service-visible

_dash-07 - A managed model is visible in the dashboard_

- Given a running managed model is available locally
- When the user opens the dashboard
- And the user opens the Observe view
- Then the managed model is displayed
- When the user quits the dashboard
- Then the dashboard exits successfully

##### dash-gen-tps-held-after-scrape-failure

_dash-08 - Gen throughput stays visible for the validity window after a scrape failure_

- Given a managed model exposes scripted serving metrics
- And dashboard observation time is deterministic
- When the user opens the dashboard
- And the user opens the Observe view
- Then positive generation throughput is displayed for the managed model
- When dashboard observation time is held
- And the metrics endpoint fails transiently
- Then generation throughput remains visible within the validity window
- When the user quits the dashboard
- Then the dashboard exits successfully

##### dash-gen-tps-expiry-boundary

_dash-09 - Gen throughput expires after the validity window following sustained failure_

- Given a managed model exposes scripted serving metrics
- And dashboard observation time is deterministic
- When the user opens the dashboard
- And the user opens the Observe view
- Then positive generation throughput is displayed for the managed model
- When dashboard observation time is held
- And the metrics endpoint fails transiently
- Then generation throughput remains visible within the validity window
- When the validity window has elapsed
- Then generation throughput is no longer displayed
- When the user quits the dashboard
- Then the dashboard exits successfully

##### dash-launcher-shows-live-serving-instance

_dash-10 - The launcher front door shows a live serving model rather than idle_

- Given a running managed model is available locally
- When the user opens the launcher
- Then the launcher shows the model serving
- When the user quits the launcher
- Then the launcher exits successfully

##### dash-manager-escape-closes-on-any-tab

_dash-11 - Escape closes a manager overlay on any tab_

- When the user opens the dashboard with demo data
- And the user opens the Observe view
- And the user opens the services manager
- Then the services manager is displayed
- When the user presses Escape
- Then the services manager is closed
- When the user quits the dashboard
- Then the dashboard exits successfully

##### dash-chat-approval-defaults-to-deny

_dash-12 - A surfaced tool call defaults to Deny and confirming without moving denies it_

- Given interactive chat uses an offline assistant
- When the user opens interactive chat
- And the user sends a message that triggers a tool approval
- Then a tool approval prompt is displayed
- When the user confirms the approval prompt without moving the cursor
- Then the tool call is shown as declined
- When the user quits interactive chat
- Then interactive chat exits successfully

##### dash-instance-detail-dims-backdrop

_dash-13 - Opening instance detail dims the screen behind the popup_

- When the user opens the dashboard with demo data
- And the user opens the Observe view
- And the user opens instance detail
- Then instance details are displayed
- And the backdrop behind the popup is dimmed
- When the user quits the dashboard
- Then the dashboard exits successfully

##### dash-chat-idle-escape-opens-menu

_dash-14 - Escape opens the menu when idle on the Chat tab_

- When the user opens the dashboard with demo data
- And the user opens the Chat view
- When the user presses Escape
- Then the dashboard menu is displayed
- When the user presses Escape
- Then the dashboard menu is closed
- When the user quits the dashboard
- Then the dashboard exits successfully

##### dash-theme-picker-dims-backdrop

_dash-15 - Opening the theme picker dims the screen behind it_

- When the user opens the dashboard with demo data
- And the user opens the theme picker
- Then the backdrop behind the popup is dimmed
- When the user quits the dashboard
- Then the dashboard exits successfully

##### dash-replay-missing-file-fails-fast

_dash-16 - Replaying a missing recording fails before entering the dashboard_

- When the user replays a recording that does not exist
- Then the dashboard is refused before taking over the terminal
- And the user is told the replay file was not found

##### dash-sigterm-restores-terminal

_dash-17 - A SIGTERM restores the terminal and exits 143_

- When the user opens the dashboard with demo data
- Then the dashboard home view is displayed
- When the dashboard receives a SIGTERM
- Then the dashboard exits from the signal with code 143
- And the terminal is restored to the normal screen

##### dash-sigint-restores-terminal

_dash-18 - A SIGINT restores the terminal and exits 130_

- When the user opens the dashboard with demo data
- Then the dashboard home view is displayed
- When the dashboard receives a SIGINT
- Then the dashboard exits from the signal with code 130
- And the terminal is restored to the normal screen

##### dash-launcher-sigterm-restores-terminal-across-a-session

_dash-19 - A SIGTERM to the launcher hub restores the terminal after a session_

- When the user opens the launcher
- Then the launcher front door is displayed
- When the user opens the dashboard from the launcher
- Then the dashboard home view is displayed
- When the user quits back to the launcher
- Then the launcher front door is displayed
- When the launcher receives a SIGTERM
- Then the launcher exits from the signal with code 143
- And the terminal is restored to the normal screen

##### dash-ctrl-c-restores-terminal

_dash-20 - Typing Ctrl-C in the dashboard restores the terminal and exits 130_

- When the user opens the dashboard with demo data
- Then the dashboard home view is displayed
- When the user presses Ctrl-C in the dashboard
- Then the dashboard exits from the keystroke with code 130
- And the terminal is restored to the normal screen

##### dash-launcher-ctrl-c-restores-terminal

_dash-21 - Typing Ctrl-C at the launcher front door restores the terminal and exits 130_

- When the user opens the launcher
- Then the launcher front door is displayed
- When the user presses Ctrl-C in the launcher
- Then the launcher exits from the keystroke with code 130
- And the terminal is restored to the normal screen

##### dash-instance-detail-scroll-hint

_dash-22 - Instance detail shows a scroll hint when content overflows_

- When the user opens the dashboard with demo data
- And the user opens the Observe view
- And the user opens instance detail
- Then the instance detail footer does not show the scroll hint
- When the user shrinks the terminal until the detail body overflows
- Then the instance detail footer shows the scroll hint
- And the instance detail body shows a scrollbar
- When the user quits the dashboard
- Then the dashboard exits successfully

##### dash-onboarding-configure-folder-browse

_dash-23 - The onboarding Configure step opens the install-folder browser_

- When the user opens the dashboard with demo data
- And the user opens the Observe view
- And the user opens onboarding setup
- Then the onboarding welcome screen is displayed
- When the user continues past the onboarding welcome screen
- Then the onboarding setup choices are displayed
- When the user chooses to install the ROCm SDK
- Then the SDK Configure step is displayed
- When the user browses for an install folder
- Then the install-folder browser is displayed
- When the user chooses the current folder
- Then the Configure step shows the chosen folder instead of the placeholder
- When the user closes onboarding setup
- And the user quits the dashboard
- Then the dashboard exits successfully

##### dash-reports-wsl-gpu-telemetry

_dash-24 - Dashboard displays GPU telemetry through WSL_

_Not run on any platform in this run._

##### dash-onboarding-adopt-honors-spawn-cwd

_dash-25 - Adopt existing opens the folder browser rooted at the session's own working directory_

- When the user opens the dashboard in a scenario-owned folder
- And the user opens the Observe view
- And the user opens onboarding setup
- Then the onboarding welcome screen is displayed
- When the user continues past the onboarding welcome screen
- Then the onboarding setup choices are displayed
- When the user chooses to adopt an existing folder
- Then the existing-folder browser lists the scenario folder's contents
- When the user closes onboarding setup
- And the user quits the dashboard
- Then the dashboard exits successfully

##### dash-quit-confirm-when-serving

_dash-26 - Quitting while a model is being served asks for confirmation first_

- Given a running managed model is available locally
- When the user opens the dashboard
- And the user opens the Observe view
- Then the managed model is displayed
- When the user tries to quit the dashboard
- Then the dashboard asks whether to quit while a model is still being served
- And the quit prompt shows the real stop command for the managed model
- When the user declines the quit prompt
- Then the managed model is displayed
- When the user tries to quit the dashboard
- Then the dashboard asks whether to quit while a model is still being served
- And the quit prompt offers to open Services for the serving model
- When the user presses s to manage the serving model
- Then the services overlay opens showing the managed model
- When the user closes the managed services overlay
- And the user quits the dashboard
- Then the dashboard exits successfully
- And the managed model is still listed as running

##### dash-launcher-quit-confirm-when-serving

_dash-27 - Quitting the launcher while a model is being served asks for confirmation first_

- Given a running managed model is available locally
- When the user opens the launcher
- Then the launcher shows the model serving
- When the user tries to quit the launcher
- Then the launcher asks whether to quit while a model is still being served
- And the quit prompt shows the real stop command for the managed model
- When the user declines the quit prompt
- Then the launcher shows the model serving
- When the user quits the launcher
- Then the launcher exits successfully
- And the managed model is still listed as running

##### dash-quit-prompt-stop-command-actually-works

_dash-28 - Running the quit prompt's printed stop command actually stops the model_

- Given a running managed model is available locally
- And the managed model's record points at a disposable process
- When the user opens the dashboard
- And the user opens the Observe view
- Then the managed model is displayed
- When the user tries to quit the dashboard
- Then the dashboard asks whether to quit while a model is still being served
- And the quit prompt shows the real stop command for the managed model
- When the user declines the quit prompt
- And the user runs the quit prompt's stop command
- Then the managed model is no longer listed as running
- And the disposable process has exited
- When the user quits the dashboard
- Then the dashboard exits successfully

##### dash-chat-quit-confirm-when-serving

_dash-29 - Quitting chat with /quit while a model is being served asks for confirmation first_

- Given a running managed model is available locally
- And interactive chat uses an offline assistant
- When the user opens interactive chat
- And the user tries to quit chat
- Then the dashboard asks whether to quit while a model is still being served
- When the user declines the quit prompt
- And the user sends a message about GPU health without refocusing the input
- Then the assistant's GPU status response is displayed
- When the user quits interactive chat
- Then interactive chat exits successfully
- And the managed model is still listed as running

##### dash-launcher-hosted-dashboard-quit-is-not-asked-twice

_dash-30 - Quitting a dashboard opened from the launcher does not ask twice_

- Given a running managed model is available locally
- When the user opens the launcher
- Then the launcher shows the model serving
- When the user opens the dashboard from the launcher
- And the user quits back to the launcher
- Then the launcher shows the model serving
- When the user tries to quit the launcher
- Then the launcher asks whether to quit while a model is still being served
- When the user quits the launcher
- Then the launcher exits successfully
- And the managed model is still listed as running

##### dash-launcher-hosted-chat-quit-is-not-asked-twice

_dash-31 - Quitting chat opened from the launcher does not ask twice_

- Given a running managed model is available locally
- When the user opens the launcher
- Then the launcher shows the model serving
- When the user opens chat from the launcher
- And the user quits chat back to the launcher
- Then the launcher shows the model serving
- When the user tries to quit the launcher
- Then the launcher asks whether to quit while a model is still being served
- When the user quits the launcher
- Then the launcher exits successfully
- And the managed model is still listed as running

##### dash-ctrl-c-skips-the-quit-confirm-while-serving

_dash-32 - Ctrl-C quits immediately even while a model is being served_

- Given a running managed model is available locally
- When the user opens the dashboard
- And the user opens the Observe view
- Then the managed model is displayed
- When the user presses Ctrl-C in the dashboard
- Then the dashboard exits from the keystroke with code 130
- And the terminal is restored to the normal screen
- And the managed model is still listed as running
- When the user opens the dashboard
- Then the dashboard home view is displayed
- When the user tries to quit the dashboard
- Then the dashboard asks whether to quit while a model is still being served
- When the user presses Ctrl-C in the dashboard
- Then the dashboard exits from the keystroke with code 130
- And the managed model is still listed as running

##### dash-quit-skips-confirm-with-nothing-serving

_dash-33 - Quitting with nothing serving exits immediately, without asking_

- When the user opens the dashboard with demo data
- Then the dashboard home view is displayed
- When the user tries to quit the dashboard
- Then the dashboard exits immediately with no quit confirmation

##### dash-esc-menu-quit-row-confirms-when-serving

_dash-34 - Choosing Quit from the Esc menu while a model is being served asks for confirmation first_

- Given a running managed model is available locally
- When the user opens the dashboard
- And the user opens the Observe view
- Then the managed model is displayed
- When the user presses Escape
- Then the dashboard menu is displayed
- When the user selects Quit from the dashboard menu
- Then the dashboard asks whether to quit while a model is still being served
- When the user declines the quit prompt
- Then the managed model is displayed
- When the user quits the dashboard
- Then the dashboard exits successfully
- And the managed model is still listed as running

##### dash-gpu-vram-uses-binary-units

_dash-35 - The compact GPU row shows VRAM in binary units_

- When the user opens the dashboard with demo data
- And the user opens the Observe view
- And the user grows the terminal until the GPU section shows compact rows
- Then the GPU section reports VRAM in binary units
- When the user quits the dashboard
- Then the dashboard exits successfully

##### dash-onboarding-adopt-whitespace-cwd-quotes-approval-preview

_dash-36 - Adopting a folder whose own path contains a space quotes it in the approval preview_

- When the user opens the dashboard in a scenario folder whose own name has a space
- And the user opens the Observe view
- And the user opens onboarding setup
- Then the onboarding welcome screen is displayed
- When the user continues past the onboarding welcome screen
- Then the onboarding setup choices are displayed
- When the user chooses to adopt an existing folder
- Then the existing-folder browser is displayed
- When the user chooses the current folder
- Then the approval preview quotes the whitespace-containing root path
- When the user denies the adopt approval and closes onboarding setup
- And the user quits the dashboard
- Then the dashboard exits successfully

##### dash-doctor-report-is-reviewed-before-sending

_dash-37 - A user reviews a Doctor report in the dashboard before anything is sent_

- When the user opens the dashboard with demo data
- And the user opens the Observe view
- And the user opens the Diagnose screen
- And the user prepares a Doctor report
- Then the report is displayed for review
- When the user leaves the report review
- Then the dashboard offers to send a report only if the CLI prepared one
- When the user asks to review the report for sending
- Then the review says the mail carries the user's own address before showing the report

#### Local server record cleanup

##### service-cleanup-removes-every-file-a-record-owns

_service-cleanup-01 - Removing a stopped record deletes every file it owns_

- Given a local server record that is no longer running
- When the user removes that local server record
- Then the CLI names the log file before deleting it
- And every file belonging to that record is gone
- And the shared launch lock is still there
- And the record no longer appears in the full list

##### service-cleanup-refuses-a-running-server

_service-cleanup-02 - Removing a running local server is refused_

- Given a local server record that is still running
- When the user tries to remove that local server record
- Then the CLI refuses and tells the user to stop the server first
- And every file belonging to that record is still there

##### service-cleanup-prunes-previews-then-sweeps-leftovers

_service-cleanup-03 - Pruning previews first, then sweeps leftover engine state_

- Given a local server record that is no longer running
- And an engine state file whose local server record was deleted by hand
- When the user previews a prune of every record that is not running
- Then the preview lists the record and the leftover file
- And every file belonging to that record is still there
- When the user prunes every record that is not running
- Then every file belonging to that record is gone
- And the leftover engine state file is gone

##### service-cleanup-any-age-takes-what-the-default-kept

_service-cleanup-04 - The default keeps a fresh record and --any-age takes it_

- Given a local server record that is no longer running
- When the user prunes with the default age rule
- Then the CLI says it kept the record for being recent and names --any-age
- And every file belonging to that record is still there
- When the user prunes every record whatever its age
- Then every file belonging to that record is gone

##### service-cleanup-prunes-a-server-that-died-long-ago

_service-cleanup-05 - A record whose server died long ago is pruned by default_

- Given a local server record whose server died long ago and was never listed since
- When the user prunes with the default age rule
- Then every file belonging to that record is gone
- And the CLI does not claim it kept anything for being recent

##### service-cleanup-names-a-file-it-could-not-remove

_service-cleanup-06 - A file prune cannot remove is named and fails the command_

- Given a local server record that is no longer running
- And that record's engine state file cannot be deleted
- When the user prunes every record that is not running
- Then the CLI names the file it could not remove and exits non-zero
- And the record's other files are gone
- And the prune is still recorded in the audit log

##### service-cleanup-prune-waits-for-a-launch-to-publish

_service-cleanup-07 - Prune waits for an in-flight launch instead of sweeping its key_

- Given a local server record that is no longer running
- And a managed launch holding the launch lock between its key write and its record write
- When the user prunes every record whatever its age
- Then the prune did not return before the staged hold elapsed
- And every file belonging to that record is gone
- And the endpoint key file of the starting server is still there

#### Local server records

##### server-records-storage-report-names-the-folder

_server-records-01 - The disk report names the folder local server records are kept in_

- Given a local server attempt has failed
- When the user asks what ROCm CLI is keeping on disk
- Then the report names the folder holding local server records
- And the report says which of its folders can be downloaded again

##### server-records-dashboard-overlay-counts-them

_server-records-02 - The dashboard's services overlay counts records that are no longer running_

- Given a local server attempt has failed
- When the user opens the dashboard
- And the user opens the Observe view
- And the user opens the managed services overlay
- Then the overlay reports the record that is no longer running
- When the user closes the managed services overlay
- And the user quits the dashboard
- Then the dashboard exits successfully

#### Log inspection

##### logs-search-reports-match-count

_logs-01 - Searching logs reports how many recent lines match_

- Given recorded command logs containing several lines about a topic
- When the user searches the logs for that topic
- Then the CLI reports the matching recent lines

##### logs-search-absent-term-no-matches

_logs-02 - Searching logs for an absent term reports no matches_

- Given recorded command logs containing several lines about a topic
- When the user searches the logs for a term that appears nowhere
- Then the CLI reports no matching lines

##### logs-service-and-search-conflict

_logs-03 - Asking for a service and a search term at once is refused_

- Given recorded command logs containing several lines about a topic
- When the user asks for one service's logs and a search term together
- Then the CLI refuses and explains only one may be used

#### Model serving

##### serve-short-name-expansion

_serve-01 - Short model names are expanded to their full name_

- When the user serves a model using its short name
- Then the output shows the full model name

##### serve-short-name-consistent-across-engines

_serve-02 - Short name expansion is consistent across engines_

- When the user serves the same short name with different engines
- Then all engines expand to the same full model name

##### serve-discoverable-by-name

_serve-03 - A running model server is discoverable by name_

- Given a model is being served on the default port
- And the model is registered with the CLI
- When the user lists running services
- Then the service appears with the correct model name and connection details

##### serve-connection-details

_serve-04 - Running services show the correct connection details_

- Given a model is being served on a non-default port
- And the model is registered with the CLI
- When the user lists running services
- Then the connection details match the actual server port

##### serve-vllm-inference

_serve-05 - A served model responds to inference requests on vLLM_

- Given a managed runtime is active
- And a model is being served on GPU
- When the user sends a chat completion request
- Then the response contains a model reply
- And the response identifies the correct model

##### serve-large-model-inference

_serve-06 - A large platform-specific model serves and responds to inference_

- Given a managed runtime is active
- And a large model is being served on GPU
- When the user sends a chat completion request
- Then the response contains a model reply
- And the response identifies the correct model

##### serve-lemonade-inference

_serve-07 - A model served on lemonade responds to inference requests_

- Given a managed runtime is active
- And a GGUF model is being served on lemonade

##### serve-hf-checkpoint-inference

_serve-08 - A canonical Hugging Face checkpoint serves and responds to inference_

- Given a managed runtime is active
- And a canonical Hugging Face GGUF checkpoint is being served on lemonade
- When the user sends a chat completion request
- Then the response contains a model reply
- And the response identifies the correct model

##### serve-default-engine-working-endpoint

_serve-09 - Serving a model without specifying an engine produces a working endpoint_

_Not run on any platform in this run._

##### serve-default-engine-inference

_serve-10 - A default-engine served model responds to inference requests_

_Not run on any platform in this run._

##### serve-vllm-default-on-instinct

_serve-11 - vLLM is the default serving engine on Instinct_

- Given a managed runtime is active
- When the user serves a vLLM-capable model without specifying an engine
- Then vLLM is selected as the default engine

##### serve-readiness-contract

_serve-12 - A service reported ready can immediately serve inference_

_Not run on any platform in this run._

##### serve-no-gpu-fails-fast

_serve-13 - Serving is refused on a host with no AMD GPU_

- When the user serves a model under the GPU-required default
- Then serving is refused before any engine starts
- And the user is told no AMD GPU was detected

##### serve-negative-temperature-rejected

_serve-14 - Serving with a temperature below zero is refused with a clear reason_

- When the user serves a model with a negative sampling temperature
- Then serving is refused before any engine starts
- And the CLI explains that temperature cannot be negative

##### serve-masked-devices-fail

_serve-15 - Serving is refused when every GPU is masked from view_

- When the user serves a model with every GPU masked from view
- Then serving is refused before any engine starts
- And the user is told no AMD GPU was detected

##### serve-absent-gpu-index-rejected

_serve-16 - Serving pinned to a GPU that does not exist is refused_

- When the user serves a model pinned to a GPU index that does not exist
- Then serving is refused before any engine starts
- And the user is told that GPU index is unavailable

##### serve-runtime-and-env-selectors-conflict

_serve-17 - Selecting both a runtime and an environment at once is refused_

- When the user serves a model selecting both a runtime and an environment
- Then serving is refused before any engine starts
- And the user is told the two selectors cannot be combined

##### serve-lemonade-preparation-recovery

_serve-18 - Repeated Lemonade preparation failure gives the user a recovery path_

- Given Lemonade preparation cannot complete
- When the user serves a model with Lemonade
- Then serving stops after one automatic retry
- And the user is told how to reinstall Lemonade and retry serving

##### serve-masked-gpu-index-rejected

_serve-19 - Serving pinned to a GPU hidden by the visibility mask is refused_

- When the user serves a model pinned to a GPU hidden by the visibility mask
- Then serving is refused before any engine starts
- And the user is told the pinned GPU is unavailable

##### serve-rocr-reindexed-gpu-index-rejected

_serve-20 - Serving pinned past the ROCR-reindexed visible set is refused_

- When the user serves a model pinned past the ROCR-reindexed visible set
- Then serving is refused before any engine starts
- And the user is told the pinned GPU is unavailable

##### serve-rocr-empty-mask-beats-hip-mask

_serve-21 - Serving is refused when ROCR hides every GPU a HIP mask names_

- When the user serves a model with ROCR hiding every GPU a HIP mask names
- Then serving is refused before any engine starts
- And the user is told no AMD GPU was detected

##### serve-past-attempts-surfaced

_serve-22 - A failed local server is counted in the default list_

- Given a local server attempt has failed
- When the user lists running services
- Then the list reports the attempt and how to look at it

##### serve-vllm-low-vram-oom-guidance

_serve-23 - A vLLM serve plan on a nearly-full GPU points at the memory knob_

- Given a managed runtime is active
- And the selected GPU is reported nearly out of VRAM
- When the user previews a vLLM serve plan pinned to that GPU
- Then the serve plan warns the GPU is low on VRAM
- And the serve plan explains how to lower vLLM's memory reservation

##### serve-require-api-key-refuses-unauthenticated-reuse

_serve-24 - Reusing a running server without a key refuses a --require-api-key request_

- Given a managed runtime is active
- And an unauthenticated Lemonade service is already running for that model
- When the user serves that same model again with --require-api-key
- Then the CLI refuses and names the exact command to stop the existing service
- And running that command actually stops the service

##### serve-model-list-output-is-ascii

_serve-25 - The recommended model list prints ASCII-only text_

- When the user lists recommended models
- Then the model list output contains only ASCII characters

#### Native HTTP networking

##### networking-native-http-endpoint-reachable

_networking-01 - The CLI reaches a served endpoint over the native HTTP stack_

- Given a model is being served
- And the model is registered with the CLI
- When the user lists running services
- Then the served model is listed
- And the served model endpoint is listed

##### networking-native-http-chat-round-trip

_networking-02 - A chat round-trip over a local endpoint uses the native HTTP stack_

- Given a model is being served
- And the model is registered with the CLI
- When the user sends a one-shot chat prompt through the CLI
- Then the CLI prints the assistant's reply

##### networking-public-bind-requires-opt-in

_networking-03 - Binding to a public interface without opt-in is refused up front_

- When the user serves a model bound to a public interface without allowing public binding
- Then serving is refused before any engine starts
- And the user is told to allow public binding first

#### Non-interactive bootstrap setup

##### bootstrap-setup-no-tty-advertises-install-folder

_bootstrap-01 - Running bootstrap setup without a terminal advertises the install-folder choice_

- When the user runs bootstrap setup without a terminal
- Then the CLI tells the user how to choose an install folder

#### Release install lifecycle

##### lifecycle-linux-install-signed-keypath

_lifecycle-01 - Linux - a bundle signed with a key file installs, verifies, and sets up the shell profile_

_Not run on any platform in this run._

##### lifecycle-linux-install-signed-pem

_lifecycle-02 - Linux - a bundle signed with an inline PEM installs and verifies_

_Not run on any platform in this run._

##### lifecycle-linux-reject-untrusted-key

_lifecycle-03 - Linux - an install with no public key falls back to the pinned trust root and rejects an untrusted signer_

_Not run on any platform in this run._

##### lifecycle-linux-reject-bad-checksum

_lifecycle-04 - Linux - a tampered checksum is rejected before activation_

_Not run on any platform in this run._

##### lifecycle-linux-reject-bad-signature

_lifecycle-05 - Linux - a tampered signature is rejected before activation_

_Not run on any platform in this run._

##### lifecycle-linux-reject-missing-signature

_lifecycle-06 - Linux - a missing signature is rejected when a signature is required_

_Not run on any platform in this run._

##### lifecycle-linux-reinstall-purges-stale

_lifecycle-07 - Linux - reinstalling purges a stale prior entry and preserves config_

_Not run on any platform in this run._

##### lifecycle-linux-installed-binary-pty

_lifecycle-08 - Linux - the installed binary opens and exits interactive chat through a pseudo-terminal_

_Not run on any platform in this run._

##### lifecycle-linux-uninstall-full-purge

_lifecycle-09 - Linux - uninstall removes binaries, manifest, XDG state, and the installer's PATH change_

_Not run on any platform in this run._

##### lifecycle-windows-install-signed

_lifecycle-10 - Windows - a signed zip installs and verifies with native crypto_

_Not run on any platform in this run._

##### lifecycle-windows-key-rotation-fallback

_lifecycle-11 - Windows - a malformed current trust root falls through to the valid next key_

_Not run on any platform in this run._

##### lifecycle-windows-all-pinned-keys-malformed

_lifecycle-12 - Windows - all malformed pinned trust roots fail deterministically_

_Not run on any platform in this run._

##### lifecycle-windows-updates-user-path

_lifecycle-13 - Windows - a default install updates the user PATH and restores it afterwards_

_Not run on any platform in this run._

##### lifecycle-windows-verifies-without-openssl

_lifecycle-14 - Windows - the installer verifies with native crypto when openssl is absent from PATH_

_Not run on any platform in this run._

##### lifecycle-windows-rejects-bad-signature-without-openssl

_lifecycle-15 - Windows - a bad signature is rejected with native crypto when openssl is absent from PATH_

_Not run on any platform in this run._

##### lifecycle-windows-reinstall-purges-stale

_lifecycle-16 - Windows - reinstalling purges a stale prior entry_

_Not run on any platform in this run._

##### lifecycle-windows-reject-untrusted-key

_lifecycle-17 - Windows - an install with no public key rejects an untrusted signer_

_Not run on any platform in this run._

##### lifecycle-windows-reject-bad-checksum

_lifecycle-18 - Windows - a tampered checksum is rejected before activation_

_Not run on any platform in this run._

##### lifecycle-windows-reject-bad-signature

_lifecycle-19 - Windows - a tampered signature is rejected before activation_

_Not run on any platform in this run._

##### lifecycle-windows-reject-missing-signature

_lifecycle-20 - Windows - a missing signature is rejected when a signature is required_

_Not run on any platform in this run._

##### lifecycle-windows-http-install

_lifecycle-21 - Windows - a signed bundle installs over a loopback HTTP download_

_Not run on any platform in this run._

##### lifecycle-windows-installed-binary-smoke

_lifecycle-22 - Windows - the installed binary honors isolated directories and removes itself on uninstall_

_Not run on any platform in this run._

##### lifecycle-linux-uninstall-keeps-shared-path

_lifecycle-23 - Linux - uninstall keeps the shell PATH change while another program shares the install directory_

_Not run on any platform in this run._

##### lifecycle-windows-uninstall-restores-user-path

_lifecycle-24 - Windows - uninstall takes the install directory back off the user PATH and keeps the rest of it_

_Not run on any platform in this run._

##### lifecycle-linux-uninstall-keep-binaries-keeps-path

_lifecycle-25 - Linux - uninstall that keeps the binaries keeps the shell PATH change_

_Not run on any platform in this run._

##### lifecycle-linux-uninstall-path-failure-keeps-binaries

_lifecycle-26 - Linux - uninstall that cannot undo the PATH change removes nothing, so it can be retried_

_Not run on any platform in this run._

##### lifecycle-linux-uninstall-follows-the-installer-record

_lifecycle-27 - Linux - uninstall undoes the PATH change in a profile it finds only through the installer's record_

_Not run on any platform in this run._

#### Runtime configuration

##### runtime-install-sdk-active

_runtime-01 - Installing the SDK makes it the active runtime_

- Given a machine with no CLI-managed runtimes
- When the user installs the SDK
- Then a runtime is registered
- And the runtime is set as active
- And the runtime includes an inference engine
- And the runtime excludes the compiler toolchain
- And the inspection reports the active runtime has no compiler toolchain

##### runtime-path-not-nested

_runtime-02 - The managed runtime path is not nested inside another runtime_

- Given a managed runtime is active
- When the user inspects the system
- Then the managed runtime folder path is not recursively nested

##### runtime-sdk-reinstall-keeps-engine-consistent

_runtime-03 - Reinstalling the SDK leaves the installed engine able to use the GPU_

- Given a managed runtime with an inference engine already installed
- When the user installs the SDK again
- Then the runtime can still use the GPU
- And the torch alignment settled rather than being skipped

##### runtime-torch-alignment-opt-out

_runtime-04 - Opting out of the torch alignment keeps the torch the user installed_

- Given a managed runtime with an inference engine already installed
- And the user has opted out of realigning torch
- When the user installs the SDK again
- Then the torch alignment reports the opt-out instead of rewriting torch
- And the install does not offer to reinstall the engine over the kept torch

##### runtime-update-reports-freshness

_runtime-05 - The update check reports the active runtime's freshness_

- Given a managed runtime is active
- When the user checks for runtime updates
- Then the report states the runtime's freshness against the channel index

##### runtime-install-records-the-real-folder

_runtime-06 - Previewing an install through a linked runtimes folder names the real folder_

- Given a machine whose runtimes folder is a link to somewhere else
- When the user previews an SDK install
- Then the planned runtime folder is inside the folder the link points at
- And the planned runtime folder is not expressed through the link

##### runtime-adopt-preexisting-rejected

_runtime-07 - Adopting a pre-existing ROCm install is rejected with guidance_

- Given a machine with a standard ROCm install
- When the user tries to adopt the existing install
- Then the adoption is refused
- And the error explains which install types can be adopted

##### runtime-resolve-canonical-nightly

_runtime-08 - Previewing a nightly SDK install reports canonical provenance_

- When the user dry-runs a nightly SDK install for a known family
- Then the SDK preview reports canonical nightly provenance

##### runtime-resolve-canonical-release

_runtime-09 - Previewing a release SDK install resolves the canonical aggregate for this GPU_

- Given a machine with an AMD GPU
- When the user dry-runs a release SDK install for this host
- Then the SDK preview reports canonical release provenance
- And the SDK preview requests the device payload for this host's GPU

##### runtime-rollback-help-states-single-level-limit

_runtime-10 - Stating rollback's single-level limit in --help_

- When the user asks for rollback help
- Then the help states that rollback has no history

##### runtime-install-sdk-overwrite-requires-yes

_runtime-11 - Reinstalling the SDK over an existing runtime without consent is refused_

- Given a managed runtime is active
- When the user reinstalls the SDK without confirming
- Then the reinstall is refused
- And the error explains how to approve the replacement non-interactively

##### runtime-install-sdk-overwrite-with-yes

_runtime-12 - Reinstalling the SDK over an existing runtime with --yes proceeds_

- Given a managed runtime is active
- When the user reinstalls the SDK with --yes
- Then the install reports that --yes approved replacing the existing runtime
- And a runtime is registered
- And the runtime is set as active

##### runtime-install-sdk-other-family-requires-yes

_runtime-13 - Installing a different GPU family while a runtime is active is refused without consent_

- Given a managed runtime is active
- When the user installs a different GPU family without confirming
- Then the reinstall is refused
- And the error explains how to approve the replacement non-interactively
- And the error names the active default runtime it would replace

##### runtime-install-sdk-help-separates-consents

_runtime-14 - Stating that the non-interactive consent flag does not approve sudo in --help_

- When the user asks for SDK install help
- Then the help offers a consent flag that does not approve system-package installs

##### runtime-freeform-yes-discloses-injected-consent

_runtime-15 - Disclosing the consent added to a natural-language install approved with --yes_

- Given the CLI cannot reach a usable Python
- When the user approves a natural-language SDK install with --yes
- Then the request plan shows an install command carrying no replacement consent
- And the executed command carries the replacement consent
- And the execution section says the consent came from the user's --yes

##### runtime-lemonade-backend-alignment-reported

_runtime-16 - Reinstalling Lemonade reports whether its ROCm backend was aligned_

- Given a managed runtime is active
- When the user reinstalls the lemonade engine
- Then the CLI reports that Lemonade's ROCm backend was aligned to the active SDK

##### runtime-lemonade-backend-alignment-opt-out

_runtime-17 - Opting out of the Lemonade backend alignment keeps the packaged pin_

- Given a managed runtime is active
- And the user has opted out of realigning Lemonade's backend
- When the user reinstalls the lemonade engine
- Then the CLI reports that Lemonade's backend alignment was skipped by the opt-out
- And the packaged pin survives the install

##### runtime-install-sdk-serves-without-toolchain

_runtime-18 - A runtime-only SDK install serves vLLM inference_

- Given a machine with no CLI-managed runtimes
- When the user installs the SDK
- Then the runtime excludes the compiler toolchain
- When the user serves a model on GPU from the installed runtime
- And the user sends a chat completion request
- Then the response contains a model reply
- And the response identifies the correct model

##### runtime-install-sdk-refuses-unsupported-gpu-target

_runtime-19 - Asking for a GPU target ROCm does not build is refused outright_

- When the user dry-runs an SDK install for the gfx90c Vega iGPU
- Then the install is refused as having no ROCm build for that GPU
- And the refusal offers no package family to install instead

#### Runtime lifecycle state machine

##### runtime-lifecycle-activate-records-previous

_runtime-lifecycle-01 - Activating a runtime records where it changed from_

- Given two registered runtimes and none active
- When the user activates the first runtime
- Then that runtime becomes active having changed from nothing
- When the user activates the second runtime
- Then that runtime becomes active having changed from the first

##### runtime-lifecycle-rollback-returns-to-previous

_runtime-lifecycle-02 - Rolling back returns to the previously active runtime_

- Given two registered runtimes with the second active after the first
- When the user rolls back
- Then the first runtime is active again

##### runtime-lifecycle-uninstall-keeps-external-folder

_runtime-lifecycle-03 - Uninstalling an externally-sourced runtime keeps its folder_

- Given a registered read-only runtime
- When the user uninstalls that runtime
- Then its registry entry is removed
- And its external folder is left in place

##### runtime-lifecycle-uninstall-requires-yes-noninteractive

_runtime-lifecycle-04 - Uninstalling without --yes is refused outside a terminal_

- Given a registered read-only runtime
- When the user tries to uninstall that runtime without confirming
- Then the CLI refuses and requires --yes

##### runtime-lifecycle-uninstall-dry-run

_runtime-lifecycle-05 - Dry-running an uninstall makes no changes_

- Given a registered read-only runtime
- When the user dry-runs an uninstall of that runtime
- Then the dry run reports the plan without confirming or changing anything

##### runtime-lifecycle-import-rejects-duplicate-unless-replacing

_runtime-lifecycle-06 - Importing a runtime, then rejecting a duplicate unless replacing_

- Given a runtime manifest to import
- When the user imports the runtime
- Then the runtime is registered as read-only
- When the user imports the same runtime again
- Then the CLI refuses because it already exists
- When the user imports it again allowing replacement
- Then the import succeeds

##### runtime-lifecycle-list-shows-marker-legend

_runtime-lifecycle-07 - Listing runtimes explains the active and rollback markers_

- Given two registered runtimes with the second active after the first
- When the user rolls back
- And the user lists the registered runtimes
- Then the listing explains the active and rollback markers
- And the first runtime is marked active
- And the second runtime is marked as the rollback target

##### runtime-lifecycle-reactivating-keeps-rollback-target

_runtime-lifecycle-08 - Re-selecting the runtime already in use keeps the rollback target_

- Given two registered runtimes with the second active after the first
- When the user activates the second runtime again
- Then the report says the runtime did not change
- And the second runtime is still the one in use
- And the first runtime is still the rollback target

##### runtime-lifecycle-case-twin-selector-refused

_runtime-lifecycle-09 - A selector matching two runtimes only by letter case is refused with both named_

- Given two registered runtimes whose keys differ only in letter case
- When the user activates a runtime with a selector that matches both only by letter case
- Then the CLI refuses and names both runtimes
- And no runtime is active
- When the user activates one of them by its exact key
- Then that exact runtime becomes active

##### runtime-lifecycle-activate-names-services-left-behind

_runtime-lifecycle-10 - Activating names the local servers left on the previous runtime_

- Given two registered runtimes and a local server recorded on the first
- When the user activates the first runtime
- Then the activation reports no local server left on a previous runtime
- When the user activates the second runtime
- Then the activation names the local server left on the first runtime
- And the activation does not print a fixed note about running services

##### runtime-lifecycle-activate-restart-services-requires-yes

_runtime-lifecycle-11 - Activating with --restart-services is refused without --yes_

- Given two registered runtimes with the second active after the first
- When the user tries to activate the first runtime restarting services without confirming
- Then the CLI refuses the restart and the second runtime stays active

##### runtime-lifecycle-activate-restart-services-succeeds

_runtime-lifecycle-12 - Activating with --restart-services --yes stops and respawns the running server_

- Given a managed runtime is active
- And a model is being served on GPU
- And the running service is recorded on a different runtime
- When the user activates the current runtime restarting services with confirmation
- Then the activation exits 0 and reports the service as restarted
- And the activation reports no local server left on a previous runtime
- And the model endpoint responds after the restart
- When the user re-activates that runtime
- Then the activation reports no local server left on a previous runtime
- And the activation reports no local server with an unrecorded runtime

##### runtime-lifecycle-activate-refused-when-services-unreadable

_runtime-lifecycle-13 - An unreadable service record refuses the activation and changes nothing_

- Given two registered runtimes and none active
- And the first runtime is active
- And the local service records cannot be read
- When the user tries to activate the second runtime
- Then the activation is refused, saying the switch was not made, and the first runtime is still active

##### runtime-lifecycle-rollback-restart-services-requires-yes

_runtime-lifecycle-14 - Rolling back with --restart-services is refused without --yes_

- Given two registered runtimes with the second active after the first
- When the user tries to roll back restarting services without confirming
- Then the CLI refuses the restart naming rollback and the second runtime stays active

##### runtime-lifecycle-failed-marker-write-rolls-back

_runtime-lifecycle-15 - A failed marker write rolls the activation back_

- Given two registered runtimes and none active
- And the first runtime is active
- And the active runtime marker cannot be written
- When the user tries to activate the second runtime
- Then the activation is refused and the config still names the first runtime

##### runtime-lifecycle-counts-unrecorded-runtime-services

_runtime-lifecycle-16 - A server recording no runtime is counted apart_

- Given two registered runtimes and a local server recording no runtime
- When the user activates the second runtime
- Then the activation counts the server under services_with_unrecorded_runtime

##### runtime-lifecycle-yes-without-restart-services-refused

_runtime-lifecycle-17 - --yes without --restart-services is refused on activate and rollback_

- Given two registered runtimes with the second active after the first
- When the user tries to activate the first runtime with only --yes
- Then the CLI refuses the bare --yes and names --restart-services
- And the second runtime is still the one in use
- And the first runtime is still the rollback target
- When the user tries to roll back with only --yes
- Then the CLI refuses the bare --yes and names --restart-services
- And the second runtime is still the one in use
- And the first runtime is still the rollback target

##### runtime-lifecycle-failed-service-restart-is-reported

_runtime-lifecycle-18 - A refused server restart is reported and the server stays on its recorded runtime_

- Given two registered runtimes and a publicly bound local server recorded on the first
- When the user activates the second runtime restarting services with confirmation
- Then the activation fails naming the server it could not restart
- And the server is still counted as left on the first runtime
- And the switch to the second runtime was kept
- And the server record still names the first runtime

#### Stopping a managed service

##### service-stop-yes-stops-a-running-service

_service-stop-01 - `rocm services stop <id> --yes` stops a running managed service_

- Given a managed service that is running
- When the user stops it with --yes
- Then the CLI reports the service as stopped
- And the service record on disk is marked stopped

##### service-stop-confirms-a-stop-and-cleans-up

_service-stop-02 - Stopping a running managed server confirms the stop and cleans up after it_

- Given a managed server whose recorded process is running
- When the daemon's stop_server tool stops that server
- Then the tool reports the server stopped, naming the process it stopped
- And the recorded process is no longer running
- And the server's record reads stopped and names no process
- And the server's endpoint key file is gone

#### System dependency installs preserve ROCm

##### deps-guard-refuses-rocm-removal

_deps-guard-01 - Installing a dependency never silently removes ROCm_

- Given a machine with a registered ROCm runtime
- And installing OpenMPI would remove the ROCm packages
- When the user installs the vLLM engine and approves system changes
- Then the CLI refuses instead of removing them
- And it does so before changing anything on the system
- And it lists every ROCm package that would have been removed

#### The ROCm Doctor skill's instructions match the CLI they drive

##### skill-catalog-ids-match-cli

_skill-01 - Every remediation the skill documents is one the CLI still offers_

- Given the ROCm Doctor skill as it is published
- When an agent asks the CLI which remediations it knows
- Then the skill and the CLI describe the same set of remediations

##### skill-auto-fix-set-matches-cli

_skill-02 - The skill agrees with the CLI about which remediations the CLI will run itself_

- Given the ROCm Doctor skill as it is published
- When an agent asks the CLI which remediations it knows
- Then the skill and the CLI agree on which ones the CLI applies without help

##### skill-os-scope-matches-cli

_skill-03 - The skill agrees with the CLI about which machines each remediation applies to_

- Given the ROCm Doctor skill as it is published
- When an agent asks the CLI which remediations it knows
- Then the skill and the CLI agree on which machines each remediation is for

##### skill-diagnosis-matches-what-the-skill-documents

_skill-04 - A diagnosis carries everything the skill tells an agent to read_

- Given the ROCm Doctor skill as it is published
- And a user who reports a recognised ROCm failure
- When an agent asks the CLI to diagnose that report for tooling
- Then the diagnosis carries every field the skill names
- And its confidence thresholds are the ones the skill reasons about

##### skill-examine-verdicts-are-documented

_skill-05 - Inspecting the machine returns a verdict the skill documents_

- Given the ROCm Doctor skill as it is published
- When an agent inspects the machine for tooling
- Then the inspection succeeds whatever it finds
- And its verdict is one the skill documents

##### skill-escalation-target-matches-cli

_skill-06 - The upstream tracker the CLI hands back is one the skill documents_

- Given the ROCm Doctor skill as it is published
- And a user who reports a failure with no catalog keyword in it
- When an agent asks the CLI to diagnose that report for tooling
- Then the CLI routes the report to a tracker the skill documents

#### TheRock "next" ROCm 10 install layout

##### therock-next-01-unpinned-release-stays-canonical

_therock-next-01 - An unpinned release install stays on the canonical multi-arch source_

- Given a canonical release pip index fixture and a ROCm 10 pip index fixture
- When the user previews a wheel SDK install for arch gfx1200 with no version pin
- Then the preview resolves the canonical release pip index
- And the preview reports the canonical multi-arch source layout generation
- And the preview never mentions the ROCm 10 pip index

##### therock-next-02-wheel-pins-raw-device-extras

_therock-next-02 - A pinned ROCm 10 wheel install resolves the next index with raw device extras_

- Given a canonical release pip index fixture and a ROCm 10 pip index fixture
- When the user previews a wheel SDK install for arch gfx1200 pinned to ROCm 10.0.0
- Then the preview resolves the ROCm 10 pip index
- And the preview reports the next source layout generation
- And the preview requests the gfx1200 device extras

##### therock-next-03-wheel-group-family-refused

_therock-next-03 - A pinned ROCm 10 wheel install refuses a group family label_

- Given a canonical release pip index fixture and a ROCm 10 pip index fixture
- When the user previews a wheel SDK install for family gfx120X-all pinned to ROCm 10.0.0
- Then the install fails
- And the failure asks for an exact GPU arch and names --family gfx1200

##### therock-next-04-tarball-skips-tests-sibling

_therock-next-04 - A pinned ROCm 10 tarball install skips the tests sibling_

- Given a canonical release tarball fixture and a ROCm 10 tarball fixture with a tests sibling
- When the user previews a tarball SDK install for arch gfx1200 pinned to ROCm 10.0.0
- Then the preview resolves the ROCm 10 tarball catalog
- And the preview reports the next source layout generation
- And the preview selects the real tarball artifact
- And the preview does not select the tests artifact

##### therock-next-05-tarball-group-family-refused

_therock-next-05 - A pinned ROCm 10 tarball install refuses a group family label_

- Given a canonical release tarball fixture and a ROCm 10 tarball fixture with a tests sibling
- When the user previews a tarball SDK install for family gfx120X-all pinned to ROCm 10.0.0
- Then the install fails
- And the failure asks for an exact GPU arch and names --family gfx1200

##### therock-next-06-base-override-requires-opt-in

_therock-next-06 - A ROCm 10 source override is ignored without explicit trust_

- Given an untrusted ROCm 10 pip base override
- When the user previews a wheel SDK install for arch gfx1200 pinned to the latest published ROCm 10 version
- Then the preview resolves the default ROCm 10 pip index
- And the preview never mentions the untrusted ROCm 10 pip index

##### therock-next-07-live-install-auto-detects-arch

_therock-next-07 - Installing the SDK from the live ROCm 10 preview source auto-detects the exact arch_

- Given a machine with no CLI-managed runtimes
- When the user installs the SDK from the ROCm 10 preview source with no family override
- Then the install used the ROCm 10 preview source
- And the install requested the device extras for this host's detected GPU
- And a runtime is registered
- And the runtime is set as active
- And the runtime includes an inference engine
- And the ROCm 10 runtime passes SDK and Torch GPU probes

##### therock-next-08-update-apply-recovers-exact-arch-from-grouped-family

_therock-next-08 - Updating a ROCm 10 wheel runtime resolves past its grouped family_

- Given a canonical release pip index fixture and a ROCm 10 pip index fixture
- And a registered ROCm 10 wheel runtime with a grouped family
- When the user previews applying the pending update to that runtime
- Then the preview requests the gfx1200 device extras with the toolchain

##### therock-next-09-live-install-reports-vllm-rocm10x-discovery-pins

_therock-next-09 - Installing vLLM against a live ROCm 10 preview runtime reports the discovery pins_

- Given a machine with no CLI-managed runtimes
- When the user installs the SDK from the ROCm 10 preview source with no family override
- Then a runtime is registered
- And the runtime is set as active
- And the runtime includes an inference engine
- And the ROCm 10 runtime provisioned a cp314 Python interpreter
- When the user reinstalls vllm
- Then the install reports the vLLM ROCm 10.x discovery pins
- Given a model is being served on GPU
- When the user sends a chat completion request
- Then the response contains a model reply
- And the response identifies the correct model

##### therock-next-09-wheel-devel-adds-the-toolchain

_therock-next-10 - A pinned ROCm 10 wheel install adds the toolchain when asked_

- Given a canonical release pip index fixture and a ROCm 10 pip index fixture
- When the user previews a wheel SDK install for arch gfx1200 pinned to ROCm 10.0.0 with the toolchain
- Then the preview resolves the ROCm 10 pip index
- And the preview requests the gfx1200 device extras with the toolchain

##### therock-next-11-older-pin-keeps-one-rocm-build

_therock-next-11 - A ROCm 10 wheel install pinned below the newest build installs only that build_

- Given a ROCm 10 pip index fixture that also publishes a newer ROCm 10 build
- When the user previews a wheel SDK install for arch gfx1200 pinned to ROCm 10.0.0
- Then the preview resolves the ROCm 10 pip index
- And every package in the preview is built for ROCm 10.0.0
- And the preview says its torchaudio is the newest build for ROCm 10.0.0 and not hardware-verified

##### therock-next-12-missing-torchaudio-build-refused

_therock-next-12 - A ROCm 10 wheel install refuses when the pinned build publishes no torchaudio_

- Given a ROCm 10 pip index fixture whose ROCm 10.0.0 torchaudio is only a wheel this host cannot install
- When the user tries to preview a wheel SDK install for arch gfx1200 pinned to ROCm 10.0.0
- Then the install fails
- And the failure says no torchaudio for ROCm 10.0.0 is published for this platform, without falling back to another

##### therock-next-13-verified-torchaudio-over-newer-rebuild

_therock-next-13 - A ROCm 10 wheel install takes the hardware-verified torchaudio over a newer rebuild_

- Given a ROCm 10 pip index fixture where several torchaudio rebuilds share one ROCm label
- When the user previews a wheel SDK install for arch gfx1200 pinned to ROCm 10.1.0
- Then the preview installs the hardware-verified torchaudio for ROCm 10.1.0, not the newer rebuild

##### therock-next-14-real-install-notes-unverified-torchaudio

_therock-next-14 - A real ROCm 10 wheel install notes an unverified torchaudio in its install log_

- Given a ROCm 10 pip index fixture that also publishes a newer ROCm 10 build
- And a registered ROCm 10 wheel runtime with a grouped family
- And that runtime is the active default
- When the user installs a wheel SDK for arch gfx1200 pinned to ROCm 10.0.0 without confirming
- Then the install is refused without replacing the active default runtime
- And the install log notes that its torchaudio is the newest build for ROCm 10.0.0 and not hardware-verified

#### Uninstall

##### uninstall-trailing-slash-link-unlinks-only

_uninstall-01 - A linked cache folder written with a trailing slash is unlinked, not emptied_

- Given the cache folder is a link to another folder holding the user's files
- When the user uninstalls only the cache, writing its folder with a trailing slash
- Then the uninstall succeeds
- And the uninstall reports the cache link as removed
- And the cache link is gone
- And the folder the link pointed to still holds the user's files

##### uninstall-dangling-link-is-removed

_uninstall-02 - A cache folder that is a broken link is listed and really removed_

- Given the cache folder is a link to a folder that no longer exists
- When the user uninstalls only the cache
- Then the uninstall succeeds
- And the uninstall reports the cache link as removed
- And the cache link is gone

##### uninstall-unreadable-root-stops-before-removing

_uninstall-03 - A cache folder that cannot be checked stops the uninstall before anything is removed_

- Given the config folder holds the user's files
- And the cache folder is reached through a link that points at itself
- When the user uninstalls the config and the cache
- Then the uninstall fails
- And the error names the cache folder it could not check
- And the config folder still holds the user's files

#### Update report

##### update-report-distinguishes-feed-status

_update-01 - The update report distinguishes configured from not-configured feeds_

- Given a machine with no managed runtimes
- When the user checks for updates
- Then the report shows there are no managed runtimes to update
- And it reports each update feed's status, marking unpublished feeds as not configured

##### update-json-reports-empty-runtimes

_update-02 - The machine-readable update check reports an empty runtimes array_

- Given a machine with no managed runtimes
- When the user checks for updates as machine-readable JSON
- Then the machine-readable check reports no runtimes to update

##### update-json-accepts-timeout-flag

_update-03 - The machine-readable update check accepts a --timeout-secs flag_

- Given a machine with no managed runtimes
- When the user checks for updates as machine-readable JSON with a 5 second timeout
- Then the machine-readable check reports no runtimes to update

##### update-dry-run-reaches-preview-path-without-apply

_update-04 - Previewing an update with --dry-run does not require --apply_

- Given a machine with no managed runtimes
- When the user previews an update
- Then the CLI refuses because no managed runtimes are registered

##### update-runtime-or-activate-without-apply-or-dry-run-is-refused

_update-05 - --runtime or --activate without --apply or --dry-run is refused_

- Given a machine with no managed runtimes
- When the user requests updating a specific runtime without --apply or --dry-run
- Then the CLI refuses because --apply or --dry-run is required with --runtime or --activate

##### update-dry-run-conflicts-with-json

_update-06 - --dry-run and --json cannot be combined_

- Given a machine with no managed runtimes
- When the user checks for updates as JSON with --dry-run
- Then the CLI refuses because --dry-run and --json cannot be combined

##### update-report-compares-versions-numerically-not-as-text

_update-07 - The update report compares catalog versions numerically, not as text_

- Given a nightly tarball catalog older than one registered runtime and newer than another
- When the user checks for updates against that catalog
- Then the report offers no update for the runtime that is ahead of the catalog
- And the report offers an update for the runtime that is behind the catalog

##### update-report-offers-nothing-when-the-catalog-is-not-newer

_update-08 - The update report offers nothing when the catalog has no newer version_

- Given a nightly tarball catalog that has no newer version for either registered runtime
- When the user checks for updates against that catalog
- Then the report calls the runtime the catalog spells differently up to date
- And the report offers no update for the four-component runtime that is ahead of the catalog

#### Working with GPU machines over a private network

##### remote-targets-lists-machines

_remote-01 - The user sees which machines could host a model_

- Given a private network with a GPU machine and a phone
- When the user asks which remote targets exist
- Then both machines are listed
- And the listing says it is not a readiness check

##### remote-targets-tag-filter

_remote-02 - The list can be narrowed to machines marked as GPU nodes_

- Given a private network with a GPU machine and a phone
- When the user asks for remote targets tagged as GPU machines
- Then only the GPU machine is listed

##### remote-targets-offline-shown

_remote-03 - A machine that is offline is still listed, marked offline_

- Given a private network whose GPU machine is offline
- When the user asks which remote targets exist
- Then the GPU machine is listed as offline

##### remote-targets-not-connected

_remote-04 - Discovery explains itself when the private network is not connected_

- Given the private network client is installed but not connected
- When the user asks which remote targets exist
- Then the user is told it is not connected and how to connect
- And the command still succeeds

##### remote-serve-unknown-machine

_remote-05 - Serving refuses a machine that is not on the private network_

- Given a private network with a GPU machine and a phone
- When the user asks to serve a model on a machine that is not there
- Then the user is told it is not on the network
- And they are pointed at the list of machines that are

##### remote-serve-offline-machine

_remote-06 - Serving refuses an offline machine instead of waiting for it_

- Given a private network whose GPU machine is offline
- When the user asks to serve a model on the GPU machine
- Then the user is told the machine is offline

##### remote-status-no-sessions

_remote-07 - The user is told when they have no remote sessions_

- When the user asks about their remote sessions
- Then the user is told there are none and how to start one

##### remote-stop-unknown-session

_remote-08 - Stopping a session that does not exist is refused_

- When the user asks to stop a remote session that does not exist
- Then the user is told no such session is recorded

##### remote-doctor-refuses-to-install

_remote-09 - Checking a machine's health never installs anything on it_

_Not run on any platform in this run._

##### remote-serve-publishes-endpoint

_remote-10 - Serving a model on another machine gives back a usable endpoint_

_Not run on any platform in this run._

##### remote-status-reports-both-halves

_remote-11 - Status reports the model and the endpoint separately_

_Not run on any platform in this run._

##### remote-attach-restores-endpoint

_remote-12 - An endpoint withdrawn behind the user's back is repairable_

_Not run on any platform in this run._

##### remote-stop-clears-both

_remote-13 - Stopping a session leaves nothing running and nothing exposed_

_Not run on any platform in this run._

##### remote-doctor-reports-remote-health

_remote-14 - Checking a remote machine reports that machine's health_

_Not run on any platform in this run._

##### remote-serve-refuses-reusing-already-serving-session

_remote-15 - Serving again on an already-serving machine is refused with a working stop command_

_Not run on any platform in this run._

