# E2E support matrix (latest nightly)

_Overwritten by the nightly workflow; do not edit by hand._

- Run: [215](https://github.com/ROCm/rocm-cli/actions/runs/50987743289)
- Commit: [`dc6b1ed348aa`](https://github.com/ROCm/rocm-cli/commit/dc6b1ed348aad210308c6dd591c27d55768252cb)
- Date: 2026-12-22 08:03 UTC

## Queue lanes

Latest finished run of the shared GPU queue on `main`: [run 50953606495](https://github.com/ROCm/rocm-cli/actions/runs/50953606495), started 2026-12-22T02:24:18Z, tested commit `dc6b1ed348aa`.

| Lane | GPU | Gate | Phase | Exit | Channels reported |
|---|---|---|---|---|---|
| mi300x | MI300X | blocking | Done | 0 | release, nightly |
| mi325x | MI325X | advisory | Done | 0 | release, nightly |
| mi350p | MI350P | advisory | Done | 0 | release, nightly |
| mi350x | MI350X | advisory | Done | 0 | release, nightly |
| mi355x | MI355X | advisory | Done | 0 | release, nightly |
| r9700s | R9700 | blocking | Done | 0 | release, nightly |
| w7900-dual | W7900 | advisory | Done | 0 | release, nightly |

The queue's own gate decides which lanes count: a lane it marks advisory is labelled `(queue, advisory)` below and is left out of the release-readiness verdict, and a blocking lane that reported no result is shown as `EMPTY` and counts as a failure there.

## E2E consolidated report

| Platform | OS | Total | Pass | Fail | Skip | Xfail | Status |
|---|---|--:|--:|--:|--:|--:|:--|
| MI300X (queue) (release)<br><sub>ROCm 10.2.0 · vLLM 0.32.1.dev0+g5df63a720.d20261204.rocm102 · lemonade 2026.47.1</sub><br><sub>GFX gfx942 · source https://stable.repo.amd.com/rocm/whl-next (next-v1)</sub> | Linux<br><sub>Ubuntu 24.04.4 LTS</sub> | 917 | 713 | 0 | 202 | 2 | PASS |
| MI300X (queue) (release)<br><sub>ROCm 10.2.0 · vLLM 0.32.1.dev0+g5df63a720.d20261204.rocm102 · lemonade 2026.47.1</sub><br><sub>GFX gfx942 · source https://stable.repo.amd.com/rocm/whl-next (next-v1)</sub> | Linux<br><sub>Ubuntu 24.04.4 LTS</sub> | 917 | 738 | 0 | 177 | 2 | PASS |
| MI325X (queue, advisory) (release)<br><sub>ROCm 10.2.0 · vLLM 0.32.1.dev0+g5df63a720.d20261204.rocm102 · lemonade 2026.47.1</sub><br><sub>GFX gfx942 · source https://stable.repo.amd.com/rocm/whl-next (next-v1)</sub> | Linux<br><sub>Ubuntu 24.04.4 LTS</sub> | 917 | 713 | 0 | 202 | 2 | PASS |
| MI325X (queue, advisory) (release)<br><sub>ROCm 10.2.0 · vLLM 0.32.1.dev0+g5df63a720.d20261204.rocm102 · lemonade 2026.47.1</sub><br><sub>GFX gfx942 · source https://stable.repo.amd.com/rocm/whl-next (next-v1)</sub> | Linux<br><sub>Ubuntu 24.04.4 LTS</sub> | 917 | 738 | 0 | 177 | 2 | PASS |
| MI350P (queue, advisory) (release)<br><sub>ROCm 10.2.0 · vLLM 0.32.1.dev0+g5df63a720.d20261204.rocm102 · lemonade 2026.47.1</sub><br><sub>GFX gfx950 · source https://stable.repo.amd.com/rocm/whl-next (next-v1)</sub> | Linux<br><sub>Ubuntu 24.04.4 LTS</sub> | 917 | 713 | 0 | 202 | 2 | PASS |
| MI350P (queue, advisory) (release)<br><sub>ROCm 10.2.0 · vLLM 0.32.1.dev0+g5df63a720.d20261204.rocm102 · lemonade 2026.47.1</sub><br><sub>GFX gfx950 · source https://stable.repo.amd.com/rocm/whl-next (next-v1)</sub> | Linux<br><sub>Ubuntu 24.04.4 LTS</sub> | 917 | 738 | 0 | 177 | 2 | PASS |
| MI350X (queue, advisory) (release)<br><sub>ROCm 10.2.0 · vLLM 0.32.1.dev0+g5df63a720.d20261204.rocm102 · lemonade 2026.47.1</sub><br><sub>GFX gfx950 · source https://stable.repo.amd.com/rocm/whl-next (next-v1)</sub> | Linux<br><sub>Ubuntu 24.04.4 LTS</sub> | 917 | 713 | 0 | 202 | 2 | PASS |
| MI350X (queue, advisory) (release)<br><sub>ROCm 10.2.0 · vLLM 0.32.1.dev0+g5df63a720.d20261204.rocm102 · lemonade 2026.47.1</sub><br><sub>GFX gfx950 · source https://stable.repo.amd.com/rocm/whl-next (next-v1)</sub> | Linux<br><sub>Ubuntu 24.04.4 LTS</sub> | 917 | 738 | 0 | 177 | 2 | PASS |
| MI355X (queue, advisory) (release)<br><sub>ROCm 10.2.0 · vLLM 0.32.1.dev0+g5df63a720.d20261204.rocm102 · lemonade 2026.47.1</sub><br><sub>GFX gfx950 · source https://stable.repo.amd.com/rocm/whl-next (next-v1)</sub> | Linux<br><sub>Ubuntu 24.04.4 LTS</sub> | 917 | 713 | 0 | 202 | 2 | PASS |
| MI355X (queue, advisory) (release)<br><sub>ROCm 10.2.0 · vLLM 0.32.1.dev0+g5df63a720.d20261204.rocm102 · lemonade 2026.47.1</sub><br><sub>GFX gfx950 · source https://stable.repo.amd.com/rocm/whl-next (next-v1)</sub> | Linux<br><sub>Ubuntu 24.04.4 LTS</sub> | 917 | 738 | 0 | 177 | 2 | PASS |
| R9700 (queue) (release)<br><sub>ROCm 10.2.0 · lemonade 2026.47.1</sub><br><sub>GFX gfx1201 · source https://stable.repo.amd.com/rocm/whl-next (next-v1)</sub> | Linux<br><sub>Ubuntu 24.04.4 LTS</sub> | 917 | 728 | 0 | 187 | 2 | PASS |
| R9700 (queue) (release)<br><sub>ROCm 10.2.0 · lemonade 2026.47.1</sub><br><sub>GFX gfx1201 · source https://stable.repo.amd.com/rocm/whl-next (next-v1)</sub> | Linux<br><sub>Ubuntu 24.04.4 LTS</sub> | 917 | 728 | 0 | 187 | 2 | PASS |
| Strix Halo (release)<br><sub>ROCm 10.2.0 · lemonade 2026.47.1</sub><br><sub>GFX gfx1151 · source https://stable.repo.amd.com/rocm/whl-next (next-v1)</sub> | Ubuntu<br><sub>Ubuntu 24.04.5 LTS</sub> | 917 | 732 | 1 | 182 | 2 | FAIL |
| Strix Halo (release)<br><sub>ROCm 10.2.0 · lemonade 2026.47.1</sub><br><sub>GFX gfx1151 · source https://stable.repo.amd.com/rocm/whl-next (next-v1)</sub> | Ubuntu<br><sub>Ubuntu 24.04.5 LTS</sub> | 917 | 733 | 0 | 182 | 2 | PASS |
| Strix Halo (nightly)<br><sub>ROCm 10.4.0a20261222 · lemonade 2026.47.1</sub><br><sub>GFX gfx1151 · source https://nightly.repo.amd.com/rocm/whl-next (next-v1)</sub> | WSL2<br><sub>Ubuntu 24.04.5 LTS</sub> | 917 | 723 | 0 | 192 | 2 | PASS |
| Strix Halo (release)<br><sub>ROCm 10.2.0 · lemonade 2026.47.1</sub><br><sub>GFX gfx1151 · source https://stable.repo.amd.com/rocm/whl-next (next-v1)</sub> | WSL2<br><sub>Ubuntu 24.04.5 LTS</sub> | 917 | 723 | 0 | 192 | 2 | PASS |
| Strix Halo (release)<br><sub>ROCm 10.2.0 · lemonade 2026.47.1</sub><br><sub>GFX gfx1151 · source https://stable.repo.amd.com/rocm/whl-next (next-v1)</sub> | Windows | 917 | 368 | 0 | 546 | 3 | PASS |
| Strix Halo (release)<br><sub>ROCm 10.2.0 · lemonade 2026.47.1</sub><br><sub>GFX gfx1151 · source https://stable.repo.amd.com/rocm/whl-next (next-v1)</sub> | Windows | 917 | 368 | 0 | 546 | 3 | PASS |
| W7900 (queue, advisory) (release)<br><sub>ROCm 10.2.0 · lemonade 2026.47.1</sub><br><sub>GFX gfx1100 · source https://stable.repo.amd.com/rocm/whl-next (next-v1)</sub> | Linux<br><sub>Ubuntu 24.04.4 LTS</sub> | 917 | 728 | 0 | 187 | 2 | PASS |
| W7900 (queue, advisory) (release)<br><sub>ROCm 10.2.0 · lemonade 2026.47.1</sub><br><sub>GFX gfx1100 · source https://stable.repo.amd.com/rocm/whl-next (next-v1)</sub> | Linux<br><sub>Ubuntu 24.04.4 LTS</sub> | 917 | 728 | 0 | 187 | 2 | PASS |
| **Total** | | 18340 | 13814 | 1 | 4483 | 42 | |

**Mock** runs the real `rocm` CLI, but fakes the inference backend: instead of downloading a runtime and launching a real engine (vLLM/lemonade) on a GPU, a tiny in-process HTTP server stands in for the OpenAI-compatible endpoint that engine would expose (`/v1/models`, `/v1/chat/completions`). This exercises CLI behaviour — alias resolution, service discovery, chat forwarding — with no GPU, no model download, and no engine process, so it runs on a GitHub-hosted runner. It **gates the PR**: it runs on every push, and if it fails the PR's required check goes red and the PR cannot merge. **Every other platform** is a real self-hosted GPU host running real engines — the rows below are the list, so naming them here would only go stale as lanes are added. They are **non-blocking**: they still run and are reported here, but a failure does NOT block the PR from merging (the hardware/runners are still being proven out, so their results are informational rather than a merge gate).

Column meanings: **Pass** = scenarios that passed as expected; **Xfail** = known bugs that failed as expected (healthy — the bug still reproduces); **Skip** = not applicable on this platform (e.g. a GPU-only scenario on Mock); **Fail** = unexpected — a scenario that should pass but failed, or a known bug that unexpectedly passed (its tag is now stale). **Status** is PASS unless a platform has any Fail, or the harness failed its lane check after the run (listed under Needs attention: platforms).

### Expectation grid (scenario × platform)

_✅ pass · ✗ known bug, failed as expected (xfail) · n/a not applicable here · ❌FAIL regression · ⚠️XPASS bug fixed here (stale entry) · ✅XPASS (flaky) known flaky bug passed this run · ⚠️n/a-ran ran despite being marked n/a · ⚠️no-result expected to run but no result recorded · · no data._

#### A local server record held by a process rocm cannot query

| Scenario | Strix Halo Ubuntu (release)<br><sub>lemonade</sub> | Strix Halo Windows (release)<br><sub>lemonade</sub> | Strix Halo WSL2 (nightly)<br><sub>lemonade</sub> | Strix Halo WSL2 (release)<br><sub>lemonade</sub> | MI300X (queue) Linux (release)<br><sub>vllm</sub> | MI300X (queue) Linux (release)<br><sub>vllm</sub> | MI325X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI325X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI350P (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI350P (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI350X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI350X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI355X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI355X (queue, advisory) Linux (release)<br><sub>vllm</sub> | R9700 (queue) Linux (release)<br><sub>lemonade</sub> | R9700 (queue) Linux (release)<br><sub>lemonade</sub> | W7900 (queue, advisory) Linux (release)<br><sub>lemonade</sub> | W7900 (queue, advisory) Linux (release)<br><sub>lemonade</sub> |
|---|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
| service-unqueryable-01 - A record whose process cannot be queried is stopped as unverified, refused by remove, and cleared by remove --force<br>[`service-unqueryable-remove-force-clears-an-unverified-record`](#service-unqueryable-remove-force-clears-an-unverified-record) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| service-unqueryable-02 - --force is refused for a record whose process is confirmed running<br>[`service-unqueryable-force-never-passes-a-running-process`](#service-unqueryable-force-never-passes-a-running-process) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |

#### Artifact prefetch cleanup

| Scenario | Strix Halo Ubuntu (release)<br><sub>lemonade</sub> | Strix Halo Windows (release)<br><sub>lemonade</sub> | Strix Halo WSL2 (nightly)<br><sub>lemonade</sub> | Strix Halo WSL2 (release)<br><sub>lemonade</sub> | MI300X (queue) Linux (release)<br><sub>vllm</sub> | MI300X (queue) Linux (release)<br><sub>vllm</sub> | MI325X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI325X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI350P (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI350P (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI350X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI350X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI355X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI355X (queue, advisory) Linux (release)<br><sub>vllm</sub> | R9700 (queue) Linux (release)<br><sub>lemonade</sub> | R9700 (queue) Linux (release)<br><sub>lemonade</sub> | W7900 (queue, advisory) Linux (release)<br><sub>lemonade</sub> | W7900 (queue, advisory) Linux (release)<br><sub>lemonade</sub> |
|---|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
| artifact-prefetch-01 - A failed artifact cache write leaves no temporary marker<br>[`artifact-prefetch-failed-marker-leaves-no-temp`](#artifact-prefetch-failed-marker-leaves-no-temp) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |

#### Automation watchers

| Scenario | Strix Halo Ubuntu (release)<br><sub>lemonade</sub> | Strix Halo Windows (release)<br><sub>lemonade</sub> | Strix Halo WSL2 (nightly)<br><sub>lemonade</sub> | Strix Halo WSL2 (release)<br><sub>lemonade</sub> | MI300X (queue) Linux (release)<br><sub>vllm</sub> | MI300X (queue) Linux (release)<br><sub>vllm</sub> | MI325X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI325X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI350P (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI350P (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI350X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI350X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI355X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI355X (queue, advisory) Linux (release)<br><sub>vllm</sub> | R9700 (queue) Linux (release)<br><sub>lemonade</sub> | R9700 (queue) Linux (release)<br><sub>lemonade</sub> | W7900 (queue, advisory) Linux (release)<br><sub>lemonade</sub> | W7900 (queue, advisory) Linux (release)<br><sub>lemonade</sub> |
|---|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
| automations-01 - Enabling a watcher confirms its mode<br>[`automations-enable-confirms-mode`](#automations-enable-confirms-mode) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| automations-02 - Disabling a watcher is confirmed<br>[`automations-disable-confirmed`](#automations-disable-confirmed) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| automations-03 - Enabling an unknown watcher is refused<br>[`automations-enable-unknown-refused`](#automations-enable-unknown-refused) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| automations-04 - Enabling during an in-flight daemon spawn starts no second daemon<br>[`automations-autostart-defers-during-spawn-window`](#automations-autostart-defers-during-spawn-window) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| automations-05 - A pending artifact-download proposal shows its approved cap in binary units<br>[`automations-proposal-size-uses-binary-units`](#automations-proposal-size-uses-binary-units) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| automations-06 - Listing automations tolerates a torn audit-log tail<br>[`automations-tolerates-torn-audit-tail`](#automations-tolerates-torn-audit-tail) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| automations-07 - A full audit log is set aside and its recent history stays visible<br>[`automations-audit-log-rotates-at-cap`](#automations-audit-log-rotates-at-cap) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| automations-08 - Approving a proposal trims old review history but keeps older pending proposals<br>[`automations-review-compaction-keeps-pending`](#automations-review-compaction-keeps-pending) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| automations-09 - A further rotation shifts the whole chain and drops the oldest generation<br>[`automations-rotation-chain-shifts-and-drops-oldest`](#automations-rotation-chain-shifts-and-drops-oldest) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| automations-10 - A command still records its audit event when the torn audit log cannot be replaced<br>[`automations-torn-audit-tail-repaired-when-log-cannot-be-replaced`](#automations-torn-audit-tail-repaired-when-log-cannot-be-replaced) | ✅ | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| automations-11 - The background helper stops on its own once no watcher is enabled<br>[`automations-helper-stops-when-no-watcher-is-enabled`](#automations-helper-stops-when-no-watcher-is-enabled) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| automations-12 - A repeated thermal alert queues no second stop request while the first waits behind newer proposals<br>[`automations-thermal-stop-not-requeued-behind-newer-proposals`](#automations-thermal-stop-not-requeued-behind-newer-proposals) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |

#### Benchmarking a served endpoint

| Scenario | Strix Halo Ubuntu (release)<br><sub>lemonade</sub> | Strix Halo Windows (release)<br><sub>lemonade</sub> | Strix Halo WSL2 (nightly)<br><sub>lemonade</sub> | Strix Halo WSL2 (release)<br><sub>lemonade</sub> | MI300X (queue) Linux (release)<br><sub>vllm</sub> | MI300X (queue) Linux (release)<br><sub>vllm</sub> | MI325X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI325X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI350P (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI350P (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI350X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI350X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI355X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI355X (queue, advisory) Linux (release)<br><sub>vllm</sub> | R9700 (queue) Linux (release)<br><sub>lemonade</sub> | R9700 (queue) Linux (release)<br><sub>lemonade</sub> | W7900 (queue, advisory) Linux (release)<br><sub>lemonade</sub> | W7900 (queue, advisory) Linux (release)<br><sub>lemonade</sub> |
|---|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
| bench-01 - Benchmarking a running server reports measured throughput<br>[`bench-load-reports-throughput`](#bench-load-reports-throughput) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| bench-02 - A plain host address is accepted and still reaches the server<br>[`bench-load-accepts-plain-address`](#bench-load-accepts-plain-address) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| bench-03 - A benchmark whose every request is rejected fails loudly<br>[`bench-load-surfaces-failures`](#bench-load-surfaces-failures) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| bench-04 - The recorded CSV row carries the engine and per-output-token latency<br>[`bench-load-records-engine-and-tpot`](#bench-load-records-engine-and-tpot) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| bench-05 - Appending over results that predate the engine column warns about the split<br>[`bench-load-warns-on-engine-split`](#bench-load-warns-on-engine-split) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| bench-06 - Benchmarking a really served model reports throughput<br>[`bench-load-real-serve`](#bench-load-real-serve) | ✅ | ✅ | n/a | n/a | n/a | ✅ | n/a | ✅ | n/a | ✅ | n/a | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ |

#### Chat and endpoint detection

| Scenario | Strix Halo Ubuntu (release)<br><sub>lemonade</sub> | Strix Halo Windows (release)<br><sub>lemonade</sub> | Strix Halo WSL2 (nightly)<br><sub>lemonade</sub> | Strix Halo WSL2 (release)<br><sub>lemonade</sub> | MI300X (queue) Linux (release)<br><sub>vllm</sub> | MI300X (queue) Linux (release)<br><sub>vllm</sub> | MI325X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI325X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI350P (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI350P (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI350X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI350X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI355X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI355X (queue, advisory) Linux (release)<br><sub>vllm</sub> | R9700 (queue) Linux (release)<br><sub>lemonade</sub> | R9700 (queue) Linux (release)<br><sub>lemonade</sub> | W7900 (queue, advisory) Linux (release)<br><sub>lemonade</sub> | W7900 (queue, advisory) Linux (release)<br><sub>lemonade</sub> |
|---|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
| chat-01 - A served model is discoverable through the services list<br>[`chat-served-model-discoverable`](#chat-served-model-discoverable) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| chat-02 - The privacy notice is shown before using a local endpoint<br>[`chat-privacy-notice-accurate`](#chat-privacy-notice-accurate) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| chat-03 - Interactive chat uses a running managed model<br>[`chat-managed-model-interactive`](#chat-managed-model-interactive) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| chat-04 - The assistant is told what machine it is running on<br>[`chat-assistant-is-told-which-machine-it-is-on`](#chat-assistant-is-told-which-machine-it-is-on) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| chat-05 - A served model's endpoint is shown in the services list<br>[`chat-endpoint-shown-in-services`](#chat-endpoint-shown-in-services) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| chat-06 - Chat requests that include tool definitions are accepted<br>[`chat-tool-definitions-accepted`](#chat-tool-definitions-accepted) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| chat-07 - End-to-end chat through a locally served model<br>[`chat-end-to-end-local-model`](#chat-end-to-end-local-model) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| chat-08 - The chat CLI answers a one-shot prompt against a local server<br>[`chat-cli-oneshot-prompt`](#chat-cli-oneshot-prompt) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| chat-09 - The chat CLI reads a one-shot prompt from stdin<br>[`chat-cli-stdin-prompt`](#chat-cli-stdin-prompt) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| chat-10 - A vague request approved with --yes consults the planning assistant once<br>[`chat-freeform-yes-plans-once`](#chat-freeform-yes-plans-once) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| chat-11 - Asking the chat assistant to plan a vague request consults the planning assistant once<br>[`chat-assistant-plan-tool-plans-once`](#chat-assistant-plan-tool-plans-once) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| chat-12 - A client asking for a vague request to be planned gets the same plan as text and as action<br>[`chat-plan-tool-text-matches-action`](#chat-plan-tool-text-matches-action) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| chat-13 - A plan that serves on the CPU is refused, not shown<br>[`chat-planning-assistant-cpu-serve-refused`](#chat-planning-assistant-cpu-serve-refused) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| chat-14 - A plan that binds the server publicly is refused, not shown<br>[`chat-planning-assistant-public-bind-serve-refused`](#chat-planning-assistant-public-bind-serve-refused) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| chat-15 - A plan that binds a non-local host is refused, not shown<br>[`chat-planning-assistant-non-local-host-serve-refused`](#chat-planning-assistant-non-local-host-serve-refused) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| chat-16 - A plan that serves in the foreground is refused, not shown<br>[`chat-planning-assistant-unmanaged-serve-refused`](#chat-planning-assistant-unmanaged-serve-refused) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| chat-17 - A tool call carrying two sets of arguments is refused before any approval prompt<br>[`chat-ambiguous-tool-call-refused-before-approval`](#chat-ambiguous-tool-call-refused-before-approval) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| chat-18 - A whole tool-call request handed to the CLI runs the tool it names<br>[`chat-mcp-call-runs-a-whole-tool-call-request`](#chat-mcp-call-runs-a-whole-tool-call-request) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| chat-19 - A direct tool request carrying two sets of arguments is refused and runs nothing<br>[`chat-mcp-call-refuses-two-sets-of-arguments`](#chat-mcp-call-refuses-two-sets-of-arguments) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| chat-20 - Asking what models this machine can run shows the deterministic ROCm CLI summary<br>[`chat-model-question-shows-the-rocm-cli-summary`](#chat-model-question-shows-the-rocm-cli-summary) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| chat-21 - The chat CLI shows a reply's hidden text instead of passing on its escape sequences<br>[`chat-cli-reply-escapes-stripped`](#chat-cli-reply-escapes-stripped) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| chat-22 - A folder the chat assistant chose that a Windows shell would split is refused, not offered to paste<br>[`chat-assistant-value-unsafe-to-paste-refused`](#chat-assistant-value-unsafe-to-paste-refused) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| chat-23 - A plan for the chat assistant's request that names a folder a Windows shell would split is refused, not shown<br>[`chat-assistant-plan-unsafe-to-paste-refused`](#chat-assistant-plan-unsafe-to-paste-refused) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| chat-24 - A request larger than the model's context window is explained in plain language<br>[`chat-context-overflow-is-explained-in-plain-language`](#chat-context-overflow-is-explained-in-plain-language) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| chat-25 - The chat talks to the served model, not the first one the server lists<br>[`chat-talks-to-the-served-model-not-the-first-listed`](#chat-talks-to-the-served-model-not-the-first-listed) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| chat-26 - A ready server that is not the built-in assistant is named, with the command that uses it<br>[`chat-local-ready-other-server-is-named`](#chat-local-ready-other-server-is-named) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| chat-27 - With no local server running the chat CLI fails and says no local assistant is running<br>[`chat-local-no-server-fails`](#chat-local-no-server-fails) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| chat-28 - With ROCm tools and a ready server that is not the built-in assistant, the advice drops --tools and says why<br>[`chat-local-ready-other-server-with-tools`](#chat-local-ready-other-server-with-tools) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| chat-29 - Naming a model no ready server serves lists the servers that are ready<br>[`chat-local-unserved-model-lists-ready-servers`](#chat-local-unserved-model-lists-ready-servers) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| chat-30 - With ROCm tools and --model naming a ready server, the advice says --tools uses only the built-in assistant<br>[`chat-local-tools-ignores-a-ready-model`](#chat-local-tools-ignores-a-ready-model) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| chat-31 - The chat names the model it is connected to<br>[`chat-names-the-connected-model`](#chat-names-the-connected-model) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| chat-32 - Interactive chat says --provider is not applied and how to switch<br>[`chat-interactive-notes-unapplied-provider-flag`](#chat-interactive-notes-unapplied-provider-flag) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| chat-33 - Detecting and accepting a different local engine renames the tab to that engine's model<br>[`chat-local-engine-switch-renames-the-tab`](#chat-local-engine-switch-renames-the-tab) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| chat-34 - An endpoint that never reports a model is captioned as unreported<br>[`chat-unreported-model-is-captioned-as-unresolved`](#chat-unreported-model-is-captioned-as-unresolved) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| chat-35 - A model name too long for the terminal is shortened rather than dropped<br>[`chat-long-model-name-is-shortened-not-dropped`](#chat-long-model-name-is-shortened-not-dropped) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| chat-36 - Returning to the Chat view reports a model that stopped while the user was away<br>[`chat-stopped-model-reported-on-return`](#chat-stopped-model-reported-on-return) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| chat-37 - A message to a stopped model is refused rather than failing against it<br>[`chat-stopped-model-refuses-the-message`](#chat-stopped-model-refuses-the-message) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| chat-38 - A /chat command to a stopped model is refused like any other message<br>[`chat-stopped-model-refuses-the-slash-command`](#chat-stopped-model-refuses-the-slash-command) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| chat-39 - A one-shot request larger than the model's context window is explained in plain language<br>[`chat-one-shot-context-overflow-is-explained-in-plain-language`](#chat-one-shot-context-overflow-is-explained-in-plain-language) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |

#### ComfyUI install reports progress, makes failures actionable and preserves the runtime

| Scenario | Strix Halo Ubuntu (release)<br><sub>lemonade</sub> | Strix Halo Windows (release)<br><sub>lemonade</sub> | Strix Halo WSL2 (nightly)<br><sub>lemonade</sub> | Strix Halo WSL2 (release)<br><sub>lemonade</sub> | MI300X (queue) Linux (release)<br><sub>vllm</sub> | MI300X (queue) Linux (release)<br><sub>vllm</sub> | MI325X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI325X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI350P (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI350P (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI350X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI350X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI355X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI355X (queue, advisory) Linux (release)<br><sub>vllm</sub> | R9700 (queue) Linux (release)<br><sub>lemonade</sub> | R9700 (queue) Linux (release)<br><sub>lemonade</sub> | W7900 (queue, advisory) Linux (release)<br><sub>lemonade</sub> | W7900 (queue, advisory) Linux (release)<br><sub>lemonade</sub> |
|---|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
| comfyui-01 - A failed dependency install names the log it wrote<br>[`comfyui-uv-install-failure-names-log`](#comfyui-uv-install-failure-names-log) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| comfyui-02 - A dependency install streams progress output<br>[`comfyui-uv-install-progress-streamed`](#comfyui-uv-install-progress-streamed) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| comfyui-03 - ComfyUI install refuses an ambiguous runtime choice and names every remediation<br>[`comfyui-ambiguous-runtime-actionable`](#comfyui-ambiguous-runtime-actionable) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| comfyui-04 - The source-archive download spinner renders progress and clears on completion<br>[`comfyui-source-download-shows-live-progress`](#comfyui-source-download-shows-live-progress) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| comfyui-05 - Reinstalling ComfyUI replaces its code and keeps the user's own files<br>[`comfyui-reinstall-keeps-user-data`](#comfyui-reinstall-keeps-user-data) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| comfyui-06 - A ComfyUI reinstall whose download fails leaves the existing install untouched<br>[`comfyui-reinstall-failed-download-changes-nothing`](#comfyui-reinstall-failed-download-changes-nothing) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| comfyui-07 - A ComfyUI reinstall dry run says what it replaces and keeps<br>[`comfyui-reinstall-dry-run-names-kept-folders`](#comfyui-reinstall-dry-run-names-kept-folders) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| comfyui-08 - A ComfyUI reinstall waits until the running ComfyUI is stopped<br>[`comfyui-reinstall-refused-while-running`](#comfyui-reinstall-refused-while-running) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| comfyui-09 - ComfyUI will not start a half-replaced install until the reinstall is finished<br>[`comfyui-interrupted-reinstall-blocks-start`](#comfyui-interrupted-reinstall-blocks-start) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| comfyui-10 - Reinstalling ComfyUI renames a folder of the user's that the new release also ships<br>[`comfyui-reinstall-sets-aside-colliding-entry`](#comfyui-reinstall-sets-aside-colliding-entry) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| comfyui-11 - A ComfyUI reinstall that fails after replacing the code says what it replaced and how to finish<br>[`comfyui-reinstall-failing-after-swap-names-the-finish`](#comfyui-reinstall-failing-after-swap-names-the-finish) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| comfyui-12 - A ComfyUI started while a reinstall downloads stops the reinstall before it replaces any code<br>[`comfyui-reinstall-rechecks-running-before-swap`](#comfyui-reinstall-rechecks-running-before-swap) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| comfyui-13 - A ComfyUI reinstall whose download is not a ComfyUI release leaves the install untouched<br>[`comfyui-reinstall-rejects-download-without-main-py`](#comfyui-reinstall-rejects-download-without-main-py) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| comfyui-14 - Installing ComfyUI does not replace the ROCm runtime with a CUDA one<br>[`comfyui-install-preserves-the-rocm-runtime`](#comfyui-install-preserves-the-rocm-runtime) | ✅ | n/a | n/a | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| comfyui-15 - A ComfyUI install preview finds the runtime setup created without writing the registry<br>[`comfyui-install-finds-the-runtime-setup-created`](#comfyui-install-finds-the-runtime-setup-created) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| comfyui-16 - A ComfyUI install restores the registry entry of the runtime setup created<br>[`comfyui-install-restores-the-runtime-setup-created`](#comfyui-install-restores-the-runtime-setup-created) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| comfyui-17 - The install command a ComfyUI install preview prints works from the state the preview left<br>[`comfyui-install-preview-command-works-as-printed`](#comfyui-install-preview-command-works-as-printed) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| comfyui-18 - The install command a ComfyUI install preview prints reports a registry that cannot take the runtime back<br>[`comfyui-install-reports-a-registry-it-cannot-write`](#comfyui-install-reports-a-registry-it-cannot-write) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| comfyui-19 - A setup runtime that is no longer usable does not stop a ComfyUI install that has one ready runtime<br>[`comfyui-install-uses-the-ready-runtime-beside-an-unusable-setup-runtime`](#comfyui-install-uses-the-ready-runtime-beside-an-unusable-setup-runtime) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| comfyui-20 - ComfyUI status, logs and stop keep working when rocm-cli's record of the ComfyUI it started cannot be parsed<br>[`comfyui-unreadable-run-record-keeps-status-logs-and-stop-working`](#comfyui-unreadable-run-record-keeps-status-logs-and-stop-working) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| comfyui-21 - ComfyUI stop keeps an unreadable record while something answers on ComfyUI's default address<br>[`comfyui-unreadable-run-record-kept-while-something-answers`](#comfyui-unreadable-run-record-kept-while-something-answers) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| comfyui-22 - The assistant's summary calls a ComfyUI rocm-cli did not start running<br>[`comfyui-assistant-summary-running-outside-rocm-cli`](#comfyui-assistant-summary-running-outside-rocm-cli) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| comfyui-23 - A ComfyUI install keeps the triton a runtime holds when torch requires another<br>[`comfyui-install-keeps-the-triton-the-runtime-holds`](#comfyui-install-keeps-the-triton-the-runtime-holds) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| comfyui-24 - ComfyUI started on the managed ROCm runtime runs on the AMD GPU and draws a picture<br>[`comfyui-runs-on-the-amd-gpu-and-draws-a-picture`](#comfyui-runs-on-the-amd-gpu-and-draws-a-picture) | ✅ | ✅ | n/a | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| comfyui-25 - A GPU check that never finishes ends `rocm comfyui start` with an error and leaves nothing running<br>[`comfyui-gpu-check-that-never-finishes-ends-start`](#comfyui-gpu-check-that-never-finishes-ends-start) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |

#### Configuration mutations

| Scenario | Strix Halo Ubuntu (release)<br><sub>lemonade</sub> | Strix Halo Windows (release)<br><sub>lemonade</sub> | Strix Halo WSL2 (nightly)<br><sub>lemonade</sub> | Strix Halo WSL2 (release)<br><sub>lemonade</sub> | MI300X (queue) Linux (release)<br><sub>vllm</sub> | MI300X (queue) Linux (release)<br><sub>vllm</sub> | MI325X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI325X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI350P (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI350P (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI350X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI350X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI355X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI355X (queue, advisory) Linux (release)<br><sub>vllm</sub> | R9700 (queue) Linux (release)<br><sub>lemonade</sub> | R9700 (queue) Linux (release)<br><sub>lemonade</sub> | W7900 (queue, advisory) Linux (release)<br><sub>lemonade</sub> | W7900 (queue, advisory) Linux (release)<br><sub>lemonade</sub> |
|---|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
| config-01 - Setting and clearing the default engine is confirmed<br>[`config-default-engine-set-and-cleared`](#config-default-engine-set-and-cleared) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| config-02 - Setting and clearing the default runtime is confirmed<br>[`config-default-runtime-set-and-cleared`](#config-default-runtime-set-and-cleared) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| config-03 - Choosing a telemetry mode is confirmed with its policy<br>[`config-telemetry-mode-confirmed`](#config-telemetry-mode-confirmed) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| config-04 - Choosing a permissions mode is confirmed<br>[`config-permissions-mode-confirmed`](#config-permissions-mode-confirmed) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| config-05 - Configuring an engine requires a target<br>[`config-set-engine-requires-target`](#config-set-engine-requires-target) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| config-06 - Enabling and disabling a cloud provider is confirmed<br>[`config-provider-enable-disable`](#config-provider-enable-disable) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| config-07 - The always-on local provider cannot be toggled as a cloud provider<br>[`config-local-provider-not-toggleable`](#config-local-provider-not-toggleable) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| config-08 - Saving a provider key without secure storage fails without leaking the key<br>[`config-provider-key-no-secret-storage`](#config-provider-key-no-secret-storage) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| config-09 - A settings file the CLI cannot read stops it instead of hiding the user's runtimes<br>[`config-unreadable-settings-not-guessed`](#config-unreadable-settings-not-guessed) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| config-10 - Changing a setting keeps a private settings file private<br>[`config-save-keeps-a-private-settings-file-private`](#config-save-keeps-a-private-settings-file-private) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| config-11 - Changing a setting through a linked settings file keeps the link<br>[`config-save-keeps-a-linked-settings-file-linked`](#config-save-keeps-a-linked-settings-file-linked) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| config-12 - Settings changed by commands running at the same time are all kept<br>[`config-concurrent-changes-all-kept`](#config-concurrent-changes-all-kept) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |

#### Diagnosing failures and listing fixes

| Scenario | Strix Halo Ubuntu (release)<br><sub>lemonade</sub> | Strix Halo Windows (release)<br><sub>lemonade</sub> | Strix Halo WSL2 (nightly)<br><sub>lemonade</sub> | Strix Halo WSL2 (release)<br><sub>lemonade</sub> | MI300X (queue) Linux (release)<br><sub>vllm</sub> | MI300X (queue) Linux (release)<br><sub>vllm</sub> | MI325X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI325X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI350P (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI350P (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI350X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI350X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI355X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI355X (queue, advisory) Linux (release)<br><sub>vllm</sub> | R9700 (queue) Linux (release)<br><sub>lemonade</sub> | R9700 (queue) Linux (release)<br><sub>lemonade</sub> | W7900 (queue, advisory) Linux (release)<br><sub>lemonade</sub> | W7900 (queue, advisory) Linux (release)<br><sub>lemonade</sub> |
|---|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
| diagnose-01 - Diagnosing a recognised failure reports a likely cause and a fix<br>[`diagnose-matches-known-symptom`](#diagnose-matches-known-symptom) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-02 - Diagnosing any failure always gives the user a way to escalate<br>[`diagnose-always-offers-a-way-forward`](#diagnose-always-offers-a-way-forward) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-03 - A diagnosis is available in machine-readable form for tooling<br>[`diagnose-json-has-match-flag`](#diagnose-json-has-match-flag) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-04 - The user can see every fix the CLI knows how to apply<br>[`diagnose-fix-lists-known-recipes`](#diagnose-fix-lists-known-recipes) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-05 - Previewing a fix explains the change without making it<br>[`diagnose-fix-dry-run-changes-nothing`](#diagnose-fix-dry-run-changes-nothing) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-06 - Asking for a fix the CLI does not know is refused clearly<br>[`diagnose-fix-unknown-id-rejected`](#diagnose-fix-unknown-id-rejected) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-07 - Asking for a fix by its position in the diagnosis is corrected<br>[`diagnose-fix-position-argument-rejected`](#diagnose-fix-position-argument-rejected) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-08 - A fix that changes the machine is not applied without agreement<br>[`diagnose-fix-requires-agreement-before-changing-anything`](#diagnose-fix-requires-agreement-before-changing-anything) | ✅ | n/a | n/a | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-09 - A tool is told plainly when no cause was established<br>[`diagnose-json-states-when-nothing-matched`](#diagnose-json-states-when-nothing-matched) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-10 - A platform the catalog does not cover says so and routes onward<br>[`diagnose-states-whether-the-platform-is-covered`](#diagnose-states-whether-the-platform-is-covered) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-11 - A fix meant for another operating system is declined, not attempted<br>[`diagnose-fix-inapplicable-here-is-declined-not-attempted`](#diagnose-fix-inapplicable-here-is-declined-not-attempted) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-12 - The CLI offers every fix its catalog documents<br>[`diagnose-fix-catalog-is-complete`](#diagnose-fix-catalog-is-complete) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-13 - A vLLM engine-startup import failure is recognised from its error text<br>[`diagnose-recognises-the-engine-import-failure`](#diagnose-recognises-the-engine-import-failure) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-14 - A fix whose steps span two shells says which shell each step runs in<br>[`diagnose-fix-says-which-shell-each-step-runs-in`](#diagnose-fix-says-which-shell-each-step-runs-in) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-15 - A fix whose helper command fails explains why, on stderr, with exit code 4<br>[`diagnose-fix-command-failure-reported-on-stderr`](#diagnose-fix-command-failure-reported-on-stderr) | ✅ | n/a | n/a | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-16 - Declining the confirmation prompt on a real terminal is reported the same way<br>[`diagnose-fix-interactive-decline-reported`](#diagnose-fix-interactive-decline-reported) | ✅ | n/a | n/a | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-17 - A WSL machine is never given a bare-metal cause<br>[`diagnose-wsl-never-reports-bare-metal-causes`](#diagnose-wsl-never-reports-bare-metal-causes) | n/a | n/a | ✅ | ✅ | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| diagnose-18 - A WSL remedy is explained rather than carried out<br>[`diagnose-wsl-fix-is-explained-not-attempted`](#diagnose-wsl-fix-is-explained-not-attempted) | n/a | n/a | ✅ | ✅ | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| diagnose-19 - Asking about a machine that cannot be reached is refused, not substituted<br>[`diagnose-unreachable-machine-is-refused-not-substituted`](#diagnose-unreachable-machine-is-refused-not-substituted) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-20 - Previewing a fix that needs sudo and a re-login says so, and that it's auto-applicable here<br>[`diagnose-fix-preview-states-required-flags`](#diagnose-fix-preview-states-required-flags) | ✅ | n/a | n/a | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-21 - A model this machine cannot serve is refused before anything is downloaded<br>[`diagnose-model-too-large-is-refused-with-something-that-fits`](#diagnose-model-too-large-is-refused-with-something-that-fits) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-22 - A model this machine can serve is reported ready, with the engine that would serve it<br>[`diagnose-model-that-fits-is-ready-and-names-the-engine`](#diagnose-model-that-fits-is-ready-and-names-the-engine) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-23 - A recipe catalog that cannot be read is not reported as an incompatible model<br>[`diagnose-model-unreachable-catalog-is-not-an-incompatible-model`](#diagnose-model-unreachable-catalog-is-not-an-incompatible-model) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-24 - A model outside the curated catalog is undetermined, not blocked<br>[`diagnose-model-not-curated-is-undetermined-not-blocked`](#diagnose-model-not-curated-is-undetermined-not-blocked) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-25 - A model that runs below its recommended system RAM is degraded, not blocked<br>[`diagnose-model-below-recommended-ram-is-degraded-not-blocked`](#diagnose-model-below-recommended-ram-is-degraded-not-blocked) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-26 - Asking --model with --distro is refused before answering for the wrong machine<br>[`diagnose-model-with-distro-is-refused-not-answered-for-the-local-host`](#diagnose-model-with-distro-is-refused-not-answered-for-the-local-host) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-27 - A fix that only explains itself here is not advertised as one the CLI will run<br>[`diagnose-fix-applicability-is-per-machine`](#diagnose-fix-applicability-is-per-machine) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-28 - A fix that needs more information says what it needs and changes nothing<br>[`diagnose-fix-needing-an-argument-says-so`](#diagnose-fix-needing-an-argument-says-so) | ✅ | ✅ | n/a | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-29 - Asking what a report would say shows it and sends nothing<br>[`diagnose-report-is-shown-and-not-sent`](#diagnose-report-is-shown-and-not-sent) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-30 - What a report would carry never identifies the machine<br>[`diagnose-report-carries-no-identifying-detail`](#diagnose-report-carries-no-identifying-detail) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-31 - Asking the CLI for a way to send a report, without asking to see it first, is refused<br>[`diagnose-send-without-report-is-refused`](#diagnose-send-without-report-is-refused) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-32 - Asking to send on a machine with no desktop prints the address and a link instead of starting a mail client<br>[`diagnose-send-on-a-headless-machine-prints-instead-of-opening`](#diagnose-send-on-a-headless-machine-prints-instead-of-opening) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-33 - The fix for a shadowed compilation library changes nothing and recommends nothing<br>[`diagnose-fix-comgr-conflict-is-advisory-only`](#diagnose-fix-comgr-conflict-is-advisory-only) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-34 - A tool can read the catalog without parsing prose, and the shared exit code 2 can be told apart<br>[`diagnose-fix-catalog-is-machine-readable`](#diagnose-fix-catalog-is-machine-readable) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-35 - Asking to apply one fix in machine-readable form is refused<br>[`diagnose-fix-catalog-json-rejects-a-fix-id`](#diagnose-fix-catalog-json-rejects-a-fix-id) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-36 - A vLLM startup OOM receives conditional remediation<br>[`diagnose-vllm-oom-is-conditional`](#diagnose-vllm-oom-is-conditional) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-37 - Another engine's OOM is not blamed on a vLLM mention elsewhere in the paste<br>[`diagnose-vllm-oom-not-attributed-across-rendered-lines`](#diagnose-vllm-oom-not-attributed-across-rendered-lines) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-38 - Fixing a missing PATH entry prepends it and survives an apostrophe already on the real PATH<br>[`diagnose-fix-path-prepends-with-apostrophe-intact`](#diagnose-fix-path-prepends-with-apostrophe-intact) | n/a | ✅ | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| diagnose-39 - A fix-6-path run that cannot read the real User PATH aborts instead of wiping it<br>[`diagnose-fix-path-aborts-on-unreadable-user-path`](#diagnose-fix-path-aborts-on-unreadable-user-path) | n/a | ✅ | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| diagnose-40 - A GPU with no ROCm build is explained, and nothing is offered to install<br>[`diagnose-unsupported-gpu-is-explained-not-fixed`](#diagnose-unsupported-gpu-is-explained-not-fixed) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-41 - On Windows the diagnosis agrees with the inspection about the old display driver<br>[`diagnose-windows-display-driver-advice-follows-the-inspection`](#diagnose-windows-display-driver-advice-follows-the-inspection) | n/a | ✅ | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| diagnose-42 - Stale repo advice on Ubuntu 24.04 names the planted repo files and a driver reinstall that exists<br>[`diagnose-stale-repos-advice-names-the-driver-reinstall`](#diagnose-stale-repos-advice-names-the-driver-reinstall) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-43 - The lines printed for the MSVC runtime fix avoid the constructs known to break in Windows PowerShell, and the verify line is a PowerShell command<br>[`diagnose-msvc-verify-line-text-is-powershell-safe`](#diagnose-msvc-verify-line-text-is-powershell-safe) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-44 - The lines printed for the GPU override fix avoid the constructs known to break in Windows PowerShell<br>[`diagnose-override-fix-lines-are-powershell-safe`](#diagnose-override-fix-lines-are-powershell-safe) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-45 - The lines printed for the PATH fix avoid the constructs known to break in Windows PowerShell<br>[`diagnose-path-fix-lines-are-powershell-safe`](#diagnose-path-fix-lines-are-powershell-safe) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-46 - The verify line printed for the GPU override cause reads the override and uses python3<br>[`diagnose-override-verify-line-names-python3`](#diagnose-override-verify-line-names-python3) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-47 - The verify line printed for the PATH cause is rocminfo alone, with no hipcc<br>[`diagnose-path-verify-line-is-rocminfo-alone`](#diagnose-path-verify-line-is-rocminfo-alone) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-48 - On Windows the diagnosis lists the HIP SDK cause only when the inspection finds something that needs it<br>[`diagnose-windows-hip-sdk-advice-follows-the-inspection`](#diagnose-windows-hip-sdk-advice-follows-the-inspection) | n/a | ✅ | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| diagnose-49 - A GGUF outside the catalog is sized from its header and reported as an estimate, not a verdict<br>[`diagnose-model-gguf-is-estimated-from-its-header-not-judged`](#diagnose-model-gguf-is-estimated-from-its-header-not-judged) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-50 - The text report labels a GGUF estimate as an estimate and never calls the file ready or blocked<br>[`diagnose-model-gguf-estimate-is-labelled-in-the-text-report`](#diagnose-model-gguf-estimate-is-labelled-in-the-text-report) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-51 - A prepared problem report never asks the hub about a model<br>[`diagnose-report-never-reaches-the-hub-for-a-model`](#diagnose-report-never-reaches-the-hub-for-a-model) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-52 - Naming a model's multimodal projector says what it is and names the model<br>[`diagnose-a-projector-named-exactly-is-answered-as-a-projector`](#diagnose-a-projector-named-exactly-is-answered-as-a-projector) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-53 - The context options are refused without a model to apply them to<br>[`diagnose-context-options-need-a-model`](#diagnose-context-options-need-a-model) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-54 - A curated model is told the context options do not apply to it<br>[`diagnose-context-options-do-not-apply-to-a-curated-model`](#diagnose-context-options-do-not-apply-to-a-curated-model) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-55 - A GGUF path that does not exist is answered as a path to check, not a model to report<br>[`diagnose-a-missing-gguf-path-is-a-path-to-check`](#diagnose-a-missing-gguf-path-is-a-path-to-check) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-56 - A bare repository with a context size sizes every quantization at that size<br>[`diagnose-a-bare-repository-with-a-context-size-sizes-every-quantization`](#diagnose-a-bare-repository-with-a-context-size-sizes-every-quantization) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-57 - A quantization that matches nothing lists the repository's files, projectors marked<br>[`diagnose-a-quantization-that-matches-nothing-lists-every-gguf`](#diagnose-a-quantization-that-matches-nothing-lists-every-gguf) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-58 - A problem report names the CLI version that rocm version prints<br>[`diagnose-report-names-the-cli-version`](#diagnose-report-names-the-cli-version) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-59 - A pasted error piped to the diagnosis is diagnosed the same as if it had been passed safely<br>[`diagnose-a-piped-paste-is-diagnosed-as-pasted`](#diagnose-a-piped-paste-is-diagnosed-as-pasted) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-60 - Pasting the error at the terminal is explained, and the paste is diagnosed when the user ends it<br>[`diagnose-a-paste-at-the-terminal-is-explained-and-diagnosed`](#diagnose-a-paste-at-the-terminal-is-explained-and-diagnosed) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-61 - An error file that cannot be read, or is not text, is refused as a usage error<br>[`diagnose-an-unreadable-error-file-is-a-usage-error`](#diagnose-an-unreadable-error-file-is-a-usage-error) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-62 - A tool can tell which causes the pasted error contributed to<br>[`diagnose-json-says-which-causes-the-paste-contributed-to`](#diagnose-json-says-which-causes-the-paste-contributed-to) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-63 - The human-readable diagnosis marks a cause the pasted error did not contribute to<br>[`diagnose-text-marks-causes-the-paste-did-not-contribute-to`](#diagnose-text-marks-causes-the-paste-did-not-contribute-to) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-64 - Without a pasted error no cause is credited to one, and none is marked<br>[`diagnose-without-a-paste-credits-no-cause-to-one`](#diagnose-without-a-paste-credits-no-cause-to-one) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-65 - The verify line printed for the render-group fix shows who owns the GPU compute device<br>[`diagnose-render-group-verify-line-shows-who-owns-the-gpu-device`](#diagnose-render-group-verify-line-shows-who-owns-the-gpu-device) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-66 - The fix for a mismatched framework wheel names the part of the version it compares<br>[`diagnose-wheel-mismatch-fix-names-the-release-it-compares`](#diagnose-wheel-mismatch-fix-names-the-release-it-compares) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-67 - Diagnosing a failed load of the ROCm runtime library names the release the framework and the system must share<br>[`diagnose-wheel-mismatch-cause-names-the-release-it-compares`](#diagnose-wheel-mismatch-cause-names-the-release-it-compares) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-68 - A fix whose helper command never finishes says the change may be partial and how to check it<br>[`diagnose-fix-command-timeout-says-change-may-be-partial`](#diagnose-fix-command-timeout-says-change-may-be-partial) | ✅ | n/a | n/a | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-69 - Clearing the GPU override stops when the saved value cannot be read, instead of calling it gone<br>[`diagnose-fix-override-aborts-on-unreadable-user-scope`](#diagnose-fix-override-aborts-on-unreadable-user-scope) | n/a | ✅ | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| diagnose-70 - A dry run of the discrete-GPU pin that cannot read the saved device setting stops with exit code 4 and previews no change<br>[`diagnose-fix-igpu-aborts-on-unreadable-user-scope`](#diagnose-fix-igpu-aborts-on-unreadable-user-scope) | n/a | ✅ | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| diagnose-71 - A pasted vLLM error is matched as vLLM's when the user names the engine, and not edited<br>[`diagnose-named-engine-matches-the-paste-unedited`](#diagnose-named-engine-matches-the-paste-unedited) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-72 - The report says which engine the user named and keeps the paste as given<br>[`diagnose-named-engine-is-recorded-in-the-report`](#diagnose-named-engine-is-recorded-in-the-report) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-73 - Naming an engine the diagnosis cannot tell apart is refused<br>[`diagnose-unknown-engine-is-refused`](#diagnose-unknown-engine-is-refused) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-74 - A report asked for with a named engine carries nothing the user pasted<br>[`diagnose-named-engine-paste-stays-out-of-the-report`](#diagnose-named-engine-paste-stays-out-of-the-report) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-75 - A vLLM error piped to the diagnosis is taken as vLLM's when the user names the engine<br>[`diagnose-named-engine-takes-a-piped-paste`](#diagnose-named-engine-takes-a-piped-paste) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-76 - The text report names the engine and says the symptom was read as that engine's<br>[`diagnose-named-engine-is-stated-in-the-text-report`](#diagnose-named-engine-is-stated-in-the-text-report) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-77 - On a machine with no entry for the named engine, the text report says the flag changed nothing<br>[`diagnose-named-engine-without-an-entry-says-it-changed-nothing`](#diagnose-named-engine-without-an-entry-says-it-changed-nothing) | n/a | ✅ | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| diagnose-78 - A pasted error with non-ASCII text is printed as ASCII JSON and reads back unchanged<br>[`diagnose-named-engine-json-is-ascii-and-keeps-the-paste`](#diagnose-named-engine-json-is-ascii-and-keeps-the-paste) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-79 - Naming vLLM for an error that is not vLLM's says how it was read and reports no vLLM cause<br>[`diagnose-named-engine-claims-no-match-for-an-unrelated-paste`](#diagnose-named-engine-claims-no-match-for-an-unrelated-paste) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-80 - A vLLM compiled extension that failed to load is recognised from its error text<br>[`diagnose-recognises-a-vllm-extension-load-failure`](#diagnose-recognises-a-vllm-extension-load-failure) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-81 - An integrated GPU is judged on the pool it allocates from, not its carve-out<br>[`diagnose-model-an-apu-is-measured-on-its-shared-pool`](#diagnose-model-an-apu-is-measured-on-its-shared-pool) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-82 - An integrated GPU whose pool cannot be read is told so, not given a number<br>[`diagnose-model-an-unreadable-shared-pool-is-said-not-guessed`](#diagnose-model-an-unreadable-shared-pool-is-said-not-guessed) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-83 - A discrete GPU is judged on its own VRAM, never on the system-memory aperture<br>[`diagnose-model-a-discrete-card-is-never-credited-with-the-aperture`](#diagnose-model-a-discrete-card-is-never-credited-with-the-aperture) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-84 - An integrated GPU beside a second AMD card is credited with neither pool<br>[`diagnose-model-two-amd-cards-leave-the-pool-unattributable`](#diagnose-model-two-amd-cards-leave-the-pool-unattributable) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-85 - A CPU-only recipe is not softened by a shared pool it never allocates from<br>[`diagnose-model-a-cpu-only-recipe-is-not-softened-by-a-pool-it-never-uses`](#diagnose-model-a-cpu-only-recipe-is-not-softened-by-a-pool-it-never-uses) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-86 - A GGUF estimate on an integrated GPU is told the figure is a shared ceiling, not free memory<br>[`diagnose-model-a-gguf-estimate-says-its-pool-is-shared`](#diagnose-model-a-gguf-estimate-says-its-pool-is-shared) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-87 - The text report of a GGUF estimate on an integrated GPU is labelled and says the pool is shared<br>[`diagnose-model-a-gguf-text-estimate-says-its-pool-is-shared`](#diagnose-model-a-gguf-text-estimate-says-its-pool-is-shared) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-88 - A WSL machine with its usual shared memory is not told it is short, and the fix explains what WSL2 gives it<br>[`diagnose-wsl-usual-shared-memory-is-not-reported-short`](#diagnose-wsl-usual-shared-memory-is-not-reported-short) | n/a | n/a | ✅ | ✅ | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| diagnose-89 - A user who has hit no failure is told to diagnose anyway, and the diagnosis finds a misconfiguration and installs nothing<br>[`diagnose-runs-before-a-failure-and-installs-nothing`](#diagnose-runs-before-a-failure-and-installs-nothing) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-90 - A GPU the program cannot reach is ranked first and named as the next step<br>[`diagnose-a-gpu-the-program-cannot-reach-is-ranked-first`](#diagnose-a-gpu-the-program-cannot-reach-is-ranked-first) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-91 - An integrated GPU whose memory nothing reports is still judged on the pool it shares<br>[`diagnose-model-an-apu-with-no-memory-telemetry-is-still-measured`](#diagnose-model-an-apu-with-no-memory-telemetry-is-still-measured) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-92 - A GPU device the user can already open is not diagnosed as a group-membership problem<br>[`diagnose-render-group-not-offered-for-a-writable-device`](#diagnose-render-group-not-offered-for-a-writable-device) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-93 - The diagnosis and the fix it names propose adding the user to the same groups<br>[`diagnose-and-fix-propose-the-same-groups`](#diagnose-and-fix-propose-the-same-groups) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-94 - Every group named in a diagnosis is one the machine recognises<br>[`diagnose-commands-name-a-real-group`](#diagnose-commands-name-a-real-group) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-95 - A GPU memory fault during the vLLM KV-cache fill is recognised from its log text<br>[`diagnose-recognises-a-vllm-gpu-memory-fault`](#diagnose-recognises-a-vllm-gpu-memory-fault) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-96 - A GPU memory fault with nothing identifying vLLM is not attributed to it<br>[`diagnose-does-not-blame-vllm-for-another-programs-gpu-fault`](#diagnose-does-not-blame-vllm-for-another-programs-gpu-fault) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-97 - A GPU memory fault is recognised as vLLM's when the user names the engine<br>[`diagnose-named-engine-claims-a-bare-gpu-memory-fault`](#diagnose-named-engine-claims-a-bare-gpu-memory-fault) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-98 - An invalid kernel file error contributes to the framework-architecture cause<br>[`diagnose-invalid-kernel-file-is-traced-to-the-build-arch-list`](#diagnose-invalid-kernel-file-is-traced-to-the-build-arch-list) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-99 - A missing math-library kernel file contributes to the framework-architecture cause<br>[`diagnose-missing-tensile-library-is-traced-to-the-build-arch-list`](#diagnose-missing-tensile-library-is-traced-to-the-build-arch-list) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-100 - With no PyTorch the CLI can read, the remedy for an ISA error names a build for the GPU's own target<br>[`diagnose-arch-remedy-installs-for-the-gpus-own-target`](#diagnose-arch-remedy-installs-for-the-gpus-own-target) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-101 - A PyTorch build that covers the discrete GPU is not blamed for the integrated one beside it<br>[`diagnose-arch-cause-sets-aside-the-integrated-gpu`](#diagnose-arch-cause-sets-aside-the-integrated-gpu) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-102 - Behind a device mask, the architecture cause names the integrated GPU and runs nothing<br>[`diagnose-arch-cause-judges-every-gpu-behind-a-device-mask`](#diagnose-arch-cause-judges-every-gpu-behind-a-device-mask) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-103 - With a GPU picked through CUDA_VISIBLE_DEVICES, the integrated-GPU cause does not claim the runtime sees both GPUs<br>[`diagnose-igpu-cause-reads-cuda-visible-devices-as-a-mask`](#diagnose-igpu-cause-reads-cuda-visible-devices-as-a-mask) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-104 - For a managed runtime's PyTorch, the remedy installs a build for the GPU's own target<br>[`diagnose-arch-remedy-installs-for-a-managed-runtime`](#diagnose-arch-remedy-installs-for-a-managed-runtime) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-105 - An ISA error from the integrated GPU is credited to the integrated-GPU cause<br>[`diagnose-igpu-isa-error-goes-to-the-igpu-cause`](#diagnose-igpu-isa-error-goes-to-the-igpu-cause) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-106 - On a machine with AMD and NVIDIA GPUs, a CUDA device list that HIP reads is listed as advice with a plan that removes it<br>[`diagnose-mixed-vendor-cuda-list-reaches-hip`](#diagnose-mixed-vendor-cuda-list-reaches-hip) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-107 - With an APU, a discrete AMD GPU and an NVIDIA GPU, a CUDA device list keeps fix-9 from saying HIP sees both AMD GPUs<br>[`diagnose-igpu-entry-counts-a-cuda-list-hip-reads`](#diagnose-igpu-entry-counts-a-cuda-list-hip-reads) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-108 - On a machine with AMD and NVIDIA GPUs, vLLM's refusal of differing device lists is reported as caused by the CUDA list<br>[`diagnose-mixed-vendor-vllm-refusal-is-the-cause`](#diagnose-mixed-vendor-vllm-refusal-is-the-cause) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-109 - On a machine with AMD and NVIDIA GPUs, a no-device error under an empty CUDA device list is reported as caused by it<br>[`diagnose-mixed-vendor-empty-cuda-list-is-the-cause-of-no-device`](#diagnose-mixed-vendor-empty-cuda-list-is-the-cause-of-no-device) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-110 - With an APU, a discrete AMD GPU and an NVIDIA GPU, an empty HIP_VISIBLE_DEVICES keeps fix-9 from saying HIP sees both AMD GPUs<br>[`diagnose-igpu-entry-counts-an-empty-hip-list`](#diagnose-igpu-entry-counts-an-empty-hip-list) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-111 - Diagnosing a project's own Python environment reports its CPU-only torch and which interpreter was read<br>[`diagnose-python-flag-reads-a-project-envs-cpu-only-torch`](#diagnose-python-flag-reads-a-project-envs-cpu-only-torch) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-112 - Diagnosing from an activated Python environment names the command that checks it<br>[`diagnose-virtual-env-is-named-not-read`](#diagnose-virtual-env-is-named-not-read) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-113 - Naming a Python environment that holds no interpreter is refused<br>[`diagnose-python-flag-refuses-a-path-with-no-interpreter`](#diagnose-python-flag-refuses-a-path-with-no-interpreter) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-114 - Naming a Python environment while examining another machine is refused<br>[`diagnose-python-flag-is-refused-with-distro`](#diagnose-python-flag-is-refused-with-distro) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-115 - Naming a Python environment for a shared report is refused<br>[`diagnose-python-flag-is-refused-with-report`](#diagnose-python-flag-is-refused-with-report) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-116 - Diagnosing a Python environment in a folder with a non-ASCII name prints only ASCII<br>[`diagnose-python-flag-reports-a-non-ascii-path-in-ascii`](#diagnose-python-flag-reports-a-non-ascii-path-in-ascii) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-117 - An activated environment in a folder with a non-ASCII name is named through VIRTUAL_ENV<br>[`diagnose-virtual-env-with-a-non-ascii-path-is-named-through-the-variable`](#diagnose-virtual-env-with-a-non-ascii-path-is-named-through-the-variable) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-118 - A fix command that names a folder with a non-ASCII name is printed commented out, and --json holds it<br>[`diagnose-a-fix-command-naming-a-non-ascii-folder-is-commented-out`](#diagnose-a-fix-command-naming-a-non-ascii-folder-is-commented-out) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-119 - Diagnosing a project's own Python environment reports its CUDA torch<br>[`diagnose-python-flag-reads-a-project-envs-cuda-torch`](#diagnose-python-flag-reads-a-project-envs-cuda-torch) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-120 - Diagnosing a project's own Python environment reports its DirectML torch<br>[`diagnose-python-flag-reads-a-project-envs-directml-torch`](#diagnose-python-flag-reads-a-project-envs-directml-torch) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-121 - The arch fix's notes tell the user to run its pip lines as the interpreter of the environment that was diagnosed<br>[`diagnose-arch-fix-notes-name-the-interpreter-for-pip`](#diagnose-arch-fix-notes-name-the-interpreter-for-pip) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-122 - Diagnosing from an activated environment in the CLI's own data folder does not suggest --python<br>[`diagnose-virtual-env-in-the-data-folder-gets-no-hint`](#diagnose-virtual-env-in-the-data-folder-gets-no-hint) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-123 - Diagnosing from an activated environment under the engine environments' root does not suggest --python<br>[`diagnose-virtual-env-under-the-engine-environments-root-gets-no-hint`](#diagnose-virtual-env-under-the-engine-environments-root-gets-no-hint) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-124 - A project environment's CUDA torch is not reported as a wheel mismatch on a machine that also has an NVIDIA GPU<br>[`diagnose-python-flag-leaves-a-cuda-torch-beside-an-nvidia-gpu-alone`](#diagnose-python-flag-leaves-a-cuda-torch-beside-an-nvidia-gpu-alone) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-125 - A project environment's CPU-only torch is not reported as a wheel mismatch when a device list may leave a GPU ROCm has no build for<br>[`diagnose-python-flag-names-no-reinstall-behind-a-device-list-that-may-pick-an-unbuilt-gpu`](#diagnose-python-flag-names-no-reinstall-behind-a-device-list-that-may-pick-an-unbuilt-gpu) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-126 - An integrated GPU whose page limit undercuts its aperture is told which one decides<br>[`diagnose-apu-page-limit-caps-the-aperture`](#diagnose-apu-page-limit-caps-the-aperture) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-127 - An integrated GPU whose two limits agree is not told to change them<br>[`diagnose-apu-agreeing-limits-are-not-a-fault`](#diagnose-apu-agreeing-limits-are-not-a-fault) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-128 - An SVM mapping failure in the kernel log is reported, and its absence is not over-claimed<br>[`diagnose-apu-svm-mapping-failure-is-detected`](#diagnose-apu-svm-mapping-failure-is-detected) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-129 - An integrated GPU with too little RAM is told so instead of being given a figure<br>[`diagnose-apu-too-small-for-an-aperture`](#diagnose-apu-too-small-for-an-aperture) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-130 - A discrete card beside the integrated one is disclosed as a possible owner of the fault<br>[`diagnose-apu-discrete-card-ambiguity-is-disclosed`](#diagnose-apu-discrete-card-ambiguity-is-disclosed) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-131 - A repository named without a quantization is answered for every quantization it publishes<br>[`diagnose-a-bare-repository-answers-for-every-quantization`](#diagnose-a-bare-repository-answers-for-every-quantization) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-132 - A repository with more quantizations than one command reads stops asking and says which it did not read<br>[`diagnose-a-repository-past-the-probe-cap-says-which-were-not-read`](#diagnose-a-repository-past-the-probe-cap-says-which-were-not-read) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-133 - A repository whose only GGUF files are multimodal projectors is told it holds no language model<br>[`diagnose-a-repository-of-only-projectors-has-nothing-to-size`](#diagnose-a-repository-of-only-projectors-has-nothing-to-size) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-134 - A repository answer on a machine with measurable memory counts and plans from what it actually compared<br>[`diagnose-a-repository-answer-counts-and-plans-from-what-it-compared`](#diagnose-a-repository-answer-counts-and-plans-from-what-it-compared) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-135 - A repository that publishes no GGUF file at all is told so, rather than told it holds only projectors<br>[`diagnose-a-repository-with-no-gguf-file-has-nothing-to-size`](#diagnose-a-repository-with-no-gguf-file-has-nothing-to-size) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-136 - A kernel log that could not be read is reported as unread rather than as clean<br>[`diagnose-apu-unreadable-kernel-log-is-not-reported-as-clean`](#diagnose-apu-unreadable-kernel-log-is-not-reported-as-clean) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-137 - A repository answer on an integrated GPU says the pool it compared against is shared with the operating system<br>[`diagnose-a-repository-answer-on-an-apu-discloses-the-shared-pool`](#diagnose-a-repository-answer-on-an-apu-discloses-the-shared-pool) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-138 - A startup update check that finds no usable Python leaves --json output as one document<br>[`diagnose-json-has-nothing-ahead-of-it-from-the-startup-update-check`](#diagnose-json-has-nothing-ahead-of-it-from-the-startup-update-check) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| diagnose-139 - A diagnosis report names a distribution-packaged ROCm Core SDK instead of reporting none<br>[`diagnose-recognises-a-distribution-packaged-sdk`](#diagnose-recognises-a-distribution-packaged-sdk) | n/a | n/a | ✅ | ✅ | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| diagnose-140 - A diagnosis report counts an unversioned distribution-packaged ROCm Core SDK beside AMD's driver repository<br>[`diagnose-recognises-a-distribution-packaged-sdk-beside-an-amd-repository`](#diagnose-recognises-a-distribution-packaged-sdk-beside-an-amd-repository) | n/a | n/a | ✅ | ✅ | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |

#### Download-progress spinner under a real terminal

| Scenario | Strix Halo Ubuntu (release)<br><sub>lemonade</sub> | Strix Halo Windows (release)<br><sub>lemonade</sub> | Strix Halo WSL2 (nightly)<br><sub>lemonade</sub> | Strix Halo WSL2 (release)<br><sub>lemonade</sub> | MI300X (queue) Linux (release)<br><sub>vllm</sub> | MI300X (queue) Linux (release)<br><sub>vllm</sub> | MI325X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI325X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI350P (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI350P (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI350X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI350X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI355X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI355X (queue, advisory) Linux (release)<br><sub>vllm</sub> | R9700 (queue) Linux (release)<br><sub>lemonade</sub> | R9700 (queue) Linux (release)<br><sub>lemonade</sub> | W7900 (queue, advisory) Linux (release)<br><sub>lemonade</sub> | W7900 (queue, advisory) Linux (release)<br><sub>lemonade</sub> |
|---|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
| download-progress-01 - The tarball download spinner renders progress and clears on completion<br>[`download-progress-linux-tarball-install-shows-live-progress`](#download-progress-linux-tarball-install-shows-live-progress) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |

#### Driver installation planning

| Scenario | Strix Halo Ubuntu (release)<br><sub>lemonade</sub> | Strix Halo Windows (release)<br><sub>lemonade</sub> | Strix Halo WSL2 (nightly)<br><sub>lemonade</sub> | Strix Halo WSL2 (release)<br><sub>lemonade</sub> | MI300X (queue) Linux (release)<br><sub>vllm</sub> | MI300X (queue) Linux (release)<br><sub>vllm</sub> | MI325X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI325X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI350P (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI350P (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI350X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI350X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI355X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI355X (queue, advisory) Linux (release)<br><sub>vllm</sub> | R9700 (queue) Linux (release)<br><sub>lemonade</sub> | R9700 (queue) Linux (release)<br><sub>lemonade</sub> | W7900 (queue, advisory) Linux (release)<br><sub>lemonade</sub> | W7900 (queue, advisory) Linux (release)<br><sub>lemonade</sub> |
|---|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
| driver-install-01 - Previewing the WSL driver install produces an actionable packaged plan<br>[`driver-install-wsl-dry-run-plan`](#driver-install-wsl-dry-run-plan) | n/a | n/a | ✅ | ✅ | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| driver-install-02 - Reviewing the WSL driver install requires approval before execution<br>[`driver-install-wsl-review-requires-approval`](#driver-install-wsl-review-requires-approval) | n/a | n/a | ✅ | ✅ | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| driver-install-03 - Installing a ROCDXG release with no known digest is refused<br>[`driver-install-wsl-unverified-release-refused`](#driver-install-wsl-unverified-release-refused) | n/a | n/a | ✅ | ✅ | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| driver-install-04 - On Windows the driver install reports the display driver and changes nothing<br>[`driver-install-windows-reports-and-changes-nothing`](#driver-install-windows-reports-and-changes-nothing) | n/a | ✅ | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| driver-install-05 - On Windows approving the driver install still changes nothing<br>[`driver-install-windows-approval-changes-nothing`](#driver-install-windows-approval-changes-nothing) | n/a | ✅ | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| driver-install-06 - Previewing the driver install on a real bare-metal host plans release-appropriate driver setup<br>[`driver-install-bare-metal-host-plan`](#driver-install-bare-metal-host-plan) | ✅ | n/a | n/a | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| driver-install-07 - An invalid ROCM_CLI_AMDGPU_DRIVER_VERSION override refuses the plan<br>[`driver-install-invalid-version-override-refused`](#driver-install-invalid-version-override-refused) | ✅ | n/a | n/a | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| driver-install-08 - A retired version pin variable refuses the plan until the advised variable replaces it<br>[`driver-install-retired-version-variable-refused`](#driver-install-retired-version-variable-refused) | ✅ | n/a | n/a | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |

#### Engine shell

| Scenario | Strix Halo Ubuntu (release)<br><sub>lemonade</sub> | Strix Halo Windows (release)<br><sub>lemonade</sub> | Strix Halo WSL2 (nightly)<br><sub>lemonade</sub> | Strix Halo WSL2 (release)<br><sub>lemonade</sub> | MI300X (queue) Linux (release)<br><sub>vllm</sub> | MI300X (queue) Linux (release)<br><sub>vllm</sub> | MI325X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI325X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI350P (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI350P (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI350X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI350X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI355X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI355X (queue, advisory) Linux (release)<br><sub>vllm</sub> | R9700 (queue) Linux (release)<br><sub>lemonade</sub> | R9700 (queue) Linux (release)<br><sub>lemonade</sub> | W7900 (queue, advisory) Linux (release)<br><sub>lemonade</sub> | W7900 (queue, advisory) Linux (release)<br><sub>lemonade</sub> |
|---|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
| engine-shell-01 - Entering an engine shell is visibly different from the shell you left<br>[`engine-shell-marks-the-prompt`](#engine-shell-marks-the-prompt) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |

#### GPU detection and system inspection

| Scenario | Strix Halo Ubuntu (release)<br><sub>lemonade</sub> | Strix Halo Windows (release)<br><sub>lemonade</sub> | Strix Halo WSL2 (nightly)<br><sub>lemonade</sub> | Strix Halo WSL2 (release)<br><sub>lemonade</sub> | MI300X (queue) Linux (release)<br><sub>vllm</sub> | MI300X (queue) Linux (release)<br><sub>vllm</sub> | MI325X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI325X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI350P (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI350P (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI350X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI350X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI355X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI355X (queue, advisory) Linux (release)<br><sub>vllm</sub> | R9700 (queue) Linux (release)<br><sub>lemonade</sub> | R9700 (queue) Linux (release)<br><sub>lemonade</sub> | W7900 (queue, advisory) Linux (release)<br><sub>lemonade</sub> | W7900 (queue, advisory) Linux (release)<br><sub>lemonade</sub> |
|---|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
| examine-01 - The CLI reports its version<br>[`examine-version`](#examine-version) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| examine-02 - The CLI lists all supported engines<br>[`examine-engines-list`](#examine-engines-list) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| examine-03 - The help output lists subcommands in alphabetical order<br>[`examine-help-lists-subcommands-alphabetically`](#examine-help-lists-subcommands-alphabetically) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| examine-04 - System inspection detects the GPU and driver<br>[`examine-detects-gpu-and-driver`](#examine-detects-gpu-and-driver) | ✅ | ✅ | n/a | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| examine-05 - System inspection names the engine this machine serves on<br>[`examine-reports-host-default-engine`](#examine-reports-host-default-engine) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| examine-06 - System inspection distinguishes CLI-managed from pre-existing ROCm<br>[`examine-distinguishes-unmanaged-rocm`](#examine-distinguishes-unmanaged-rocm) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| examine-07 - What the inspection tells a tool matches what it tells a person<br>[`examine-machine-readable-report`](#examine-machine-readable-report) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| examine-08 - Both forms of the inspection agree about the GPU<br>[`examine-both-forms-agree-on-gpu`](#examine-both-forms-agree-on-gpu) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| examine-09 - Inspecting a machine reports what it finds without failing<br>[`examine-reports-without-failing`](#examine-reports-without-failing) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| examine-10 - The user can leave the frameworks out of the inspection<br>[`examine-can-skip-framework-probing`](#examine-can-skip-framework-probing) | ✅ | ✅ | n/a | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| examine-11 - System inspection recognizes a WSL host<br>[`examine-detects-wsl`](#examine-detects-wsl) | n/a | n/a | ✅ | ✅ | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| examine-12 - The driver install dry-run shows the effective repo version<br>[`examine-install-driver-dry-run-resolves-repo-version`](#examine-install-driver-dry-run-resolves-repo-version) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| examine-13 - Listing engines explains the default-engine marker<br>[`examine-engines-list-shows-default-engine-legend`](#examine-engines-list-shows-default-engine-legend) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| examine-14 - Inspecting the system explains the default-engine marker<br>[`examine-shows-default-engine-legend`](#examine-shows-default-engine-legend) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| examine-15 - The framework report describes the runtime the engines will use<br>[`examine-framework-names-the-interpreter-that-answered`](#examine-framework-names-the-interpreter-that-answered) | ✅ | ✅ | n/a | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| examine-16 - The scripting form names the setup runtime folder unaided<br>[`examine-json-names-the-setup-runtime-folder`](#examine-json-names-the-setup-runtime-folder) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| examine-17 - The machine-readable report lists every GPU the kernel sees<br>[`examine-lists-every-gpu-with-its-address-and-target`](#examine-lists-every-gpu-with-its-address-and-target) | ✅ | ✅ | n/a | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| examine-18 - The inspection says which code object manager libraries the machine holds<br>[`examine-reports-code-object-manager-copies`](#examine-reports-code-object-manager-copies) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| examine-19 - The inspection finds the compilation library the CLI installed itself<br>[`examine-finds-the-managed-runtimes-own-compilation-library`](#examine-finds-the-managed-runtimes-own-compilation-library) | ✅ | n/a | n/a | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| examine-20 - The inspection names a distribution whose release file uses single quotes<br>[`examine-reads-single-quoted-os-release`](#examine-reads-single-quoted-os-release) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| examine-21 - The inspection names the distribution a repeated release-file entry ends on<br>[`examine-reads-last-os-release-assignment`](#examine-reads-last-os-release-assignment) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| examine-22 - The inspection says which line of an unreadable release file it could not read<br>[`examine-reports-unreadable-os-release`](#examine-reports-unreadable-os-release) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| examine-23 - An unreadable release file degrades the verdict on a machine with a GPU<br>[`examine-degrades-on-unreadable-os-release`](#examine-degrades-on-unreadable-os-release) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| examine-24 - GPU telemetry survives an amd-smi that outruns the pipe buffer<br>[`examine-telemetry-survives-large-amd-smi-output`](#examine-telemetry-survives-large-amd-smi-output) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| examine-25 - A stalled amd-smi leaves a bounded note that names the timeout<br>[`examine-telemetry-note-is-bounded-when-amd-smi-stalls`](#examine-telemetry-note-is-bounded-when-amd-smi-stalls) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| examine-26 - A stalled monitor probe keeps the static data and explains itself<br>[`examine-telemetry-note-names-the-stalled-monitor-probe`](#examine-telemetry-note-names-the-stalled-monitor-probe) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| examine-27 - The inspection falls back to /usr/lib/os-release when /etc/os-release is absent<br>[`examine-falls-back-to-usr-lib-os-release`](#examine-falls-back-to-usr-lib-os-release) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| examine-28 - An unreadable release file degrades the verdict on a machine with a GPU<br>[`examine-degrades-on-unreadable-release-file`](#examine-degrades-on-unreadable-release-file) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| examine-29 - On Windows the inspection reports the display driver and judges its age by its date<br>[`examine-windows-driver-version-date-and-age`](#examine-windows-driver-version-date-and-age) | n/a | ✅ | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| examine-30 - System inspection reports a current install-method name, not the retired amdgpu-install naming<br>[`examine-reports-a-current-install-method-name`](#examine-reports-a-current-install-method-name) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| examine-31 - An unopenable KFD device stops amd-smi being launched at all<br>[`examine-telemetry-declines-an-unopenable-kfd-device`](#examine-telemetry-declines-an-unopenable-kfd-device) | ✅ | n/a | n/a | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| examine-32 - The inspection reports ROCDXG ready when the loader reaches it through LD_LIBRARY_PATH<br>[`examine-rocdxg-ready-from-ld-library-path`](#examine-rocdxg-ready-from-ld-library-path) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| examine-33 - The inspection reports ROCDXG missing when neither the linker cache nor LD_LIBRARY_PATH reaches it<br>[`examine-rocdxg-missing-without-loader-path`](#examine-rocdxg-missing-without-loader-path) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| examine-34 - The inspection reports ROCDXG ready when the library sits beside the runtime that opens it<br>[`examine-rocdxg-ready-beside-runtime`](#examine-rocdxg-ready-beside-runtime) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| examine-35 - Both reports find a rocminfo that sits in a PATH directory<br>[`examine-rocminfo-on-path-is-found-by-both-reports`](#examine-rocminfo-on-path-is-found-by-both-reports) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| examine-36 - Neither report reads an empty PATH entry as the working directory<br>[`examine-rocminfo-in-working-directory-is-not-installed`](#examine-rocminfo-in-working-directory-is-not-installed) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| examine-37 - Both reports search a PATH that is not valid Unicode<br>[`examine-rocminfo-on-a-path-that-is-not-unicode-is-found`](#examine-rocminfo-on-a-path-that-is-not-unicode-is-found) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| examine-38 - Both reports find a rocminfo in the working directory when PATH names it<br>[`examine-rocminfo-in-working-directory-named-on-path-is-found`](#examine-rocminfo-in-working-directory-named-on-path-is-found) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| examine-39 - The inspection reports kfd on a machine whose module list has no amdkfd<br>[`examine-reports-kfd-built-into-the-kernel`](#examine-reports-kfd-built-into-the-kernel) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| examine-40 - The inspection reports kfd as not loaded on a machine without it<br>[`examine-reports-kfd-absent-without-kfd-interfaces`](#examine-reports-kfd-absent-without-kfd-interfaces) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| examine-41 - A built-in amdgpu is reported as loaded and diagnose finds no driver fault<br>[`examine-reports-amdgpu-built-into-the-kernel`](#examine-reports-amdgpu-built-into-the-kernel) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| examine-42 - The inspection reports kfd and amdgpu from the kernel's kfd node when no module list can be read<br>[`examine-reports-drivers-from-kfd-without-a-module-list`](#examine-reports-drivers-from-kfd-without-a-module-list) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| examine-43 - The summary and the examination report the same kernel release<br>[`examine-reports-one-kernel-release-in-both-forms`](#examine-reports-one-kernel-release-in-both-forms) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| examine-44 - Neither report keeps a kernel release from a uname that failed<br>[`examine-reports-no-kernel-release-from-a-failing-uname`](#examine-reports-no-kernel-release-from-a-failing-uname) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| examine-45 - The summary and the examination report the same CPU model and its vendor<br>[`examine-reports-one-cpu-in-both-forms`](#examine-reports-one-cpu-in-both-forms) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| examine-46 - Both reports name a CPU that cpuinfo gives only as Hardware<br>[`examine-reports-a-hardware-line-cpu-in-both-forms`](#examine-reports-a-hardware-line-cpu-in-both-forms) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| examine-47 - On WSL the summary and the examination report the same CPU model and its vendor<br>[`examine-reports-one-cpu-in-both-forms-on-wsl`](#examine-reports-one-cpu-in-both-forms-on-wsl) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| examine-48 - A PCI listing tool that leaves a background process behind does not hold up the inspection<br>[`examine-lspci-leaving-a-background-process-does-not-hold-up-the-inspection`](#examine-lspci-leaving-a-background-process-does-not-hold-up-the-inspection) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| examine-49 - The inspection lists a managed runtime's librocdxg that its own runtime does not load<br>[`examine-lists-a-runtime-librocdxg-its-runtime-does-not-load`](#examine-lists-a-runtime-librocdxg-its-runtime-does-not-load) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| examine-50 - The inspection lists nothing when the runtime has librocdxg.so beside its own copy<br>[`examine-lists-no-runtime-librocdxg-when-the-runtime-loads-its-own`](#examine-lists-no-runtime-librocdxg-when-the-runtime-loads-its-own) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| examine-51 - Running the command the inspection advises clears the runtime librocdxg finding<br>[`examine-runtime-librocdxg-advice-clears-the-finding`](#examine-runtime-librocdxg-advice-clears-the-finding) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| examine-52 - The inspection lists no runtime librocdxg on a machine that is not WSL<br>[`examine-lists-no-runtime-librocdxg-off-wsl`](#examine-lists-no-runtime-librocdxg-off-wsl) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| examine-53 - A dangling librocdxg.so link is listed and the advised command replaces it<br>[`examine-lists-a-dangling-runtime-librocdxg-link-and-the-advice-clears-it`](#examine-lists-a-dangling-runtime-librocdxg-link-and-the-advice-clears-it) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| examine-54 - Examining the system says where the active runtime came from<br>[`examine-reports-where-the-active-runtime-came-from`](#examine-reports-where-the-active-runtime-came-from) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| examine-55 - A GPU the ROCm runtime cannot see does not borrow another GPU's identity<br>[`examine-each-gpu-keeps-its-own-reading`](#examine-each-gpu-keeps-its-own-reading) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| examine-56 - A runtime told to report a different GPU architecture does not change the architecture reported for the card<br>[`examine-overridden-runtime-target-keeps-native`](#examine-overridden-runtime-target-keeps-native) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| examine-57 - The kernel's architecture is reported over one guessed from the GPU's model name<br>[`examine-kernel-architecture-outranks-the-name-guess`](#examine-kernel-architecture-outranks-the-name-guess) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| examine-58 - A GPU the PCI listing cannot name takes the kernel's architecture and is reported as integrated<br>[`examine-kernel-architecture-fills-an-unnamed-gpu`](#examine-kernel-architecture-fills-an-unnamed-gpu) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| examine-59 - GPU readings the ROCm runtime does not tie to a card are reported, not guessed<br>[`examine-unaddressed-runtime-readings-are-reported-not-guessed`](#examine-unaddressed-runtime-readings-are-reported-not-guessed) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| examine-60 - System inspection says whether this machine's GPU is supported by ROCm<br>[`examine-reports-this-hosts-rocm-support-level`](#examine-reports-this-hosts-rocm-support-level) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| examine-61 - A GPU the official stack rejects is told which way it can still run models<br>[`examine-names-the-vulkan-driver-an-unsupported-gpu-can-use`](#examine-names-the-vulkan-driver-an-unsupported-gpu-can-use) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| examine-62 - A machine with no way to run models is not told it has one<br>[`examine-does-not-promise-vulkan-without-a-driver`](#examine-does-not-promise-vulkan-without-a-driver) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| examine-63 - A software renderer does not count as a way to run on the GPU<br>[`examine-does-not-count-a-software-renderer-as-a-gpu-path`](#examine-does-not-count-a-software-renderer-as-a-gpu-path) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| examine-64 - A machine that cannot be checked for Vulkan is not told either way<br>[`examine-cannot-confirm-vulkan-without-vulkaninfo`](#examine-cannot-confirm-vulkan-without-vulkaninfo) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| examine-65 - An installed GPU driver masked by a software renderer is not reported as missing<br>[`examine-does-not-deny-an-installed-vulkan-driver-a-software-renderer-masks`](#examine-does-not-deny-an-installed-vulkan-driver-a-software-renderer-masks) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| examine-66 - A machine whose only Vulkan device is not an AMD GPU is told exactly that<br>[`examine-names-a-non-amd-enumeration-as-such`](#examine-names-a-non-amd-enumeration-as-such) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| examine-67 - A machine whose Vulkan driver enumerates nothing is not sent to install vulkaninfo<br>[`examine-does-not-send-an-answered-host-after-vulkaninfo`](#examine-does-not-send-an-answered-host-after-vulkaninfo) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| examine-68 - A machine with a Vulkan driver but no vulkaninfo is asked to install it<br>[`examine-asks-an-unanswered-host-to-install-vulkaninfo`](#examine-asks-an-unanswered-host-to-install-vulkaninfo) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| examine-69 - Every model the help offers as an example is one the CLI can resolve<br>[`examine-help-serve-example-names-a-resolvable-model`](#examine-help-serve-example-names-a-resolvable-model) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| examine-70 - The help tells the two ways of opening a screen apart<br>[`examine-help-describes-the-default-command`](#examine-help-describes-the-default-command) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| examine-71 - The inspection tells integrated GPUs from discrete ones by the part they are<br>[`examine-tells-integrated-gpus-from-discrete-ones`](#examine-tells-integrated-gpus-from-discrete-ones) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| examine-72 - An integrated GPU that only the kernel identifies is reported as integrated<br>[`examine-classifies-an-igpu-from-the-kernel-topology`](#examine-classifies-an-igpu-from-the-kernel-topology) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| examine-73 - An integrated GPU that only the kernel lists is reported as integrated<br>[`examine-classifies-gpus-only-the-kernel-lists`](#examine-classifies-gpus-only-the-kernel-lists) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| examine-74 - A long command description continues under its column in an 80-column terminal<br>[`examine-help-wraps-long-descriptions-in-an-80-column-terminal`](#examine-help-wraps-long-descriptions-in-an-80-column-terminal) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| examine-75 - A long command description continues under its column in a 100-column terminal<br>[`examine-help-wraps-long-descriptions-in-a-100-column-terminal`](#examine-help-wraps-long-descriptions-in-a-100-column-terminal) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| examine-76 - A wide terminal shows each command description on one line<br>[`examine-help-leaves-descriptions-whole-in-a-200-column-terminal`](#examine-help-leaves-descriptions-whole-in-a-200-column-terminal) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| examine-77 - A machine that is ready gets its answer on one screen<br>[`examine-short-report-for-a-ready-machine`](#examine-short-report-for-a-ready-machine) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| examine-78 - A machine whose driver is not ready is told what is missing<br>[`examine-short-report-says-what-the-driver-lacks`](#examine-short-report-says-what-the-driver-lacks) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| examine-79 - A GPU that ROCm cannot use is still called out without the full report<br>[`examine-short-report-keeps-the-support-verdict`](#examine-short-report-keeps-the-support-verdict) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| examine-80 - The full report is the short result followed by every detail<br>[`examine-full-report-extends-the-short-one`](#examine-full-report-extends-the-short-one) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| examine-81 - The short report says how to get the full report<br>[`examine-short-report-says-how-to-get-more`](#examine-short-report-says-how-to-get-more) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| examine-82 - Asking for the full report and the machine-readable report together is refused<br>[`examine-refuses-the-full-and-machine-readable-reports-together`](#examine-refuses-the-full-and-machine-readable-reports-together) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| examine-83 - On Windows the GPU the report names is listed in the machine-readable form<br>[`examine-windows-listed-gpu-matches-the-reported-target`](#examine-windows-listed-gpu-matches-the-reported-target) | n/a | ✅ | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| examine-84 - The supervisor reports the same version as the CLI<br>[`examine-supervisor-reports-the-cli-version`](#examine-supervisor-reports-the-cli-version) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| examine-85 - The supervisor's examine tool answers with the full report<br>[`examine-supervisor-examine-tool-answers-with-the-cli-report`](#examine-supervisor-examine-tool-answers-with-the-cli-report) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| examine-86 - A modprobe line with no whitespace after the directive is not reported as a blacklist<br>[`examine-blacklistamdgpu-without-whitespace-is-not-a-blacklist`](#examine-blacklistamdgpu-without-whitespace-is-not-a-blacklist) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| examine-87 - A ROCm Core SDK installed from Ubuntu's packages is recognised<br>[`examine-recognises-a-distribution-packaged-sdk-on-ubuntu`](#examine-recognises-a-distribution-packaged-sdk-on-ubuntu) | n/a | n/a | ✅ | ✅ | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| examine-88 - A ROCm Core SDK installed from Debian's packages is recognised<br>[`examine-recognises-a-distribution-packaged-sdk-on-debian`](#examine-recognises-a-distribution-packaged-sdk-on-debian) | n/a | n/a | ✅ | ✅ | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| examine-89 - A ROCm Core SDK installed from RHEL's packages is recognised<br>[`examine-recognises-a-distribution-packaged-sdk-on-rhel`](#examine-recognises-a-distribution-packaged-sdk-on-rhel) | n/a | n/a | ✅ | ✅ | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| examine-90 - A ROCm Core SDK installed from Fedora's packages is recognised<br>[`examine-recognises-a-distribution-packaged-sdk-on-fedora`](#examine-recognises-a-distribution-packaged-sdk-on-fedora) | n/a | n/a | ✅ | ✅ | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| examine-91 - A CLI-managed install is still offered beside a distribution-packaged SDK<br>[`examine-offers-a-managed-install-beside-a-distribution-sdk`](#examine-offers-a-managed-install-beside-a-distribution-sdk) | n/a | n/a | ✅ | ✅ | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| examine-92 - A machine with no ROCm Core SDK is still reported as having none<br>[`examine-still-reports-no-sdk-where-none-is-installed`](#examine-still-reports-no-sdk-where-none-is-installed) | n/a | n/a | ✅ | ✅ | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| examine-93 - A distribution SDK is still reported on a machine with AMD's driver repository<br>[`examine-reports-a-distribution-sdk-beside-an-amd-driver-repository`](#examine-reports-a-distribution-sdk-beside-an-amd-driver-repository) | n/a | n/a | ✅ | ✅ | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| examine-94 - A distribution SDK and a pre-existing install are both reported<br>[`examine-reports-a-distribution-sdk-beside-a-path-install`](#examine-reports-a-distribution-sdk-beside-a-path-install) | n/a | n/a | ✅ | ✅ | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| examine-95 - A ROCm Core package from AMD's repository is not reported as the distribution's<br>[`examine-does-not-take-amds-rocm-core-for-the-distributions`](#examine-does-not-take-amds-rocm-core-for-the-distributions) | n/a | n/a | ✅ | ✅ | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| examine-96 - The version command reports a ROCm Core SDK installed from the distribution's packages<br>[`examine-version-reports-a-distribution-packaged-sdk`](#examine-version-reports-a-distribution-packaged-sdk) | n/a | n/a | ✅ | ✅ | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| examine-97 - The version command reports a pre-existing install and the distribution's SDK together<br>[`examine-version-reports-a-path-install-beside-a-distribution-sdk`](#examine-version-reports-a-path-install-beside-a-distribution-sdk) | n/a | n/a | ✅ | ✅ | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| examine-98 - The version command reports a pre-existing install whose version cannot be read<br>[`examine-version-reports-a-path-install-whose-version-is-unreadable`](#examine-version-reports-a-path-install-whose-version-is-unreadable) | n/a | n/a | ✅ | ✅ | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| examine-99 - A distribution SDK whose version cannot be read is reported without a version<br>[`examine-reports-a-distribution-sdk-whose-version-is-unreadable`](#examine-reports-a-distribution-sdk-whose-version-is-unreadable) | n/a | n/a | ✅ | ✅ | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| examine-100 - The version command reports a distribution SDK whose version cannot be read<br>[`examine-version-reports-a-distribution-sdk-whose-version-is-unreadable`](#examine-version-reports-a-distribution-sdk-whose-version-is-unreadable) | n/a | n/a | ✅ | ✅ | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| examine-101 - A plain question about ROCm separates the managed runtime from the distribution's SDK<br>[`examine-plain-answer-separates-the-managed-runtime-from-a-distribution-sdk`](#examine-plain-answer-separates-the-managed-runtime-from-a-distribution-sdk) | n/a | n/a | ✅ | ✅ | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| examine-102 - A machine that is ready but has no SDK is told to install one<br>[`examine-report-ends-on-the-install-for-a-ready-machine`](#examine-report-ends-on-the-install-for-a-ready-machine) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| examine-103 - A machine whose GPU is out of reach is told to diagnose it first<br>[`examine-report-ends-on-diagnose-when-the-gpu-is-out-of-reach`](#examine-report-ends-on-diagnose-when-the-gpu-is-out-of-reach) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| examine-104 - A GPU that only Vulkan can use is pointed at the Vulkan engine<br>[`examine-report-ends-on-the-vulkan-engine-for-an-unsupported-gpu`](#examine-report-ends-on-the-vulkan-engine-for-an-unsupported-gpu) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| examine-105 - A GPU the Windows host reports but the distro cannot reach is sent to diagnose, not to an install<br>[`examine-report-ends-on-diagnose-for-a-host-gpu-the-distro-cannot-reach`](#examine-report-ends-on-diagnose-for-a-host-gpu-the-distro-cannot-reach) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| examine-106 - A GPU with no Vulkan driver and no ROCm support gets no closing command<br>[`examine-report-names-no-next-step-without-a-rocm-command`](#examine-report-names-no-next-step-without-a-rocm-command) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| examine-107 - The support level sends a WSL host with a GPU path that is not ready to diagnose it<br>[`examine-support-level-yields-to-a-wsl-path-that-is-not-ready`](#examine-support-level-yields-to-a-wsl-path-that-is-not-ready) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| examine-108 - A WSL machine whose GPU setup is complete says so in plain words<br>[`examine-driver-line-says-the-wsl-setup-is-complete`](#examine-driver-line-says-the-wsl-setup-is-complete) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| examine-109 - A WSL machine with no GPU device or library says so in plain words<br>[`examine-driver-line-says-the-wsl-gpu-device-or-library-is-missing`](#examine-driver-line-says-the-wsl-gpu-device-or-library-is-missing) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| examine-110 - A machine with the SDK for its GPU installed is told to serve a model<br>[`examine-report-ends-on-serve-when-the-sdk-is-installed`](#examine-report-ends-on-serve-when-the-sdk-is-installed) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| examine-111 - A machine with an SDK for a different GPU is told which family to install<br>[`examine-report-ends-on-install-with-family-for-another-gpus-sdk`](#examine-report-ends-on-install-with-family-for-another-gpus-sdk) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| examine-112 - A GPU this version does not recognize is told to serve a model<br>[`examine-report-ends-on-serve-for-a-gpu-this-version-does-not-recognize`](#examine-report-ends-on-serve-for-a-gpu-this-version-does-not-recognize) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| examine-113 - A script learns that a machine without a GPU is not ready<br>[`examine-check-fails-for-a-machine-without-a-gpu`](#examine-check-fails-for-a-machine-without-a-gpu) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| examine-114 - A machine with a working GPU but no ROCm runtime is not ready<br>[`examine-check-fails-for-a-gpu-without-a-rocm-runtime`](#examine-check-fails-for-a-gpu-without-a-rocm-runtime) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| examine-115 - A machine with a GPU, its driver and a ROCm runtime for that GPU is ready<br>[`examine-check-passes-for-a-ready-machine`](#examine-check-passes-for-a-ready-machine) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| examine-116 - On WSL, a GPU the Windows host sees but the distro cannot reach is not ready<br>[`examine-check-fails-when-wsl-cannot-reach-the-host-gpu`](#examine-check-fails-when-wsl-cannot-reach-the-host-gpu) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| examine-117 - Without the check, a machine that is not ready is still reported without failing<br>[`examine-without-check-still-succeeds-when-not-ready`](#examine-without-check-still-succeeds-when-not-ready) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| examine-118 - The machine-readable report of a machine that is not ready is printed without failing<br>[`examine-json-without-check-still-succeeds-when-not-ready`](#examine-json-without-check-still-succeeds-when-not-ready) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| examine-119 - A GPU with no ROCm build but a working Vulkan driver is ready for the Vulkan engine<br>[`examine-check-passes-for-a-gpu-that-only-vulkan-can-use`](#examine-check-passes-for-a-gpu-that-only-vulkan-can-use) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| examine-120 - Naming a framework without asking for the machine-readable report is refused<br>[`examine-refuses-a-framework-choice-without-the-machine-readable-report`](#examine-refuses-a-framework-choice-without-the-machine-readable-report) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| examine-121 - A PCI listing tool that never answers is reported as having timed out<br>[`examine-lspci-that-never-answers-is-reported-as-timed-out`](#examine-lspci-that-never-answers-is-reported-as-timed-out) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |

#### How the daemon and an engine read each other over stdio

| Scenario | Strix Halo Ubuntu (release)<br><sub>lemonade</sub> | Strix Halo Windows (release)<br><sub>lemonade</sub> | Strix Halo WSL2 (nightly)<br><sub>lemonade</sub> | Strix Halo WSL2 (release)<br><sub>lemonade</sub> | MI300X (queue) Linux (release)<br><sub>vllm</sub> | MI300X (queue) Linux (release)<br><sub>vllm</sub> | MI325X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI325X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI350P (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI350P (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI350X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI350X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI355X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI355X (queue, advisory) Linux (release)<br><sub>vllm</sub> | R9700 (queue) Linux (release)<br><sub>lemonade</sub> | R9700 (queue) Linux (release)<br><sub>lemonade</sub> | W7900 (queue, advisory) Linux (release)<br><sub>lemonade</sub> | W7900 (queue, advisory) Linux (release)<br><sub>lemonade</sub> |
|---|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
| engine-ipc-01 - An engine that answers the stop and then exits non-zero is read as having answered it<br>[`engine-ipc-reads-an-answer-printed-before-a-failing-exit`](#engine-ipc-reads-an-answer-printed-before-a-failing-exit) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| engine-ipc-02 - An engine that prints something unreadable and fails reports its stderr, and the stop still completes<br>[`engine-ipc-reports-an-unreadable-answer-with-the-engines-stderr`](#engine-ipc-reports-an-unreadable-answer-with-the-engines-stderr) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| engine-ipc-03 - An engine's answer in an engine protocol this release cannot use is refused, and the stop still completes<br>[`engine-ipc-refuses-an-answer-in-a-protocol-it-cannot-use`](#engine-ipc-refuses-an-answer-in-a-protocol-it-cannot-use) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| engine-ipc-04 - An engine's answer with a log line before it on stdout is refused, and the stop still completes<br>[`engine-ipc-refuses-an-answer-with-other-output-on-stdout`](#engine-ipc-refuses-an-answer-with-other-output-on-stdout) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| engine-ipc-05 - An engine that answers in this release's engine protocol is read as having answered<br>[`engine-ipc-reads-an-answer-in-its-own-protocol`](#engine-ipc-reads-an-answer-in-its-own-protocol) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| engine-ipc-06 - An engine that answers in a newer engine protocol that only adds to this release's is read as having answered<br>[`engine-ipc-reads-an-answer-in-a-newer-compatible-protocol`](#engine-ipc-reads-an-answer-in-a-newer-compatible-protocol) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| engine-ipc-07 - An engine that names no engine protocol, as one from before the field, is read as having answered<br>[`engine-ipc-reads-an-answer-that-names-no-protocol`](#engine-ipc-reads-an-answer-that-names-no-protocol) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| engine-ipc-08 - An engine asked to stop a server in an engine protocol it cannot serve refuses, and leaves the server running<br>[`engine-ipc-engine-refuses-a-request-in-a-protocol-it-cannot-serve`](#engine-ipc-engine-refuses-a-request-in-a-protocol-it-cannot-serve) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| engine-ipc-09 - An engine sent a method it does not have, in an engine protocol it cannot serve, refuses it for the protocol<br>[`engine-ipc-engine-refuses-an-unknown-method-in-a-protocol-it-cannot-serve`](#engine-ipc-engine-refuses-an-unknown-method-in-a-protocol-it-cannot-serve) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| engine-ipc-10 - An engine asked to stop a server with a protocol version that is not text refuses, and leaves the server running<br>[`engine-ipc-engine-refuses-a-version-that-is-not-text`](#engine-ipc-engine-refuses-a-version-that-is-not-text) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| engine-ipc-11 - An engine sent a method it does not have, in its own engine protocol, says it has no such method<br>[`engine-ipc-engine-answers-an-unknown-method`](#engine-ipc-engine-answers-an-unknown-method) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| engine-ipc-12 - An engine sent something that is not a request says so in an answer<br>[`engine-ipc-engine-answers-input-that-is-not-a-request`](#engine-ipc-engine-answers-input-that-is-not-a-request) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |

#### Interactive dashboard

| Scenario | Strix Halo Ubuntu (release)<br><sub>lemonade</sub> | Strix Halo Windows (release)<br><sub>lemonade</sub> | Strix Halo WSL2 (nightly)<br><sub>lemonade</sub> | Strix Halo WSL2 (release)<br><sub>lemonade</sub> | MI300X (queue) Linux (release)<br><sub>vllm</sub> | MI300X (queue) Linux (release)<br><sub>vllm</sub> | MI325X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI325X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI350P (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI350P (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI350X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI350X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI355X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI355X (queue, advisory) Linux (release)<br><sub>vllm</sub> | R9700 (queue) Linux (release)<br><sub>lemonade</sub> | R9700 (queue) Linux (release)<br><sub>lemonade</sub> | W7900 (queue, advisory) Linux (release)<br><sub>lemonade</sub> | W7900 (queue, advisory) Linux (release)<br><sub>lemonade</sub> |
|---|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
| dash-01 - A user opens the dashboard and navigates to ROCm setup<br>[`dash-opens-and-navigates`](#dash-opens-and-navigates) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| dash-02 - A user receives a response in interactive chat<br>[`dash-chat-offline-reply`](#dash-chat-offline-reply) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| dash-03 - The dashboard reports a model that is still loading as loading<br>[`dash-loading-service-status`](#dash-loading-service-status) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| dash-04 - Observe displays metrics from a managed model<br>[`dash-managed-service-metrics`](#dash-managed-service-metrics) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| dash-05 - A user can discover dashboard help and next-step guidance<br>[`dash-help-guidance`](#dash-help-guidance) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| dash-06 - A user navigates to Serving through the command palette<br>[`dash-command-palette-navigation`](#dash-command-palette-navigation) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| dash-07 - A managed model is visible in the dashboard<br>[`dash-managed-service-visible`](#dash-managed-service-visible) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| dash-08 - Gen throughput stays visible for the validity window after a scrape failure<br>[`dash-gen-tps-held-after-scrape-failure`](#dash-gen-tps-held-after-scrape-failure) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| dash-09 - Gen throughput expires after the validity window following sustained failure<br>[`dash-gen-tps-expiry-boundary`](#dash-gen-tps-expiry-boundary) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| dash-10 - The launcher front door shows a live serving model rather than idle<br>[`dash-launcher-shows-live-serving-instance`](#dash-launcher-shows-live-serving-instance) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| dash-11 - Escape closes a manager overlay on any tab<br>[`dash-manager-escape-closes-on-any-tab`](#dash-manager-escape-closes-on-any-tab) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| dash-12 - A surfaced tool call defaults to Deny and confirming without moving denies it<br>[`dash-chat-approval-defaults-to-deny`](#dash-chat-approval-defaults-to-deny) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| dash-13 - Opening instance detail dims the screen behind the popup<br>[`dash-instance-detail-dims-backdrop`](#dash-instance-detail-dims-backdrop) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| dash-14 - Escape opens the menu when idle on the Chat tab<br>[`dash-chat-idle-escape-opens-menu`](#dash-chat-idle-escape-opens-menu) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| dash-15 - Opening the theme picker dims the screen behind it<br>[`dash-theme-picker-dims-backdrop`](#dash-theme-picker-dims-backdrop) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| dash-16 - Replaying a missing recording fails before entering the dashboard<br>[`dash-replay-missing-file-fails-fast`](#dash-replay-missing-file-fails-fast) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| dash-17 - A SIGTERM restores the terminal and exits 143<br>[`dash-sigterm-restores-terminal`](#dash-sigterm-restores-terminal) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| dash-18 - A SIGINT restores the terminal and exits 130<br>[`dash-sigint-restores-terminal`](#dash-sigint-restores-terminal) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| dash-19 - A SIGTERM to the launcher hub restores the terminal after a session<br>[`dash-launcher-sigterm-restores-terminal-across-a-session`](#dash-launcher-sigterm-restores-terminal-across-a-session) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| dash-20 - Typing Ctrl-C in the dashboard restores the terminal and exits 130<br>[`dash-ctrl-c-restores-terminal`](#dash-ctrl-c-restores-terminal) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| dash-21 - Typing Ctrl-C at the launcher front door restores the terminal and exits 130<br>[`dash-launcher-ctrl-c-restores-terminal`](#dash-launcher-ctrl-c-restores-terminal) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| dash-22 - Instance detail shows a scroll hint when content overflows<br>[`dash-instance-detail-scroll-hint`](#dash-instance-detail-scroll-hint) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| dash-23 - The onboarding Configure step opens the install-folder browser<br>[`dash-onboarding-configure-folder-browse`](#dash-onboarding-configure-folder-browse) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| dash-24 - Dashboard displays GPU telemetry through WSL<br>[`dash-reports-wsl-gpu-telemetry`](#dash-reports-wsl-gpu-telemetry) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| dash-25 - Adopt existing opens the folder browser rooted at the session's own working directory<br>[`dash-onboarding-adopt-honors-spawn-cwd`](#dash-onboarding-adopt-honors-spawn-cwd) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| dash-26 - Quitting while a model is being served asks for confirmation first<br>[`dash-quit-confirm-when-serving`](#dash-quit-confirm-when-serving) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| dash-27 - Quitting the launcher while a model is being served asks for confirmation first<br>[`dash-launcher-quit-confirm-when-serving`](#dash-launcher-quit-confirm-when-serving) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| dash-28 - Running the quit prompt's printed stop command actually stops the model<br>[`dash-quit-prompt-stop-command-actually-works`](#dash-quit-prompt-stop-command-actually-works) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| dash-29 - Quitting chat with /quit while a model is being served asks for confirmation first<br>[`dash-chat-quit-confirm-when-serving`](#dash-chat-quit-confirm-when-serving) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| dash-30 - Quitting a dashboard opened from the launcher does not ask twice<br>[`dash-launcher-hosted-dashboard-quit-is-not-asked-twice`](#dash-launcher-hosted-dashboard-quit-is-not-asked-twice) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| dash-31 - Quitting chat opened from the launcher does not ask twice<br>[`dash-launcher-hosted-chat-quit-is-not-asked-twice`](#dash-launcher-hosted-chat-quit-is-not-asked-twice) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| dash-32 - Ctrl-C quits immediately even while a model is being served<br>[`dash-ctrl-c-skips-the-quit-confirm-while-serving`](#dash-ctrl-c-skips-the-quit-confirm-while-serving) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| dash-33 - Quitting with nothing serving exits immediately, without asking<br>[`dash-quit-skips-confirm-with-nothing-serving`](#dash-quit-skips-confirm-with-nothing-serving) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| dash-34 - Choosing Quit from the Esc menu while a model is being served asks for confirmation first<br>[`dash-esc-menu-quit-row-confirms-when-serving`](#dash-esc-menu-quit-row-confirms-when-serving) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| dash-35 - The compact GPU row shows VRAM in binary units<br>[`dash-gpu-vram-uses-binary-units`](#dash-gpu-vram-uses-binary-units) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| dash-36 - Adopting a folder whose own path contains a space quotes it in the approval preview<br>[`dash-onboarding-adopt-whitespace-cwd-quotes-approval-preview`](#dash-onboarding-adopt-whitespace-cwd-quotes-approval-preview) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| dash-37 - The hero shows placeholders, not fake zeros, when no GPU is detected<br>[`dash-reports-no-gpu-telemetry`](#dash-reports-no-gpu-telemetry) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| dash-38 - A user reviews a Doctor report in the dashboard before anything is sent<br>[`dash-doctor-report-is-reviewed-before-sending`](#dash-doctor-report-is-reviewed-before-sending) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| dash-39 - A user reads the warning behind the header badge<br>[`dash-warning-badge-opens-the-warning`](#dash-warning-badge-opens-the-warning) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| dash-40 - The Services manager colors each service's status by its state<br>[`dash-services-status-colored-by-state`](#dash-services-status-colored-by-state) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| dash-41 - Home counts a still-loading model as running and shows its stage<br>[`dash-home-lists-starting-service`](#dash-home-lists-starting-service) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| dash-42 - Instance detail lists recent throughput samples for a serving model<br>[`dash-instance-detail-recent-throughput`](#dash-instance-detail-recent-throughput) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| dash-43 - A managed model stays on screen while its registry cannot be read<br>[`dash-managed-model-survives-unreadable-registry`](#dash-managed-model-survives-unreadable-registry) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| dash-44 - A newly served model appears while another record in the registry cannot be read<br>[`dash-new-model-appears-beside-unreadable-record`](#dash-new-model-appears-beside-unreadable-record) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| dash-45 - Opening the serve wizard shows only the model, Advanced settings, and Launch<br>[`dash-serve-wizard-opens-collapsed`](#dash-serve-wizard-opens-collapsed) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| dash-46 - Escape cancels an in-progress host edit without closing the serve wizard<br>[`dash-serve-wizard-escape-cancels-edit-without-closing`](#dash-serve-wizard-escape-cancels-edit-without-closing) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| dash-47 - An automatic serve form stages a bare serve command with an automatic port<br>[`dash-serve-wizard-automatic-form-stages-bare-serve`](#dash-serve-wizard-automatic-form-stages-bare-serve) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| dash-48 - A custom host with an automatic port is refused in the form<br>[`dash-serve-wizard-refuses-custom-host-with-automatic-port`](#dash-serve-wizard-refuses-custom-host-with-automatic-port) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| dash-49 - A public host is refused in the form with the CLI pointer<br>[`dash-serve-wizard-refuses-public-host`](#dash-serve-wizard-refuses-public-host) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| dash-50 - The CPU graph stays a line when the host is idle<br>[`dash-idle-cpu-graph-is-continuous`](#dash-idle-cpu-graph-is-continuous) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| dash-51 - A modest core count puts the CPU graph beside the per-core strip<br>[`dash-cpu-boxes-side-by-side`](#dash-cpu-boxes-side-by-side) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| dash-52 - A real managed Lemonade GPU model responds to inference and appears in the dashboard<br>[`dash-lemonade-managed-inference-journey`](#dash-lemonade-managed-inference-journey) | ✅ | n/a | n/a | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| dash-53 - External Lemonade protocol discovery displays every loaded model without adopting the service<br>[`dash-lemonade-external-protocol-discovery`](#dash-lemonade-external-protocol-discovery) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| dash-54 - External Lemonade protocol models disappear on unload, return on reload, and disappear again when the server stops responding<br>[`dash-lemonade-external-protocol-transitions`](#dash-lemonade-external-protocol-transitions) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| dash-55 - The Esc menu still shows its selected action on a terminal too short for the logo<br>[`dash-esc-menu-survives-a-short-terminal`](#dash-esc-menu-survives-a-short-terminal) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| dash-56 - Closing one dashboard leaves another open dashboard connected<br>[`dash-second-session-survives-first-closing`](#dash-second-session-survives-first-closing) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| dash-57 - A dashboard whose telemetry daemon could not start says why after it closes<br>[`dash-reports-unusable-telemetry-socket-on-exit`](#dash-reports-unusable-telemetry-socket-on-exit) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| dash-58 - A dashboard that stays open through a hand-off lists each benchmark result once<br>[`dash-handoff-lists-each-benchmark-result-once`](#dash-handoff-lists-each-benchmark-result-once) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| dash-59 - A dashboard whose telemetry daemon stopped serving says so after it closes<br>[`dash-reports-telemetry-daemon-that-stopped-serving`](#dash-reports-telemetry-daemon-that-stopped-serving) | ✅ | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| dash-60 - A dashboard ended with Ctrl-C still says why its telemetry daemon could not start<br>[`dash-reports-unusable-telemetry-socket-on-ctrl-c`](#dash-reports-unusable-telemetry-socket-on-ctrl-c) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| dash-61 - A dashboard ended by a SIGTERM still says why its telemetry daemon could not start<br>[`dash-reports-unusable-telemetry-socket-on-sigterm`](#dash-reports-unusable-telemetry-socket-on-sigterm) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| dash-62 - A dashboard ended by a SIGINT still says why its telemetry daemon could not start<br>[`dash-reports-unusable-telemetry-socket-on-sigint`](#dash-reports-unusable-telemetry-socket-on-sigint) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| dash-63 - Serving a model from the launcher opens the form in its own window and Escape returns to the menu<br>[`dash-launcher-serve-row-opens-a-focused-window`](#dash-launcher-serve-row-opens-a-focused-window) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| dash-64 - The quit prompt still shows the stop command on a short terminal<br>[`dash-quit-confirm-survives-a-short-terminal`](#dash-quit-confirm-survives-a-short-terminal) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| dash-65 - A quit prompt too tall for the window says so and names the keys that scroll it<br>[`dash-quit-confirm-overflow-names-its-keys`](#dash-quit-confirm-overflow-names-its-keys) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| dash-66 - Letter shortcuts still work with Caps Lock on<br>[`dash-caps-lock-letter-shortcuts`](#dash-caps-lock-letter-shortcuts) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| dash-67 - A dialog streaming a job's output opens at the newest output, not the oldest<br>[`dash-dialog-follows-newest-output`](#dash-dialog-follows-newest-output) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| dash-68 - Nothing is marked where every engine has an adapter<br>[`dash-serve-wizard-marks-nothing-where-every-engine-runs`](#dash-serve-wizard-marks-nothing-where-every-engine-runs) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| dash-69 - The same keys stage a vLLM launch where vLLM has an adapter<br>[`dash-serve-wizard-stages-a-launch-where-the-engine-runs`](#dash-serve-wizard-stages-a-launch-where-the-engine-runs) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| dash-70 - Releasing and restoring mouse capture changes the terminal's real tracking mode<br>[`dash-mouse-capture-toggle-changes-the-real-terminal-mode`](#dash-mouse-capture-toggle-changes-the-real-terminal-mode) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |

#### Lemonade installs on disk

| Scenario | Strix Halo Ubuntu (release)<br><sub>lemonade</sub> | Strix Halo Windows (release)<br><sub>lemonade</sub> | Strix Halo WSL2 (nightly)<br><sub>lemonade</sub> | Strix Halo WSL2 (release)<br><sub>lemonade</sub> | MI300X (queue) Linux (release)<br><sub>vllm</sub> | MI300X (queue) Linux (release)<br><sub>vllm</sub> | MI325X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI325X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI350P (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI350P (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI350X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI350X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI355X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI355X (queue, advisory) Linux (release)<br><sub>vllm</sub> | R9700 (queue) Linux (release)<br><sub>lemonade</sub> | R9700 (queue) Linux (release)<br><sub>lemonade</sub> | W7900 (queue, advisory) Linux (release)<br><sub>lemonade</sub> | W7900 (queue, advisory) Linux (release)<br><sub>lemonade</sub> |
|---|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
| lemonade-installs-01 - A Lemonade install the drive cannot hold is refused before downloading<br>[`lemonade-installs-refused-without-space`](#lemonade-installs-refused-without-space) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| lemonade-installs-02 - Serving with Lemonade on a drive that cannot hold it is refused before downloading<br>[`lemonade-installs-serve-refused-without-space`](#lemonade-installs-serve-refused-without-space) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| lemonade-installs-03 - The disk report lists both Lemonade copies and flags the unused one<br>[`lemonade-installs-storage-lists-both-copies`](#lemonade-installs-storage-lists-both-copies) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| lemonade-installs-04 - Removing the ROCm install that held Lemonade clears its install record<br>[`lemonade-installs-runtime-uninstall-clears-record`](#lemonade-installs-runtime-uninstall-clears-record) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| lemonade-installs-05 - A record naming a folder with no install does not make the surviving copy reclaimable<br>[`lemonade-installs-dangling-record-keeps-the-survivor`](#lemonade-installs-dangling-record-keeps-the-survivor) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| lemonade-installs-06 - Uninstalling a read-only ROCm install leaves its Lemonade copy, and the report says so<br>[`lemonade-installs-read-only-runtime-keeps-its-copy`](#lemonade-installs-read-only-runtime-keeps-its-copy) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| lemonade-installs-07 - A Lemonade install on a host with too old a glibc and no OpenSSL 3 is refused before downloading<br>[`lemonade-installs-refused-on-too-old-host-libraries`](#lemonade-installs-refused-on-too-old-host-libraries) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| lemonade-installs-08 - Turning the host-library check off lets a Lemonade install go ahead with a warning<br>[`lemonade-installs-host-library-check-opt-out`](#lemonade-installs-host-library-check-opt-out) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| lemonade-installs-09 - Re-running a Lemonade install on a host too old for it leaves the installed copy as it is<br>[`lemonade-installs-refused-on-too-old-host-libraries-when-installed`](#lemonade-installs-refused-on-too-old-host-libraries-when-installed) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| lemonade-installs-10 - A Lemonade install says the active ROCm SDK is offered to it and stages the root Lemonade accepts<br>[`lemonade-installs-offers-the-active-sdk`](#lemonade-installs-offers-the-active-sdk) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| lemonade-installs-11 - A Lemonade install does not say the active ROCm SDK is offered when its version cannot be read<br>[`lemonade-installs-does-not-claim-an-sdk-it-cannot-offer`](#lemonade-installs-does-not-claim-an-sdk-it-cannot-offer) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| lemonade-installs-12 - A Lemonade install on Windows says the active ROCm SDK is offered to it and stages nothing<br>[`lemonade-installs-offers-the-windows-sdk-as-it-is`](#lemonade-installs-offers-the-windows-sdk-as-it-is) | n/a | ✅ | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| lemonade-installs-13 - A Lemonade reinstall the drive cannot hold is refused and leaves the installed copy as it is<br>[`lemonade-installs-reinstall-refused-without-space-keeps-installed-copy`](#lemonade-installs-reinstall-refused-without-space-keeps-installed-copy) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| lemonade-installs-14 - A Lemonade backend download shows which file is arriving and how much of it has arrived<br>[`lemonade-installs-backend-download-shows-progress`](#lemonade-installs-backend-download-shows-progress) | n/a | n/a | ✅ | ✅ | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| lemonade-installs-15 - A backend install that goes quiet still tells the user it is working<br>[`lemonade-installs-quiet-backend-install-keeps-talking`](#lemonade-installs-quiet-backend-install-keeps-talking) | n/a | n/a | ✅ | ✅ | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| lemonade-installs-16 - A failed backend install says why, and its retry counts from the start<br>[`lemonade-installs-failed-backend-install-says-why-and-starts-over`](#lemonade-installs-failed-backend-install-says-why-and-starts-over) | n/a | n/a | ✅ | ✅ | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| lemonade-installs-17 - A Lemonade that stops answering does not hold serving forever<br>[`lemonade-installs-stalled-backend-install-is-given-up-on`](#lemonade-installs-stalled-backend-install-is-given-up-on) | n/a | n/a | ✅ | ✅ | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| lemonade-installs-18 - A failure Lemonade reports after saying the install completed still fails it<br>[`lemonade-installs-failure-after-complete-still-fails`](#lemonade-installs-failure-after-complete-still-fails) | n/a | n/a | ✅ | ✅ | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| lemonade-installs-19 - A Lemonade API key in the environment is presented by the backend install<br>[`lemonade-installs-environment-key-is-presented`](#lemonade-installs-environment-key-is-presented) | n/a | n/a | ✅ | ✅ | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| lemonade-installs-20 - A Lemonade API key the install cannot send is refused without being shown or retried<br>[`lemonade-installs-unsendable-environment-key-is-refused`](#lemonade-installs-unsendable-environment-key-is-refused) | n/a | n/a | ✅ | ✅ | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |

#### Local server record cleanup

| Scenario | Strix Halo Ubuntu (release)<br><sub>lemonade</sub> | Strix Halo Windows (release)<br><sub>lemonade</sub> | Strix Halo WSL2 (nightly)<br><sub>lemonade</sub> | Strix Halo WSL2 (release)<br><sub>lemonade</sub> | MI300X (queue) Linux (release)<br><sub>vllm</sub> | MI300X (queue) Linux (release)<br><sub>vllm</sub> | MI325X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI325X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI350P (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI350P (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI350X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI350X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI355X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI355X (queue, advisory) Linux (release)<br><sub>vllm</sub> | R9700 (queue) Linux (release)<br><sub>lemonade</sub> | R9700 (queue) Linux (release)<br><sub>lemonade</sub> | W7900 (queue, advisory) Linux (release)<br><sub>lemonade</sub> | W7900 (queue, advisory) Linux (release)<br><sub>lemonade</sub> |
|---|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
| service-cleanup-01 - Removing a stopped record deletes every file it owns<br>[`service-cleanup-removes-every-file-a-record-owns`](#service-cleanup-removes-every-file-a-record-owns) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| service-cleanup-02 - Removing a running local server is refused<br>[`service-cleanup-refuses-a-running-server`](#service-cleanup-refuses-a-running-server) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| service-cleanup-03 - Pruning previews first, then sweeps leftover engine state<br>[`service-cleanup-prunes-previews-then-sweeps-leftovers`](#service-cleanup-prunes-previews-then-sweeps-leftovers) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| service-cleanup-04 - The default keeps a fresh record and --any-age takes it<br>[`service-cleanup-any-age-takes-what-the-default-kept`](#service-cleanup-any-age-takes-what-the-default-kept) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| service-cleanup-05 - A record whose server died long ago is pruned by default<br>[`service-cleanup-prunes-a-server-that-died-long-ago`](#service-cleanup-prunes-a-server-that-died-long-ago) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| service-cleanup-06 - A file prune cannot remove is named and fails the command<br>[`service-cleanup-names-a-file-it-could-not-remove`](#service-cleanup-names-a-file-it-could-not-remove) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| service-cleanup-07 - Prune waits for an in-flight launch instead of sweeping its key<br>[`service-cleanup-prune-waits-for-a-launch-to-publish`](#service-cleanup-prune-waits-for-a-launch-to-publish) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |

#### Local server records

| Scenario | Strix Halo Ubuntu (release)<br><sub>lemonade</sub> | Strix Halo Windows (release)<br><sub>lemonade</sub> | Strix Halo WSL2 (nightly)<br><sub>lemonade</sub> | Strix Halo WSL2 (release)<br><sub>lemonade</sub> | MI300X (queue) Linux (release)<br><sub>vllm</sub> | MI300X (queue) Linux (release)<br><sub>vllm</sub> | MI325X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI325X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI350P (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI350P (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI350X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI350X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI355X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI355X (queue, advisory) Linux (release)<br><sub>vllm</sub> | R9700 (queue) Linux (release)<br><sub>lemonade</sub> | R9700 (queue) Linux (release)<br><sub>lemonade</sub> | W7900 (queue, advisory) Linux (release)<br><sub>lemonade</sub> | W7900 (queue, advisory) Linux (release)<br><sub>lemonade</sub> |
|---|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
| server-records-01 - The disk report names the folder local server records are kept in<br>[`server-records-storage-report-names-the-folder`](#server-records-storage-report-names-the-folder) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| server-records-02 - The dashboard's services overlay counts records that are no longer running<br>[`server-records-dashboard-overlay-counts-them`](#server-records-dashboard-overlay-counts-them) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |

#### Log inspection

| Scenario | Strix Halo Ubuntu (release)<br><sub>lemonade</sub> | Strix Halo Windows (release)<br><sub>lemonade</sub> | Strix Halo WSL2 (nightly)<br><sub>lemonade</sub> | Strix Halo WSL2 (release)<br><sub>lemonade</sub> | MI300X (queue) Linux (release)<br><sub>vllm</sub> | MI300X (queue) Linux (release)<br><sub>vllm</sub> | MI325X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI325X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI350P (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI350P (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI350X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI350X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI355X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI355X (queue, advisory) Linux (release)<br><sub>vllm</sub> | R9700 (queue) Linux (release)<br><sub>lemonade</sub> | R9700 (queue) Linux (release)<br><sub>lemonade</sub> | W7900 (queue, advisory) Linux (release)<br><sub>lemonade</sub> | W7900 (queue, advisory) Linux (release)<br><sub>lemonade</sub> |
|---|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
| logs-01 - Searching logs reports how many recent lines match<br>[`logs-search-reports-match-count`](#logs-search-reports-match-count) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| logs-02 - Searching logs for an absent term reports no matches<br>[`logs-search-absent-term-no-matches`](#logs-search-absent-term-no-matches) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| logs-03 - Asking for a service and a search term at once is refused<br>[`logs-service-and-search-conflict`](#logs-service-and-search-conflict) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| logs-04 - Following a stopped server's logs prints them and returns<br>[`logs-follow-stopped-service-returns`](#logs-follow-stopped-service-returns) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| logs-05 - Following without naming a server is refused<br>[`logs-follow-requires-service`](#logs-follow-requires-service) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| logs-06 - Following a stopped server's logs through the services command returns<br>[`logs-services-follow-stopped-service-returns`](#logs-services-follow-stopped-service-returns) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| logs-07 - Following a failed server's logs prints them and exits with an error<br>[`logs-follow-failed-service-exits-nonzero`](#logs-follow-failed-service-exits-nonzero) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| logs-08 - A log with a byte that is not valid text still yields its matching lines<br>[`logs-invalid-byte-keeps-matching-lines`](#logs-invalid-byte-keeps-matching-lines) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| logs-09 - A server log whose only line is longer than the read bound is not reported as having no output<br>[`logs-service-log-longer-than-the-read-bound-is-not-called-empty`](#logs-service-log-longer-than-the-read-bound-is-not-called-empty) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| logs-10 - An empty server log is reported as having no output yet<br>[`logs-service-log-empty-says-no-output-yet`](#logs-service-log-empty-says-no-output-yet) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| logs-11 - A ComfyUI log whose only line is longer than the read bound is not reported as empty<br>[`logs-comfyui-log-longer-than-the-read-bound-is-not-called-empty`](#logs-comfyui-log-longer-than-the-read-bound-is-not-called-empty) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| logs-12 - An empty ComfyUI log is reported as empty<br>[`logs-comfyui-log-empty-says-empty`](#logs-comfyui-log-empty-says-empty) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| logs-13 - The service_logs tool does not report a log with one over-long line as empty<br>[`logs-service-logs-tool-longer-than-the-read-bound-is-not-called-empty`](#logs-service-logs-tool-longer-than-the-read-bound-is-not-called-empty) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| logs-14 - The service_logs tool reports an empty log as having no output yet<br>[`logs-service-logs-tool-empty-says-no-output-yet`](#logs-service-logs-tool-empty-says-no-output-yet) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| logs-15 - A command log whose only line is longer than the read bound is not reported as no logs found<br>[`logs-command-log-longer-than-the-read-bound-is-not-called-absent`](#logs-command-log-longer-than-the-read-bound-is-not-called-absent) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| logs-16 - The service_logs tool reports the lines it returned, not the number it was asked for<br>[`logs-service-logs-tool-reports-lines-returned`](#logs-service-logs-tool-reports-lines-returned) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |

#### Model catalog listing

| Scenario | Strix Halo Ubuntu (release)<br><sub>lemonade</sub> | Strix Halo Windows (release)<br><sub>lemonade</sub> | Strix Halo WSL2 (nightly)<br><sub>lemonade</sub> | Strix Halo WSL2 (release)<br><sub>lemonade</sub> | MI300X (queue) Linux (release)<br><sub>vllm</sub> | MI300X (queue) Linux (release)<br><sub>vllm</sub> | MI325X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI325X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI350P (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI350P (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI350X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI350X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI355X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI355X (queue, advisory) Linux (release)<br><sub>vllm</sub> | R9700 (queue) Linux (release)<br><sub>lemonade</sub> | R9700 (queue) Linux (release)<br><sub>lemonade</sub> | W7900 (queue, advisory) Linux (release)<br><sub>lemonade</sub> | W7900 (queue, advisory) Linux (release)<br><sub>lemonade</sub> |
|---|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
| model-catalog-01 - Discovering available AIM images via rocm model<br>[`model-catalog-lists-aim-recipe`](#model-catalog-lists-aim-recipe) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| model-catalog-02 - AIM image is flagged unavailable with no Docker daemon<br>[`model-catalog-flags-aim-unavailable-with-no-docker-daemon`](#model-catalog-flags-aim-unavailable-with-no-docker-daemon) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| model-catalog-03 - A stale AIM catalog entry is flagged in rocm model --verbose<br>[`model-catalog-warns-on-stale-aim-entry`](#model-catalog-warns-on-stale-aim-entry) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| model-catalog-04 - A tool-using client asking about models gets the recommendations<br>[`model-catalog-tool-client-gets-the-recommendations`](#model-catalog-tool-client-gets-the-recommendations) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| model-catalog-05 - A tool-using client can still ask for the full diagnostics<br>[`model-catalog-tool-client-can-ask-for-diagnostics`](#model-catalog-tool-client-can-ask-for-diagnostics) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| model-catalog-06 - A small machine is recommended models it can run<br>[`model-catalog-recommends-only-what-this-machine-can-run`](#model-catalog-recommends-only-what-this-machine-can-run) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| model-catalog-07 - A machine too small for any curated model is told so<br>[`model-catalog-says-when-nothing-fits`](#model-catalog-says-when-nothing-fits) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| model-catalog-08 - A machine whose memory could not be read is not narrowed<br>[`model-catalog-does-not-narrow-an-unmeasured-machine`](#model-catalog-does-not-narrow-an-unmeasured-machine) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| model-catalog-09 - An assistant is told what the user is told<br>[`model-catalog-assistant-is-told-what-the-user-is-told`](#model-catalog-assistant-is-told-what-the-user-is-told) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| model-catalog-10 - A machine whose graphics share system memory is recommended models that fit it<br>[`model-catalog-narrows-a-machine-whose-graphics-share-memory`](#model-catalog-narrows-a-machine-whose-graphics-share-memory) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| model-catalog-11 - A machine whose shared memory cannot be read is not narrowed<br>[`model-catalog-does-not-narrow-unreadable-shared-memory`](#model-catalog-does-not-narrow-unreadable-shared-memory) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| model-catalog-12 - A machine whose graphics report no memory of their own is narrowed on the shared pool<br>[`model-catalog-narrows-shared-memory-with-no-vram-reading`](#model-catalog-narrows-shared-memory-with-no-vram-reading) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| model-catalog-13 - The per-recipe detail calls shared memory what it is<br>[`model-catalog-detail-names-shared-memory`](#model-catalog-detail-names-shared-memory) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |

#### Model serving

| Scenario | Strix Halo Ubuntu (release)<br><sub>lemonade</sub> | Strix Halo Windows (release)<br><sub>lemonade</sub> | Strix Halo WSL2 (nightly)<br><sub>lemonade</sub> | Strix Halo WSL2 (release)<br><sub>lemonade</sub> | MI300X (queue) Linux (release)<br><sub>vllm</sub> | MI300X (queue) Linux (release)<br><sub>vllm</sub> | MI325X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI325X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI350P (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI350P (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI350X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI350X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI355X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI355X (queue, advisory) Linux (release)<br><sub>vllm</sub> | R9700 (queue) Linux (release)<br><sub>lemonade</sub> | R9700 (queue) Linux (release)<br><sub>lemonade</sub> | W7900 (queue, advisory) Linux (release)<br><sub>lemonade</sub> | W7900 (queue, advisory) Linux (release)<br><sub>lemonade</sub> |
|---|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
| serve-01 - Short model names are expanded to their full name<br>[`serve-short-name-expansion`](#serve-short-name-expansion) | ✗ | ✗ | ✗ | ✗ | ✗ | ✗ | ✗ | ✗ | ✗ | ✗ | ✗ | ✗ | ✗ | ✗ | ✗ | ✗ | ✗ | ✗ |
| serve-02 - Every engine expands a short name rather than serving it<br>[`serve-short-name-consistent-across-engines`](#serve-short-name-consistent-across-engines) | ✗ | ✗ | ✗ | ✗ | ✗ | ✗ | ✗ | ✗ | ✗ | ✗ | ✗ | ✗ | ✗ | ✗ | ✗ | ✗ | ✗ | ✗ |
| serve-03 - A running model server is discoverable by name<br>[`serve-discoverable-by-name`](#serve-discoverable-by-name) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| serve-04 - Running services show the correct connection details<br>[`serve-connection-details`](#serve-connection-details) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| serve-05 - A served model responds to inference requests on vLLM<br>[`serve-vllm-inference`](#serve-vllm-inference) | n/a | n/a | n/a | n/a | n/a | ✅ | n/a | ✅ | n/a | ✅ | n/a | ✅ | n/a | ✅ | n/a | n/a | n/a | n/a |
| serve-06 - A large platform-specific model serves and responds to inference<br>[`serve-large-model-inference`](#serve-large-model-inference) | ❌FAIL | ✅ | n/a | n/a | n/a | ✅ | n/a | ✅ | n/a | ✅ | n/a | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ |
| serve-07 - A model served on lemonade responds to inference requests<br>[`serve-lemonade-inference`](#serve-lemonade-inference) | ✅ | ✅ | n/a | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| serve-08 - A canonical Hugging Face checkpoint serves and responds to inference<br>[`serve-hf-checkpoint-inference`](#serve-hf-checkpoint-inference) | ✅ | ✅ | n/a | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| serve-09 - Serving a model without specifying an engine produces a working endpoint<br>[`serve-default-engine-working-endpoint`](#serve-default-engine-working-endpoint) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| serve-10 - A default-engine served model responds to inference requests<br>[`serve-default-engine-inference`](#serve-default-engine-inference) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| serve-11 - vLLM is the default serving engine on Instinct<br>[`serve-vllm-default-on-instinct`](#serve-vllm-default-on-instinct) | n/a | n/a | n/a | n/a | n/a | ✅ | n/a | ✅ | n/a | ✅ | n/a | ✅ | n/a | ✅ | n/a | n/a | n/a | n/a |
| serve-12 - A service reported ready can immediately serve inference<br>[`serve-readiness-contract`](#serve-readiness-contract) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| serve-13 - Serving is refused on a host with no AMD GPU<br>[`serve-no-gpu-fails-fast`](#serve-no-gpu-fails-fast) | n/a | n/a | ✅ | ✅ | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| serve-14 - Serving with a temperature below zero is refused with a clear reason<br>[`serve-negative-temperature-rejected`](#serve-negative-temperature-rejected) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| serve-15 - Serving is refused when every GPU is masked from view<br>[`serve-masked-devices-fail`](#serve-masked-devices-fail) | ✅ | n/a | n/a | n/a | n/a | ✅ | n/a | ✅ | n/a | ✅ | n/a | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ |
| serve-16 - Serving pinned to a GPU that does not exist is refused<br>[`serve-absent-gpu-index-rejected`](#serve-absent-gpu-index-rejected) | ✅ | ✅ | n/a | n/a | n/a | ✅ | n/a | ✅ | n/a | ✅ | n/a | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ |
| serve-17 - Selecting both a runtime and an environment at once is refused<br>[`serve-runtime-and-env-selectors-conflict`](#serve-runtime-and-env-selectors-conflict) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| serve-18 - Repeated Lemonade preparation failure gives the user a recovery path<br>[`serve-lemonade-preparation-recovery`](#serve-lemonade-preparation-recovery) | n/a | n/a | ✅ | ✅ | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| serve-19 - Serving pinned to a GPU hidden by the visibility mask is refused<br>[`serve-masked-gpu-index-rejected`](#serve-masked-gpu-index-rejected) | ✅ | n/a | n/a | n/a | n/a | ✅ | n/a | ✅ | n/a | ✅ | n/a | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ |
| serve-20 - Serving pinned past the ROCR-reindexed visible set is refused<br>[`serve-rocr-reindexed-gpu-index-rejected`](#serve-rocr-reindexed-gpu-index-rejected) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| serve-21 - Serving is refused when ROCR hides every GPU a HIP mask names<br>[`serve-rocr-empty-mask-beats-hip-mask`](#serve-rocr-empty-mask-beats-hip-mask) | ✅ | n/a | n/a | n/a | n/a | ✅ | n/a | ✅ | n/a | ✅ | n/a | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ |
| serve-22 - A failed local server is counted in the default list<br>[`serve-past-attempts-surfaced`](#serve-past-attempts-surfaced) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| serve-23 - A vLLM serve plan on a nearly-full GPU points at the memory knob<br>[`serve-vllm-low-vram-oom-guidance`](#serve-vllm-low-vram-oom-guidance) | n/a | n/a | n/a | n/a | n/a | ✅ | n/a | ✅ | n/a | ✅ | n/a | ✅ | n/a | ✅ | n/a | n/a | n/a | n/a |
| serve-24 - Reusing a running server without a key refuses a --require-api-key request<br>[`serve-require-api-key-refuses-unauthenticated-reuse`](#serve-require-api-key-refuses-unauthenticated-reuse) | ✅ | n/a | n/a | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| serve-25 - The recommended model list prints ASCII-only text<br>[`serve-model-list-output-is-ascii`](#serve-model-list-output-is-ascii) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| serve-26 - A model served on AIM responds to inference requests<br>[`serve-aim-inference`](#serve-aim-inference) | ✅ | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| serve-27 - A stopped AIM service can be restarted and serves inference again<br>[`serve-aim-lifecycle-parity`](#serve-aim-lifecycle-parity) | ✅ | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| serve-28 - Reuse succeeds on a GPU-less host<br>[`serve-reuse-exempt-from-no-gpu-refusal`](#serve-reuse-exempt-from-no-gpu-refusal) | n/a | n/a | ✅ | ✅ | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| serve-29 - A live service for another model does not soften the no-GPU refusal<br>[`serve-unrelated-live-service-still-fails-fast`](#serve-unrelated-live-service-still-fails-fast) | n/a | n/a | ✅ | ✅ | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| serve-30 - A live service this invocation cannot reuse does not soften the no-GPU refusal<br>[`serve-unreusable-live-service-still-fails-fast`](#serve-unreusable-live-service-still-fails-fast) | n/a | n/a | ✅ | ✅ | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| serve-31 - A reusable live service does not pull engine work ahead of --gpu validation<br>[`serve-live-reuse-candidate-does-not-preempt-gpu-validation`](#serve-live-reuse-candidate-does-not-preempt-gpu-validation) | ✅ | n/a | n/a | n/a | n/a | ✅ | n/a | ✅ | n/a | ✅ | n/a | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ |
| serve-32 - A live service with a different recipe does not soften the no-GPU refusal<br>[`serve-recipe-mismatched-live-service-still-fails-fast`](#serve-recipe-mismatched-live-service-still-fails-fast) | n/a | n/a | ✅ | ✅ | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| serve-33 - Serving with vLLM on native Windows is refused before anything launches<br>[`serve-vllm-refused-on-native-windows`](#serve-vllm-refused-on-native-windows) | n/a | ✅ | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| serve-34 - Installing vLLM on native Windows is refused with the platform reason<br>[`serve-vllm-install-refused-on-native-windows`](#serve-vllm-install-refused-on-native-windows) | n/a | ✅ | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| serve-35 - Installing vLLM on native Windows with an active runtime never starts the install<br>[`serve-vllm-install-with-runtime-refused-on-native-windows`](#serve-vllm-install-with-runtime-refused-on-native-windows) | n/a | ✅ | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| serve-36 - A gated AIM image is refused without a Hugging Face token<br>[`serve-gated-aim-refused-without-hf-token`](#serve-gated-aim-refused-without-hf-token) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| serve-37 - Passing the exported Hugging Face token clears the gated AIM refusal<br>[`serve-gated-aim-token-remedy-clears-refusal`](#serve-gated-aim-token-remedy-clears-refusal) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| serve-38 - An AIM image is refused on a GPU it has no profile for<br>[`serve-aim-refused-on-unsupported-gpu`](#serve-aim-refused-on-unsupported-gpu) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| serve-39 - An AIM image that needs several GPUs is refused<br>[`serve-aim-refused-when-it-needs-several-gpus`](#serve-aim-refused-when-it-needs-several-gpus) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| serve-40 - Serving a model with no automation enabled starts no background helper<br>[`serve-stop-leaves-no-background-helper`](#serve-stop-leaves-no-background-helper) | ✅ | ✅ | n/a | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| serve-41 - A launch that runs out of GPU memory names the memory knobs<br>[`serve-oom-launch-memory-guidance`](#serve-oom-launch-memory-guidance) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| serve-42 - Serving on a WSL host whose ROCDXG library the loader cannot find is refused with WSL advice<br>[`serve-wsl-refusal-names-the-wsl-driver-status`](#serve-wsl-refusal-names-the-wsl-driver-status) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| serve-43 - Waiting for readiness cannot be combined with attached mode<br>[`serve-wait-conflicts-with-attached-modes`](#serve-wait-conflicts-with-attached-modes) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| serve-44 - Serving with an out-of-range port is refused with a clear reason<br>[`serve-invalid-port-rejected`](#serve-invalid-port-rejected) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| serve-45 - Serving on a port another managed service already holds is refused<br>[`serve-explicit-port-reserved`](#serve-explicit-port-reserved) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| serve-46 - Serving on a port an untracked process already holds is refused<br>[`serve-explicit-port-in-use-by-untracked-process`](#serve-explicit-port-in-use-by-untracked-process) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| serve-47 - Automatic serving skips an occupied default port<br>[`serve-auto-port-skips-occupied`](#serve-auto-port-skips-occupied) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| serve-48 - An explicit port that differs from a running equivalent service is refused<br>[`serve-explicit-port-refused-for-live-equivalent`](#serve-explicit-port-refused-for-live-equivalent) | ✅ | n/a | n/a | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| serve-49 - Restarting a service whose port another service holds is refused<br>[`serve-restart-refused-when-port-claimed`](#serve-restart-refused-when-port-claimed) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| serve-50 - A served model advertises an Anthropic-compatible endpoint<br>[`serve-anthropic-endpoint-advertised`](#serve-anthropic-endpoint-advertised) | ✅XPASS (flaky) | ✅ | n/a | n/a | n/a | ✅ | n/a | ✅ | n/a | ✅ | n/a | ✅ | n/a | ✅ | ✅XPASS (flaky) | ✅XPASS (flaky) | ✅XPASS (flaky) | ✅XPASS (flaky) |
| serve-51 - A served model responds to an Anthropic Messages API request<br>[`serve-anthropic-messages-inference`](#serve-anthropic-messages-inference) | ✅ | ✅ | n/a | n/a | n/a | ✅ | n/a | ✅ | n/a | ✅ | n/a | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ |
| serve-52 - Readiness covers the Anthropic-compatible endpoint<br>[`serve-anthropic-endpoint-readiness`](#serve-anthropic-endpoint-readiness) | ✅XPASS (flaky) | ✅ | n/a | n/a | n/a | ✅ | n/a | ✅ | n/a | ✅ | n/a | ✅ | n/a | ✅ | ✅XPASS (flaky) | ✅XPASS (flaky) | ✅XPASS (flaky) | ✅XPASS (flaky) |
| serve-53 - A served model handles tool use via the Anthropic Messages API<br>[`serve-anthropic-messages-tool-use`](#serve-anthropic-messages-tool-use) | ✅ | ✅ | n/a | n/a | n/a | ✅ | n/a | ✅ | n/a | ✅ | n/a | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ |
| serve-54 - A served model streams responses via the Anthropic Messages API<br>[`serve-anthropic-messages-streaming`](#serve-anthropic-messages-streaming) | ✅ | ✅ | n/a | n/a | n/a | ✅ | n/a | ✅ | n/a | ✅ | n/a | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ |
| serve-55 - The recommended small assistant serves from its short name alone<br>[`serve-small-assistant-short-name`](#serve-small-assistant-short-name) | ✅ | ✅ | n/a | n/a | n/a | ✅ | n/a | ✅ | n/a | ✅ | n/a | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ |
| serve-56 - Serving a Hugging Face repo with no quantization variant is refused<br>[`serve-missing-gguf-variant-refused`](#serve-missing-gguf-variant-refused) | ✅ | ✅ | n/a | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| serve-57 - A registered vision GGUF retains the Lemonade router and managed lifecycle<br>[`serve-lemonade-complex-registered-inference`](#serve-lemonade-complex-registered-inference) | ✅ | n/a | n/a | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| serve-58 - A simple registered GGUF name is served directly by the selected GPU backend<br>[`serve-lemonade-simple-registered-direct-route`](#serve-lemonade-simple-registered-direct-route) | ✅ | n/a | n/a | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| serve-59 - Only the user who started a key-protected server can read its key<br>[`serve-endpoint-key-readable-by-owner-only`](#serve-endpoint-key-readable-by-owner-only) | ✅ | n/a | n/a | n/a | n/a | ✅ | n/a | ✅ | n/a | ✅ | n/a | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ |
| serve-60 - A launch whose first chat request fails is not presented as ready<br>[`serve-smoke-failure-summary`](#serve-smoke-failure-summary) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| serve-61 - A key-protected vLLM endpoint refuses keyless requests outside the OpenAI API<br>[`serve-vllm-key-guards-every-route`](#serve-vllm-key-guards-every-route) | n/a | n/a | n/a | n/a | n/a | ✅ | n/a | ✅ | n/a | ✅ | n/a | ✅ | n/a | ✅ | n/a | n/a | n/a | n/a |
| serve-62 - A vLLM install whose compiled extensions do not import is not reported as ready<br>[`serve-vllm-broken-extensions-reported-not-usable`](#serve-vllm-broken-extensions-reported-not-usable) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| serve-63 - A key-protected AIM endpoint refuses keyless requests outside the OpenAI API<br>[`serve-aim-key-guards-every-route`](#serve-aim-key-guards-every-route) | ✅ | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| serve-64 - Interactive serve shows how to follow startup and exits when the model is served<br>[`serve-interactive-startup-progress`](#serve-interactive-startup-progress) | ✅ | n/a | n/a | n/a | n/a | ✅ | n/a | ✅ | n/a | ✅ | n/a | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ |
| serve-65 - An engine that exits during interactive startup fails the serve and names its log<br>[`serve-startup-exit-names-log`](#serve-startup-exit-names-log) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| serve-66 - A launch that died on a vLLM compiled extension that did not load says so and points at diagnose<br>[`serve-vllm-extension-load-hint`](#serve-vllm-extension-load-hint) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| serve-67 - A managed engine that dies after startup fails loudly<br>[`serve-scripted-death-after-startup`](#serve-scripted-death-after-startup) | n/a | n/a | ✅ | ✅ | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| serve-68 - An externally stopped attached serve exits cleanly, not as a crash<br>[`serve-scripted-external-stop-while-attached`](#serve-scripted-external-stop-while-attached) | n/a | n/a | ✅ | ✅ | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| serve-69 - An engine that dies at startup fails the serve and names its log<br>[`serve-managed-engine-dies-at-startup`](#serve-managed-engine-dies-at-startup) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| serve-70 - Serving is not refused on a Vulkan-only APU the kernel gives no compute node<br>[`serve-accepts-an-apu-the-kernel-gives-no-compute-node`](#serve-accepts-an-apu-the-kernel-gives-no-compute-node) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| serve-71 - Every device policy the serve command offers is one it accepts<br>[`serve-rejects-no-advertised-device-policy`](#serve-rejects-no-advertised-device-policy) | n/a | n/a | ✅ | ✅ | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| serve-72 - A launch whose engine hit a GPU fault during startup names the fault instead of blaming memory<br>[`serve-vllm-fatal-startup-error-named`](#serve-vllm-fatal-startup-error-named) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| serve-73 - A --wait whose engine died of a GPU fault during startup names the fault and does not advise a longer timeout<br>[`serve-wait-fatal-startup-error-named`](#serve-wait-fatal-startup-error-named) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| serve-74 - An interactive serve whose engine died of a GPU fault during startup names the fault<br>[`serve-startup-exit-names-fatal-error`](#serve-startup-exit-names-fatal-error) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| serve-75 - A --wait on an already-running server that dies of a GPU fault names no cause and keeps the timeout advice<br>[`serve-wait-on-reused-server-names-no-cause`](#serve-wait-on-reused-server-names-no-cause) | n/a | n/a | ✅ | ✅ | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| serve-76 - A vLLM launch on an APU reserves a smaller share of memory and says so<br>[`serve-apu-vllm-reserves-a-smaller-share`](#serve-apu-vllm-reserves-a-smaller-share) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| serve-77 - A memory reservation the user asked for is not replaced on an APU<br>[`serve-apu-vllm-keeps-the-users-reservation`](#serve-apu-vllm-keeps-the-users-reservation) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| serve-78 - A discrete GPU is left on vLLM's own memory reservation<br>[`serve-discrete-gpu-vllm-keeps-its-own-default`](#serve-discrete-gpu-vllm-keeps-its-own-default) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| serve-79 - A vLLM server started without the APU memory default is still reused<br>[`serve-apu-reuses-a-server-started-without-the-default`](#serve-apu-reuses-a-server-started-without-the-default) | n/a | n/a | ✅ | ✅ | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| serve-80 - An APU launched under a GPU visibility mask naming a UUID is left on vLLM's own memory reservation<br>[`serve-apu-vllm-keeps-its-own-default-under-a-gpu-mask-it-cannot-read`](#serve-apu-vllm-keeps-its-own-default-under-a-gpu-mask-it-cannot-read) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| serve-81 - An APU beside a second GPU is left on vLLM's own memory reservation<br>[`serve-apu-vllm-keeps-its-own-default-beside-a-second-gpu`](#serve-apu-vllm-keeps-its-own-default-beside-a-second-gpu) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| serve-82 - An APU beside a second GPU, with a visibility mask keeping only the APU, is left on vLLM's own memory reservation<br>[`serve-apu-vllm-keeps-its-own-default-when-a-mask-leaves-only-the-apu`](#serve-apu-vllm-keeps-its-own-default-when-a-mask-leaves-only-the-apu) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| serve-83 - A launch that ran out of memory under the APU default says it was already limited<br>[`serve-oom-on-the-apu-default-says-it-was-already-limited`](#serve-oom-on-the-apu-default-says-it-was-already-limited) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| serve-84 - A piped serve on an APU prints the note about the smaller memory reservation<br>[`serve-apu-default-note-on-the-plain-output`](#serve-apu-default-note-on-the-plain-output) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| serve-85 - An attached serve on an APU prints the note about the smaller memory reservation<br>[`serve-apu-default-note-on-the-attached-output`](#serve-apu-default-note-on-the-attached-output) | n/a | n/a | ✅ | ✅ | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| serve-86 - Attaching to a running server that was started with the APU default says so<br>[`serve-apu-default-note-when-attaching-to-a-running-server`](#serve-apu-default-note-when-attaching-to-a-running-server) | n/a | n/a | ✅ | ✅ | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| serve-87 - A discrete GPU isolated by a visibility mask beside an APU is left on vLLM's own memory reservation<br>[`serve-discrete-gpu-isolated-by-a-mask-keeps-its-own-default`](#serve-discrete-gpu-isolated-by-a-mask-keeps-its-own-default) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| serve-88 - Serving with a GPU backend that crashes when it is run fails at once and names the exit code<br>[`serve-lemonade-backend-crash-refused`](#serve-lemonade-backend-crash-refused) | n/a | n/a | ✅ | ✅ | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| serve-89 - Serving with a GPU backend that reports no GPU device is refused rather than run on the CPU<br>[`serve-lemonade-backend-without-gpu-refused`](#serve-lemonade-backend-without-gpu-refused) | n/a | n/a | ✅ | ✅ | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| serve-90 - A vLLM server runs inside the managed runtime it was started for<br>[`serve-vllm-server-runs-in-the-managed-runtime`](#serve-vllm-server-runs-in-the-managed-runtime) | n/a | n/a | n/a | n/a | n/a | ✅ | n/a | ✅ | n/a | ✅ | n/a | ✅ | n/a | ✅ | n/a | n/a | n/a | n/a |
| serve-91 - The services list names the ROCm version a server's backend was built for<br>[`serve-services-list-names-the-backend-rocm-version`](#serve-services-list-names-the-backend-rocm-version) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| serve-92 - The services list names no ROCm version for a server that has not reported one<br>[`serve-services-list-omits-an-unknown-backend-rocm-version`](#serve-services-list-omits-an-unknown-backend-rocm-version) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| serve-93 - The help for a server's backend ROCm version says where to compare it with the active runtime<br>[`serve-backend-rocm-help-points-at-the-runtime-list`](#serve-backend-rocm-help-points-at-the-runtime-list) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| serve-94 - A malformed automatic port window is refused before any engine starts<br>[`serve-malformed-port-window-refused`](#serve-malformed-port-window-refused) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| serve-95 - Automatic serving does not leave a window whose only port is occupied<br>[`serve-auto-port-stays-inside-window`](#serve-auto-port-stays-inside-window) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |

#### Naming a local server that does not exist

| Scenario | Strix Halo Ubuntu (release)<br><sub>lemonade</sub> | Strix Halo Windows (release)<br><sub>lemonade</sub> | Strix Halo WSL2 (nightly)<br><sub>lemonade</sub> | Strix Halo WSL2 (release)<br><sub>lemonade</sub> | MI300X (queue) Linux (release)<br><sub>vllm</sub> | MI300X (queue) Linux (release)<br><sub>vllm</sub> | MI325X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI325X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI350P (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI350P (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI350X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI350X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI355X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI355X (queue, advisory) Linux (release)<br><sub>vllm</sub> | R9700 (queue) Linux (release)<br><sub>lemonade</sub> | R9700 (queue) Linux (release)<br><sub>lemonade</sub> | W7900 (queue, advisory) Linux (release)<br><sub>lemonade</sub> | W7900 (queue, advisory) Linux (release)<br><sub>lemonade</sub> |
|---|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
| service-unknown-01 - Stopping an unknown local server says it does not exist<br>[`service-unknown-stop`](#service-unknown-stop) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| service-unknown-02 - Restarting an unknown local server says it does not exist<br>[`service-unknown-restart`](#service-unknown-restart) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| service-unknown-03 - Showing an unknown local server's logs says it does not exist<br>[`service-unknown-logs`](#service-unknown-logs) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| service-unknown-04 - Removing an unknown local server's record says it does not exist<br>[`service-unknown-remove`](#service-unknown-remove) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| service-unknown-05 - `rocm logs --service` for an unknown local server says it does not exist<br>[`service-unknown-logs-service`](#service-unknown-logs-service) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |

#### Native HTTP networking

| Scenario | Strix Halo Ubuntu (release)<br><sub>lemonade</sub> | Strix Halo Windows (release)<br><sub>lemonade</sub> | Strix Halo WSL2 (nightly)<br><sub>lemonade</sub> | Strix Halo WSL2 (release)<br><sub>lemonade</sub> | MI300X (queue) Linux (release)<br><sub>vllm</sub> | MI300X (queue) Linux (release)<br><sub>vllm</sub> | MI325X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI325X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI350P (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI350P (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI350X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI350X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI355X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI355X (queue, advisory) Linux (release)<br><sub>vllm</sub> | R9700 (queue) Linux (release)<br><sub>lemonade</sub> | R9700 (queue) Linux (release)<br><sub>lemonade</sub> | W7900 (queue, advisory) Linux (release)<br><sub>lemonade</sub> | W7900 (queue, advisory) Linux (release)<br><sub>lemonade</sub> |
|---|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
| networking-01 - The CLI reaches a served endpoint over the native HTTP stack<br>[`networking-native-http-endpoint-reachable`](#networking-native-http-endpoint-reachable) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| networking-02 - A chat round-trip over a local endpoint uses the native HTTP stack<br>[`networking-native-http-chat-round-trip`](#networking-native-http-chat-round-trip) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| networking-03 - Binding to a public interface without opt-in is refused up front<br>[`networking-public-bind-requires-opt-in`](#networking-public-bind-requires-opt-in) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| networking-04 - A non-canonical host without an explicit port is refused up front<br>[`networking-custom-host-needs-explicit-port`](#networking-custom-host-needs-explicit-port) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |

#### Non-interactive bootstrap setup

| Scenario | Strix Halo Ubuntu (release)<br><sub>lemonade</sub> | Strix Halo Windows (release)<br><sub>lemonade</sub> | Strix Halo WSL2 (nightly)<br><sub>lemonade</sub> | Strix Halo WSL2 (release)<br><sub>lemonade</sub> | MI300X (queue) Linux (release)<br><sub>vllm</sub> | MI300X (queue) Linux (release)<br><sub>vllm</sub> | MI325X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI325X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI350P (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI350P (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI350X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI350X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI355X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI355X (queue, advisory) Linux (release)<br><sub>vllm</sub> | R9700 (queue) Linux (release)<br><sub>lemonade</sub> | R9700 (queue) Linux (release)<br><sub>lemonade</sub> | W7900 (queue, advisory) Linux (release)<br><sub>lemonade</sub> | W7900 (queue, advisory) Linux (release)<br><sub>lemonade</sub> |
|---|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
| bootstrap-01 - Running bootstrap setup without a terminal advertises the install-folder choice<br>[`bootstrap-setup-no-tty-advertises-install-folder`](#bootstrap-setup-no-tty-advertises-install-folder) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |

#### Release install lifecycle

| Scenario | Strix Halo Ubuntu (release)<br><sub>lemonade</sub> | Strix Halo Windows (release)<br><sub>lemonade</sub> | Strix Halo WSL2 (nightly)<br><sub>lemonade</sub> | Strix Halo WSL2 (release)<br><sub>lemonade</sub> | MI300X (queue) Linux (release)<br><sub>vllm</sub> | MI300X (queue) Linux (release)<br><sub>vllm</sub> | MI325X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI325X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI350P (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI350P (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI350X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI350X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI355X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI355X (queue, advisory) Linux (release)<br><sub>vllm</sub> | R9700 (queue) Linux (release)<br><sub>lemonade</sub> | R9700 (queue) Linux (release)<br><sub>lemonade</sub> | W7900 (queue, advisory) Linux (release)<br><sub>lemonade</sub> | W7900 (queue, advisory) Linux (release)<br><sub>lemonade</sub> |
|---|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
| lifecycle-01 - Linux - a bundle signed with a key file installs, verifies, and sets up the shell profile<br>[`lifecycle-linux-install-signed-keypath`](#lifecycle-linux-install-signed-keypath) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| lifecycle-02 - Linux - a bundle signed with an inline PEM installs and verifies<br>[`lifecycle-linux-install-signed-pem`](#lifecycle-linux-install-signed-pem) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| lifecycle-03 - Linux - an install with no public key falls back to the pinned trust root and rejects an untrusted signer<br>[`lifecycle-linux-reject-untrusted-key`](#lifecycle-linux-reject-untrusted-key) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| lifecycle-04 - Linux - a tampered checksum is rejected before activation<br>[`lifecycle-linux-reject-bad-checksum`](#lifecycle-linux-reject-bad-checksum) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| lifecycle-05 - Linux - a tampered signature is rejected before activation<br>[`lifecycle-linux-reject-bad-signature`](#lifecycle-linux-reject-bad-signature) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| lifecycle-06 - Linux - a missing signature is rejected when a signature is required<br>[`lifecycle-linux-reject-missing-signature`](#lifecycle-linux-reject-missing-signature) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| lifecycle-07 - Linux - reinstalling purges a stale prior entry and preserves config<br>[`lifecycle-linux-reinstall-purges-stale`](#lifecycle-linux-reinstall-purges-stale) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| lifecycle-08 - Linux - the installed binary opens and exits interactive chat through a pseudo-terminal<br>[`lifecycle-linux-installed-binary-pty`](#lifecycle-linux-installed-binary-pty) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| lifecycle-09 - Linux - uninstall removes binaries, manifest, XDG state, and the installer's PATH change<br>[`lifecycle-linux-uninstall-full-purge`](#lifecycle-linux-uninstall-full-purge) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| lifecycle-10 - Windows - a signed zip installs and verifies with native crypto<br>[`lifecycle-windows-install-signed`](#lifecycle-windows-install-signed) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| lifecycle-11 - Windows - a malformed current trust root falls through to the valid next key<br>[`lifecycle-windows-key-rotation-fallback`](#lifecycle-windows-key-rotation-fallback) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| lifecycle-12 - Windows - all malformed pinned trust roots fail deterministically<br>[`lifecycle-windows-all-pinned-keys-malformed`](#lifecycle-windows-all-pinned-keys-malformed) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| lifecycle-13 - Windows - a default install updates the user PATH and restores it afterwards<br>[`lifecycle-windows-updates-user-path`](#lifecycle-windows-updates-user-path) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| lifecycle-14 - Windows - the installer verifies with native crypto when openssl is absent from PATH<br>[`lifecycle-windows-verifies-without-openssl`](#lifecycle-windows-verifies-without-openssl) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| lifecycle-15 - Windows - a bad signature is rejected with native crypto when openssl is absent from PATH<br>[`lifecycle-windows-rejects-bad-signature-without-openssl`](#lifecycle-windows-rejects-bad-signature-without-openssl) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| lifecycle-16 - Windows - reinstalling purges a stale prior entry<br>[`lifecycle-windows-reinstall-purges-stale`](#lifecycle-windows-reinstall-purges-stale) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| lifecycle-17 - Windows - an install with no public key rejects an untrusted signer<br>[`lifecycle-windows-reject-untrusted-key`](#lifecycle-windows-reject-untrusted-key) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| lifecycle-18 - Windows - a tampered checksum is rejected before activation<br>[`lifecycle-windows-reject-bad-checksum`](#lifecycle-windows-reject-bad-checksum) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| lifecycle-19 - Windows - a tampered signature is rejected before activation<br>[`lifecycle-windows-reject-bad-signature`](#lifecycle-windows-reject-bad-signature) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| lifecycle-20 - Windows - a missing signature is rejected when a signature is required<br>[`lifecycle-windows-reject-missing-signature`](#lifecycle-windows-reject-missing-signature) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| lifecycle-21 - Windows - a signed bundle installs over a loopback HTTP download<br>[`lifecycle-windows-http-install`](#lifecycle-windows-http-install) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| lifecycle-22 - Windows - the installed binary honors isolated directories and removes itself on uninstall<br>[`lifecycle-windows-installed-binary-smoke`](#lifecycle-windows-installed-binary-smoke) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| lifecycle-23 - Linux - uninstall keeps the shell PATH change while another program shares the install directory<br>[`lifecycle-linux-uninstall-keeps-shared-path`](#lifecycle-linux-uninstall-keeps-shared-path) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| lifecycle-24 - Windows - uninstall takes the install directory back off the user PATH and keeps the rest of it<br>[`lifecycle-windows-uninstall-restores-user-path`](#lifecycle-windows-uninstall-restores-user-path) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| lifecycle-25 - Linux - uninstall that keeps the binaries keeps the shell PATH change and the fish completions<br>[`lifecycle-linux-uninstall-keep-binaries-keeps-path`](#lifecycle-linux-uninstall-keep-binaries-keeps-path) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| lifecycle-26 - Linux - uninstall that cannot undo the PATH change removes nothing, so it can be retried<br>[`lifecycle-linux-uninstall-path-failure-keeps-binaries`](#lifecycle-linux-uninstall-path-failure-keeps-binaries) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| lifecycle-27 - Linux - uninstall undoes the PATH change in a profile it finds only through the installer's record<br>[`lifecycle-linux-uninstall-follows-the-installer-record`](#lifecycle-linux-uninstall-follows-the-installer-record) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| lifecycle-28 - Linux - a piped install prints the get-started block without the art, and a hint that names the installed binary, with no ANSI escapes<br>[`lifecycle-linux-install-output-banner-and-hint`](#lifecycle-linux-install-output-banner-and-hint) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| lifecycle-29 - Linux - NO_COLOR keeps the installer output free of ANSI escapes<br>[`lifecycle-linux-install-output-no-color-env`](#lifecycle-linux-install-output-no-color-env) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| lifecycle-30 - Linux - an installer failure is marked with the !! prefix and carries no ANSI escapes when piped<br>[`lifecycle-linux-install-failure-marker`](#lifecycle-linux-install-failure-marker) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| lifecycle-31 - Windows - a piped install prints the get-started block with a hint that names the installed binary, and no ANSI escapes<br>[`lifecycle-windows-install-output-banner`](#lifecycle-windows-install-output-banner) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| lifecycle-32 - Linux - a bash login shell on a machine with fish also gets fish's PATH and completions, and uninstall undoes both<br>[`lifecycle-linux-fish-configured-from-bash`](#lifecycle-linux-fish-configured-from-bash) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| lifecycle-33 - Linux - uninstall leaves fish completions the installer did not write, and says so<br>[`lifecycle-linux-fish-completions-not-ours-kept`](#lifecycle-linux-fish-completions-not-ours-kept) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| lifecycle-34 - Linux - fish completions that cannot be removed are a warning, and the rest of the uninstall still happens<br>[`lifecycle-linux-fish-completions-removal-failure-warns`](#lifecycle-linux-fish-completions-removal-failure-warns) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| lifecycle-35 - Linux - the installer leaves a rocm.fish it did not write, says so, and uninstall leaves it too<br>[`lifecycle-linux-fish-existing-completions-left-alone`](#lifecycle-linux-fish-existing-completions-left-alone) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| lifecycle-36 - Linux - installing a specific version with the signature requirement turned off still checks the pinned release key and rejects an untrusted signer<br>[`lifecycle-linux-default-rejects-untrusted-signer`](#lifecycle-linux-default-rejects-untrusted-signer) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| lifecycle-37 - Linux - a release install that asks for nothing still rejects a bundle with no signature<br>[`lifecycle-linux-default-rejects-missing-signature`](#lifecycle-linux-default-rejects-missing-signature) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| lifecycle-38 - Linux - the pr channel installs the newest unexpired CI build of a pull request on its checksum alone<br>[`lifecycle-linux-pr-channel-installs-ci-build`](#lifecycle-linux-pr-channel-installs-ci-build) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| lifecycle-39 - Windows - the pr channel installs the newest unexpired CI build of a pull request on its checksum alone<br>[`lifecycle-windows-pr-channel-installs-ci-build`](#lifecycle-windows-pr-channel-installs-ci-build) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| lifecycle-40 - Linux - the pr channel refuses to skip a required signature, and installs nothing<br>[`lifecycle-linux-pr-channel-refuses-required-signature`](#lifecycle-linux-pr-channel-refuses-required-signature) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| lifecycle-41 - Windows - the pr channel refuses to skip a required signature, and installs nothing<br>[`lifecycle-windows-pr-channel-refuses-required-signature`](#lifecycle-windows-pr-channel-refuses-required-signature) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| lifecycle-42 - Linux - the pr channel refuses an unsigned bundle when a public key is supplied, and installs nothing<br>[`lifecycle-linux-pr-channel-refuses-bundle-without-signature`](#lifecycle-linux-pr-channel-refuses-bundle-without-signature) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| lifecycle-43 - Windows - the pr channel refuses an unsigned bundle when a public key is supplied, and installs nothing<br>[`lifecycle-windows-pr-channel-refuses-bundle-without-signature`](#lifecycle-windows-pr-channel-refuses-bundle-without-signature) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| lifecycle-44 - Linux - the pr channel refuses a pull request whose CI builds have all expired, and installs nothing<br>[`lifecycle-linux-pr-channel-refuses-expired-builds`](#lifecycle-linux-pr-channel-refuses-expired-builds) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| lifecycle-45 - Windows - the pr channel refuses a pull request whose CI builds have all expired, and installs nothing<br>[`lifecycle-windows-pr-channel-refuses-expired-builds`](#lifecycle-windows-pr-channel-refuses-expired-builds) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| lifecycle-46 - Linux - the pr channel rejects a bundle whose checksum does not match, and installs nothing<br>[`lifecycle-linux-pr-channel-rejects-bad-checksum`](#lifecycle-linux-pr-channel-rejects-bad-checksum) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| lifecycle-47 - Windows - the pr channel rejects a bundle whose checksum does not match, and installs nothing<br>[`lifecycle-windows-pr-channel-rejects-bad-checksum`](#lifecycle-windows-pr-channel-rejects-bad-checksum) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| lifecycle-48 - Linux - the pr channel names a pull request GitHub does not know, and installs nothing<br>[`lifecycle-linux-pr-channel-unknown-pull-request`](#lifecycle-linux-pr-channel-unknown-pull-request) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| lifecycle-49 - Windows - the pr channel names a pull request GitHub does not know, and installs nothing<br>[`lifecycle-windows-pr-channel-unknown-pull-request`](#lifecycle-windows-pr-channel-unknown-pull-request) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| lifecycle-50 - Linux - a channel that is not pr-<number> is refused before gh is called, and installs nothing<br>[`lifecycle-linux-pr-channel-malformed-number`](#lifecycle-linux-pr-channel-malformed-number) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| lifecycle-51 - Windows - a channel that is not pr-<number> is refused before gh is called, and installs nothing<br>[`lifecycle-windows-pr-channel-malformed-number`](#lifecycle-windows-pr-channel-malformed-number) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| lifecycle-52 - Linux - the pr channel names a pull request CI has not run for, and installs nothing<br>[`lifecycle-linux-pr-channel-no-ci-run`](#lifecycle-linux-pr-channel-no-ci-run) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| lifecycle-53 - Windows - the pr channel names a pull request CI has not run for, and installs nothing<br>[`lifecycle-windows-pr-channel-no-ci-run`](#lifecycle-windows-pr-channel-no-ci-run) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| lifecycle-54 - Linux - the pr channel names the missing GitHub CLI, and installs nothing<br>[`lifecycle-linux-pr-channel-gh-missing`](#lifecycle-linux-pr-channel-gh-missing) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| lifecycle-55 - Windows - the pr channel names the missing GitHub CLI, and installs nothing<br>[`lifecycle-windows-pr-channel-gh-missing`](#lifecycle-windows-pr-channel-gh-missing) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| lifecycle-56 - Linux - the pr channel refuses a download base before gh is called, and installs nothing<br>[`lifecycle-linux-pr-channel-refuses-download-base`](#lifecycle-linux-pr-channel-refuses-download-base) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| lifecycle-57 - Windows - the pr channel refuses a download base before gh is called, and installs nothing<br>[`lifecycle-windows-pr-channel-refuses-download-base`](#lifecycle-windows-pr-channel-refuses-download-base) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| lifecycle-58 - Linux - a download draws one progress bar that stays inside the terminal<br>[`lifecycle-linux-progress-single-line`](#lifecycle-linux-progress-single-line) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| lifecycle-59 - Linux - a terminal too narrow for a bar downloads quietly and says why<br>[`lifecycle-linux-progress-narrow-terminal`](#lifecycle-linux-progress-narrow-terminal) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| lifecycle-60 - Linux - the wget fallback keeps its progress bar inside the terminal<br>[`lifecycle-linux-progress-wget-fallback`](#lifecycle-linux-progress-wget-fallback) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| lifecycle-61 - Linux - piping the installer into a shell still sizes the bar from the terminal<br>[`lifecycle-linux-progress-piped-into-shell`](#lifecycle-linux-progress-piped-into-shell) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| lifecycle-62 - Linux - a terminal reporting no size still gets a progress bar<br>[`lifecycle-linux-progress-unsized-terminal`](#lifecycle-linux-progress-unsized-terminal) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| lifecycle-63 - Linux - a zero-padded COLUMNS does not abort the install<br>[`lifecycle-linux-progress-zero-padded-columns`](#lifecycle-linux-progress-zero-padded-columns) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| lifecycle-64 - Linux - a reinstall does not delete a file outside the install directory named by a recorded entry with ..<br>[`lifecycle-linux-reinstall-refuses-record-entry-outside-install-dir`](#lifecycle-linux-reinstall-refuses-record-entry-outside-install-dir) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| lifecycle-65 - Linux - a signature required as ROCM_CLI_REQUIRE_SIGNATURE=True is refused for a pull request build, as =1 is, and installs nothing<br>[`lifecycle-linux-switch-mixed-case-requires-signature`](#lifecycle-linux-switch-mixed-case-requires-signature) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| lifecycle-66 - Windows - ROCM_CLI_UPDATE_SHELL_PATH=Off leaves the user PATH alone<br>[`lifecycle-windows-switch-spelled-off-keeps-user-path-shell`](#lifecycle-windows-switch-spelled-off-keeps-user-path-shell) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| lifecycle-67 - Linux - an unrecognised ROCM_CLI_REQUIRE_SIGNATURE value is refused by name before gh is called, and installs nothing<br>[`lifecycle-linux-switch-unrecognised-signature-value`](#lifecycle-linux-switch-unrecognised-signature-value) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| lifecycle-68 - Windows - an unrecognised ROCM_CLI_REQUIRE_SIGNATURE value is refused by name before gh is called, and installs nothing<br>[`lifecycle-windows-switch-unrecognised-signature-value`](#lifecycle-windows-switch-unrecognised-signature-value) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| lifecycle-69 - Linux - an unrecognised ROCM_CLI_UPDATE_SHELL_PATH value is refused by name before gh is called, and installs nothing<br>[`lifecycle-linux-switch-unrecognised-path-value`](#lifecycle-linux-switch-unrecognised-path-value) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| lifecycle-70 - Windows - an unrecognised ROCM_CLI_UPDATE_USER_PATH value is refused by name before gh is called, and installs nothing<br>[`lifecycle-windows-switch-unrecognised-path-value`](#lifecycle-windows-switch-unrecognised-path-value) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| lifecycle-71 - Linux - an unrecognised ROCM_CLI_DOWNLOAD_ONLY value is refused by name before gh is called, and installs nothing<br>[`lifecycle-linux-switch-unrecognised-download-only-value`](#lifecycle-linux-switch-unrecognised-download-only-value) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| lifecycle-72 - Windows - ROCM_CLI_UPDATE_USER_PATH=False leaves the user PATH alone<br>[`lifecycle-windows-switch-spelled-off-keeps-user-path`](#lifecycle-windows-switch-spelled-off-keeps-user-path) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |

#### Runtime configuration

| Scenario | Strix Halo Ubuntu (release)<br><sub>lemonade</sub> | Strix Halo Windows (release)<br><sub>lemonade</sub> | Strix Halo WSL2 (nightly)<br><sub>lemonade</sub> | Strix Halo WSL2 (release)<br><sub>lemonade</sub> | MI300X (queue) Linux (release)<br><sub>vllm</sub> | MI300X (queue) Linux (release)<br><sub>vllm</sub> | MI325X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI325X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI350P (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI350P (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI350X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI350X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI355X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI355X (queue, advisory) Linux (release)<br><sub>vllm</sub> | R9700 (queue) Linux (release)<br><sub>lemonade</sub> | R9700 (queue) Linux (release)<br><sub>lemonade</sub> | W7900 (queue, advisory) Linux (release)<br><sub>lemonade</sub> | W7900 (queue, advisory) Linux (release)<br><sub>lemonade</sub> |
|---|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
| runtime-01 - Installing the SDK makes it the active runtime<br>[`runtime-install-sdk-active`](#runtime-install-sdk-active) | ✅ | ✅ | n/a | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| runtime-02 - The managed runtime path is not nested inside another runtime<br>[`runtime-path-not-nested`](#runtime-path-not-nested) | ✅ | ✅ | n/a | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| runtime-03 - Reinstalling the SDK leaves the installed engine able to use the GPU<br>[`runtime-sdk-reinstall-keeps-engine-consistent`](#runtime-sdk-reinstall-keeps-engine-consistent) | n/a | n/a | n/a | n/a | n/a | ✅ | n/a | ✅ | n/a | ✅ | n/a | ✅ | n/a | ✅ | n/a | n/a | n/a | n/a |
| runtime-04 - Opting out of the torch alignment keeps the torch the user installed<br>[`runtime-torch-alignment-opt-out`](#runtime-torch-alignment-opt-out) | n/a | n/a | n/a | n/a | n/a | ✅ | n/a | ✅ | n/a | ✅ | n/a | ✅ | n/a | ✅ | n/a | n/a | n/a | n/a |
| runtime-05 - The update check reports the active runtime's freshness<br>[`runtime-update-reports-freshness`](#runtime-update-reports-freshness) | ✅ | ✅ | n/a | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| runtime-06 - Previewing an install through a linked runtimes folder names the real folder<br>[`runtime-install-records-the-real-folder`](#runtime-install-records-the-real-folder) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| runtime-07 - Adopting a pre-existing ROCm install is rejected with guidance<br>[`runtime-adopt-preexisting-rejected`](#runtime-adopt-preexisting-rejected) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| runtime-08 - Previewing a nightly SDK install reports the newest layout's provenance<br>[`runtime-resolve-canonical-nightly`](#runtime-resolve-canonical-nightly) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| runtime-09 - Previewing a release SDK install resolves the newest layout's aggregate for this GPU<br>[`runtime-resolve-canonical-release`](#runtime-resolve-canonical-release) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| runtime-10 - Stating rollback's single-level limit in --help<br>[`runtime-rollback-help-states-single-level-limit`](#runtime-rollback-help-states-single-level-limit) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| runtime-11 - Reinstalling the SDK over an existing runtime without consent is refused<br>[`runtime-install-sdk-overwrite-requires-yes`](#runtime-install-sdk-overwrite-requires-yes) | ✅ | ✅ | n/a | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| runtime-12 - Reinstalling the SDK over an existing runtime with --yes proceeds<br>[`runtime-install-sdk-overwrite-with-yes`](#runtime-install-sdk-overwrite-with-yes) | ✅ | ✅ | n/a | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| runtime-13 - Installing a different GPU family while a runtime is active is refused without consent<br>[`runtime-install-sdk-other-family-requires-yes`](#runtime-install-sdk-other-family-requires-yes) | ✅ | n/a | n/a | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| runtime-14 - Stating that the non-interactive consent flag does not approve sudo in --help<br>[`runtime-install-sdk-help-separates-consents`](#runtime-install-sdk-help-separates-consents) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| runtime-15 - Disclosing the consent added to a natural-language install approved with --yes<br>[`runtime-freeform-yes-discloses-injected-consent`](#runtime-freeform-yes-discloses-injected-consent) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| runtime-16 - Reinstalling Lemonade pairs its ROCm backend with the active SDK<br>[`runtime-lemonade-backend-alignment-reported`](#runtime-lemonade-backend-alignment-reported) | n/a | ✗ | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| runtime-17 - Opting out of the Lemonade backend alignment keeps the packaged pin<br>[`runtime-lemonade-backend-alignment-opt-out`](#runtime-lemonade-backend-alignment-opt-out) | ✅ | ✅ | n/a | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| runtime-18 - A runtime-only SDK install serves vLLM inference<br>[`runtime-install-sdk-serves-without-toolchain`](#runtime-install-sdk-serves-without-toolchain) | n/a | n/a | n/a | n/a | n/a | ✅ | n/a | ✅ | n/a | ✅ | n/a | ✅ | n/a | ✅ | n/a | n/a | n/a | n/a |
| runtime-19 - Asking for a GPU target ROCm does not build is refused outright<br>[`runtime-install-sdk-refuses-unsupported-gpu-target`](#runtime-install-sdk-refuses-unsupported-gpu-target) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| runtime-20 - Previewing an install on a host with newer ROCm explains why the older SDK is selected<br>[`runtime-install-preview-notes-newer-host-rocm`](#runtime-install-preview-notes-newer-host-rocm) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| runtime-21 - Previewing an install on a host whose ROCm version cannot be read makes no newer-host claim<br>[`runtime-install-preview-ignores-unreadable-host-rocm`](#runtime-install-preview-ignores-unreadable-host-rocm) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| runtime-22 - A natural-language install into a folder named with a quote keeps the folder one argument<br>[`runtime-freeform-prefix-with-quote-is-one-argument`](#runtime-freeform-prefix-with-quote-is-one-argument) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| runtime-23 - Previewing an SDK install on a host with no usable Python prepares no Python<br>[`runtime-install-preview-prepares-no-python`](#runtime-install-preview-prepares-no-python) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| runtime-24 - Previewing an SDK install is refused when the install would refuse the managed Python version<br>[`runtime-install-preview-refuses-unusable-managed-python`](#runtime-install-preview-refuses-unusable-managed-python) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| runtime-25 - Previewing an SDK install is refused when managed Python is disabled and the host's Python is unusable<br>[`runtime-install-preview-refuses-disabled-managed-python`](#runtime-install-preview-refuses-disabled-managed-python) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| runtime-26 - Adopting a Python that sits outside any environment's bin folder asks for --root<br>[`runtime-adopt-outside-a-venv-asks-for-root`](#runtime-adopt-outside-a-venv-asks-for-root) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| runtime-27 - Previewing a ROCm 10 SDK install with a uv already present resolves the package versions with it<br>[`runtime-install-preview-of-rocm-10-uses-the-uv-that-is-present`](#runtime-install-preview-of-rocm-10-uses-the-uv-that-is-present) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| runtime-28 - Previewing a ROCm 10 SDK install on a host with no uv fetches none and says what it did not resolve<br>[`runtime-install-preview-of-rocm-10-fetches-no-uv`](#runtime-install-preview-of-rocm-10-fetches-no-uv) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| runtime-29 - Previewing a ROCm 10 SDK install with --python-version plans that Python and not the default<br>[`runtime-install-preview-of-rocm-10-honours-python-version`](#runtime-install-preview-of-rocm-10-honours-python-version) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| runtime-30 - Previewing an SDK install with a --python-version the layout is not published for is refused<br>[`runtime-install-refuses-python-version-it-cannot-honour`](#runtime-install-refuses-python-version-it-cannot-honour) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| runtime-31 - Previewing a nightly SDK install pinned to an earlier build reports the earlier stream's provenance<br>[`runtime-resolve-earlier-nightly`](#runtime-resolve-earlier-nightly) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| runtime-32 - Previewing a release SDK install pinned to an earlier ROCm 7 release reports the earlier stream's provenance<br>[`runtime-resolve-earlier-release`](#runtime-resolve-earlier-release) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| runtime-33 - A Lemonade backend that could not be aligned is not retried by the next install<br>[`runtime-lemonade-backend-alignment-failure-remembered`](#runtime-lemonade-backend-alignment-failure-remembered) | ✅ | ✅ | n/a | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| runtime-34 - Previewing an SDK install on a host with no GPU target fails the way the install would<br>[`runtime-install-preview-refused-without-a-gpu-target`](#runtime-install-preview-refused-without-a-gpu-target) | n/a | n/a | ✅ | ✅ | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| runtime-35 - An SDK install on a host with no visible GPU says why and points at diagnose<br>[`runtime-install-sdk-without-gpu-names-cause`](#runtime-install-sdk-without-gpu-names-cause) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| runtime-36 - A refused SDK install for want of a GPU target points at diagnose<br>[`runtime-install-preview-refusal-points-at-diagnose`](#runtime-install-preview-refusal-points-at-diagnose) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| runtime-37 - An SDK install with no visible GPU quotes the finding diagnose ranks first<br>[`runtime-install-sdk-without-gpu-quotes-what-diagnose-ranks-first`](#runtime-install-sdk-without-gpu-quotes-what-diagnose-ranks-first) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| runtime-38 - A refused SDK preview for want of a GPU target quotes the finding diagnose ranks first<br>[`runtime-install-preview-quotes-what-diagnose-ranks-first`](#runtime-install-preview-quotes-what-diagnose-ranks-first) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| runtime-39 - A freshly installed SDK runtime resolves its libraries and records what it holds<br>[`runtime-install-sdk-leaves-a-working-sdk`](#runtime-install-sdk-leaves-a-working-sdk) | ✅ | ✅ | n/a | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| runtime-40 - An SDK install whose managed Python cannot be prepared says which step failed and leaves nothing behind<br>[`runtime-install-sdk-python-failure-names-the-step`](#runtime-install-sdk-python-failure-names-the-step) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| runtime-41 - A failed package lookup for ROCm 10 and newer says what it was looking up in words<br>[`runtime-install-rocm-10-lookup-failure-names-the-lookup`](#runtime-install-rocm-10-lookup-failure-names-the-lookup) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |

#### Runtime lifecycle state machine

| Scenario | Strix Halo Ubuntu (release)<br><sub>lemonade</sub> | Strix Halo Windows (release)<br><sub>lemonade</sub> | Strix Halo WSL2 (nightly)<br><sub>lemonade</sub> | Strix Halo WSL2 (release)<br><sub>lemonade</sub> | MI300X (queue) Linux (release)<br><sub>vllm</sub> | MI300X (queue) Linux (release)<br><sub>vllm</sub> | MI325X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI325X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI350P (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI350P (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI350X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI350X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI355X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI355X (queue, advisory) Linux (release)<br><sub>vllm</sub> | R9700 (queue) Linux (release)<br><sub>lemonade</sub> | R9700 (queue) Linux (release)<br><sub>lemonade</sub> | W7900 (queue, advisory) Linux (release)<br><sub>lemonade</sub> | W7900 (queue, advisory) Linux (release)<br><sub>lemonade</sub> |
|---|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
| runtime-lifecycle-01 - Activating a runtime records where it changed from<br>[`runtime-lifecycle-activate-records-previous`](#runtime-lifecycle-activate-records-previous) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| runtime-lifecycle-02 - Rolling back returns to the previously active runtime<br>[`runtime-lifecycle-rollback-returns-to-previous`](#runtime-lifecycle-rollback-returns-to-previous) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| runtime-lifecycle-03 - Uninstalling an externally-sourced runtime keeps its folder<br>[`runtime-lifecycle-uninstall-keeps-external-folder`](#runtime-lifecycle-uninstall-keeps-external-folder) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| runtime-lifecycle-04 - Uninstalling without --yes is refused outside a terminal<br>[`runtime-lifecycle-uninstall-requires-yes-noninteractive`](#runtime-lifecycle-uninstall-requires-yes-noninteractive) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| runtime-lifecycle-05 - Dry-running an uninstall makes no changes<br>[`runtime-lifecycle-uninstall-dry-run`](#runtime-lifecycle-uninstall-dry-run) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| runtime-lifecycle-06 - Importing a runtime, then rejecting a duplicate unless replacing<br>[`runtime-lifecycle-import-rejects-duplicate-unless-replacing`](#runtime-lifecycle-import-rejects-duplicate-unless-replacing) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| runtime-lifecycle-07 - Listing runtimes explains the active and rollback markers<br>[`runtime-lifecycle-list-shows-marker-legend`](#runtime-lifecycle-list-shows-marker-legend) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| runtime-lifecycle-08 - Re-selecting the runtime already in use keeps the rollback target<br>[`runtime-lifecycle-reactivating-keeps-rollback-target`](#runtime-lifecycle-reactivating-keeps-rollback-target) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| runtime-lifecycle-09 - A selector matching two runtimes only by letter case is refused with both named<br>[`runtime-lifecycle-case-twin-selector-refused`](#runtime-lifecycle-case-twin-selector-refused) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| runtime-lifecycle-10 - Activating names the local servers left on the previous runtime<br>[`runtime-lifecycle-activate-names-services-left-behind`](#runtime-lifecycle-activate-names-services-left-behind) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| runtime-lifecycle-11 - Activating with --restart-services is refused without --yes<br>[`runtime-lifecycle-activate-restart-services-requires-yes`](#runtime-lifecycle-activate-restart-services-requires-yes) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| runtime-lifecycle-12 - Activating with --restart-services --yes stops and respawns the running server<br>[`runtime-lifecycle-activate-restart-services-succeeds`](#runtime-lifecycle-activate-restart-services-succeeds) | n/a | n/a | n/a | n/a | n/a | ✅ | n/a | ✅ | n/a | ✅ | n/a | ✅ | n/a | ✅ | n/a | n/a | n/a | n/a |
| runtime-lifecycle-13 - An unreadable service record refuses the activation and changes nothing<br>[`runtime-lifecycle-activate-refused-when-services-unreadable`](#runtime-lifecycle-activate-refused-when-services-unreadable) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| runtime-lifecycle-14 - Rolling back with --restart-services is refused without --yes<br>[`runtime-lifecycle-rollback-restart-services-requires-yes`](#runtime-lifecycle-rollback-restart-services-requires-yes) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| runtime-lifecycle-15 - A failed marker write rolls the activation back<br>[`runtime-lifecycle-failed-marker-write-rolls-back`](#runtime-lifecycle-failed-marker-write-rolls-back) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| runtime-lifecycle-16 - A server recording no runtime is counted apart<br>[`runtime-lifecycle-counts-unrecorded-runtime-services`](#runtime-lifecycle-counts-unrecorded-runtime-services) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| runtime-lifecycle-17 - --yes without --restart-services is refused on activate and rollback<br>[`runtime-lifecycle-yes-without-restart-services-refused`](#runtime-lifecycle-yes-without-restart-services-refused) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| runtime-lifecycle-18 - A refused server restart is reported and the server stays on its recorded runtime<br>[`runtime-lifecycle-failed-service-restart-is-reported`](#runtime-lifecycle-failed-service-restart-is-reported) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| runtime-lifecycle-19 - Runtimes installed before and after the ROCm 10 layout are used side by side<br>[`runtime-lifecycle-side-by-side-across-packaging-change`](#runtime-lifecycle-side-by-side-across-packaging-change) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| runtime-lifecycle-20 - Uninstalling one side-by-side runtime leaves the others usable<br>[`runtime-lifecycle-side-by-side-uninstall-keeps-the-others`](#runtime-lifecycle-side-by-side-uninstall-keeps-the-others) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| runtime-lifecycle-21 - A name shared by side-by-side runtimes is refused with each runtime named<br>[`runtime-lifecycle-side-by-side-shared-name-refused`](#runtime-lifecycle-side-by-side-shared-name-refused) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| runtime-lifecycle-22 - Listing runtimes says which stream, source and GPU each runtime was installed from<br>[`runtime-lifecycle-list-names-runtime-provenance`](#runtime-lifecycle-list-names-runtime-provenance) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| runtime-lifecycle-23 - A script reads the runtime list as JSON<br>[`runtime-lifecycle-list-json-marks-active-and-rollback`](#runtime-lifecycle-list-json-marks-active-and-rollback) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| runtime-lifecycle-24 - Listing runtimes as JSON with none registered<br>[`runtime-lifecycle-list-json-empty-registry`](#runtime-lifecycle-list-json-empty-registry) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| runtime-lifecycle-25 - The JSON runtime list reports a runtime whose folder is gone as unusable<br>[`runtime-lifecycle-list-json-reports-unusable-runtime`](#runtime-lifecycle-list-json-reports-unusable-runtime) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| runtime-lifecycle-26 - The JSON runtime list says when the active runtime's registry entry is gone<br>[`runtime-lifecycle-list-json-reports-missing-active-manifest`](#runtime-lifecycle-list-json-reports-missing-active-manifest) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| runtime-lifecycle-27 - A default runtime set in other letter case is listed as active with no problem<br>[`runtime-lifecycle-list-default-id-in-other-letter-case`](#runtime-lifecycle-list-default-id-in-other-letter-case) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| runtime-lifecycle-28 - An active runtime named in other letter case is listed as the one examine reports<br>[`runtime-lifecycle-list-active-key-in-other-letter-case`](#runtime-lifecycle-list-active-key-in-other-letter-case) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| runtime-lifecycle-29 - A missing active runtime is reported while the default runtime the commands use is listed active<br>[`runtime-lifecycle-list-dead-active-key-falls-back-to-default`](#runtime-lifecycle-list-dead-active-key-falls-back-to-default) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| runtime-lifecycle-30 - A runtime list that cannot be read fails as JSON with nothing on stdout<br>[`runtime-lifecycle-list-json-failure-prints-nothing-on-stdout`](#runtime-lifecycle-list-json-failure-prints-nothing-on-stdout) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| runtime-lifecycle-31 - A script reads from the JSON runtime list which stream, source and GPU each runtime was installed from<br>[`runtime-lifecycle-list-json-names-runtime-provenance`](#runtime-lifecycle-list-json-names-runtime-provenance) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| runtime-lifecycle-32 - An error naming a runtime prints the name without its terminal escape sequences<br>[`runtime-lifecycle-error-report-carries-no-escape`](#runtime-lifecycle-error-report-carries-no-escape) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| runtime-lifecycle-33 - Activating ROCm SDK 10.2.0 on WSL2 warns that loading a model can be slow, and activating 10.1.0 ends the warning<br>[`runtime-lifecycle-activate-warns-about-slow-sdk-on-wsl`](#runtime-lifecycle-activate-warns-about-slow-sdk-on-wsl) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| runtime-lifecycle-34 - Activating ROCm SDK 10.2.0 on a host that is not WSL2 prints no slow-loading warning<br>[`runtime-lifecycle-slow-sdk-warning-is-wsl-only`](#runtime-lifecycle-slow-sdk-warning-is-wsl-only) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| runtime-lifecycle-35 - Rolling back to ROCm SDK 10.2.0 on WSL2 warns that loading a model can be slow<br>[`runtime-lifecycle-rollback-warns-about-slow-sdk-on-wsl`](#runtime-lifecycle-rollback-warns-about-slow-sdk-on-wsl) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| runtime-lifecycle-36 - Serving with Lemonade on ROCm SDK 10.2.0 on WSL2 warns on stderr that loading a model can be slow<br>[`runtime-lifecycle-serve-warns-about-slow-sdk-on-wsl`](#runtime-lifecycle-serve-warns-about-slow-sdk-on-wsl) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| runtime-lifecycle-37 - Declining a runtime uninstall tells the caller nothing was removed<br>[`runtime-lifecycle-uninstall-declined-at-a-terminal`](#runtime-lifecycle-uninstall-declined-at-a-terminal) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| runtime-lifecycle-38 - An SDK install from a channel that does not exist is a usage error that lists the channels<br>[`runtime-lifecycle-install-sdk-unknown-channel-is-a-usage-error`](#runtime-lifecycle-install-sdk-unknown-channel-is-a-usage-error) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| runtime-lifecycle-39 - Adopting a runtime into a channel that does not exist is a usage error that lists the channels<br>[`runtime-lifecycle-adopt-unknown-channel-is-a-usage-error`](#runtime-lifecycle-adopt-unknown-channel-is-a-usage-error) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |

#### Stopping a managed service

| Scenario | Strix Halo Ubuntu (release)<br><sub>lemonade</sub> | Strix Halo Windows (release)<br><sub>lemonade</sub> | Strix Halo WSL2 (nightly)<br><sub>lemonade</sub> | Strix Halo WSL2 (release)<br><sub>lemonade</sub> | MI300X (queue) Linux (release)<br><sub>vllm</sub> | MI300X (queue) Linux (release)<br><sub>vllm</sub> | MI325X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI325X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI350P (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI350P (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI350X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI350X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI355X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI355X (queue, advisory) Linux (release)<br><sub>vllm</sub> | R9700 (queue) Linux (release)<br><sub>lemonade</sub> | R9700 (queue) Linux (release)<br><sub>lemonade</sub> | W7900 (queue, advisory) Linux (release)<br><sub>lemonade</sub> | W7900 (queue, advisory) Linux (release)<br><sub>lemonade</sub> |
|---|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
| service-stop-01 - `rocm services stop <id> --yes` stops a running managed service<br>[`service-stop-yes-stops-a-running-service`](#service-stop-yes-stops-a-running-service) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| service-stop-02 - Stopping a running managed server confirms the stop and cleans up after it<br>[`service-stop-confirms-a-stop-and-cleans-up`](#service-stop-confirms-a-stop-and-cleans-up) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| service-stop-03 - A stop that cannot confirm the exit fails, keeps the server's record, and names no retry<br>[`service-stop-unconfirmed-fails-and-keeps-the-record`](#service-stop-unconfirmed-fails-and-keeps-the-record) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| service-stop-04 - A stop that cannot verify its process fails, keeps the server's record, and names a check, not a retry<br>[`service-stop-unverified-fails-without-a-retry`](#service-stop-unverified-fails-without-a-retry) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| service-stop-05 - An unconfirmed stop of a server without an endpoint key reports keeping only its record<br>[`service-stop-unconfirmed-keyless-keeps-only-the-record`](#service-stop-unconfirmed-keyless-keeps-only-the-record) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| service-stop-06 - `rocm services stop` of a running managed server confirms the stop and leaves no process in its record<br>[`service-stop-cli-confirms-a-stop-and-clears-the-record`](#service-stop-cli-confirms-a-stop-and-clears-the-record) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| service-stop-07 - Stopping a managed server on Windows takes down its recorded process together with the process it started<br>[`service-stop-takes-down-the-whole-process-tree-on-windows`](#service-stop-takes-down-the-whole-process-tree-on-windows) | n/a | ✅ | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| service-stop-08 - Stopping a managed server whose recorded PID now belongs to another process leaves that process running<br>[`service-stop-leaves-a-process-that-reused-the-recorded-pid-alone`](#service-stop-leaves-a-process-that-reused-the-recorded-pid-alone) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| service-stop-09 - Restarting a public server whose endpoint key is gone is refused and leaves it running<br>[`service-stop-restart-refuses-a-public-server-without-its-key`](#service-stop-restart-refuses-a-public-server-without-its-key) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| service-stop-10 - Restarting a loopback server that required an API key, whose key is gone, is refused and leaves it running<br>[`service-stop-restart-refuses-a-loopback-server-that-required-a-key`](#service-stop-restart-refuses-a-loopback-server-that-required-a-key) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| service-stop-11 - The stop a restart refusal names succeeds on a server that is already stopped and leaves it stopped<br>[`service-stop-the-stop-a-refusal-names-is-harmless-on-a-stopped-server`](#service-stop-the-stop-a-refusal-names-is-harmless-on-a-stopped-server) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| service-stop-12 - At a terminal, stopping a managed service asks first and a yes stops it<br>[`service-stop-asks-first-and-a-yes-stops-it`](#service-stop-asks-first-and-a-yes-stops-it) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| service-stop-13 - At a terminal, accepting the default answer leaves a managed service running<br>[`service-stop-default-answer-leaves-it-running`](#service-stop-default-answer-leaves-it-running) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| service-stop-14 - Outside a terminal, stopping a managed service without approval in advance is refused, names the command that stops it, and that command works<br>[`service-stop-refused-without-approval-outside-terminal`](#service-stop-refused-without-approval-outside-terminal) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| service-stop-15 - At a terminal, accepting the default answer when asked about a restart leaves a managed service as it was<br>[`service-stop-restart-default-answer-leaves-it-as-it-was`](#service-stop-restart-default-answer-leaves-it-as-it-was) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| service-stop-16 - Outside a terminal, restarting a managed service without approval in advance is refused and names the command that restarts it<br>[`service-stop-restart-refused-without-approval-outside-terminal`](#service-stop-restart-refused-without-approval-outside-terminal) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |

#### Storage cleanup

| Scenario | Strix Halo Ubuntu (release)<br><sub>lemonade</sub> | Strix Halo Windows (release)<br><sub>lemonade</sub> | Strix Halo WSL2 (nightly)<br><sub>lemonade</sub> | Strix Halo WSL2 (release)<br><sub>lemonade</sub> | MI300X (queue) Linux (release)<br><sub>vllm</sub> | MI300X (queue) Linux (release)<br><sub>vllm</sub> | MI325X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI325X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI350P (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI350P (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI350X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI350X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI355X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI355X (queue, advisory) Linux (release)<br><sub>vllm</sub> | R9700 (queue) Linux (release)<br><sub>lemonade</sub> | R9700 (queue) Linux (release)<br><sub>lemonade</sub> | W7900 (queue, advisory) Linux (release)<br><sub>lemonade</sub> | W7900 (queue, advisory) Linux (release)<br><sub>lemonade</sub> |
|---|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
| storage-01 - Removing downloaded files without confirming outside a terminal is refused and removes nothing<br>[`storage-remove-downloads-refused-without-yes-outside-terminal`](#storage-remove-downloads-refused-without-yes-outside-terminal) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| storage-02 - The assistant can read what ROCm CLI keeps on disk<br>[`storage-assistant-reads-the-disk-report`](#storage-assistant-reads-the-disk-report) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| storage-03 - The disk report measures the scenario's own copies of the caches shared with other tools<br>[`storage-report-measures-the-scenarios-own-shared-caches`](#storage-report-measures-the-scenarios-own-shared-caches) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| storage-04 - At a terminal, removing downloaded files asks first and a yes removes them and nothing else<br>[`storage-remove-downloads-asks-first-and-a-yes-removes-them`](#storage-remove-downloads-asks-first-and-a-yes-removes-them) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| storage-05 - At a terminal, accepting the default answer when asked about removing downloaded files removes nothing<br>[`storage-remove-downloads-default-answer-removes-nothing`](#storage-remove-downloads-default-answer-removes-nothing) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| storage-06 - At a terminal, removing old installs asks first and a yes removes the oldest and keeps the two newest<br>[`storage-remove-old-installs-asks-first-and-a-yes-removes-the-oldest`](#storage-remove-old-installs-asks-first-and-a-yes-removes-the-oldest) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| storage-07 - At a terminal, accepting the default answer when asked about removing old installs removes nothing<br>[`storage-remove-old-installs-default-answer-removes-nothing`](#storage-remove-old-installs-default-answer-removes-nothing) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |

#### System dependency installs preserve ROCm

| Scenario | Strix Halo Ubuntu (release)<br><sub>lemonade</sub> | Strix Halo Windows (release)<br><sub>lemonade</sub> | Strix Halo WSL2 (nightly)<br><sub>lemonade</sub> | Strix Halo WSL2 (release)<br><sub>lemonade</sub> | MI300X (queue) Linux (release)<br><sub>vllm</sub> | MI300X (queue) Linux (release)<br><sub>vllm</sub> | MI325X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI325X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI350P (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI350P (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI350X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI350X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI355X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI355X (queue, advisory) Linux (release)<br><sub>vllm</sub> | R9700 (queue) Linux (release)<br><sub>lemonade</sub> | R9700 (queue) Linux (release)<br><sub>lemonade</sub> | W7900 (queue, advisory) Linux (release)<br><sub>lemonade</sub> | W7900 (queue, advisory) Linux (release)<br><sub>lemonade</sub> |
|---|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
| deps-guard-01 - Installing a dependency never silently removes ROCm<br>[`deps-guard-refuses-rocm-removal`](#deps-guard-refuses-rocm-removal) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |

#### The ROCm Doctor skill's instructions match the CLI they drive

| Scenario | Strix Halo Ubuntu (release)<br><sub>lemonade</sub> | Strix Halo Windows (release)<br><sub>lemonade</sub> | Strix Halo WSL2 (nightly)<br><sub>lemonade</sub> | Strix Halo WSL2 (release)<br><sub>lemonade</sub> | MI300X (queue) Linux (release)<br><sub>vllm</sub> | MI300X (queue) Linux (release)<br><sub>vllm</sub> | MI325X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI325X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI350P (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI350P (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI350X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI350X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI355X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI355X (queue, advisory) Linux (release)<br><sub>vllm</sub> | R9700 (queue) Linux (release)<br><sub>lemonade</sub> | R9700 (queue) Linux (release)<br><sub>lemonade</sub> | W7900 (queue, advisory) Linux (release)<br><sub>lemonade</sub> | W7900 (queue, advisory) Linux (release)<br><sub>lemonade</sub> |
|---|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
| skill-01 - Every remediation the skill documents is one the CLI still offers<br>[`skill-catalog-ids-match-cli`](#skill-catalog-ids-match-cli) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| skill-02 - The skill agrees with the CLI about which remediations the CLI will run itself<br>[`skill-auto-fix-set-matches-cli`](#skill-auto-fix-set-matches-cli) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| skill-03 - The skill agrees with the CLI about which machines each remediation applies to<br>[`skill-os-scope-matches-cli`](#skill-os-scope-matches-cli) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| skill-04 - A diagnosis carries everything the skill tells an agent to read<br>[`skill-diagnosis-matches-what-the-skill-documents`](#skill-diagnosis-matches-what-the-skill-documents) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| skill-05 - Inspecting the machine returns a verdict the skill documents<br>[`skill-examine-verdicts-are-documented`](#skill-examine-verdicts-are-documented) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| skill-06 - The upstream tracker the CLI hands back is one the skill documents<br>[`skill-escalation-target-matches-cli`](#skill-escalation-target-matches-cli) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| skill-07 - The skill requires the same catalog contract that the CLI publishes<br>[`skill-required-contract-is-the-one-the-cli-publishes`](#skill-required-contract-is-the-one-the-cli-publishes) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| skill-08 - The fix replies the skill's evals replay are what the CLI prints<br>[`skill-apply-replay-is-what-the-cli-prints`](#skill-apply-replay-is-what-the-cli-prints) | ✅ | n/a | n/a | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |

#### TheRock "next" ROCm 10 install layout

| Scenario | Strix Halo Ubuntu (release)<br><sub>lemonade</sub> | Strix Halo Windows (release)<br><sub>lemonade</sub> | Strix Halo WSL2 (nightly)<br><sub>lemonade</sub> | Strix Halo WSL2 (release)<br><sub>lemonade</sub> | MI300X (queue) Linux (release)<br><sub>vllm</sub> | MI300X (queue) Linux (release)<br><sub>vllm</sub> | MI325X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI325X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI350P (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI350P (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI350X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI350X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI355X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI355X (queue, advisory) Linux (release)<br><sub>vllm</sub> | R9700 (queue) Linux (release)<br><sub>lemonade</sub> | R9700 (queue) Linux (release)<br><sub>lemonade</sub> | W7900 (queue, advisory) Linux (release)<br><sub>lemonade</sub> | W7900 (queue, advisory) Linux (release)<br><sub>lemonade</sub> |
|---|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
| therock-next-01 - An unpinned release install reads the newest layout's source<br>[`therock-next-01-unpinned-release-reads-the-newest-layout`](#therock-next-01-unpinned-release-reads-the-newest-layout) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| therock-next-02 - A pinned ROCm 10 wheel install resolves the next index with raw device extras<br>[`therock-next-02-wheel-pins-raw-device-extras`](#therock-next-02-wheel-pins-raw-device-extras) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| therock-next-03 - A pinned ROCm 10 wheel install refuses a group family label<br>[`therock-next-03-wheel-group-family-refused`](#therock-next-03-wheel-group-family-refused) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| therock-next-04 - A pinned ROCm 10 tarball install skips the tests sibling<br>[`therock-next-04-tarball-skips-tests-sibling`](#therock-next-04-tarball-skips-tests-sibling) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| therock-next-05 - A pinned ROCm 10 tarball install refuses a group family label<br>[`therock-next-05-tarball-group-family-refused`](#therock-next-05-tarball-group-family-refused) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| therock-next-06 - A ROCm 10 source override is ignored without explicit trust<br>[`therock-next-06-base-override-requires-opt-in`](#therock-next-06-base-override-requires-opt-in) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| therock-next-07 - Installing the SDK from the live ROCm 10 preview source auto-detects the exact arch<br>[`therock-next-07-live-install-auto-detects-arch`](#therock-next-07-live-install-auto-detects-arch) | ✅ | ✅ | n/a | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| therock-next-08 - Updating a ROCm 10 wheel runtime resolves past its grouped family<br>[`therock-next-08-update-apply-recovers-exact-arch-from-grouped-family`](#therock-next-08-update-apply-recovers-exact-arch-from-grouped-family) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| therock-next-09 - Installing vLLM against a live ROCm 10 preview runtime reports the discovery pins<br>[`therock-next-09-live-install-reports-vllm-rocm10x-discovery-pins`](#therock-next-09-live-install-reports-vllm-rocm10x-discovery-pins) | n/a | n/a | n/a | n/a | n/a | ✅ | n/a | ✅ | n/a | ✅ | n/a | ✅ | n/a | ✅ | n/a | n/a | n/a | n/a |
| therock-next-10 - A pinned ROCm 10 wheel install adds the toolchain when asked<br>[`therock-next-09-wheel-devel-adds-the-toolchain`](#therock-next-09-wheel-devel-adds-the-toolchain) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| therock-next-11 - A ROCm 10 wheel install pinned below the newest build installs only that build<br>[`therock-next-11-older-pin-keeps-one-rocm-build`](#therock-next-11-older-pin-keeps-one-rocm-build) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| therock-next-12 - A ROCm 10 wheel install refuses when the pinned build publishes no torchaudio<br>[`therock-next-12-missing-torchaudio-build-refused`](#therock-next-12-missing-torchaudio-build-refused) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| therock-next-13 - A ROCm 10 wheel install takes the hardware-verified torchaudio over a newer rebuild<br>[`therock-next-13-verified-torchaudio-over-newer-rebuild`](#therock-next-13-verified-torchaudio-over-newer-rebuild) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| therock-next-14 - A real ROCm 10 wheel install notes an unverified torchaudio in its install log<br>[`therock-next-14-real-install-notes-unverified-torchaudio`](#therock-next-14-real-install-notes-unverified-torchaudio) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| therock-next-15 - The dry-run command line keeps an install folder named with a quote as one argument<br>[`therock-next-15-dry-run-command-keeps-a-quoted-folder-whole`](#therock-next-15-dry-run-command-keeps-a-quoted-folder-whole) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| therock-next-16 - A release install pinned to an earlier ROCm 7 release reads the canonical stream<br>[`therock-next-16-earlier-release-pin-reads-the-canonical-stream`](#therock-next-16-earlier-release-pin-reads-the-canonical-stream) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| therock-next-17 - An unpinned release install refuses a group family, and the earlier-release pin it names installs<br>[`therock-next-17-unpinned-group-family-refused-and-the-named-pin-works`](#therock-next-17-unpinned-group-family-refused-and-the-named-pin-works) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| therock-next-18 - An unpinned release tarball install reads the newest layout's catalog<br>[`therock-next-18-unpinned-tarball-reads-the-newest-catalog`](#therock-next-18-unpinned-tarball-reads-the-newest-catalog) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| therock-next-19 - A release tarball install pinned to an earlier ROCm 7 release points to a wheel install<br>[`therock-next-19-earlier-release-tarball-pin-points-to-wheel`](#therock-next-19-earlier-release-tarball-pin-points-to-wheel) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| therock-next-20 - An unpinned nightly install reads the newest layout's index at its newest installable build<br>[`therock-next-20-unpinned-nightly-reads-the-newest-layout-and-skips-an-unbuilt-build`](#therock-next-20-unpinned-nightly-reads-the-newest-layout-and-skips-an-unbuilt-build) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| therock-next-21 - A nightly install pinned to the earlier stream's last build date reads the canonical stream<br>[`therock-next-21-earlier-nightly-pin-reads-the-canonical-stream`](#therock-next-21-earlier-nightly-pin-reads-the-canonical-stream) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| therock-next-22 - A nightly install pinned to a build date from the newest layout reads that layout<br>[`therock-next-22-newer-nightly-pin-reads-the-newest-layout`](#therock-next-22-newer-nightly-pin-reads-the-newest-layout) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| therock-next-23 - A nightly tarball install pinned to the earlier stream's last build date points to a wheel install<br>[`therock-next-23-earlier-nightly-tarball-pin-points-to-wheel`](#therock-next-23-earlier-nightly-tarball-pin-points-to-wheel) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| therock-next-24 - A tarball SDK preview reads its catalog through the configured proxy<br>[`therock-next-24-tarball-catalog-is-read-through-the-configured-proxy`](#therock-next-24-tarball-catalog-is-read-through-the-configured-proxy) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| therock-next-25 - A command run on a host with a ROCm 10 runtime and no uv does not wait for the startup update check to download one<br>[`therock-next-25-startup-update-check-never-downloads-uv`](#therock-next-25-startup-update-check-never-downloads-uv) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| therock-next-26 - A command run on a host with a ROCm 10 runtime and a uv installed still gets the startup update check's verdict<br>[`therock-next-26-startup-update-check-uses-the-uv-that-is-present`](#therock-next-26-startup-update-check-uses-the-uv-that-is-present) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |

#### Uninstall

| Scenario | Strix Halo Ubuntu (release)<br><sub>lemonade</sub> | Strix Halo Windows (release)<br><sub>lemonade</sub> | Strix Halo WSL2 (nightly)<br><sub>lemonade</sub> | Strix Halo WSL2 (release)<br><sub>lemonade</sub> | MI300X (queue) Linux (release)<br><sub>vllm</sub> | MI300X (queue) Linux (release)<br><sub>vllm</sub> | MI325X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI325X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI350P (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI350P (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI350X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI350X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI355X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI355X (queue, advisory) Linux (release)<br><sub>vllm</sub> | R9700 (queue) Linux (release)<br><sub>lemonade</sub> | R9700 (queue) Linux (release)<br><sub>lemonade</sub> | W7900 (queue, advisory) Linux (release)<br><sub>lemonade</sub> | W7900 (queue, advisory) Linux (release)<br><sub>lemonade</sub> |
|---|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
| uninstall-01 - A linked cache folder written with a trailing slash is unlinked, not emptied<br>[`uninstall-trailing-slash-link-unlinks-only`](#uninstall-trailing-slash-link-unlinks-only) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| uninstall-02 - A cache folder that is a broken link is listed and really removed<br>[`uninstall-dangling-link-is-removed`](#uninstall-dangling-link-is-removed) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| uninstall-03 - A cache folder that cannot be checked stops the uninstall before anything is removed<br>[`uninstall-unreadable-root-stops-before-removing`](#uninstall-unreadable-root-stops-before-removing) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| uninstall-04 - Uninstalling without confirming outside a terminal is refused and removes nothing<br>[`uninstall-refused-without-yes-outside-terminal`](#uninstall-refused-without-yes-outside-terminal) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| uninstall-05 - With only the config and data folders set, the cache folder is the data folder's own<br>[`uninstall-moved-data-folder-keeps-its-own-cache`](#uninstall-moved-data-folder-keeps-its-own-cache) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| uninstall-06 - A dry run on a machine ROCm CLI never touched reports nothing to remove and creates nothing<br>[`uninstall-dry-run-on-an-untouched-machine-creates-nothing`](#uninstall-dry-run-on-an-untouched-machine-creates-nothing) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| uninstall-07 - At a terminal, a dry run removes nothing and running it again without --dry-run removes what it listed<br>[`uninstall-dry-run-at-a-terminal-says-to-run-it-again-to-remove`](#uninstall-dry-run-at-a-terminal-says-to-run-it-again-to-remove) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| uninstall-08 - Outside a terminal, a dry run lists what it would remove and offers no step to remove it<br>[`uninstall-dry-run-outside-a-terminal-offers-no-next-step`](#uninstall-dry-run-outside-a-terminal-offers-no-next-step) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| uninstall-09 - At a terminal, a dry run with nothing to remove offers no step to remove it<br>[`uninstall-dry-run-with-nothing-to-remove-offers-no-next-step`](#uninstall-dry-run-with-nothing-to-remove-offers-no-next-step) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| uninstall-10 - A mistyped --force is refused without pointing at the flag that removes development binaries<br>[`uninstall-mistyped-force-is-not-answered-with-a-destructive-flag`](#uninstall-mistyped-force-is-not-answered-with-a-destructive-flag) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| uninstall-11 - The uninstall help shows a dry run before the real run<br>[`uninstall-help-shows-a-dry-run-before-the-real-run`](#uninstall-help-shows-a-dry-run-before-the-real-run) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| uninstall-12 - The assistant's uninstall preview lists what it would remove, says removal needs approval, and removes nothing<br>[`uninstall-assistant-preview-says-removal-needs-approval`](#uninstall-assistant-preview-says-removal-needs-approval) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| uninstall-13 - An answer that is neither yes nor no is declined, and the user is told so<br>[`uninstall-unrecognized-answer-is-declined-and-said-so`](#uninstall-unrecognized-answer-is-declined-and-said-so) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| uninstall-14 - Ending the input at the confirmation prompt cancels on a fresh line<br>[`uninstall-end-of-input-cancels-on-a-fresh-line`](#uninstall-end-of-input-cancels-on-a-fresh-line) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| uninstall-15 - Answering no is declined without any complaint<br>[`uninstall-plain-no-is-declined-without-complaint`](#uninstall-plain-no-is-declined-without-complaint) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| uninstall-16 - Running the command a refused uninstall suggests removes what was listed and keeps what was kept<br>[`uninstall-refusal-names-the-command-that-completes-it`](#uninstall-refusal-names-the-command-that-completes-it) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| uninstall-17 - Running the command a refused --force suggests removes the config folder and keeps the data folder<br>[`uninstall-force-refusal-names-the-command-that-completes-it`](#uninstall-force-refusal-names-the-command-that-completes-it) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| uninstall-18 - A dry run names a refused remote session record that stop cannot reach<br>[`uninstall-dry-run-names-refused-remote-session-record`](#uninstall-dry-run-names-refused-remote-session-record) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| uninstall-19 - A data folder set to the top of the filesystem is refused<br>[`uninstall-filesystem-root-refused`](#uninstall-filesystem-root-refused) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| uninstall-20 - A data folder set to the home folder is refused, nothing is removed, and the advised flag works<br>[`uninstall-home-refused-nothing-removed`](#uninstall-home-refused-nothing-removed) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| uninstall-21 - Shared caches inside the cache folder are named as deleted before anything is removed<br>[`uninstall-shared-cache-inside-root-warned`](#uninstall-shared-cache-inside-root-warned) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| uninstall-22 - A data folder of `.` run from the home folder is refused and nothing is removed<br>[`uninstall-dot-from-home-refused`](#uninstall-dot-from-home-refused) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| uninstall-23 - A data folder outside home without ROCm CLI's marker is refused until the advised marker exists<br>[`uninstall-unmarked-folder-refused-until-marked`](#uninstall-unmarked-folder-refused-until-marked) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| uninstall-24 - From the dashboard, a refusal names setup.therock_venv rather than a pinned variable<br>[`uninstall-dashboard-names-the-real-setting`](#uninstall-dashboard-names-the-real-setting) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| uninstall-25 - A data setting naming a file reached through a link to a system folder is refused<br>[`uninstall-file-through-linked-folder-refused`](#uninstall-file-through-linked-folder-refused) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| uninstall-26 - A binary inside a Python environment is left to its package manager<br>[`uninstall-leaves-python-installed-binaries-to-pip`](#uninstall-leaves-python-installed-binaries-to-pip) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| uninstall-27 - A binary in an ordinary install folder is still planned for removal<br>[`uninstall-still-plans-an-ordinary-install-for-removal`](#uninstall-still-plans-an-ordinary-install-for-removal) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| uninstall-28 - The Python uv installs goes into the data folder, which --keep-data keeps and a full uninstall removes<br>[`uninstall-managed-python-lives-in-the-data-folder`](#uninstall-managed-python-lives-in-the-data-folder) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| uninstall-29 - The review shows how much space an entry holds<br>[`uninstall-review-shows-what-each-entry-holds`](#uninstall-review-shows-what-each-entry-holds) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| uninstall-30 - The user is told removal cannot be undone before being asked<br>[`uninstall-review-says-removal-is-permanent`](#uninstall-review-says-removal-is-permanent) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| uninstall-31 - A linked cache folder is shown as a link that is unlinked, not as its target's size<br>[`uninstall-review-shows-a-link-as-a-link`](#uninstall-review-shows-a-link-as-a-link) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| uninstall-32 - A cache link into the config folder is not said to keep its target<br>[`uninstall-review-does-not-promise-a-link-target-inside-the-config`](#uninstall-review-does-not-promise-a-link-target-inside-the-config) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| uninstall-33 - A folder a cache link points to inside the config folder is removed with the config folder<br>[`uninstall-link-target-inside-the-config-goes-with-it`](#uninstall-link-target-inside-the-config-goes-with-it) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| uninstall-34 - Without a Hugging Face setting, the storage report names the hub folder inside the user's home<br>[`uninstall-storage-report-names-the-default-hugging-face-hub-folder`](#uninstall-storage-report-names-the-default-hugging-face-hub-folder) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| uninstall-35 - A cache reached through a linked config folder is left in place and not reported as removed<br>[`uninstall-leaves-an-entry-behind-a-planned-link`](#uninstall-leaves-an-entry-behind-a-planned-link) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| uninstall-36 - A cache behind a linked config folder goes with a data folder that holds it, and the review says so<br>[`uninstall-entry-behind-a-link-goes-with-the-folder-that-holds-it`](#uninstall-entry-behind-a-link-goes-with-the-folder-that-holds-it) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| uninstall-37 - A cache the plan did not match to the linked config is reported as left in place by the run<br>[`uninstall-run-leaves-a-cut-off-entry-in-place`](#uninstall-run-leaves-a-cut-off-entry-in-place) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |

#### Update report

| Scenario | Strix Halo Ubuntu (release)<br><sub>lemonade</sub> | Strix Halo Windows (release)<br><sub>lemonade</sub> | Strix Halo WSL2 (nightly)<br><sub>lemonade</sub> | Strix Halo WSL2 (release)<br><sub>lemonade</sub> | MI300X (queue) Linux (release)<br><sub>vllm</sub> | MI300X (queue) Linux (release)<br><sub>vllm</sub> | MI325X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI325X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI350P (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI350P (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI350X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI350X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI355X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI355X (queue, advisory) Linux (release)<br><sub>vllm</sub> | R9700 (queue) Linux (release)<br><sub>lemonade</sub> | R9700 (queue) Linux (release)<br><sub>lemonade</sub> | W7900 (queue, advisory) Linux (release)<br><sub>lemonade</sub> | W7900 (queue, advisory) Linux (release)<br><sub>lemonade</sub> |
|---|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
| update-01 - The update report distinguishes configured from not-configured feeds<br>[`update-report-distinguishes-feed-status`](#update-report-distinguishes-feed-status) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| update-02 - The machine-readable update check reports an empty runtimes array<br>[`update-json-reports-empty-runtimes`](#update-json-reports-empty-runtimes) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| update-03 - The machine-readable update check accepts a --timeout-secs flag<br>[`update-json-accepts-timeout-flag`](#update-json-accepts-timeout-flag) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| update-04 - Previewing an update with --dry-run does not require --apply<br>[`update-dry-run-reaches-preview-path-without-apply`](#update-dry-run-reaches-preview-path-without-apply) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| update-05 - --runtime or --activate without --apply or --dry-run is refused<br>[`update-runtime-or-activate-without-apply-or-dry-run-is-refused`](#update-runtime-or-activate-without-apply-or-dry-run-is-refused) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| update-06 - --dry-run and --json cannot be combined<br>[`update-dry-run-conflicts-with-json`](#update-dry-run-conflicts-with-json) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| update-07 - The update report compares catalog versions numerically, not as text<br>[`update-report-compares-versions-numerically-not-as-text`](#update-report-compares-versions-numerically-not-as-text) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| update-08 - The update report offers nothing when the catalog has no newer version<br>[`update-report-offers-nothing-when-the-catalog-is-not-newer`](#update-report-offers-nothing-when-the-catalog-is-not-newer) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| update-09 - Checking for updates on a host with no usable Python prepares no Python<br>[`update-check-prepares-no-python`](#update-check-prepares-no-python) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| update-10 - Previewing an update on a host with no usable Python prepares no Python<br>[`update-dry-run-prepares-no-python`](#update-dry-run-prepares-no-python) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| update-11 - Previewing an update of an earlier-stream runtime recorded with a family label keeps it on that stream<br>[`update-apply-keeps-a-grouped-family-runtime-on-its-recorded-stream`](#update-apply-keeps-a-grouped-family-runtime-on-its-recorded-stream) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |

#### Working with GPU machines over a private network

| Scenario | Strix Halo Ubuntu (release)<br><sub>lemonade</sub> | Strix Halo Windows (release)<br><sub>lemonade</sub> | Strix Halo WSL2 (nightly)<br><sub>lemonade</sub> | Strix Halo WSL2 (release)<br><sub>lemonade</sub> | MI300X (queue) Linux (release)<br><sub>vllm</sub> | MI300X (queue) Linux (release)<br><sub>vllm</sub> | MI325X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI325X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI350P (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI350P (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI350X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI350X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI355X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI355X (queue, advisory) Linux (release)<br><sub>vllm</sub> | R9700 (queue) Linux (release)<br><sub>lemonade</sub> | R9700 (queue) Linux (release)<br><sub>lemonade</sub> | W7900 (queue, advisory) Linux (release)<br><sub>lemonade</sub> | W7900 (queue, advisory) Linux (release)<br><sub>lemonade</sub> |
|---|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
| remote-01 - The user sees which machines could host a model<br>[`remote-targets-lists-machines`](#remote-targets-lists-machines) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| remote-02 - The list can be narrowed to machines marked as GPU nodes<br>[`remote-targets-tag-filter`](#remote-targets-tag-filter) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| remote-03 - A machine that is offline is still listed, marked offline<br>[`remote-targets-offline-shown`](#remote-targets-offline-shown) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| remote-04 - Discovery explains itself when the private network is not connected<br>[`remote-targets-not-connected`](#remote-targets-not-connected) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| remote-05 - Serving refuses a machine that is not on the private network<br>[`remote-serve-unknown-machine`](#remote-serve-unknown-machine) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| remote-06 - Serving refuses an offline machine instead of waiting for it<br>[`remote-serve-offline-machine`](#remote-serve-offline-machine) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| remote-07 - The user is told when they have no remote sessions<br>[`remote-status-no-sessions`](#remote-status-no-sessions) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| remote-08 - Stopping a session that does not exist is refused<br>[`remote-stop-unknown-session`](#remote-stop-unknown-session) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| remote-09 - Checking a machine's health never installs anything on it<br>[`remote-doctor-refuses-to-install`](#remote-doctor-refuses-to-install) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| remote-10 - Serving a model on another machine gives back a usable endpoint<br>[`remote-serve-publishes-endpoint`](#remote-serve-publishes-endpoint) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| remote-11 - Status reports the model and the endpoint separately<br>[`remote-status-reports-both-halves`](#remote-status-reports-both-halves) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| remote-12 - An endpoint withdrawn behind the user's back is repairable<br>[`remote-attach-restores-endpoint`](#remote-attach-restores-endpoint) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| remote-13 - Stopping a session leaves nothing running and nothing exposed<br>[`remote-stop-clears-both`](#remote-stop-clears-both) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| remote-14 - Checking a remote machine reports that machine's health<br>[`remote-doctor-reports-remote-health`](#remote-doctor-reports-remote-health) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| remote-15 - Serving again on an already-serving machine is refused with a working stop command<br>[`remote-serve-refuses-reusing-already-serving-session`](#remote-serve-refuses-reusing-already-serving-session) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| remote-16 - A session record altered to run something else is refused, not run<br>[`remote-status-refuses-altered-record`](#remote-status-refuses-altered-record) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| remote-17 - A refused session record is counted, not reported as no sessions<br>[`remote-status-counts-refused-record`](#remote-status-counts-refused-record) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| remote-18 - Stopping a refused session names the record instead of claiming nothing is recorded<br>[`remote-stop-names-refused-record`](#remote-stop-names-refused-record) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| remote-19 - A session record filed under another session's name is refused<br>[`remote-status-refuses-misnamed-record`](#remote-status-refuses-misnamed-record) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| remote-20 - Serving over a refused session record names the record instead of offering stop<br>[`remote-serve-refuses-over-refused-record`](#remote-serve-refuses-over-refused-record) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| remote-21 - Stopping by a name that also matches a refused record is refused and names both<br>[`remote-stop-fragment-matching-a-refused-record-is-ambiguous`](#remote-stop-fragment-matching-a-refused-record-is-ambiguous) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| remote-22 - Stopping by the full peer name that also matches a refused record is refused and names both<br>[`remote-stop-peer-name-matching-a-refused-record-is-ambiguous`](#remote-stop-peer-name-matching-a-refused-record-is-ambiguous) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| remote-23 - The assistant has to be approved before it checks a remote machine<br>[`remote-assistant-doctor-needs-approval`](#remote-assistant-doctor-needs-approval) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| remote-24 - Serving over a port that Tailscale Funnel exposes publicly is refused<br>[`remote-serve-refuses-funnel-exposed-port`](#remote-serve-refuses-funnel-exposed-port) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |

#### vLLM installs keep the wheels selected for the runtime's ROCm line through installation

| Scenario | Strix Halo Ubuntu (release)<br><sub>lemonade</sub> | Strix Halo Windows (release)<br><sub>lemonade</sub> | Strix Halo WSL2 (nightly)<br><sub>lemonade</sub> | Strix Halo WSL2 (release)<br><sub>lemonade</sub> | MI300X (queue) Linux (release)<br><sub>vllm</sub> | MI300X (queue) Linux (release)<br><sub>vllm</sub> | MI325X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI325X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI350P (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI350P (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI350X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI350X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI355X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI355X (queue, advisory) Linux (release)<br><sub>vllm</sub> | R9700 (queue) Linux (release)<br><sub>lemonade</sub> | R9700 (queue) Linux (release)<br><sub>lemonade</sub> | W7900 (queue, advisory) Linux (release)<br><sub>lemonade</sub> | W7900 (queue, advisory) Linux (release)<br><sub>lemonade</sub> |
|---|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
| vllm-companion-01 - Plain companions stay selected and the SDK 10.1 torch stack is retained<br>[`vllm-companion-strict-recovery-rocm-10-1`](#vllm-companion-strict-recovery-rocm-10-1) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| vllm-companion-02 - Plain companions stay selected and the SDK 10.2 torch stack is retained<br>[`vllm-companion-strict-recovery-rocm-10-2`](#vllm-companion-strict-recovery-rocm-10-2) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| vllm-companion-03 - A cross-line companion without a plain wheel is refused before installation<br>[`vllm-companion-missing-plain-refused`](#vllm-companion-missing-plain-refused) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| vllm-companion-04 - vLLM installs the runtime's own ROCm line when a newer build targets another line<br>[`vllm-companion-steps-past-another-lines-vllm`](#vllm-companion-steps-past-another-lines-vllm) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| vllm-companion-05 - The install report names the flash-attn wheel it installed<br>[`vllm-companion-names-the-flash-attn-wheel`](#vllm-companion-names-the-flash-attn-wheel) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| vllm-companion-06 - An installed flash-attn wheel that does not import fails the install<br>[`vllm-companion-flash-attn-import-failure-fails-install`](#vllm-companion-flash-attn-import-failure-fails-install) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| vllm-companion-07 - A second install does not report a flash-attn wheel that failed the check as installed<br>[`vllm-companion-flash-attn-failure-survives-a-second-install`](#vllm-companion-flash-attn-failure-survives-a-second-install) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| vllm-companion-08 - A host with no visible GPU installs flash-attn and warns it was not exercised<br>[`vllm-companion-flash-attn-without-a-gpu-warns`](#vllm-companion-flash-attn-without-a-gpu-warns) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |

#### vLLM's tensorizer dependency must import before an install is reported usable

| Scenario | Strix Halo Ubuntu (release)<br><sub>lemonade</sub> | Strix Halo Windows (release)<br><sub>lemonade</sub> | Strix Halo WSL2 (nightly)<br><sub>lemonade</sub> | Strix Halo WSL2 (release)<br><sub>lemonade</sub> | MI300X (queue) Linux (release)<br><sub>vllm</sub> | MI300X (queue) Linux (release)<br><sub>vllm</sub> | MI325X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI325X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI350P (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI350P (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI350X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI350X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI355X (queue, advisory) Linux (release)<br><sub>vllm</sub> | MI355X (queue, advisory) Linux (release)<br><sub>vllm</sub> | R9700 (queue) Linux (release)<br><sub>lemonade</sub> | R9700 (queue) Linux (release)<br><sub>lemonade</sub> | W7900 (queue, advisory) Linux (release)<br><sub>lemonade</sub> | W7900 (queue, advisory) Linux (release)<br><sub>lemonade</sub> |
|---|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
| vllm-tensorizer-01 - An unimportable tensorizer pin is upgraded and reported as a deliberate divergence<br>[`vllm-tensorizer-upgraded-when-pin-cannot-import`](#vllm-tensorizer-upgraded-when-pin-cannot-import) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| vllm-tensorizer-02 - Installing again keeps the upgraded tensorizer and does not reinstall vLLM<br>[`vllm-tensorizer-second-install-leaves-upgrade-alone`](#vllm-tensorizer-second-install-leaves-upgrade-alone) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| vllm-tensorizer-03 - An upgrade that does not help only warns on a runtime this run did not install into<br>[`vllm-tensorizer-warns-when-upgrade-does-not-help`](#vllm-tensorizer-warns-when-upgrade-does-not-help) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| vllm-tensorizer-04 - A coloured traceback does not hide a broken tensorizer<br>[`vllm-tensorizer-coloured-traceback-still-upgraded`](#vllm-tensorizer-coloured-traceback-still-upgraded) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| vllm-tensorizer-05 - A tensorizer that cannot be upgraded only warns on an existing runtime<br>[`vllm-tensorizer-failed-upgrade-warns-on-existing-runtime`](#vllm-tensorizer-failed-upgrade-warns-on-existing-runtime) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| vllm-tensorizer-06 - A tensorizer that cannot be upgraded fails an install that reinstalls vLLM<br>[`vllm-tensorizer-failed-upgrade-refuses-reinstall`](#vllm-tensorizer-failed-upgrade-refuses-reinstall) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| vllm-tensorizer-07 - The probe runs with the PYTHONPATH the server launches with<br>[`vllm-tensorizer-probe-keeps-the-server-pythonpath`](#vllm-tensorizer-probe-keeps-the-server-pythonpath) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| vllm-tensorizer-08 - A missing library below tensorizer does not trigger an upgrade<br>[`vllm-tensorizer-library-failure-is-left-alone`](#vllm-tensorizer-library-failure-is-left-alone) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| vllm-tensorizer-09 - A missing-library error raised by tensorizer's own code does not trigger an upgrade<br>[`vllm-tensorizer-library-error-in-tensorizer-is-left-alone`](#vllm-tensorizer-library-error-in-tensorizer-is-left-alone) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| vllm-tensorizer-10 - A non-library exception raised below tensorizer does not trigger an upgrade<br>[`vllm-tensorizer-non-library-error-below-tensorizer-is-left-alone`](#vllm-tensorizer-non-library-error-below-tensorizer-is-left-alone) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| vllm-tensorizer-11 - A reinstall whose tensorizer still cannot be imported says vLLM was installed<br>[`vllm-tensorizer-still-broken-after-reinstall-is-refused`](#vllm-tensorizer-still-broken-after-reinstall-is-refused) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| vllm-tensorizer-12 - Repairing a genuine violation beside the upgraded tensorizer keeps the upgrade<br>[`vllm-tensorizer-repair-clears-violation-and-keeps-upgrade`](#vllm-tensorizer-repair-clears-violation-and-keeps-upgrade) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| vllm-tensorizer-13 - The advised reinstall clears a violation beside the upgraded tensorizer and keeps the upgrade<br>[`vllm-tensorizer-advised-reinstall-clears-violation`](#vllm-tensorizer-advised-reinstall-clears-violation) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| vllm-tensorizer-14 - A tensorizer that cannot be upgraded fails the first install of vLLM<br>[`vllm-tensorizer-failed-upgrade-refuses-first-install`](#vllm-tensorizer-failed-upgrade-refuses-first-install) | ✅ | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |


### Needs attention: scenarios

- **unexpected failure** on `Strix Halo Ubuntu (release)`: `serve-large-model-inference` [engine: lemonade]

### Command coverage

**CLI surface coverage: 45/52 commands (86%)** exercised by at least one platform.

_Which `rocm` commands are exercised, with which engine, per platform. ✅ ran and worked here · ❌ ran but did not work here · `n/a` not run on this platform — this row is a specific model/engine invocation and this platform serves a different one, or the command is not applicable to its GPU/OS/engine._

| Command | Engine | MI300X (queue) Linux (release) | MI325X (queue, advisory) Linux (release) | MI350P (queue, advisory) Linux (release) | MI350X (queue, advisory) Linux (release) | MI355X (queue, advisory) Linux (release) | R9700 (queue) Linux (release) | Strix Halo Ubuntu (release) | Strix Halo WSL2 (nightly) | Strix Halo WSL2 (release) | Strix Halo Windows (release) | W7900 (queue, advisory) Linux (release) |
|---|---|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
| `rocm ` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm --version` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm --yes install the latest TheRock nightly for this GPU into /mnt/scratch/actions-runner-01/_work/_temp/rocm-e2e-CIPebL/it's-here` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm --yes install the latest TheRock nightly for this GPU into /mnt/scratch/actions-runner-01/_work/_temp/rocm-e2e-Codq0D/freeform-therock` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm --yes install the latest TheRock nightly for this GPU into /mnt/scratch/actions-runner-01/_work/_temp/rocm-e2e-iDYeFE/freeform-therock` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm --yes install the latest TheRock nightly for this GPU into /mnt/scratch/actions-runner-01/_work/_temp/rocm-e2e-rRNwnW/it's-here` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm --yes install the latest TheRock nightly for this GPU into /tmp/rocm-e2e-3e91xx/freeform-therock` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ |
| `rocm --yes install the latest TheRock nightly for this GPU into /tmp/rocm-e2e-6NGt6I/freeform-therock` | n/a | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm --yes install the latest TheRock nightly for this GPU into /tmp/rocm-e2e-7aguYF/it's-here` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` |
| `rocm --yes install the latest TheRock nightly for this GPU into /tmp/rocm-e2e-9IHo8L/it's-here` | n/a | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm --yes install the latest TheRock nightly for this GPU into /tmp/rocm-e2e-A9c4YU/it's-here` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ |
| `rocm --yes install the latest TheRock nightly for this GPU into /tmp/rocm-e2e-AYJVP5/it's-here` | n/a | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm --yes install the latest TheRock nightly for this GPU into /tmp/rocm-e2e-CE4ahm/it's-here` | n/a | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm --yes install the latest TheRock nightly for this GPU into /tmp/rocm-e2e-KcKMXw/freeform-therock` | n/a | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm --yes install the latest TheRock nightly for this GPU into /tmp/rocm-e2e-LXcXz8/it's-here` | n/a | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm --yes install the latest TheRock nightly for this GPU into /tmp/rocm-e2e-M4dEYv/freeform-therock` | n/a | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm --yes install the latest TheRock nightly for this GPU into /tmp/rocm-e2e-MDMZzi/it's-here` | n/a | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm --yes install the latest TheRock nightly for this GPU into /tmp/rocm-e2e-MVreNk/freeform-therock` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ |
| `rocm --yes install the latest TheRock nightly for this GPU into /tmp/rocm-e2e-MnsTiV/freeform-therock` | n/a | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm --yes install the latest TheRock nightly for this GPU into /tmp/rocm-e2e-NZwC77/it's-here` | n/a | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm --yes install the latest TheRock nightly for this GPU into /tmp/rocm-e2e-Pwa1kc/it's-here` | n/a | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm --yes install the latest TheRock nightly for this GPU into /tmp/rocm-e2e-TEcPaX/it's-here` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm --yes install the latest TheRock nightly for this GPU into /tmp/rocm-e2e-THEZOs/freeform-therock` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` |
| `rocm --yes install the latest TheRock nightly for this GPU into /tmp/rocm-e2e-U25MRp/freeform-therock` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm --yes install the latest TheRock nightly for this GPU into /tmp/rocm-e2e-UO6zqL/it's-here` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm --yes install the latest TheRock nightly for this GPU into /tmp/rocm-e2e-UkMgr3/freeform-therock` | n/a | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm --yes install the latest TheRock nightly for this GPU into /tmp/rocm-e2e-Wmrkoo/freeform-therock` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm --yes install the latest TheRock nightly for this GPU into /tmp/rocm-e2e-bFttP1/it's-here` | n/a | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm --yes install the latest TheRock nightly for this GPU into /tmp/rocm-e2e-fn402Z/it's-here` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ |
| `rocm --yes install the latest TheRock nightly for this GPU into /tmp/rocm-e2e-ivvJN0/freeform-therock` | n/a | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm --yes install the latest TheRock nightly for this GPU into /tmp/rocm-e2e-jutRk9/it's-here` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm --yes install the latest TheRock nightly for this GPU into /tmp/rocm-e2e-nHDmdW/freeform-therock` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm --yes install the latest TheRock nightly for this GPU into /tmp/rocm-e2e-nShXUK/freeform-therock` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` |
| `rocm --yes install the latest TheRock nightly for this GPU into /tmp/rocm-e2e-t8vNh9/freeform-therock` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm --yes install the latest TheRock nightly for this GPU into /tmp/rocm-e2e-tioEEQ/it's-here` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm --yes install the latest TheRock nightly for this GPU into /tmp/rocm-e2e-uF8233/freeform-therock` | n/a | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm --yes install the latest TheRock nightly for this GPU into /tmp/rocm-e2e-xU0TFi/it's-here` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` |
| `rocm --yes install the latest TheRock nightly for this GPU into /tmp/rocm-e2e-zUEOcb/freeform-therock` | n/a | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm --yes install the latest TheRock nightly for this GPU into C:\Users\ADMINI~1\AppData\Local\Temp\rocm-e2e-G4Zj69\freeform-therock` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` |
| `rocm --yes install the latest TheRock nightly for this GPU into C:\Users\ADMINI~1\AppData\Local\Temp\rocm-e2e-HTtoAk\it's-here` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` |
| `rocm --yes install the latest TheRock nightly for this GPU into C:\Users\ADMINI~1\AppData\Local\Temp\rocm-e2e-XRPW7X\freeform-therock` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` |
| `rocm --yes install the latest TheRock nightly for this GPU into C:\Users\ADMINI~1\AppData\Local\Temp\rocm-e2e-iHFDvP\it's-here` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` |
| `rocm --yes serve a model` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm -V` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm automations` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm automations disable therock-update` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm automations enable e2e-no-such-watcher --mode observe` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm automations enable gpu-thermal-protect --mode propose` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | ✅ |
| `rocm automations enable therock-update --mode observe` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm automations enable therock-update --mode propose` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm bench load --endpoint http://127.0.0.1:11435/v1 --model Qwen3-0.6B-GGUF --concurrency 1 --isl 8 --osl 4 --requests 2` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | ✅ | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:12000/v1 --model Qwen/Qwen3.5-0.8B --concurrency 1 --isl 8 --osl 4 --requests 2` | n/a | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:12020/v1 --model Qwen/Qwen3.5-0.8B --concurrency 1 --isl 8 --osl 4 --requests 2` | n/a | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:12040/v1 --model Qwen/Qwen3.5-0.8B --concurrency 1 --isl 8 --osl 4 --requests 2` | n/a | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:12060/v1 --model Qwen/Qwen3.5-0.8B --concurrency 1 --isl 8 --osl 4 --requests 2` | n/a | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:12080/v1 --model Qwen/Qwen3.5-0.8B --concurrency 1 --isl 8 --osl 4 --requests 2` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:12100/v1 --model Qwen3-0.6B-GGUF --concurrency 1 --isl 8 --osl 4 --requests 2` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:12120/v1 --model Qwen3-0.6B-GGUF --concurrency 1 --isl 8 --osl 4 --requests 2` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ |
| `rocm bench load --endpoint http://127.0.0.1:32921/v1 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:32935/v1 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:33261/v1 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2 --out /tmp/rocm-e2e-o9kb42/bench-results.csv` | n/a | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:33411 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:33585/v1 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2 --out /tmp/rocm-e2e-WLgptN/bench-results.csv` | n/a | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:33827 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:33845/v1 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2 --out /tmp/rocm-e2e-voB2Ub/bench-results.csv` | n/a | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:33909/v1 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2` | n/a | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:34007/v1 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2` | n/a | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:34065/v1 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2 --out /tmp/rocm-e2e-i5kKw3/bench-results.csv` | n/a | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:34187/v1 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2 --out /tmp/rocm-e2e-e6zsC1/bench-results.csv` | n/a | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:34297/v1 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2 --out /tmp/rocm-e2e-1qYMzB/bench-results.csv` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:34343/v1 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2 --out /mnt/scratch/actions-runner-01/_work/_temp/rocm-e2e-s1hSkB/bench-results.csv` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:34687/v1 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:34795/v1 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ |
| `rocm bench load --endpoint http://127.0.0.1:34987/v1 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2 --out /tmp/rocm-e2e-k7a80J/bench-results.csv` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:34997 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ |
| `rocm bench load --endpoint http://127.0.0.1:35147 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2` | n/a | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:35487 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2` | n/a | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:35811/v1 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2` | n/a | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:35845 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2` | n/a | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:36051 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:36099/v1 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:36263/v1 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:36649 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:36793/v1 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:36993/v1 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2 --out /tmp/rocm-e2e-uw7FKs/bench-results.csv` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ |
| `rocm bench load --endpoint http://127.0.0.1:37157/v1 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2` | n/a | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:37385/v1 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2 --out /tmp/rocm-e2e-wY84xX/bench-results.csv` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:37471/v1 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:37483/v1 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2` | n/a | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:37533/v1 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:38389/v1 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2 --out /mnt/scratch/actions-runner-01/_work/_temp/rocm-e2e-fp0TDH/bench-results.csv` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:38415/v1 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2 --out /tmp/rocm-e2e-7H9oW1/bench-results.csv` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:38419/v1 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:38489/v1 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2` | n/a | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:38699/v1 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2` | n/a | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:38729/v1 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ |
| `rocm bench load --endpoint http://127.0.0.1:38789 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2` | n/a | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:39175/v1 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2 --out /tmp/rocm-e2e-6O5fPL/bench-results.csv` | n/a | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:39221/v1 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2 --out /tmp/rocm-e2e-TxPXj6/bench-results.csv` | n/a | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:39391 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ |
| `rocm bench load --endpoint http://127.0.0.1:39415 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:39541 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:39695 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2` | n/a | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:39805/v1 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:39811/v1 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:39999/v1 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2 --out /tmp/rocm-e2e-YI5t2f/bench-results.csv` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ |
| `rocm bench load --endpoint http://127.0.0.1:40387/v1 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:40701/v1 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ |
| `rocm bench load --endpoint http://127.0.0.1:40821/v1 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2 --out /tmp/rocm-e2e-JKujLP/bench-results.csv` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:41099/v1 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:41233/v1 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2` | n/a | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:41331/v1 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2 --out /tmp/rocm-e2e-sHLeM2/bench-results.csv` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:41699/v1 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2 --out /tmp/rocm-e2e-Otg3oQ/bench-results.csv` | n/a | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:41875/v1 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:42049/v1 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2` | n/a | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:42385 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:42423/v1 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2` | n/a | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:42691/v1 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2 --out /tmp/rocm-e2e-HNOjDg/bench-results.csv` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ |
| `rocm bench load --endpoint http://127.0.0.1:42875 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:42905/v1 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2 --out /tmp/rocm-e2e-FcyoF0/bench-results.csv` | n/a | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:43067/v1 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2 --out /mnt/scratch/actions-runner-01/_work/_temp/rocm-e2e-9ecvWG/bench-results.csv` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:43195/v1 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ |
| `rocm bench load --endpoint http://127.0.0.1:43393/v1 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2` | n/a | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:43693/v1 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2 --out /tmp/rocm-e2e-Zb80FM/bench-results.csv` | n/a | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:43713/v1 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2 --out /mnt/scratch/actions-runner-01/_work/_temp/rocm-e2e-06UV1N/bench-results.csv` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:43797/v1 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:44003/v1 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2` | n/a | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:44041 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2` | n/a | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:44451/v1 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2 --out /tmp/rocm-e2e-6DlVpT/bench-results.csv` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:44513/v1 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2 --out /tmp/rocm-e2e-dz1ae2/bench-results.csv` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:44595/v1 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2 --out /tmp/rocm-e2e-9Iytky/bench-results.csv` | n/a | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:44635/v1 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2` | n/a | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:44945/v1 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2` | n/a | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:44993/v1 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2 --out /tmp/rocm-e2e-qp07Lk/bench-results.csv` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ |
| `rocm bench load --endpoint http://127.0.0.1:45133/v1 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2` | n/a | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:45153/v1 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2` | n/a | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:45161/v1 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2 --out /tmp/rocm-e2e-iteOQo/bench-results.csv` | n/a | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:45219/v1 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2 --out /tmp/rocm-e2e-l10lFe/bench-results.csv` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:45291 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2` | n/a | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:45445/v1 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2 --out /tmp/rocm-e2e-pnVF59/bench-results.csv` | n/a | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:45517/v1 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2 --out /tmp/rocm-e2e-UVElmJ/bench-results.csv` | n/a | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:45659/v1 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2 --out /tmp/rocm-e2e-KxMS7D/bench-results.csv` | n/a | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:45741/v1 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2 --out /tmp/rocm-e2e-GWCj03/bench-results.csv` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:45967 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2` | n/a | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:46139/v1 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2 --out /tmp/rocm-e2e-L6Fqfx/bench-results.csv` | n/a | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:46189/v1 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2 --out /tmp/rocm-e2e-dG75MY/bench-results.csv` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:46413/v1 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2 --out /tmp/rocm-e2e-5Ug5RY/bench-results.csv` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:46653/v1 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:58948/v1 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:58951 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:58954/v1 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:58957/v1 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2 --out C:\Users\ADMINI~1\AppData\Local\Temp\rocm-e2e-KldNqJ\bench-results.csv` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:58960/v1 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2 --out C:\Users\ADMINI~1\AppData\Local\Temp\rocm-e2e-ngVxmu\bench-results.csv` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:65025/v1 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:65028 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:65031/v1 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:65034/v1 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2 --out C:\Users\ADMINI~1\AppData\Local\Temp\rocm-e2e-h7p3Xr\bench-results.csv` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` |
| `rocm bench load --endpoint http://127.0.0.1:65037/v1 --model TestModel/E2E-1B --concurrency 1 --isl 8 --osl 4 --requests 2 --out C:\Users\ADMINI~1\AppData\Local\Temp\rocm-e2e-Cr6b1V\bench-results.csv` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` |
| `rocm bootstrap setup` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm chat` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | ✅ |
| `rocm chat --chat-mock` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | ✅ |
| `rocm chat --chat-mock --provider anthropic` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | ✅ |
| `rocm chat --model Nobody/Serves-This --provider local --prompt What is 17*23?` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm chat --model TestModel/E2E-1B --provider local --prompt What is 17*23?` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm chat --provider local --model Qwen3-4B-Instruct-2507-GGUF --prompt Hello` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm chat --provider local --model Qwen3-4B-Instruct-2507-GGUF --tools --prompt which models can I run on this machine?` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm chat --provider local --model TestModel/E2E-1B` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm chat --provider local --model TestModel/E2E-1B --prompt Hello` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm chat --provider local --model TestModel/E2E-1B --prompt What is 17*23?` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm chat --provider local --prompt What is 17*23?` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm chat --tools --model TestModel/E2E-1B --provider local --prompt What is 17*23?` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm chat --tools --provider local --prompt I would like some help figuring out what to do with my GPU` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm chat --tools --provider local --prompt Is ComfyUI running?` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm chat --tools --provider local --prompt What is 17*23?` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm comfyui install` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm comfyui install --dry-run` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm comfyui install --runtime-id e2e-comfyui-runtime` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm comfyui install --runtime-id e2e-comfyui-runtime --reinstall` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm comfyui install --runtime-id e2e-comfyui-runtime --reinstall --dry-run` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm comfyui install --runtime-id e2e-setup-created-runtime` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm comfyui logs` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm comfyui logs --lines 80` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | `n/a` | ✅ | ✅ |
| `rocm comfyui start --host 127.0.0.1 --port 33373 --no-open-browser` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ |
| `rocm comfyui start --host 127.0.0.1 --port 33417 --no-open-browser` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ |
| `rocm comfyui start --host 127.0.0.1 --port 33945 --no-open-browser` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm comfyui start --host 127.0.0.1 --port 34461 --no-open-browser` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm comfyui start --host 127.0.0.1 --port 35857 --no-open-browser` | n/a | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm comfyui start --host 127.0.0.1 --port 35879 --no-open-browser` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm comfyui start --host 127.0.0.1 --port 35895 --no-open-browser` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm comfyui start --host 127.0.0.1 --port 37559 --no-open-browser` | n/a | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm comfyui start --host 127.0.0.1 --port 37673 --no-open-browser` | n/a | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm comfyui start --host 127.0.0.1 --port 38815 --no-open-browser` | n/a | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm comfyui start --host 127.0.0.1 --port 42533 --no-open-browser` | n/a | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm comfyui start --host 127.0.0.1 --port 44529 --no-open-browser` | n/a | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm comfyui start --host 127.0.0.1 --port 44739 --no-open-browser` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm comfyui start --host 127.0.0.1 --port 44835 --no-open-browser` | n/a | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm comfyui start --host 127.0.0.1 --port 46327 --no-open-browser` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm comfyui start --host 127.0.0.1 --port 46669 --no-open-browser` | n/a | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm comfyui start --host 127.0.0.1 --port 59336 --no-open-browser` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` |
| `rocm comfyui start --host 127.0.0.1 --port 65368 --no-open-browser` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` |
| `rocm comfyui start --no-open-browser --port 1` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm comfyui start --no-open-browser --port 33399` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm comfyui start --no-open-browser --port 34103` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` |
| `rocm comfyui start --no-open-browser --port 34977` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm comfyui start --no-open-browser --port 36843` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm comfyui start --no-open-browser --port 36917` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` |
| `rocm comfyui start --no-open-browser --port 37821` | n/a | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm comfyui start --no-open-browser --port 39593` | n/a | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm comfyui start --no-open-browser --port 41557` | n/a | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm comfyui start --no-open-browser --port 42971` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ |
| `rocm comfyui start --no-open-browser --port 43175` | n/a | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm comfyui start --no-open-browser --port 43329` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm comfyui start --no-open-browser --port 43615` | n/a | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm comfyui start --no-open-browser --port 43855` | n/a | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm comfyui start --no-open-browser --port 43919` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm comfyui start --no-open-browser --port 44771` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm comfyui start --no-open-browser --port 45231` | n/a | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm comfyui start --no-open-browser --port 45813` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ |
| `rocm comfyui start --no-open-browser --port 46235` | n/a | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm comfyui start --no-open-browser --port 59361` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` |
| `rocm comfyui start --no-open-browser --port 65395` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` |
| `rocm comfyui status` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm comfyui stop` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm config clear-default-engine` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm config clear-default-runtime` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm config clear-planner-provider` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm config disable-provider openai` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm config enable-provider local` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm config enable-provider openai` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm config set-default-engine lemonade` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm config set-default-engine vllm` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm config set-default-runtime THEROCK-RELEASE:GFX942` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm config set-default-runtime therock-release:gfx942` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm config set-engine lemonade --clear` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm config set-engine lemonade --env-id env-a` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm config set-engine vllm` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm config set-engine vllm --runtime-id runtime-a` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm config set-engine vllm --runtime-id runtime-b` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm config set-engine vllm --runtime-id therock-release:gfx942` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm config set-permissions ask` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm config set-permissions full-access` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm config set-planner-provider anthropic` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm config set-planner-provider local` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm config set-provider-key openai` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | ✅ |
| `rocm config set-telemetry local` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm config set-telemetry off` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm daemon --status` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm dash` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | ✅ |
| `rocm dash --demo` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | ✅ |
| `rocm dash --replay /mnt/scratch/actions-runner-01/_work/_temp/rocm-cli-e2e-no-such-recording-eai-8366-1160694.ndjson` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm dash --replay /mnt/scratch/actions-runner-01/_work/_temp/rocm-cli-e2e-no-such-recording-eai-8366-2658592.ndjson` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm dash --replay /mnt/scratch/actions-runner-01/_work/_temp/rocm-e2e-3F1Ui3/idle-16-core-recording.ndjson` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm dash --replay /mnt/scratch/actions-runner-01/_work/_temp/rocm-e2e-5KP3Nf/service-states-recording.ndjson` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm dash --replay /mnt/scratch/actions-runner-01/_work/_temp/rocm-e2e-Gv3Qil/idle-host-recording.ndjson` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm dash --replay /mnt/scratch/actions-runner-01/_work/_temp/rocm-e2e-T65hDP/warning-recording.ndjson` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm dash --replay /mnt/scratch/actions-runner-01/_work/_temp/rocm-e2e-Y3oo8P/idle-host-recording.ndjson` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm dash --replay /mnt/scratch/actions-runner-01/_work/_temp/rocm-e2e-juTQso/warning-recording.ndjson` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm dash --replay /mnt/scratch/actions-runner-01/_work/_temp/rocm-e2e-pl99Z0/idle-16-core-recording.ndjson` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm dash --replay /mnt/scratch/actions-runner-01/_work/_temp/rocm-e2e-zsS6uN/service-states-recording.ndjson` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm dash --replay /tmp/rocm-cli-e2e-no-such-recording-eai-8366-131401.ndjson` | n/a | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm dash --replay /tmp/rocm-cli-e2e-no-such-recording-eai-8366-157735.ndjson` | n/a | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm dash --replay /tmp/rocm-cli-e2e-no-such-recording-eai-8366-157782.ndjson` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm dash --replay /tmp/rocm-cli-e2e-no-such-recording-eai-8366-158161.ndjson` | n/a | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm dash --replay /tmp/rocm-cli-e2e-no-such-recording-eai-8366-25660.ndjson` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ |
| `rocm dash --replay /tmp/rocm-cli-e2e-no-such-recording-eai-8366-25830.ndjson` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm dash --replay /tmp/rocm-cli-e2e-no-such-recording-eai-8366-26023.ndjson` | n/a | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm dash --replay /tmp/rocm-cli-e2e-no-such-recording-eai-8366-28028.ndjson` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` |
| `rocm dash --replay /tmp/rocm-cli-e2e-no-such-recording-eai-8366-28109.ndjson` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` |
| `rocm dash --replay /tmp/rocm-cli-e2e-no-such-recording-eai-8366-28195.ndjson` | n/a | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm dash --replay /tmp/rocm-cli-e2e-no-such-recording-eai-8366-28575.ndjson` | n/a | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm dash --replay /tmp/rocm-cli-e2e-no-such-recording-eai-8366-28593.ndjson` | n/a | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm dash --replay /tmp/rocm-cli-e2e-no-such-recording-eai-8366-28598.ndjson` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm dash --replay /tmp/rocm-cli-e2e-no-such-recording-eai-8366-59942.ndjson` | n/a | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm dash --replay /tmp/rocm-cli-e2e-no-such-recording-eai-8366-65826.ndjson` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ |
| `rocm dash --replay /tmp/rocm-cli-e2e-no-such-recording-eai-8366-82783.ndjson` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm dash --replay /tmp/rocm-e2e-0jvamj/service-states-recording.ndjson` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm dash --replay /tmp/rocm-e2e-1Q9MC8/idle-host-recording.ndjson` | n/a | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm dash --replay /tmp/rocm-e2e-28c3Xt/idle-16-core-recording.ndjson` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm dash --replay /tmp/rocm-e2e-2adlVK/idle-host-recording.ndjson` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ |
| `rocm dash --replay /tmp/rocm-e2e-73QsMo/service-states-recording.ndjson` | n/a | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm dash --replay /tmp/rocm-e2e-8MrT8D/idle-host-recording.ndjson` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm dash --replay /tmp/rocm-e2e-9BsgUe/idle-host-recording.ndjson` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` |
| `rocm dash --replay /tmp/rocm-e2e-9gFsoN/idle-16-core-recording.ndjson` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm dash --replay /tmp/rocm-e2e-A68TOb/service-states-recording.ndjson` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm dash --replay /tmp/rocm-e2e-ApQtzF/warning-recording.ndjson` | n/a | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm dash --replay /tmp/rocm-e2e-BSXE7i/idle-16-core-recording.ndjson` | n/a | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm dash --replay /tmp/rocm-e2e-CI7HLP/service-states-recording.ndjson` | n/a | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm dash --replay /tmp/rocm-e2e-DAxUjl/idle-16-core-recording.ndjson` | n/a | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm dash --replay /tmp/rocm-e2e-EC7zZP/service-states-recording.ndjson` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ |
| `rocm dash --replay /tmp/rocm-e2e-F65p3o/warning-recording.ndjson` | n/a | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm dash --replay /tmp/rocm-e2e-FGsckU/warning-recording.ndjson` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm dash --replay /tmp/rocm-e2e-G6o7Rp/idle-16-core-recording.ndjson` | n/a | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm dash --replay /tmp/rocm-e2e-G7dD75/warning-recording.ndjson` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ |
| `rocm dash --replay /tmp/rocm-e2e-H0JkFJ/service-states-recording.ndjson` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` |
| `rocm dash --replay /tmp/rocm-e2e-HISVMO/service-states-recording.ndjson` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm dash --replay /tmp/rocm-e2e-HgSfR1/warning-recording.ndjson` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` |
| `rocm dash --replay /tmp/rocm-e2e-I2UIqT/service-states-recording.ndjson` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm dash --replay /tmp/rocm-e2e-KECir1/idle-16-core-recording.ndjson` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ |
| `rocm dash --replay /tmp/rocm-e2e-KPXpgR/idle-16-core-recording.ndjson` | n/a | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm dash --replay /tmp/rocm-e2e-KkFLiE/warning-recording.ndjson` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` |
| `rocm dash --replay /tmp/rocm-e2e-LHHpTa/service-states-recording.ndjson` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` |
| `rocm dash --replay /tmp/rocm-e2e-MyLVXS/warning-recording.ndjson` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm dash --replay /tmp/rocm-e2e-NwfuWp/warning-recording.ndjson` | n/a | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm dash --replay /tmp/rocm-e2e-OTIW7A/idle-host-recording.ndjson` | n/a | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm dash --replay /tmp/rocm-e2e-RhL8EF/idle-16-core-recording.ndjson` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm dash --replay /tmp/rocm-e2e-Rr8LIN/idle-16-core-recording.ndjson` | n/a | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm dash --replay /tmp/rocm-e2e-S3z418/service-states-recording.ndjson` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ |
| `rocm dash --replay /tmp/rocm-e2e-Sg4sPv/idle-16-core-recording.ndjson` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` |
| `rocm dash --replay /tmp/rocm-e2e-UXt54j/idle-host-recording.ndjson` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` |
| `rocm dash --replay /tmp/rocm-e2e-Ujz6PF/idle-host-recording.ndjson` | n/a | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm dash --replay /tmp/rocm-e2e-VZVEdN/idle-host-recording.ndjson` | n/a | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm dash --replay /tmp/rocm-e2e-VgN6rd/service-states-recording.ndjson` | n/a | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm dash --replay /tmp/rocm-e2e-YvNcIV/warning-recording.ndjson` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm dash --replay /tmp/rocm-e2e-ZSHfoT/service-states-recording.ndjson` | n/a | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm dash --replay /tmp/rocm-e2e-azZFmz/idle-host-recording.ndjson` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm dash --replay /tmp/rocm-e2e-bkHR8W/idle-16-core-recording.ndjson` | n/a | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm dash --replay /tmp/rocm-e2e-bnofjh/idle-host-recording.ndjson` | n/a | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm dash --replay /tmp/rocm-e2e-dGEmRz/warning-recording.ndjson` | n/a | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm dash --replay /tmp/rocm-e2e-dq6gQr/idle-16-core-recording.ndjson` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ |
| `rocm dash --replay /tmp/rocm-e2e-f4LFL5/idle-16-core-recording.ndjson` | n/a | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm dash --replay /tmp/rocm-e2e-gT6U71/idle-host-recording.ndjson` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm dash --replay /tmp/rocm-e2e-gnuq0I/idle-host-recording.ndjson` | n/a | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm dash --replay /tmp/rocm-e2e-hIag3S/idle-host-recording.ndjson` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm dash --replay /tmp/rocm-e2e-iUWozc/idle-host-recording.ndjson` | n/a | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm dash --replay /tmp/rocm-e2e-im8rdR/warning-recording.ndjson` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ |
| `rocm dash --replay /tmp/rocm-e2e-kuFHA1/service-states-recording.ndjson` | n/a | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm dash --replay /tmp/rocm-e2e-lFsD6y/service-states-recording.ndjson` | n/a | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm dash --replay /tmp/rocm-e2e-lUzzsd/service-states-recording.ndjson` | n/a | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm dash --replay /tmp/rocm-e2e-lXqFDz/warning-recording.ndjson` | n/a | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm dash --replay /tmp/rocm-e2e-m3YkUx/warning-recording.ndjson` | n/a | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm dash --replay /tmp/rocm-e2e-p5yEVP/idle-host-recording.ndjson` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ |
| `rocm dash --replay /tmp/rocm-e2e-r8rVXg/warning-recording.ndjson` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm dash --replay /tmp/rocm-e2e-t9GQkB/idle-16-core-recording.ndjson` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm dash --replay /tmp/rocm-e2e-tZ6j0G/idle-host-recording.ndjson` | n/a | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm dash --replay /tmp/rocm-e2e-trhPEb/warning-recording.ndjson` | n/a | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm dash --replay /tmp/rocm-e2e-wVadLE/idle-16-core-recording.ndjson` | n/a | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm dash --replay /tmp/rocm-e2e-xGd1Ka/service-states-recording.ndjson` | n/a | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm dash --replay /tmp/rocm-e2e-zLb5l7/warning-recording.ndjson` | n/a | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm dash --replay /tmp/rocm-e2e-znKNzp/idle-16-core-recording.ndjson` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` |
| `rocm diagnose` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | ✅ |
| `rocm diagnose --context-size 8192` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm diagnose --distro rocm-cli-e2e-no-such-distro` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm diagnose --help` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm diagnose --json` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm diagnose --json --top 1` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | ✅ |
| `rocm diagnose --json --top 20` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | ✅ |
| `rocm diagnose --json --top 20 --symptom=RuntimeError: No HIP GPUs are available` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | ✅ |
| `rocm diagnose --json --top 20 --symptom=ValueError: Inconsistent GPU visibility env vars: HIP_VISIBLE_DEVICES='0' vs CUDA_VISIBLE_DEVICES='1'.` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | ✅ |
| `rocm diagnose --kv-cache-type q8_0` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm diagnose --model /mnt/scratch/actions-runner-01/_work/_temp/rocm-e2e-ByIm6B/tiny-e2e-model.gguf --context-size 2048 --kv-cache-type q8_0 --json` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --model /mnt/scratch/actions-runner-01/_work/_temp/rocm-e2e-E54viT/tiny-e2e-model.gguf --context-size 2048 --kv-cache-type q8_0` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --model /mnt/scratch/actions-runner-01/_work/_temp/rocm-e2e-HDSrzj/tiny-e2e-model.gguf --context-size 2048 --kv-cache-type q8_0` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --model /mnt/scratch/actions-runner-01/_work/_temp/rocm-e2e-JrFHVo/tiny-e2e-model.gguf --context-size 2048 --kv-cache-type q8_0 --json` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --model /mnt/scratch/actions-runner-01/_work/_temp/rocm-e2e-W9LaVO/tiny-e2e-model.gguf --context-size 2048 --kv-cache-type q8_0 --json` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --model /mnt/scratch/actions-runner-01/_work/_temp/rocm-e2e-Y1FExS/tiny-e2e-model.gguf --context-size 2048 --kv-cache-type q8_0` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --model /mnt/scratch/actions-runner-01/_work/_temp/rocm-e2e-j3eJ2N/no-such-model.gguf --json` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --model /mnt/scratch/actions-runner-01/_work/_temp/rocm-e2e-sTWx6b/tiny-e2e-model.gguf --context-size 2048 --kv-cache-type q8_0 --json` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --model /mnt/scratch/actions-runner-01/_work/_temp/rocm-e2e-wkoiAR/tiny-e2e-model.gguf --context-size 2048 --kv-cache-type q8_0` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --model /mnt/scratch/actions-runner-01/_work/_temp/rocm-e2e-xoMqDD/no-such-model.gguf --json` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --model /tmp/rocm-e2e-0lNELu/no-such-model.gguf --json` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ |
| `rocm diagnose --model /tmp/rocm-e2e-13Nlte/tiny-e2e-model.gguf --context-size 2048 --kv-cache-type q8_0` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ |
| `rocm diagnose --model /tmp/rocm-e2e-1geJtF/no-such-model.gguf --json` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ |
| `rocm diagnose --model /tmp/rocm-e2e-1tv2QQ/tiny-e2e-model.gguf --context-size 2048 --kv-cache-type q8_0` | n/a | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --model /tmp/rocm-e2e-3HgwUs/no-such-model.gguf --json` | n/a | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --model /tmp/rocm-e2e-3oqFwC/tiny-e2e-model.gguf --context-size 2048 --kv-cache-type q8_0 --json` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --model /tmp/rocm-e2e-4Cdnq5/tiny-e2e-model.gguf --context-size 2048 --kv-cache-type q8_0` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --model /tmp/rocm-e2e-4PZwk4/tiny-e2e-model.gguf --context-size 2048 --kv-cache-type q8_0 --json` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --model /tmp/rocm-e2e-6a1NMo/tiny-e2e-model.gguf --context-size 2048 --kv-cache-type q8_0` | n/a | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --model /tmp/rocm-e2e-6f0ria/tiny-e2e-model.gguf --context-size 2048 --kv-cache-type q8_0 --json` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ |
| `rocm diagnose --model /tmp/rocm-e2e-7A06g1/no-such-model.gguf --json` | n/a | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --model /tmp/rocm-e2e-8EB6HW/tiny-e2e-model.gguf --context-size 2048 --kv-cache-type q8_0 --json` | n/a | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --model /tmp/rocm-e2e-8Esh7H/tiny-e2e-model.gguf --context-size 2048 --kv-cache-type q8_0 --json` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ |
| `rocm diagnose --model /tmp/rocm-e2e-AkzCAP/no-such-model.gguf --json` | n/a | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --model /tmp/rocm-e2e-Ax4oUU/tiny-e2e-model.gguf --context-size 2048 --kv-cache-type q8_0 --json` | n/a | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --model /tmp/rocm-e2e-C8twuw/tiny-e2e-model.gguf --context-size 2048 --kv-cache-type q8_0 --json` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --model /tmp/rocm-e2e-DRb4ou/tiny-e2e-model.gguf --context-size 2048 --kv-cache-type q8_0 --json` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` |
| `rocm diagnose --model /tmp/rocm-e2e-DsCUSz/tiny-e2e-model.gguf --context-size 2048 --kv-cache-type q8_0` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --model /tmp/rocm-e2e-EmUjvj/tiny-e2e-model.gguf --context-size 2048 --kv-cache-type q8_0 --json` | n/a | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --model /tmp/rocm-e2e-Eu9UQu/tiny-e2e-model.gguf --context-size 2048 --kv-cache-type q8_0` | n/a | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --model /tmp/rocm-e2e-GB6X4S/tiny-e2e-model.gguf --context-size 2048 --kv-cache-type q8_0` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --model /tmp/rocm-e2e-GPQHL4/tiny-e2e-model.gguf --context-size 2048 --kv-cache-type q8_0` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` |
| `rocm diagnose --model /tmp/rocm-e2e-Hk5uhs/tiny-e2e-model.gguf --context-size 2048 --kv-cache-type q8_0` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ |
| `rocm diagnose --model /tmp/rocm-e2e-Ir3D4x/tiny-e2e-model.gguf --context-size 2048 --kv-cache-type q8_0` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --model /tmp/rocm-e2e-Iy3chA/tiny-e2e-model.gguf --context-size 2048 --kv-cache-type q8_0 --json` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --model /tmp/rocm-e2e-J8bQQT/tiny-e2e-model.gguf --context-size 2048 --kv-cache-type q8_0 --json` | n/a | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --model /tmp/rocm-e2e-JwNMvY/tiny-e2e-model.gguf --context-size 2048 --kv-cache-type q8_0` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --model /tmp/rocm-e2e-KDlIXd/tiny-e2e-model.gguf --context-size 2048 --kv-cache-type q8_0 --json` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --model /tmp/rocm-e2e-Mp8GNv/tiny-e2e-model.gguf --context-size 2048 --kv-cache-type q8_0 --json` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ |
| `rocm diagnose --model /tmp/rocm-e2e-N2U489/tiny-e2e-model.gguf --context-size 2048 --kv-cache-type q8_0 --json` | n/a | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --model /tmp/rocm-e2e-Ov8dNJ/no-such-model.gguf --json` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --model /tmp/rocm-e2e-PQvUKj/no-such-model.gguf --json` | n/a | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --model /tmp/rocm-e2e-PVltCl/tiny-e2e-model.gguf --context-size 2048 --kv-cache-type q8_0 --json` | n/a | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --model /tmp/rocm-e2e-PZKtWW/tiny-e2e-model.gguf --context-size 2048 --kv-cache-type q8_0` | n/a | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --model /tmp/rocm-e2e-T1RdUZ/tiny-e2e-model.gguf --context-size 2048 --kv-cache-type q8_0 --json` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --model /tmp/rocm-e2e-T1zofL/tiny-e2e-model.gguf --context-size 2048 --kv-cache-type q8_0` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --model /tmp/rocm-e2e-T4v8oN/tiny-e2e-model.gguf --context-size 2048 --kv-cache-type q8_0 --json` | n/a | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --model /tmp/rocm-e2e-TCPf9V/tiny-e2e-model.gguf --context-size 2048 --kv-cache-type q8_0` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --model /tmp/rocm-e2e-VGQnZu/tiny-e2e-model.gguf --context-size 2048 --kv-cache-type q8_0` | n/a | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --model /tmp/rocm-e2e-VHa1OM/no-such-model.gguf --json` | n/a | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --model /tmp/rocm-e2e-VW0v2s/no-such-model.gguf --json` | n/a | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --model /tmp/rocm-e2e-WMBYR9/no-such-model.gguf --json` | n/a | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --model /tmp/rocm-e2e-WoRCOL/tiny-e2e-model.gguf --context-size 2048 --kv-cache-type q8_0` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ |
| `rocm diagnose --model /tmp/rocm-e2e-XrWsoc/no-such-model.gguf --json` | n/a | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --model /tmp/rocm-e2e-YHe3LO/tiny-e2e-model.gguf --context-size 2048 --kv-cache-type q8_0` | n/a | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --model /tmp/rocm-e2e-Yeb8yA/tiny-e2e-model.gguf --context-size 2048 --kv-cache-type q8_0 --json` | n/a | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --model /tmp/rocm-e2e-aQoJJz/tiny-e2e-model.gguf --context-size 2048 --kv-cache-type q8_0 --json` | n/a | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --model /tmp/rocm-e2e-aRYfcC/no-such-model.gguf --json` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --model /tmp/rocm-e2e-bY6rok/tiny-e2e-model.gguf --context-size 2048 --kv-cache-type q8_0 --json` | n/a | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --model /tmp/rocm-e2e-edBQZK/tiny-e2e-model.gguf --context-size 2048 --kv-cache-type q8_0 --json` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --model /tmp/rocm-e2e-edMu66/tiny-e2e-model.gguf --context-size 2048 --kv-cache-type q8_0` | n/a | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --model /tmp/rocm-e2e-f2gCMB/tiny-e2e-model.gguf --context-size 2048 --kv-cache-type q8_0 --json` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` |
| `rocm diagnose --model /tmp/rocm-e2e-fBcdqE/tiny-e2e-model.gguf --context-size 2048 --kv-cache-type q8_0` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --model /tmp/rocm-e2e-fJaUAE/tiny-e2e-model.gguf --context-size 2048 --kv-cache-type q8_0` | n/a | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --model /tmp/rocm-e2e-gIq90A/tiny-e2e-model.gguf --context-size 2048 --kv-cache-type q8_0` | n/a | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --model /tmp/rocm-e2e-gg7ZmO/tiny-e2e-model.gguf --context-size 2048 --kv-cache-type q8_0` | n/a | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --model /tmp/rocm-e2e-giGs7w/tiny-e2e-model.gguf --context-size 2048 --kv-cache-type q8_0` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` |
| `rocm diagnose --model /tmp/rocm-e2e-i3iPQk/tiny-e2e-model.gguf --context-size 2048 --kv-cache-type q8_0 --json` | n/a | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --model /tmp/rocm-e2e-jBQ7jy/tiny-e2e-model.gguf --context-size 2048 --kv-cache-type q8_0` | n/a | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --model /tmp/rocm-e2e-jgvAZq/tiny-e2e-model.gguf --context-size 2048 --kv-cache-type q8_0 --json` | n/a | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --model /tmp/rocm-e2e-k1Hx6X/tiny-e2e-model.gguf --context-size 2048 --kv-cache-type q8_0` | n/a | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --model /tmp/rocm-e2e-ksRsQl/tiny-e2e-model.gguf --context-size 2048 --kv-cache-type q8_0 --json` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ |
| `rocm diagnose --model /tmp/rocm-e2e-lzhf1H/no-such-model.gguf --json` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` |
| `rocm diagnose --model /tmp/rocm-e2e-nTFo2t/tiny-e2e-model.gguf --context-size 2048 --kv-cache-type q8_0 --json` | n/a | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --model /tmp/rocm-e2e-nhObTA/tiny-e2e-model.gguf --context-size 2048 --kv-cache-type q8_0 --json` | n/a | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --model /tmp/rocm-e2e-pXDXi7/tiny-e2e-model.gguf --context-size 2048 --kv-cache-type q8_0` | n/a | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --model /tmp/rocm-e2e-sypGtl/tiny-e2e-model.gguf --context-size 2048 --kv-cache-type q8_0` | n/a | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --model /tmp/rocm-e2e-t9mRWy/tiny-e2e-model.gguf --context-size 2048 --kv-cache-type q8_0` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --model /tmp/rocm-e2e-uOEusF/no-such-model.gguf --json` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --model /tmp/rocm-e2e-ueHDRC/tiny-e2e-model.gguf --context-size 2048 --kv-cache-type q8_0 --json` | n/a | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --model /tmp/rocm-e2e-vdWuHV/no-such-model.gguf --json` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --model /tmp/rocm-e2e-vlftaX/tiny-e2e-model.gguf --context-size 2048 --kv-cache-type q8_0 --json` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --model /tmp/rocm-e2e-wdeaQa/tiny-e2e-model.gguf --context-size 2048 --kv-cache-type q8_0` | n/a | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --model /tmp/rocm-e2e-wrHxjz/tiny-e2e-model.gguf --context-size 2048 --kv-cache-type q8_0 --json` | n/a | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --model /tmp/rocm-e2e-xktqiB/tiny-e2e-model.gguf --context-size 2048 --kv-cache-type q8_0` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --model /tmp/rocm-e2e-yJutmb/tiny-e2e-model.gguf --context-size 2048 --kv-cache-type q8_0` | n/a | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --model /tmp/rocm-e2e-yKf98q/no-such-model.gguf --json` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --model /tmp/rocm-e2e-yPakft/tiny-e2e-model.gguf --context-size 2048 --kv-cache-type q8_0 --json` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --model /tmp/rocm-e2e-yj1Jvo/tiny-e2e-model.gguf --context-size 2048 --kv-cache-type q8_0 --json` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --model /tmp/rocm-e2e-zT5Gbz/tiny-e2e-model.gguf --context-size 2048 --kv-cache-type q8_0` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ |
| `rocm diagnose --model C:\Users\ADMINI~1\AppData\Local\Temp\rocm-e2e-B8meRB\tiny-e2e-model.gguf --context-size 2048 --kv-cache-type q8_0 --json` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` |
| `rocm diagnose --model C:\Users\ADMINI~1\AppData\Local\Temp\rocm-e2e-CLaSX0\no-such-model.gguf --json` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` |
| `rocm diagnose --model C:\Users\ADMINI~1\AppData\Local\Temp\rocm-e2e-KCUmAV\tiny-e2e-model.gguf --context-size 2048 --kv-cache-type q8_0` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` |
| `rocm diagnose --model C:\Users\ADMINI~1\AppData\Local\Temp\rocm-e2e-fyvHzV\tiny-e2e-model.gguf --context-size 2048 --kv-cache-type q8_0 --json` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` |
| `rocm diagnose --model C:\Users\ADMINI~1\AppData\Local\Temp\rocm-e2e-iPfoat\tiny-e2e-model.gguf --context-size 2048 --kv-cache-type q8_0` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` |
| `rocm diagnose --model C:\Users\ADMINI~1\AppData\Local\Temp\rocm-e2e-tThK2s\no-such-model.gguf --json` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` |
| `rocm diagnose --model e2e-fixtures/cpu-only-probe --json` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | ✅ |
| `rocm diagnose --model e2e-fixtures/not-a-curated-model` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | ✅ |
| `rocm diagnose --model e2e-fixtures/not-a-curated-model --context-size 8192 --json` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm diagnose --model e2e-fixtures/not-a-curated-model --json` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm diagnose --model e2e-fixtures/ram-degraded --json` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm diagnose --model e2e-owner/e2e-repo:Q4_K_M --json` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm diagnose --model e2e-owner/e2e-repo:Q8_0` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm diagnose --model e2e-owner/e2e-repo:mmproj-e2e-model-f16.gguf` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm diagnose --model glm5` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | `n/a` | ✅ | ✅ |
| `rocm diagnose --model glm5 --json` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm diagnose --model qwen-smoke --context-size 8192 --json` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm diagnose --model qwen-smoke --distro` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm diagnose --model qwen-smoke --json` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm diagnose --python /mnt/scratch/actions-runner-01/_work/_temp/rocm-e2e-24WUCE/my project/.venv --top 30` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --python /mnt/scratch/actions-runner-01/_work/_temp/rocm-e2e-9zbenD/my project/.venv` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --python /mnt/scratch/actions-runner-01/_work/_temp/rocm-e2e-CQafOs/my projét/.venv --top 30` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --python /mnt/scratch/actions-runner-01/_work/_temp/rocm-e2e-GNfCtK/my project/.venv --top 30` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --python /mnt/scratch/actions-runner-01/_work/_temp/rocm-e2e-IeT7YH/my project/.venv --top 30` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --python /mnt/scratch/actions-runner-01/_work/_temp/rocm-e2e-M8KPfO/my project/.venv --top 30` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --python /mnt/scratch/actions-runner-01/_work/_temp/rocm-e2e-OLHjeR/my project/.venv --distro` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --python /mnt/scratch/actions-runner-01/_work/_temp/rocm-e2e-OmzLOU/my project/.venv` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --python /mnt/scratch/actions-runner-01/_work/_temp/rocm-e2e-POfp2n/my project/.venv --report` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --python /mnt/scratch/actions-runner-01/_work/_temp/rocm-e2e-UldaWi/my projét/.venv --top 30` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --python /mnt/scratch/actions-runner-01/_work/_temp/rocm-e2e-Zeww1y/my project/.venv --top 30` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --python /mnt/scratch/actions-runner-01/_work/_temp/rocm-e2e-bWsPg0/my project/.venv --top 30` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --python /mnt/scratch/actions-runner-01/_work/_temp/rocm-e2e-frOPZD/my project/.venv --top 30` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --python /mnt/scratch/actions-runner-01/_work/_temp/rocm-e2e-jVUsy6/my project/.venv --top 30` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --python /mnt/scratch/actions-runner-01/_work/_temp/rocm-e2e-rlROTV/my project/.venv --report` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --python /mnt/scratch/actions-runner-01/_work/_temp/rocm-e2e-xPoicz/my project/.venv --top 30` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --python /mnt/scratch/actions-runner-01/_work/_temp/rocm-e2e-yLzH12/my project/.venv --distro` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --python /mnt/scratch/actions-runner-01/_work/_temp/rocm-e2e-zDsShp/my project/.venv --top 30` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --python /tmp/rocm-e2e-0dOGMU/my project/.venv` | n/a | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --python /tmp/rocm-e2e-0dhcG7/my project/.venv --top 30` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --python /tmp/rocm-e2e-2QiNc6/my project/.venv --distro` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ |
| `rocm diagnose --python /tmp/rocm-e2e-2SIDAD/my project/.venv --top 30` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --python /tmp/rocm-e2e-2cSPFr/my project/.venv --top 30` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --python /tmp/rocm-e2e-4LqDI7/my project/.venv --top 30` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` |
| `rocm diagnose --python /tmp/rocm-e2e-4lfuAy/my project/.venv --top 30` | n/a | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --python /tmp/rocm-e2e-4wyBkh/my project/.venv --report` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --python /tmp/rocm-e2e-57JJpu/my project/.venv --top 30` | n/a | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --python /tmp/rocm-e2e-5JsICC/my project/.venv --report` | n/a | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --python /tmp/rocm-e2e-5OxDKQ/my project/.venv --distro` | n/a | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --python /tmp/rocm-e2e-5f57Er/my project/.venv --top 30` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --python /tmp/rocm-e2e-6altCT/my project/.venv --top 30` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ |
| `rocm diagnose --python /tmp/rocm-e2e-6m6AQf/my project/.venv --top 30` | n/a | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --python /tmp/rocm-e2e-7nRraz/my project/.venv --distro` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ |
| `rocm diagnose --python /tmp/rocm-e2e-8n4mxC/my projét/.venv --top 30` | n/a | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --python /tmp/rocm-e2e-8rPELS/my project/.venv --top 30` | n/a | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --python /tmp/rocm-e2e-ABiZyW/my project/.venv --distro` | n/a | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --python /tmp/rocm-e2e-AfNr8Y/my project/.venv --report` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` |
| `rocm diagnose --python /tmp/rocm-e2e-Au8klE/my project/.venv --top 30` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --python /tmp/rocm-e2e-BmueTt/my project/.venv --top 30` | n/a | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --python /tmp/rocm-e2e-ChNucu/my project/.venv --report` | n/a | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --python /tmp/rocm-e2e-CmdXaW/my project/.venv --distro` | n/a | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --python /tmp/rocm-e2e-D575rY/my project/.venv --top 30` | n/a | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --python /tmp/rocm-e2e-DAZM8o/my project/.venv --top 30` | n/a | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --python /tmp/rocm-e2e-DF0aYZ/my project/.venv --top 30` | n/a | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --python /tmp/rocm-e2e-DayKaD/my project/.venv --report` | n/a | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --python /tmp/rocm-e2e-Dqz6D3/my project/.venv --top 30` | n/a | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --python /tmp/rocm-e2e-EGUWHg/my project/.venv` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --python /tmp/rocm-e2e-EQfVeg/my project/.venv --distro` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --python /tmp/rocm-e2e-EQwlhO/my project/.venv --top 30` | n/a | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --python /tmp/rocm-e2e-EmZtEC/my project/.venv --distro` | n/a | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --python /tmp/rocm-e2e-F9SYKg/my project/.venv --top 30` | n/a | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --python /tmp/rocm-e2e-FmZ4P8/my project/.venv` | n/a | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --python /tmp/rocm-e2e-GhlgX6/my projét/.venv --top 30` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --python /tmp/rocm-e2e-GpjHDF/my project/.venv --distro` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --python /tmp/rocm-e2e-H3SapJ/my project/.venv` | n/a | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --python /tmp/rocm-e2e-H5wRDW/my project/.venv` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --python /tmp/rocm-e2e-HrcYHf/my projét/.venv --top 30` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --python /tmp/rocm-e2e-IX1jAO/my project/.venv --top 30` | n/a | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --python /tmp/rocm-e2e-Ib2DCG/my project/.venv --top 30` | n/a | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --python /tmp/rocm-e2e-IhzD4U/my project/.venv --top 30` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ |
| `rocm diagnose --python /tmp/rocm-e2e-JMDOwW/my project/.venv --top 30` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --python /tmp/rocm-e2e-JWoNA1/my project/.venv --distro` | n/a | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --python /tmp/rocm-e2e-KF0iHS/my project/.venv --top 30` | n/a | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --python /tmp/rocm-e2e-KphMUm/my projét/.venv --top 30` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --python /tmp/rocm-e2e-Krl99e/my project/.venv --top 30` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --python /tmp/rocm-e2e-KtnQVG/my project/.venv --top 30` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` |
| `rocm diagnose --python /tmp/rocm-e2e-LItAAk/my project/.venv --report` | n/a | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --python /tmp/rocm-e2e-LP05xO/my project/.venv --top 30` | n/a | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --python /tmp/rocm-e2e-LuOGDo/my project/.venv --top 30` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ |
| `rocm diagnose --python /tmp/rocm-e2e-MGDrnz/my project/.venv --top 30` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --python /tmp/rocm-e2e-MtN6EV/my project/.venv --report` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --python /tmp/rocm-e2e-MuEPvn/my project/.venv --top 30` | n/a | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --python /tmp/rocm-e2e-MwLQwM/my project/.venv --top 30` | n/a | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --python /tmp/rocm-e2e-N3QS89/my project/.venv --top 30` | n/a | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --python /tmp/rocm-e2e-NBjhNn/my project/.venv --top 30` | n/a | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --python /tmp/rocm-e2e-NQk23Y/my projét/.venv --top 30` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --python /tmp/rocm-e2e-NastKL/my projét/.venv --top 30` | n/a | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --python /tmp/rocm-e2e-NrvR8g/my project/.venv --top 30` | n/a | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --python /tmp/rocm-e2e-ONd4WE/my project/.venv --top 30` | n/a | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --python /tmp/rocm-e2e-PLwQfE/my project/.venv --top 30` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ |
| `rocm diagnose --python /tmp/rocm-e2e-PlIamw/my project/.venv --top 30` | n/a | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --python /tmp/rocm-e2e-Q0yz9e/my projét/.venv --top 30` | n/a | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --python /tmp/rocm-e2e-Qm26qw/my project/.venv --top 30` | n/a | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --python /tmp/rocm-e2e-SC9e09/my project/.venv --top 30` | n/a | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --python /tmp/rocm-e2e-SguFUD/my project/.venv` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ |
| `rocm diagnose --python /tmp/rocm-e2e-SsDjfr/my project/.venv --distro` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --python /tmp/rocm-e2e-T4rWOc/my project/.venv --top 30` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ |
| `rocm diagnose --python /tmp/rocm-e2e-TBXbLU/my project/.venv --top 30` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ |
| `rocm diagnose --python /tmp/rocm-e2e-TYCtwP/my project/.venv --top 30` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --python /tmp/rocm-e2e-Th6ACT/my project/.venv --top 30` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --python /tmp/rocm-e2e-UOqo2Z/my project/.venv --top 30` | n/a | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --python /tmp/rocm-e2e-UjWAyW/my project/.venv --distro` | n/a | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --python /tmp/rocm-e2e-WSY6Ig/my projét/.venv --top 30` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ |
| `rocm diagnose --python /tmp/rocm-e2e-XtZc5A/my project/.venv --top 30` | n/a | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --python /tmp/rocm-e2e-ZWwAgU/my project/.venv --top 30` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --python /tmp/rocm-e2e-Zf8jkA/my project/.venv --top 30` | n/a | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --python /tmp/rocm-e2e-ZxrYfB/my project/.venv --top 30` | n/a | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --python /tmp/rocm-e2e-aaZzYA/my project/.venv --report` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ |
| `rocm diagnose --python /tmp/rocm-e2e-bFOggi/my projét/.venv --top 30` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --python /tmp/rocm-e2e-bJnIwk/my project/.venv --top 30` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ |
| `rocm diagnose --python /tmp/rocm-e2e-bOADkp/my project/.venv` | n/a | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --python /tmp/rocm-e2e-bRoAkv/my projét/.venv --top 30` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` |
| `rocm diagnose --python /tmp/rocm-e2e-bkJX0A/my project/.venv --top 30` | n/a | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --python /tmp/rocm-e2e-bvESYc/my projét/.venv --top 30` | n/a | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --python /tmp/rocm-e2e-cAcCLr/my project/.venv --top 30` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --python /tmp/rocm-e2e-cdsBuL/my project/.venv --distro` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` |
| `rocm diagnose --python /tmp/rocm-e2e-cpiKOv/my project/.venv --top 30` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --python /tmp/rocm-e2e-cvQiRY/my project/.venv --report` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --python /tmp/rocm-e2e-dLjrOr/my project/.venv --report` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --python /tmp/rocm-e2e-dd3bdL/my project/.venv --distro` | n/a | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --python /tmp/rocm-e2e-duZimL/my project/.venv --top 30` | n/a | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --python /tmp/rocm-e2e-dw6iHE/my project/.venv --distro` | n/a | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --python /tmp/rocm-e2e-dxMvFl/my project/.venv --top 30` | n/a | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --python /tmp/rocm-e2e-e3dIYL/my project/.venv --report` | n/a | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --python /tmp/rocm-e2e-eiqD5h/my project/.venv` | n/a | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --python /tmp/rocm-e2e-esKlQe/my project/.venv` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --python /tmp/rocm-e2e-fmSX17/my project/.venv --top 30` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --python /tmp/rocm-e2e-gOxRwZ/my project/.venv --report` | n/a | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --python /tmp/rocm-e2e-gUAapC/my project/.venv --distro` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --python /tmp/rocm-e2e-haqwDL/my project/.venv --top 30` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --python /tmp/rocm-e2e-hhRnXf/my project/.venv --report` | n/a | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --python /tmp/rocm-e2e-icUtct/my project/.venv` | n/a | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --python /tmp/rocm-e2e-iz6CaQ/my projét/.venv --top 30` | n/a | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --python /tmp/rocm-e2e-jUgeFf/my projét/.venv --top 30` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ |
| `rocm diagnose --python /tmp/rocm-e2e-jXkAMc/my project/.venv --top 30` | n/a | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --python /tmp/rocm-e2e-jYBbUv/my project/.venv --top 30` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ |
| `rocm diagnose --python /tmp/rocm-e2e-kAohba/my project/.venv --top 30` | n/a | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --python /tmp/rocm-e2e-kJ8Hin/my projét/.venv --top 30` | n/a | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --python /tmp/rocm-e2e-kenBD0/my project/.venv` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --python /tmp/rocm-e2e-l4mhvA/my project/.venv --report` | n/a | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --python /tmp/rocm-e2e-nBl5zA/my project/.venv --top 30` | n/a | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --python /tmp/rocm-e2e-nErJzd/my project/.venv --report` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ |
| `rocm diagnose --python /tmp/rocm-e2e-nItHGi/my project/.venv --top 30` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --python /tmp/rocm-e2e-nRvCwG/my project/.venv --top 30` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` |
| `rocm diagnose --python /tmp/rocm-e2e-nfucw9/my project/.venv --top 30` | n/a | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --python /tmp/rocm-e2e-nk8AdS/my project/.venv --top 30` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --python /tmp/rocm-e2e-o5yMxy/my project/.venv --top 30` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` |
| `rocm diagnose --python /tmp/rocm-e2e-o8M2zZ/my projét/.venv --top 30` | n/a | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --python /tmp/rocm-e2e-oe0aeG/my project/.venv --top 30` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --python /tmp/rocm-e2e-oojAE1/my project/.venv` | n/a | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --python /tmp/rocm-e2e-os5pe8/my project/.venv --top 30` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --python /tmp/rocm-e2e-p9dHXL/my project/.venv` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` |
| `rocm diagnose --python /tmp/rocm-e2e-pHYJ3X/my project/.venv --top 30` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ |
| `rocm diagnose --python /tmp/rocm-e2e-pu6kxS/my project/.venv --top 30` | n/a | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --python /tmp/rocm-e2e-q9gR9C/my project/.venv` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --python /tmp/rocm-e2e-qTBufT/my project/.venv --top 30` | n/a | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --python /tmp/rocm-e2e-rllVhC/my projét/.venv --top 30` | n/a | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --python /tmp/rocm-e2e-sx3vVu/my project/.venv --top 30` | n/a | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --python /tmp/rocm-e2e-tMTXL9/my project/.venv --top 30` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --python /tmp/rocm-e2e-tponeM/my project/.venv --top 30` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ |
| `rocm diagnose --python /tmp/rocm-e2e-uGl2I2/my project/.venv --top 30` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --python /tmp/rocm-e2e-ueTVmV/my project/.venv --top 30` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --python /tmp/rocm-e2e-v6R7MR/my project/.venv` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ |
| `rocm diagnose --python /tmp/rocm-e2e-vBJlry/my project/.venv --top 30` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --python /tmp/rocm-e2e-vRkAw4/my project/.venv --report` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --python /tmp/rocm-e2e-wMgS1w/my project/.venv --top 30` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --python /tmp/rocm-e2e-waXsmL/my project/.venv --top 30` | n/a | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --python /tmp/rocm-e2e-xHJEev/my project/.venv --top 30` | n/a | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --python /tmp/rocm-e2e-xktXaO/my project/.venv --top 30` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` |
| `rocm diagnose --python /tmp/rocm-e2e-yTLgtx/my project/.venv --distro` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --python /tmp/rocm-e2e-zhcofK/my project/.venv --top 30` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --python /tmp/rocm-e2e-zjNi8p/my project/.venv` | n/a | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --python C:\Users\ADMINI~1\AppData\Local\Temp\rocm-e2e-1D6JI1\my project\.venv` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` |
| `rocm diagnose --python C:\Users\ADMINI~1\AppData\Local\Temp\rocm-e2e-CjsbIJ\my project\.venv --report` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` |
| `rocm diagnose --python C:\Users\ADMINI~1\AppData\Local\Temp\rocm-e2e-Csqwqa\my project\.venv --report` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` |
| `rocm diagnose --python C:\Users\ADMINI~1\AppData\Local\Temp\rocm-e2e-H5VGIT\my project\.venv --distro` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` |
| `rocm diagnose --python C:\Users\ADMINI~1\AppData\Local\Temp\rocm-e2e-IKffQJ\my project\.venv --distro` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` |
| `rocm diagnose --python C:\Users\ADMINI~1\AppData\Local\Temp\rocm-e2e-TqrDIW\my project\.venv` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` |
| `rocm diagnose --report` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm diagnose --report --json` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm diagnose --report --model e2e-owner/e2e-repo:Q4_K_M --json` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm diagnose --report --send` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | ✅ |
| `rocm diagnose --send` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm diagnose --symptom (EngineCore pid=4242) INFO GPU KV cache size: 916,000 tokens
(EngineCore pid=4242) WARNING GPU stall detected after 30 s, possible device memory fault
:0:rocdevice.cpp:3000: HSA_STATUS_ERROR_MEMORY_APERTURE_VIOLATION in at::native::FillFunctor<signed char> --json` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | ✅ |
| `rocm diagnose --symptom (EngineCore pid=629513) ERROR 11-16 11:48:44 [core.py:1374] AttributeError: '_OpNamespace' '_C' object has no attribute 'get_cuda_view_from_cpu_tensor' --json` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | ✅ |
| `rocm diagnose --symptom :0:rocdevice.cpp:3000: HSA_STATUS_ERROR_MEMORY_APERTURE_VIOLATION in at::native::FillFunctor<signed char> --engine vllm --json` | vllm | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | ✅ |
| `rocm diagnose --symptom :0:rocdevice.cpp:3000: HSA_STATUS_ERROR_MEMORY_APERTURE_VIOLATION in at::native::FillFunctor<signed char> --json` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | ✅ |
| `rocm diagnose --symptom Downloading shards:  10%Evllm serve starting upEDownloading shards:  90%Ellama.cpp: torch.OutOfMemoryError: CUDA out of memory. Tried to allocate 7.21 GiB.E --json` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | ✅ |
| `rocm diagnose --symptom HSA_STATUS_ERROR_INVALID_ISA` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm diagnose --symptom HSA_STATUS_ERROR_INVALID_ISA --json` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm diagnose --symptom INFO Loading model weights took 14.9 GiB
torch.OutOfMemoryError: HIP out of memory. Tried to allocate 2.00 GiB  ` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm diagnose --symptom INFO Loading model weights took 14.9 GiB
torch.OutOfMemoryError: HIP out of memory. Tried to allocate 2.00 GiB   --engine lemonade --json` | lemonade | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm diagnose --symptom INFO Loading model weights took 14.9 GiB
torch.OutOfMemoryError: HIP out of memory. Tried to allocate 2.00 GiB   --engine vllm` | vllm | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm diagnose --symptom INFO Loading model weights took 14.9 GiB
torch.OutOfMemoryError: HIP out of memory. Tried to allocate 2.00 GiB   --engine vllm --json` | vllm | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm diagnose --symptom Traceback (most recent call last):
  File "train.py", line 3, in <module>
ZeroDivisionError: division by zero` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | ✅ |
| `rocm diagnose --symptom Traceback (most recent call last):
  File "train.py", line 3, in <module>
ZeroDivisionError: division by zero --engine vllm` | vllm | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | ✅ |
| `rocm diagnose --symptom libamdhip64.so.6: cannot open shared object file --top 20` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm diagnose --symptom page fault --top 20` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | ✅ |
| `rocm diagnose --symptom rocminfo: command not found --top 20` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | ✅ |
| `rocm diagnose --symptom rocminfo: command not found --top 20 --json` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | ✅ |
| `rocm diagnose --symptom stale repo conflict --top 20` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | ✅ |
| `rocm diagnose --symptom the office printer keeps jamming on page three --json` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm diagnose --symptom torch.OutOfMemoryError: HIP out of memory. Tried to allocate 2.00 GiB
File "/home/e2e-paste-user/serve.py" on e2e-paste-host, HF_TOKEN=e2e-paste-token --engine vllm --report` | vllm | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | ✅ |
| `rocm diagnose --symptom unable to open /dev/kfd --top 20` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | ✅ |
| `rocm diagnose --symptom vllm engine fails to start: OSError: libtorch_cuda.so: cannot open shared object file --json` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | ✅ |
| `rocm diagnose --symptom vllm: torch.OutOfMemoryError: HIP out of memory. Tried to allocate 7.21 GiB. --json` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | ✅ |
| `rocm diagnose --symptom vllm: torch.OutOfMemoryError: HIP out of memory. Tried to allocate 7.21 GiB. --top 20` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | ✅ |
| `rocm diagnose --symptom xyzzy totally unrelated gibberish --json` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm diagnose --symptom-file -` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | ✅ |
| `rocm diagnose --symptom-file - --engine vllm --json` | vllm | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm diagnose --symptom-file - --json` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm diagnose --symptom-file /mnt/scratch/actions-runner-01/_work/_temp/rocm-e2e-0Pgh6y/paste/capture.bin --json` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --symptom-file /mnt/scratch/actions-runner-01/_work/_temp/rocm-e2e-0Pgh6y/paste/no-such-error.txt --json` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --symptom-file /mnt/scratch/actions-runner-01/_work/_temp/rocm-e2e-WigmaV/paste/capture.bin --json` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --symptom-file /mnt/scratch/actions-runner-01/_work/_temp/rocm-e2e-WigmaV/paste/no-such-error.txt --json` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --symptom-file /mnt/scratch/actions-runner-01/_work/_temp/rocm-e2e-eeFz3L/engine-paste.txt --engine vllm --json` | vllm | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --symptom-file /mnt/scratch/actions-runner-01/_work/_temp/rocm-e2e-ifp9UL/engine-paste.txt --engine vllm --json` | vllm | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --symptom-file /tmp/rocm-e2e-4N4WVt/paste/capture.bin --json` | n/a | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --symptom-file /tmp/rocm-e2e-4N4WVt/paste/no-such-error.txt --json` | n/a | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --symptom-file /tmp/rocm-e2e-4fKlrM/engine-paste.txt --engine vllm --json` | vllm | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --symptom-file /tmp/rocm-e2e-6cjXUE/engine-paste.txt --engine vllm --json` | vllm | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ |
| `rocm diagnose --symptom-file /tmp/rocm-e2e-8NOtkd/engine-paste.txt --engine vllm --json` | vllm | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --symptom-file /tmp/rocm-e2e-8zhGyu/paste/capture.bin --json` | n/a | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --symptom-file /tmp/rocm-e2e-8zhGyu/paste/no-such-error.txt --json` | n/a | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --symptom-file /tmp/rocm-e2e-JWzgCm/engine-paste.txt --engine vllm --json` | vllm | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --symptom-file /tmp/rocm-e2e-JcNiSw/paste/capture.bin --json` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --symptom-file /tmp/rocm-e2e-JcNiSw/paste/no-such-error.txt --json` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --symptom-file /tmp/rocm-e2e-MqjHO6/paste/capture.bin --json` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` |
| `rocm diagnose --symptom-file /tmp/rocm-e2e-MqjHO6/paste/no-such-error.txt --json` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` |
| `rocm diagnose --symptom-file /tmp/rocm-e2e-Nd5Inn/paste/capture.bin --json` | n/a | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --symptom-file /tmp/rocm-e2e-Nd5Inn/paste/no-such-error.txt --json` | n/a | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --symptom-file /tmp/rocm-e2e-VrIwfG/paste/capture.bin --json` | n/a | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --symptom-file /tmp/rocm-e2e-VrIwfG/paste/no-such-error.txt --json` | n/a | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --symptom-file /tmp/rocm-e2e-XI3mhF/engine-paste.txt --engine vllm --json` | vllm | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --symptom-file /tmp/rocm-e2e-YvxPgW/engine-paste.txt --engine vllm --json` | vllm | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` |
| `rocm diagnose --symptom-file /tmp/rocm-e2e-Z2Zre2/engine-paste.txt --engine vllm --json` | vllm | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --symptom-file /tmp/rocm-e2e-ZpkshQ/paste/capture.bin --json` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --symptom-file /tmp/rocm-e2e-ZpkshQ/paste/no-such-error.txt --json` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --symptom-file /tmp/rocm-e2e-ZsRXVO/engine-paste.txt --engine vllm --json` | vllm | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --symptom-file /tmp/rocm-e2e-cLMnGK/paste/capture.bin --json` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --symptom-file /tmp/rocm-e2e-cLMnGK/paste/no-such-error.txt --json` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --symptom-file /tmp/rocm-e2e-hXGZoP/paste/capture.bin --json` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ |
| `rocm diagnose --symptom-file /tmp/rocm-e2e-hXGZoP/paste/no-such-error.txt --json` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ |
| `rocm diagnose --symptom-file /tmp/rocm-e2e-kBhFeT/paste/capture.bin --json` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --symptom-file /tmp/rocm-e2e-kBhFeT/paste/no-such-error.txt --json` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --symptom-file /tmp/rocm-e2e-lBPSmj/engine-paste.txt --engine vllm --json` | vllm | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --symptom-file /tmp/rocm-e2e-lgAhWV/paste/capture.bin --json` | n/a | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --symptom-file /tmp/rocm-e2e-lgAhWV/paste/no-such-error.txt --json` | n/a | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --symptom-file /tmp/rocm-e2e-mbjiWw/paste/capture.bin --json` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --symptom-file /tmp/rocm-e2e-mbjiWw/paste/no-such-error.txt --json` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --symptom-file /tmp/rocm-e2e-oLjKvq/engine-paste.txt --engine vllm --json` | vllm | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --symptom-file /tmp/rocm-e2e-pFCivR/paste/capture.bin --json` | n/a | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --symptom-file /tmp/rocm-e2e-pFCivR/paste/no-such-error.txt --json` | n/a | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --symptom-file /tmp/rocm-e2e-s0r9lz/paste/capture.bin --json` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ |
| `rocm diagnose --symptom-file /tmp/rocm-e2e-s0r9lz/paste/no-such-error.txt --json` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ |
| `rocm diagnose --symptom-file /tmp/rocm-e2e-sVUwUI/engine-paste.txt --engine vllm --json` | vllm | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --symptom-file /tmp/rocm-e2e-vULvya/paste/capture.bin --json` | n/a | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --symptom-file /tmp/rocm-e2e-vULvya/paste/no-such-error.txt --json` | n/a | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --symptom-file /tmp/rocm-e2e-vic9LQ/engine-paste.txt --engine vllm --json` | vllm | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ |
| `rocm diagnose --symptom-file /tmp/rocm-e2e-vuBMOo/paste/capture.bin --json` | n/a | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --symptom-file /tmp/rocm-e2e-vuBMOo/paste/no-such-error.txt --json` | n/a | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --symptom-file /tmp/rocm-e2e-w2XQ6p/engine-paste.txt --engine vllm --json` | vllm | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --symptom-file /tmp/rocm-e2e-wFWa7H/engine-paste.txt --engine vllm --json` | vllm | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --symptom-file /tmp/rocm-e2e-wlEWvU/engine-paste.txt --engine vllm --json` | vllm | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --symptom-file /tmp/rocm-e2e-xuR9pr/engine-paste.txt --engine vllm --json` | vllm | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm diagnose --symptom-file C:\Users\ADMINI~1\AppData\Local\Temp\rocm-e2e-Ye3uzy\paste\capture.bin --json` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` |
| `rocm diagnose --symptom-file C:\Users\ADMINI~1\AppData\Local\Temp\rocm-e2e-Ye3uzy\paste\no-such-error.txt --json` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` |
| `rocm diagnose --symptom-file C:\Users\ADMINI~1\AppData\Local\Temp\rocm-e2e-hr60yH\engine-paste.txt --engine vllm --json` | vllm | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` |
| `rocm diagnose --symptom-file C:\Users\ADMINI~1\AppData\Local\Temp\rocm-e2e-qQ3O1Y\paste\capture.bin --json` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` |
| `rocm diagnose --symptom-file C:\Users\ADMINI~1\AppData\Local\Temp\rocm-e2e-qQ3O1Y\paste\no-such-error.txt --json` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` |
| `rocm diagnose --symptom-file C:\Users\ADMINI~1\AppData\Local\Temp\rocm-e2e-sEuDR4\engine-paste.txt --engine vllm --json` | vllm | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` |
| `rocm diagnose --symptom=-v "HSA_STATUS_ERROR_INVALID_ISA" isn't it? $(echo ran > shell-ran-the-paste) & echo ran > shell-ran-the-paste` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | ✅ |
| `rocm diagnose --symptom=-v "HSA_STATUS_ERROR_INVALID_ISA" isn't it? $(echo ran > shell-ran-the-paste) & echo ran > shell-ran-the-paste --json` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm diagnose --top 20` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | ✅ |
| `rocm diagnose --top 20 --symptom=ValueError: Inconsistent GPU visibility env vars: HIP_VISIBLE_DEVICES='0' vs CUDA_VISIBLE_DEVICES='1'.` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | ✅ |
| `rocm diagnose --top 50` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm diagnose --top 50 --json` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm diagnose --top 50 --json --symptom HSA_STATUS_ERROR_INVALID_ISA` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | ✅ |
| `rocm diagnose --top 50 --json --symptom rocBLAS error: Cannot read /opt/rocm/lib/rocblas/library/TensileLibrary.dat: Illegal seek for GPU arch : gfx1103
List of available TensileLibrary Files :
"/opt/rocm/lib/rocblas/library/TensileLibrary_lazy_gfx1100.dat"` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | ✅ |
| `rocm diagnose --top 50 --symptom HSA_STATUS_ERROR_INVALID_ISA` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm diagnose --top 50 --symptom HSA_STATUS_ERROR_INVALID_ISA --json` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm diagnose --top 50 --symptom RuntimeError: HIP error: invalid kernel file --json` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm diagnose --top 50 --symptom rocBLAS error: Cannot read /opt/rocm/lib/rocblas/library/TensileLibrary.dat: No such file or directory for GPU arch : gfx1036 --json` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm engines install lemonade` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ❌ | `n/a` |
| `rocm engines install lemonade --reinstall` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | `n/a` | ❌ | ✅ |
| `rocm engines install lemonade --reinstall --yes` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | ✅ |
| `rocm engines install lemonade --yes` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm engines install vllm --reinstall --yes` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm engines install vllm --runtime-id release-wheel-gfx1151-e2e-companion --yes` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | ✅ |
| `rocm engines install vllm --runtime-id release-wheel-gfx1151-e2e-companion --yes --reinstall` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | ✅ |
| `rocm engines install vllm --runtime-id release-wheel-gfx1151-e2e-tensorizer --yes` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | ✅ |
| `rocm engines install vllm --runtime-id release-wheel-gfx1151-e2e-tensorizer --yes --reinstall` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | ✅ |
| `rocm engines install vllm --runtime-id therock-release-gfx94X-dcgpu-e2e-guard --yes` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | ✅ |
| `rocm engines install vllm --yes` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` |
| `rocm engines list` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm engines shell vllm --env-id e2e-shell --shell /bin/bash` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | ✅ |
| `rocm examine` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm examine --check` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | ✅ |
| `rocm examine --check --json --framework skip` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | ✅ |
| `rocm examine --framework skip` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm examine --framework skip --json` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm examine --json` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm examine --verbose` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm examine --verbose --framework skip` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm examine --verbose --json` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm fix` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm fix #1` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm fix --json` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm fix --no-such-option` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm fix fix-1-arch --dry-run` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm fix fix-1-arch --json` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm fix fix-13-hip-sdk-missing` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | ✅ |
| `rocm fix fix-15-msvc-redist --dry-run` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm fix fix-16-vllm-oom` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | ✅ |
| `rocm fix fix-17-torch-dlpack` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | ✅ |
| `rocm fix fix-17-torch-dlpack --dry-run` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm fix fix-18-comgr-conflict` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | ✅ |
| `rocm fix fix-19-shm-too-small` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | ✅ | `n/a` | `n/a` |
| `rocm fix fix-2-unset-override --dry-run` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm fix fix-2-unset-override --yes` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` |
| `rocm fix fix-23-vllm-extension-load` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | ✅ |
| `rocm fix fix-24-vllm-gpu-memory-fault` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | ✅ |
| `rocm fix fix-26-mixed-vendor-gpus` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | ✅ |
| `rocm fix fix-27-llamacpp-backend-crash` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | ✅ | `n/a` | `n/a` |
| `rocm fix fix-4-render-group` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | `n/a` | `n/a` | ✅ |
| `rocm fix fix-4-render-group --dry-run` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm fix fix-4-render-group --yes` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | `n/a` | `n/a` | ✅ |
| `rocm fix fix-5-amdgpu-load` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` |
| `rocm fix fix-6-path --dry-run` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm fix fix-6-path --yes` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` |
| `rocm fix fix-8-wheel-rocm --dry-run` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm fix fix-9-igpu-dgpu` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | `n/a` | ✅ | ✅ |
| `rocm fix fix-9-igpu-dgpu --device-index 1` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | `n/a` | `n/a` | ✅ |
| `rocm fix fix-9-igpu-dgpu --device-index 1 --dry-run` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` |
| `rocm fix fix-does-not-exist` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm fix fix-wsl-1-gpu-not-exposed` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | ✅ |
| `rocm fix fix-wsl-6-host-driver-too-old` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | ✅ | `n/a` | `n/a` |
| `rocm fix info-20-gpu-no-rocm-support --yes` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | ✅ |
| `rocm help` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm install driver` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | ✅ | ✅ | `n/a` |
| `rocm install driver --dkms --dry-run` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | `n/a` | `n/a` | ✅ |
| `rocm install driver --dkms --yes` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | `n/a` | `n/a` | ✅ |
| `rocm install driver --dry-run` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | ✅ |
| `rocm install driver --help` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | ✅ |
| `rocm install driver --yes` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` |
| `rocm install sdk` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | `n/a` | ✅ | ✅ |
| `rocm install sdk --channel bogus --family gfx1100 --dry-run` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm install sdk --channel nightly --family gfx1200 --build-date 2026-08-19 --dry-run` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm install sdk --channel nightly --family gfx1200 --dry-run` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm install sdk --channel nightly --format tarball --family gfx1200 --build-date 2026-08-22 --dry-run` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | ✅ |
| `rocm install sdk --channel nightly --format wheel --family gfx1200 --build-date 2026-08-22 --dry-run` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm install sdk --channel nightly --format wheel --family gfx1200 --build-date 2026-11-10 --dry-run` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm install sdk --channel nightly --format wheel --family gfx1200 --dry-run` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm install sdk --channel release --dry-run` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm install sdk --channel release --format tarball --family gfx1200 --dry-run` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | ✅ |
| `rocm install sdk --channel release --format tarball --family gfx1200 --version 10.0.0 --dry-run` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | ✅ |
| `rocm install sdk --channel release --format tarball --family gfx1200 --version 7.10.0 --dry-run` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | ✅ |
| `rocm install sdk --channel release --format tarball --family gfx1200 --yes` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | ✅ |
| `rocm install sdk --channel release --format tarball --family gfx120X-all --version 10.0.0 --dry-run` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | ✅ |
| `rocm install sdk --channel release --format wheel --family gfx1200 --dry-run` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm install sdk --channel release --format wheel --family gfx1200 --prefix /mnt/scratch/actions-runner-01/_work/_temp/rocm-e2e-K0C6c1/R&D-rocm --dry-run` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm install sdk --channel release --format wheel --family gfx1200 --prefix /mnt/scratch/actions-runner-01/_work/_temp/rocm-e2e-XuqQsA/it's-here --dry-run` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm install sdk --channel release --format wheel --family gfx1200 --prefix /mnt/scratch/actions-runner-01/_work/_temp/rocm-e2e-hFoH4j/it's-here --dry-run` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm install sdk --channel release --format wheel --family gfx1200 --prefix /mnt/scratch/actions-runner-01/_work/_temp/rocm-e2e-qM4KoF/R&D-rocm --dry-run` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm install sdk --channel release --format wheel --family gfx1200 --prefix /tmp/rocm-e2e-4eCWD0/it's-here --dry-run` | n/a | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm install sdk --channel release --format wheel --family gfx1200 --prefix /tmp/rocm-e2e-5I3FdT/R&D-rocm --dry-run` | n/a | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm install sdk --channel release --format wheel --family gfx1200 --prefix /tmp/rocm-e2e-7uW7xd/it's-here --dry-run` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` |
| `rocm install sdk --channel release --format wheel --family gfx1200 --prefix /tmp/rocm-e2e-96GpjX/R&D-rocm --dry-run` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm install sdk --channel release --format wheel --family gfx1200 --prefix /tmp/rocm-e2e-9d0SyM/R&D-rocm --dry-run` | n/a | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm install sdk --channel release --format wheel --family gfx1200 --prefix /tmp/rocm-e2e-9hsP5a/R&D-rocm --dry-run` | n/a | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm install sdk --channel release --format wheel --family gfx1200 --prefix /tmp/rocm-e2e-BtYL1v/R&D-rocm --dry-run` | n/a | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm install sdk --channel release --format wheel --family gfx1200 --prefix /tmp/rocm-e2e-FVyicx/it's-here --dry-run` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ |
| `rocm install sdk --channel release --format wheel --family gfx1200 --prefix /tmp/rocm-e2e-GmEUh7/R&D-rocm --dry-run` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ |
| `rocm install sdk --channel release --format wheel --family gfx1200 --prefix /tmp/rocm-e2e-KRwGTn/R&D-rocm --dry-run` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm install sdk --channel release --format wheel --family gfx1200 --prefix /tmp/rocm-e2e-NDnQFT/R&D-rocm --dry-run` | n/a | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm install sdk --channel release --format wheel --family gfx1200 --prefix /tmp/rocm-e2e-OVMVNO/it's-here --dry-run` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm install sdk --channel release --format wheel --family gfx1200 --prefix /tmp/rocm-e2e-PeZIlr/R&D-rocm --dry-run` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm install sdk --channel release --format wheel --family gfx1200 --prefix /tmp/rocm-e2e-R2mwRo/it's-here --dry-run` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ |
| `rocm install sdk --channel release --format wheel --family gfx1200 --prefix /tmp/rocm-e2e-R7vafC/it's-here --dry-run` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm install sdk --channel release --format wheel --family gfx1200 --prefix /tmp/rocm-e2e-RTS9W3/it's-here --dry-run` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm install sdk --channel release --format wheel --family gfx1200 --prefix /tmp/rocm-e2e-TsfPuj/R&D-rocm --dry-run` | n/a | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm install sdk --channel release --format wheel --family gfx1200 --prefix /tmp/rocm-e2e-WzpOrO/R&D-rocm --dry-run` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` |
| `rocm install sdk --channel release --format wheel --family gfx1200 --prefix /tmp/rocm-e2e-Y7WgC1/it's-here --dry-run` | n/a | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm install sdk --channel release --format wheel --family gfx1200 --prefix /tmp/rocm-e2e-YorqmL/R&D-rocm --dry-run` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` |
| `rocm install sdk --channel release --format wheel --family gfx1200 --prefix /tmp/rocm-e2e-aiQvXM/it's-here --dry-run` | n/a | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm install sdk --channel release --format wheel --family gfx1200 --prefix /tmp/rocm-e2e-ajaxBM/R&D-rocm --dry-run` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm install sdk --channel release --format wheel --family gfx1200 --prefix /tmp/rocm-e2e-fXWEPh/R&D-rocm --dry-run` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ |
| `rocm install sdk --channel release --format wheel --family gfx1200 --prefix /tmp/rocm-e2e-fstYvi/it's-here --dry-run` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm install sdk --channel release --format wheel --family gfx1200 --prefix /tmp/rocm-e2e-jFFGDe/it's-here --dry-run` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` |
| `rocm install sdk --channel release --format wheel --family gfx1200 --prefix /tmp/rocm-e2e-kydrZ6/R&D-rocm --dry-run` | n/a | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm install sdk --channel release --format wheel --family gfx1200 --prefix /tmp/rocm-e2e-qjw4JY/R&D-rocm --dry-run` | n/a | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm install sdk --channel release --format wheel --family gfx1200 --prefix /tmp/rocm-e2e-rJM9rG/it's-here --dry-run` | n/a | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm install sdk --channel release --format wheel --family gfx1200 --prefix /tmp/rocm-e2e-sHQ7i6/it's-here --dry-run` | n/a | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm install sdk --channel release --format wheel --family gfx1200 --prefix /tmp/rocm-e2e-vuolhd/it's-here --dry-run` | n/a | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm install sdk --channel release --format wheel --family gfx1200 --prefix /tmp/rocm-e2e-y4i5nJ/it's-here --dry-run` | n/a | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm install sdk --channel release --format wheel --family gfx1200 --prefix /tmp/rocm-e2e-yO2IGs/it's-here --dry-run` | n/a | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm install sdk --channel release --format wheel --family gfx1200 --prefix C:\Users\ADMINI~1\AppData\Local\Temp\rocm-e2e-BJ7f5s\it's-here --dry-run` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` |
| `rocm install sdk --channel release --format wheel --family gfx1200 --prefix C:\Users\ADMINI~1\AppData\Local\Temp\rocm-e2e-ZyKTtN\R&D-rocm --dry-run` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` |
| `rocm install sdk --channel release --format wheel --family gfx1200 --prefix C:\Users\ADMINI~1\AppData\Local\Temp\rocm-e2e-uOpts9\it's-here --dry-run` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` |
| `rocm install sdk --channel release --format wheel --family gfx1200 --prefix C:\Users\ADMINI~1\AppData\Local\Temp\rocm-e2e-vboUKa\R&D-rocm --dry-run` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` |
| `rocm install sdk --channel release --format wheel --family gfx1200 --version 10.0.0` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm install sdk --channel release --format wheel --family gfx1200 --version 10.0.0 --devel --dry-run` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm install sdk --channel release --format wheel --family gfx1200 --version 10.0.0 --dry-run` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm install sdk --channel release --format wheel --family gfx1200 --version 10.0.0 --python-version 3.12 --dry-run` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | ✅ |
| `rocm install sdk --channel release --format wheel --family gfx1200 --version 10.1.0 --dry-run` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm install sdk --channel release --format wheel --family gfx1200 --version 10.2.0 --dry-run` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm install sdk --channel release --format wheel --family gfx1200 --version 7.10.0 --dry-run` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm install sdk --channel release --format wheel --family gfx1200 --version 7.10.0 --python-version 3.13 --dry-run` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | ✅ |
| `rocm install sdk --channel release --format wheel --family gfx1200 --version 7.10.0 --yes` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | ✅ |
| `rocm install sdk --channel release --format wheel --family gfx120X-all --dry-run` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm install sdk --channel release --format wheel --family gfx120X-all --version 10.0.0 --dry-run` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm install sdk --channel release --format wheel --family gfx120X-all --version 7.10.0 --dry-run` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm install sdk --channel release --format wheel --version 10.2.0` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | `n/a` | ✅ | ✅ |
| `rocm install sdk --channel release --version 7.14.1 --dry-run` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm install sdk --dry-run` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | ✅ |
| `rocm install sdk --family gfx1100 --dry-run` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm install sdk --family gfx1151 --help` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | ✅ |
| `rocm install sdk --family gfx90c --dry-run` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm install sdk --format tarball --family gfx1100` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm install sdk --format tarball --family gfx1200` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ |
| `rocm install sdk --help` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm install sdk --yes` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | `n/a` | ✅ | ✅ |
| `rocm logs` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm logs --follow` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm logs --search E2ENEEDLE` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm logs --search e2e-no-such-term` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm logs --service lemonade-qwen3-0-6b-gguf-1797908438078` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ |
| `rocm logs --service lemonade-qwen3-0-6b-gguf-1797908977602` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm logs --service lemonade-qwen3-0-6b-gguf-1797909908306` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm logs --service lemonade-qwen3-0-6b-gguf-1797909926518` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ |
| `rocm logs --service lemonade-qwen3-0-6b-gguf-1797925897025` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm logs --service lemonade-qwen3-0-6b-gguf-1797926193302` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm logs --service nope` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm logs --service some-service --search E2ENEEDLE` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm logs --service vllm-e2e-follow --follow` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm logs --service vllm-qwen-qwen3-5-0-8b-1797908332527` | n/a | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm logs --service vllm-qwen-qwen3-5-0-8b-1797909060206` | n/a | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm logs --service vllm-qwen-qwen3-5-0-8b-1797909187001` | n/a | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm logs --service vllm-qwen-qwen3-5-0-8b-1797909806135` | n/a | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm logs --service vllm-qwen-qwen3-5-0-8b-1797913575010` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm mcp-call natural_language_plan --arguments-json {"request":"serve a model"}` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm mcp-call path_exists --arguments-json {"_meta":{"progressToken":1},"arguments":{"path":"/mnt/scratch/actions-runner-01/_work/rocm-cli/rocm-cli/tests/e2e-cucumber"},"name":"path_exists"}` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm mcp-call path_exists --arguments-json {"_meta":{"progressToken":1},"arguments":{"path":"/root/work/rocm-cli/tests/e2e-cucumber"},"name":"path_exists"}` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | ✅ | `n/a` | `n/a` |
| `rocm mcp-call path_exists --arguments-json {"_meta":{"progressToken":1},"arguments":{"path":"/src/tests/e2e-cucumber"},"name":"path_exists"}` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | ✅ |
| `rocm mcp-call path_exists --arguments-json {"_meta":{"progressToken":1},"arguments":{"path":"C:\\actions-runner-01\\_work\\rocm-cli\\rocm-cli\\tests\\e2e-cucumber"},"name":"path_exists"}` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` |
| `rocm mcp-call path_exists --arguments-json {"arguments":{"path":"/mnt/scratch/actions-runner-01/_work/rocm-cli/rocm-cli/tests/e2e-cucumber/e2e-no-such-path"},"path":"/mnt/scratch/actions-runner-01/_work/rocm-cli/rocm-cli/tests/e2e-cucumber"}` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm mcp-call path_exists --arguments-json {"arguments":{"path":"/root/work/rocm-cli/tests/e2e-cucumber/e2e-no-such-path"},"path":"/root/work/rocm-cli/tests/e2e-cucumber"}` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | ✅ | `n/a` | `n/a` |
| `rocm mcp-call path_exists --arguments-json {"arguments":{"path":"/src/tests/e2e-cucumber/e2e-no-such-path"},"path":"/src/tests/e2e-cucumber"}` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | ✅ |
| `rocm mcp-call path_exists --arguments-json {"arguments":{"path":"C:\\actions-runner-01\\_work\\rocm-cli\\rocm-cli\\tests\\e2e-cucumber\\e2e-no-such-path"},"path":"C:\\actions-runner-01\\_work\\rocm-cli\\rocm-cli\\tests\\e2e-cucumber"}` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` |
| `rocm mcp-call proposal_action --arguments-json {"action":"approve","proposal_id":"e2e-pending-new"} --allow-mutation` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm mcp-call proposal_action --arguments-json {"action":"show","proposal_id":"e2e-pending-old"} --allow-mutation` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm mcp-call rocm_command --allow-mutation --arguments-json {"args":["uninstall","--keep-binaries","--keep-cache"]}` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm mcp-call rocm_command --arguments-json {"args":["model","--verbose"]}` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm mcp-call rocm_command --arguments-json {"args":["model"]}` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm mcp-call rocm_command --arguments-json {"args":["remote","doctor","gpu-box"]}` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm mcp-call rocm_command --arguments-json {"args":["storage","report"]}` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm mcp-call rocm_command --arguments-json {"args":["uninstall","--dry-run"]}` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm mcp-call service_logs --arguments-json {"lines":50,"service_id":"vllm-e2e-cleanup"}` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm mcp-call service_logs --arguments-json {"service_id":"vllm-e2e-cleanup"}` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm model` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm model --verbose` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm remote serve gpu-box some-model` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm remote serve not-a-machine some-model` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm remote status` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm remote stop gpu-box` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm remote stop gpu-box.example-tailnet.ts.net` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm remote stop no-such-session` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm remote stop remote-gpu-box-11434` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm remote targets` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm remote targets --tag gpu` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm runtimes activate RELEASE-TARBALL-GFX942` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | ✅ |
| `rocm runtimes activate Release-Tarball-Gfx942` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | ✅ |
| `rocm runtimes activate nightly-wheel-multi-arch-10-1-0a20260822-95e3a823499c530b` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm runtimes activate nightly-wheel-multi-arch-10-4-0a20261221-2008affbc6beea8f` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ |
| `rocm runtimes activate nightly-wheel-multi-arch-10-4-0a20261221-37aa3f3c275540f2` | n/a | `n/a` | `n/a` | ✅ | ✅ | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm runtimes activate nightly-wheel-multi-arch-10-4-0a20261221-5cde36c1ecf789a8` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` |
| `rocm runtimes activate nightly-wheel-multi-arch-10-4-0a20261221-6b40d8a880e84f04` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm runtimes activate nightly-wheel-multi-arch-10-4-0a20261221-b10e68fbd1045b85` | n/a | ✅ | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm runtimes activate nightly-wheel-multi-arch-10-4-0a20261222-023dc3a3cbaedb87` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ❌ | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm runtimes activate release-tarball]0;rocm-gfx9[2K42-copy` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm runtimes activate release-tarball-gfx1100` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm runtimes activate release-tarball-gfx1100 --restart-services --yes` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm runtimes activate release-tarball-gfx942` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm runtimes activate release-tarball-gfx942 --restart-services` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm runtimes activate release-tarball-gfx942 --yes` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm runtimes activate release-wheel-multi-arch-10-0-0-3d0e256f664a960d` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm runtimes activate release-wheel-multi-arch-10-1-0-bbbbbbbbbbbbbbbb` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | ✅ |
| `rocm runtimes activate release-wheel-multi-arch-10-2-0-103af43c47e045b8` | n/a | `n/a` | `n/a` | ✅ | ✅ | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm runtimes activate release-wheel-multi-arch-10-2-0-103af43c47e045b8 --restart-services --yes` | n/a | `n/a` | `n/a` | ✅ | ✅ | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm runtimes activate release-wheel-multi-arch-10-2-0-4158767387276ec1` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm runtimes activate release-wheel-multi-arch-10-2-0-6aab68281d8cd99b` | n/a | ✅ | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm runtimes activate release-wheel-multi-arch-10-2-0-6aab68281d8cd99b --restart-services --yes` | n/a | ✅ | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm runtimes activate release-wheel-multi-arch-10-2-0-9e85cc82c2e62f88` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ |
| `rocm runtimes activate release-wheel-multi-arch-10-2-0-aaaaaaaaaaaaaaaa` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | ✅ |
| `rocm runtimes activate release-wheel-multi-arch-10-2-0-c9190df4a8b28630` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | ❌ | `n/a` |
| `rocm runtimes activate release-wheel-multi-arch-7-14-0-992a08553d8be8f0` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm runtimes activate therock-release:gfx94X-dcgpu` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm runtimes adopt --python /mnt/scratch/actions-runner-01/_work/_temp/rocm-e2e-2e12sa/not-a-venv/tools/python` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm runtimes adopt --python /mnt/scratch/actions-runner-01/_work/_temp/rocm-e2e-HPmDHv/not-a-venv/tools/python` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm runtimes adopt --python /mnt/scratch/actions-runner-01/_work/_temp/rocm-e2e-SLjCNG/no-such-python --channel bogus` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm runtimes adopt --python /mnt/scratch/actions-runner-01/_work/_temp/rocm-e2e-ehyp3Z/no-such-python --channel bogus` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm runtimes adopt --python /tmp/rocm-e2e-1FDByS/no-such-python --channel bogus` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` |
| `rocm runtimes adopt --python /tmp/rocm-e2e-3IFpg9/no-such-python --channel bogus` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ |
| `rocm runtimes adopt --python /tmp/rocm-e2e-5pEsuR/not-a-venv/tools/python` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` |
| `rocm runtimes adopt --python /tmp/rocm-e2e-8OMlqO/no-such-python --channel bogus` | n/a | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm runtimes adopt --python /tmp/rocm-e2e-8fsSM0/not-a-venv/tools/python` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ |
| `rocm runtimes adopt --python /tmp/rocm-e2e-B5wCfT/no-such-python --channel bogus` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm runtimes adopt --python /tmp/rocm-e2e-BZ4CSt/not-a-venv/tools/python` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ |
| `rocm runtimes adopt --python /tmp/rocm-e2e-C6kytM/not-a-venv/tools/python` | n/a | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm runtimes adopt --python /tmp/rocm-e2e-EdCJgH/not-a-venv/tools/python` | n/a | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm runtimes adopt --python /tmp/rocm-e2e-FtGA8o/no-such-python --channel bogus` | n/a | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm runtimes adopt --python /tmp/rocm-e2e-G8Eq1n/not-a-venv/tools/python` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` |
| `rocm runtimes adopt --python /tmp/rocm-e2e-OO5g7t/no-such-python --channel bogus` | n/a | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm runtimes adopt --python /tmp/rocm-e2e-ObgOka/no-such-python --channel bogus` | n/a | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm runtimes adopt --python /tmp/rocm-e2e-PozxTh/not-a-venv/tools/python` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm runtimes adopt --python /tmp/rocm-e2e-Q1uRMX/not-a-venv/tools/python` | n/a | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm runtimes adopt --python /tmp/rocm-e2e-RL4j5A/no-such-python --channel bogus` | n/a | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm runtimes adopt --python /tmp/rocm-e2e-SxX7zU/not-a-venv/tools/python` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm runtimes adopt --python /tmp/rocm-e2e-TKt7cN/not-a-venv/tools/python` | n/a | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm runtimes adopt --python /tmp/rocm-e2e-VSIyPt/no-such-python --channel bogus` | n/a | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm runtimes adopt --python /tmp/rocm-e2e-WdS7hv/no-such-python --channel bogus` | n/a | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm runtimes adopt --python /tmp/rocm-e2e-YWNw4O/not-a-venv/tools/python` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm runtimes adopt --python /tmp/rocm-e2e-cj6ff9/no-such-python --channel bogus` | n/a | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm runtimes adopt --python /tmp/rocm-e2e-cpKxmm/not-a-venv/tools/python` | n/a | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm runtimes adopt --python /tmp/rocm-e2e-dJgrfm/not-a-venv/tools/python` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm runtimes adopt --python /tmp/rocm-e2e-fcZKJc/no-such-python --channel bogus` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm runtimes adopt --python /tmp/rocm-e2e-it7rYK/not-a-venv/tools/python` | n/a | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm runtimes adopt --python /tmp/rocm-e2e-o6i2DF/no-such-python --channel bogus` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm runtimes adopt --python /tmp/rocm-e2e-piE2WT/no-such-python --channel bogus` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm runtimes adopt --python /tmp/rocm-e2e-r03jX4/not-a-venv/tools/python` | n/a | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm runtimes adopt --python /tmp/rocm-e2e-re0kOX/not-a-venv/tools/python` | n/a | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm runtimes adopt --python /tmp/rocm-e2e-s7kndR/no-such-python --channel bogus` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ |
| `rocm runtimes adopt --python /tmp/rocm-e2e-xr9oe1/no-such-python --channel bogus` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` |
| `rocm runtimes adopt --python /usr/bin/python3 --root /opt/rocm` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | ✅ |
| `rocm runtimes adopt --python C:\Users\ADMINI~1\AppData\Local\Temp\rocm-e2e-ftL2i5\no-such-python --channel bogus` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` |
| `rocm runtimes adopt --python C:\Users\ADMINI~1\AppData\Local\Temp\rocm-e2e-kMjXyo\no-such-python --channel bogus` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` |
| `rocm runtimes import /mnt/scratch/actions-runner-01/_work/_temp/rocm-e2e-30Uq0h/import-manifest.json` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm runtimes import /mnt/scratch/actions-runner-01/_work/_temp/rocm-e2e-30Uq0h/import-manifest.json --replace` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm runtimes import /mnt/scratch/actions-runner-01/_work/_temp/rocm-e2e-bwDVZR/import-manifest.json` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm runtimes import /mnt/scratch/actions-runner-01/_work/_temp/rocm-e2e-bwDVZR/import-manifest.json --replace` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm runtimes import /tmp/rocm-e2e-5GOiRE/import-manifest.json` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ |
| `rocm runtimes import /tmp/rocm-e2e-5GOiRE/import-manifest.json --replace` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ |
| `rocm runtimes import /tmp/rocm-e2e-5PIZ5z/import-manifest.json` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm runtimes import /tmp/rocm-e2e-5PIZ5z/import-manifest.json --replace` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm runtimes import /tmp/rocm-e2e-7DsYMx/import-manifest.json` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm runtimes import /tmp/rocm-e2e-7DsYMx/import-manifest.json --replace` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm runtimes import /tmp/rocm-e2e-7rHgjy/import-manifest.json` | n/a | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm runtimes import /tmp/rocm-e2e-7rHgjy/import-manifest.json --replace` | n/a | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm runtimes import /tmp/rocm-e2e-FiB5Zt/import-manifest.json` | n/a | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm runtimes import /tmp/rocm-e2e-FiB5Zt/import-manifest.json --replace` | n/a | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm runtimes import /tmp/rocm-e2e-HgRX4k/import-manifest.json` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm runtimes import /tmp/rocm-e2e-HgRX4k/import-manifest.json --replace` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm runtimes import /tmp/rocm-e2e-Vo3Fgi/import-manifest.json` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` |
| `rocm runtimes import /tmp/rocm-e2e-Vo3Fgi/import-manifest.json --replace` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` |
| `rocm runtimes import /tmp/rocm-e2e-aV6D4l/import-manifest.json` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm runtimes import /tmp/rocm-e2e-aV6D4l/import-manifest.json --replace` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm runtimes import /tmp/rocm-e2e-eSUZrK/import-manifest.json` | n/a | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm runtimes import /tmp/rocm-e2e-eSUZrK/import-manifest.json --replace` | n/a | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm runtimes import /tmp/rocm-e2e-eTOOe3/import-manifest.json` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` |
| `rocm runtimes import /tmp/rocm-e2e-eTOOe3/import-manifest.json --replace` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` |
| `rocm runtimes import /tmp/rocm-e2e-h1orqU/import-manifest.json` | n/a | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm runtimes import /tmp/rocm-e2e-h1orqU/import-manifest.json --replace` | n/a | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm runtimes import /tmp/rocm-e2e-lt8u2x/import-manifest.json` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ |
| `rocm runtimes import /tmp/rocm-e2e-lt8u2x/import-manifest.json --replace` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ |
| `rocm runtimes import /tmp/rocm-e2e-pHciNW/import-manifest.json` | n/a | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm runtimes import /tmp/rocm-e2e-pHciNW/import-manifest.json --replace` | n/a | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm runtimes import /tmp/rocm-e2e-qcaeKD/import-manifest.json` | n/a | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm runtimes import /tmp/rocm-e2e-qcaeKD/import-manifest.json --replace` | n/a | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm runtimes import /tmp/rocm-e2e-tQWoeh/import-manifest.json` | n/a | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm runtimes import /tmp/rocm-e2e-tQWoeh/import-manifest.json --replace` | n/a | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm runtimes import /tmp/rocm-e2e-zzy3BQ/import-manifest.json` | n/a | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm runtimes import /tmp/rocm-e2e-zzy3BQ/import-manifest.json --replace` | n/a | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm runtimes import C:\Users\ADMINI~1\AppData\Local\Temp\rocm-e2e-pertmI\import-manifest.json` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` |
| `rocm runtimes import C:\Users\ADMINI~1\AppData\Local\Temp\rocm-e2e-pertmI\import-manifest.json --replace` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` |
| `rocm runtimes import C:\Users\ADMINI~1\AppData\Local\Temp\rocm-e2e-r3nLNz\import-manifest.json` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` |
| `rocm runtimes import C:\Users\ADMINI~1\AppData\Local\Temp\rocm-e2e-r3nLNz\import-manifest.json --replace` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` |
| `rocm runtimes list` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ✅ | ✅ | ❌ | ✅ |
| `rocm runtimes list --json` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm runtimes rollback` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm runtimes rollback --help` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm runtimes rollback --restart-services` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm runtimes rollback --yes` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm runtimes uninstall nightly-wheel-multi-arch-10-1-0a20260822-95e3a823499c530b --yes` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm runtimes uninstall release-tarball-gfx1151 --yes` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm runtimes uninstall release-tarball-gfx942` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm runtimes uninstall release-tarball-gfx942 --dry-run` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm runtimes uninstall release-tarball-gfx942 --yes` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm runtimes uninstall release-wheel-multi-arch-10-0-0-3d0e256f664a960d --yes` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm serve --help` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm serve Qwen/Qwen2.5-0.5B-Instruct --engine vllm --gpu 0 --managed` | vllm | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm serve Qwen/Qwen2.5-0.5B-Instruct --managed` | vllm (default) | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm serve Qwen/Qwen2.5-3B-Instruct --engine lemonade --managed` | lemonade | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | `n/a` | ✅ | ✅ |
| `rocm serve Qwen/Qwen3-0.6B --host 0.0.0.0 --port 9 --allow-public-bind --help` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | ✅ |
| `rocm serve Qwen/Qwen3-0.6B --host 0.0.0.0 --port 9 --allow-public-bind --no-such-flag --help` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | ✅ |
| `rocm serve Qwen/Qwen3-0.6B --port 9 --require-api-key --help` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | ✅ |
| `rocm serve Qwen/Qwen3-0.6B --port 9 --require-api-key --no-such-flag --help` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | ✅ |
| `rocm serve Qwen/Qwen3.5-0.8B --engine vllm` | vllm | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm serve Qwen/Qwen3.5-0.8B --engine vllm --gpu 1` | vllm | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm serve Qwen/Qwen3.5-0.8B --engine vllm --gpu 99` | vllm | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm serve Qwen/Qwen3.5-0.8B --engine vllm --managed` | vllm | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm serve Qwen/Qwen3.5-0.8B --engine vllm --managed --require-api-key` | vllm | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm serve Qwen/Qwen3.5-0.8B --engine vllm --managed --tool-call-parser hermes` | vllm | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm serve Qwen/Qwen3.5-9B --engine aim` | aim | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | ✅ |
| `rocm serve Qwen/Qwen3.6-27B --engine vllm --managed` | vllm | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm serve Qwen3-0.6B-GGUF --engine lemonade` | lemonade | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | ✅ | ✅ | ✅ | `n/a` | ✅ |
| `rocm serve Qwen3-0.6B-GGUF --engine lemonade --device gpu_preferred` | lemonade | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | ✅ | `n/a` | `n/a` |
| `rocm serve Qwen3-0.6B-GGUF --engine lemonade --device gpu_required` | lemonade | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | ✅ | `n/a` | `n/a` |
| `rocm serve Qwen3-0.6B-GGUF --engine lemonade --gpu 1` | lemonade | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | ✅ | `n/a` | `n/a` | `n/a` | ✅ |
| `rocm serve Qwen3-0.6B-GGUF --engine lemonade --gpu 99` | lemonade | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | ✅ | `n/a` | `n/a` | ✅ | ✅ |
| `rocm serve Qwen3-0.6B-GGUF --engine lemonade --managed` | lemonade | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm serve Qwen3-0.6B-GGUF --engine lemonade --managed --host 127.0.0.1 --port 33297` | lemonade | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm serve Qwen3-0.6B-GGUF --engine lemonade --managed --host 127.0.0.1 --port 35969` | lemonade | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm serve Qwen3-0.6B-GGUF --engine lemonade --managed --host 127.0.0.1 --port 36023` | lemonade | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm serve Qwen3-0.6B-GGUF --engine lemonade --managed --host 127.0.0.1 --port 36591` | lemonade | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm serve Qwen3-0.6B-GGUF --engine lemonade --managed --host 127.0.0.1 --port 38197` | lemonade | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm serve Qwen3-0.6B-GGUF --engine lemonade --managed --host 127.0.0.1 --port 39795` | lemonade | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm serve Qwen3-0.6B-GGUF --engine lemonade --managed --host 127.0.0.1 --port 40987` | lemonade | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm serve Qwen3-0.6B-GGUF --engine lemonade --managed --host 127.0.0.1 --port 41161` | lemonade | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ |
| `rocm serve Qwen3-0.6B-GGUF --engine lemonade --managed --host 127.0.0.1 --port 41617` | lemonade | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm serve Qwen3-0.6B-GGUF --engine lemonade --managed --host 127.0.0.1 --port 42011` | lemonade | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm serve Qwen3-0.6B-GGUF --engine lemonade --managed --host 127.0.0.1 --port 43173` | lemonade | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm serve Qwen3-0.6B-GGUF --engine lemonade --managed --host 127.0.0.1 --port 43525` | lemonade | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm serve Qwen3-0.6B-GGUF --engine lemonade --managed --host 127.0.0.1 --port 44297` | lemonade | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm serve Qwen3-0.6B-GGUF --engine lemonade --managed --host 127.0.0.1 --port 45337` | lemonade | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ |
| `rocm serve Qwen3-0.6B-GGUF --engine lemonade --managed --host 127.0.0.1 --port 45655` | lemonade | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm serve Qwen3-0.6B-GGUF --engine lemonade --managed --host 127.0.0.1 --port 45937` | lemonade | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm serve Qwen3-0.6B-GGUF --engine lemonade --managed --port 11500` | lemonade | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm serve Qwen3-0.6B-GGUF --engine lemonade --managed --port 12002` | lemonade | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm serve Qwen3-0.6B-GGUF --engine lemonade --managed --port 12022` | lemonade | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm serve Qwen3-0.6B-GGUF --engine lemonade --managed --port 12042` | lemonade | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm serve Qwen3-0.6B-GGUF --engine lemonade --managed --port 12062` | lemonade | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm serve Qwen3-0.6B-GGUF --engine lemonade --managed --port 12082` | lemonade | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm serve Qwen3-0.6B-GGUF --engine lemonade --managed --port 12102` | lemonade | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm serve Qwen3-0.6B-GGUF --engine lemonade --managed --port 12122` | lemonade | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ |
| `rocm serve Qwen3-0.6B-GGUF --engine lemonade --managed --require-api-key` | lemonade | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | `n/a` | `n/a` | ✅ |
| `rocm serve Qwen3-0.6B-GGUF --engine lemonade --port 37131 --verbose` | lemonade | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` |
| `rocm serve Qwen3-0.6B-GGUF --engine lemonade --port 37361 --verbose` | lemonade | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` |
| `rocm serve Qwen3.5-0.8B-GGUF --engine lemonade --managed --host 127.0.0.1 --port 34873` | lemonade | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm serve Qwen3.5-0.8B-GGUF --engine lemonade --managed --host 127.0.0.1 --port 35541` | lemonade | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm serve Qwen3.5-0.8B-GGUF --engine lemonade --managed --host 127.0.0.1 --port 35759` | lemonade | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm serve Qwen3.5-0.8B-GGUF --engine lemonade --managed --host 127.0.0.1 --port 36335` | lemonade | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm serve Qwen3.5-0.8B-GGUF --engine lemonade --managed --host 127.0.0.1 --port 38059` | lemonade | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ |
| `rocm serve Qwen3.5-0.8B-GGUF --engine lemonade --managed --host 127.0.0.1 --port 39199` | lemonade | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm serve Qwen3.5-0.8B-GGUF --engine lemonade --managed --host 127.0.0.1 --port 39343` | lemonade | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm serve Qwen3.5-0.8B-GGUF --engine lemonade --managed --host 127.0.0.1 --port 39701` | lemonade | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm serve Qwen3.5-0.8B-GGUF --engine lemonade --managed --host 127.0.0.1 --port 39829` | lemonade | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm serve Qwen3.5-0.8B-GGUF --engine lemonade --managed --host 127.0.0.1 --port 40749` | lemonade | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm serve Qwen3.5-0.8B-GGUF --engine lemonade --managed --host 127.0.0.1 --port 41097` | lemonade | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm serve Qwen3.5-0.8B-GGUF --engine lemonade --managed --host 127.0.0.1 --port 42137` | lemonade | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm serve Qwen3.5-0.8B-GGUF --engine lemonade --managed --host 127.0.0.1 --port 44119` | lemonade | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ |
| `rocm serve Qwen3.5-0.8B-GGUF --engine lemonade --managed --host 127.0.0.1 --port 45677` | lemonade | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm serve Qwen3.5-0.8B-GGUF --engine lemonade --managed --host 127.0.0.1 --port 46055` | lemonade | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm serve Qwen3.5-0.8B-GGUF --engine lemonade --managed --host 127.0.0.1 --port 46205` | lemonade | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm serve a model` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm serve amdenterpriseai/aim-radeon-qwen-qwen3-5-9b:0.12.0-preview --engine aim --engine-env AIM_PROFILE_ID=vllm-w7900-bf16-tp1-latency --managed` | aim | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm serve amdenterpriseai/aim-radeon-qwen-qwen3-5-9b:0.12.0-preview --engine aim --engine-env AIM_PROFILE_ID=vllm-w7900-bf16-tp1-latency --managed --require-api-key` | aim | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm serve deepseek-ai/DeepSeek-R1 --engine aim` | aim | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | ✅ |
| `rocm serve e2e/oom-launch-model --engine vllm --env-id e2e-attached-reservation --port 36493 --verbose` | vllm | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` |
| `rocm serve e2e/oom-launch-model --engine vllm --env-id e2e-attached-reservation --port 45335 --verbose` | vllm | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` |
| `rocm serve e2e/reuse-model --engine vllm --env-id e2e-reuse` | vllm | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | ✅ | `n/a` | `n/a` |
| `rocm serve e2e/reuse-model --engine vllm --env-id e2e-reuse --require-api-key` | vllm | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | ✅ | `n/a` | `n/a` |
| `rocm serve e2e/reuse-model --engine vllm --env-id e2e-reuse --tool-call-parser hermes` | vllm | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | ✅ | `n/a` | `n/a` |
| `rocm serve e2e/reuse-model --engine vllm --env-id e2e-reuse --verbose` | vllm | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | ✅ | `n/a` | `n/a` |
| `rocm serve e2e/reuse-model --engine vllm --env-id e2e-reuse --wait` | vllm | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | ✅ | `n/a` | `n/a` |
| `rocm serve e2e/reuse-model --engine vllm --gpu 99` | vllm | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | `n/a` | `n/a` | ✅ |
| `rocm serve meta-llama/Llama-3.1-8B-Instruct --engine aim` | aim | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm serve meta-llama/Llama-3.1-8B-Instruct --engine-env HF_TOKEN --engine aim` | aim | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | ✅ |
| `rocm serve nonexistent-model-xyz --engine vllm` | vllm | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` |
| `rocm serve qwen --wait --verbose` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm serve qwen-small --managed` | lemonade (default) | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | ✅ | `n/a` | `n/a` | ✅ | ✅ |
| `rocm serve qwen-small --managed` | vllm (default) | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm serve qwen2.5 --engine lemonade` | lemonade | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| `rocm serve qwen2.5 --engine vllm` | vllm | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| `rocm serve sampling-check-model --temperature -1` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm serve some-model --engine lemonade --gpu 99` | lemonade | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | ✅ |
| `rocm serve some-model --host 0.0.0.0` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm serve some-model --host localhost` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm serve some-model --port 0` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm serve some-model --runtime-id therock-release:gfx942 --env-id some-env` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm serve unsloth/Qwen3-0.6B-GGUF:Q4_0 --engine lemonade --gpu auto --no-smoke-test` | lemonade | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | ✅ |
| `rocm serve unsloth/Qwen3-0.6B-GGUF:Q4_0 --engine lemonade --managed` | lemonade | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | `n/a` | ✅ | ✅ |
| `rocm serve unsloth/Qwen3.6-35B-A3B-GGUF:UD-Q4_K_XL --engine lemonade --managed` | lemonade | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | ❌ | `n/a` | `n/a` | ✅ | ✅ |
| `rocm services list` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm services list --all` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm services list --help` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm services list --json` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | ✅ |
| `rocm services logs nope` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm services logs vllm-e2e-cleanup` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm services logs vllm-e2e-follow -f` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm services prune --any-age --yes` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm services prune --older-than-hours 0 --dry-run` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm services prune --older-than-hours 0 --yes` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm services prune --yes` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm services remove nope --yes` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm services remove vllm-e2e-cleanup --force --yes` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm services remove vllm-e2e-cleanup --yes` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm services restart e2e-stopped --yes` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | ✅ |
| `rocm services restart nope --yes` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm services restart vllm-e2e-stop` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm services restart vllm-e2e-stop --yes` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm services stop e2e-mock --yes` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | ✅ |
| `rocm services stop lemonade-e2e-reuse --yes` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | `n/a` | `n/a` | ✅ |
| `rocm services stop lemonade-qwen3-0-6b-gguf-1797908199489 --yes` | n/a | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm services stop lemonade-qwen3-0-6b-gguf-1797908415190 --yes` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ |
| `rocm services stop lemonade-qwen3-0-6b-gguf-1797908903485 --yes` | n/a | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm services stop lemonade-qwen3-0-6b-gguf-1797908961242 --yes` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm services stop lemonade-qwen3-0-6b-gguf-1797909058143 --yes` | n/a | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm services stop lemonade-qwen3-0-6b-gguf-1797909670235 --yes` | n/a | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm services stop lemonade-qwen3-0-6b-gguf-1797909892617 --yes` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm services stop lemonade-qwen3-0-6b-gguf-1797909906415 --yes` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ |
| `rocm services stop lemonade-qwen3-0-6b-gguf-1797909934014 --yes` | n/a | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm services stop lemonade-qwen3-0-6b-gguf-1797911171893 --yes` | n/a | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm services stop lemonade-qwen3-0-6b-gguf-1797911199349 --yes` | n/a | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm services stop lemonade-qwen3-0-6b-gguf-1797912743038 --yes` | n/a | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm services stop lemonade-qwen3-0-6b-gguf-1797913436057 --yes` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm services stop lemonade-qwen3-0-6b-gguf-1797916156255 --yes` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm services stop lemonade-qwen3-0-6b-gguf-1797923020260 --yes` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` |
| `rocm services stop lemonade-qwen3-0-6b-gguf-1797924099626 --yes` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` |
| `rocm services stop lemonade-qwen3-0-6b-gguf-1797925381597 --yes` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm services stop lemonade-qwen3-0-6b-gguf-1797925686969 --yes` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm services stop lemonade-qwen3-5-0-8b-gguf-1797908177023 --yes` | n/a | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm services stop lemonade-qwen3-5-0-8b-gguf-1797908381117 --yes` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ |
| `rocm services stop lemonade-qwen3-5-0-8b-gguf-1797908880895 --yes` | n/a | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm services stop lemonade-qwen3-5-0-8b-gguf-1797908938778 --yes` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm services stop lemonade-qwen3-5-0-8b-gguf-1797909031406 --yes` | n/a | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm services stop lemonade-qwen3-5-0-8b-gguf-1797909627683 --yes` | n/a | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm services stop lemonade-qwen3-5-0-8b-gguf-1797909874173 --yes` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm services stop lemonade-qwen3-5-0-8b-gguf-1797909882501 --yes` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ |
| `rocm services stop lemonade-qwen3-5-0-8b-gguf-1797909917526 --yes` | n/a | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm services stop lemonade-qwen3-5-0-8b-gguf-1797911153123 --yes` | n/a | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm services stop lemonade-qwen3-5-0-8b-gguf-1797911180710 --yes` | n/a | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm services stop lemonade-qwen3-5-0-8b-gguf-1797912724405 --yes` | n/a | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm services stop lemonade-qwen3-5-0-8b-gguf-1797913393386 --yes` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm services stop lemonade-qwen3-5-0-8b-gguf-1797916137605 --yes` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm services stop lemonade-qwen3-5-0-8b-gguf-1797925288723 --yes` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm services stop lemonade-qwen3-5-0-8b-gguf-1797925614107 --yes` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | `n/a` | `n/a` | `n/a` | `n/a` |
| `rocm services stop nope --yes` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm services stop vllm-e2e-cleanup --yes` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm services stop vllm-e2e-stop` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm services stop vllm-e2e-stop --yes` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm services stop vllm-e2e-stop --yes --help` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm services stop vllm-e2e-stop --yes --no-such-flag --help` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm storage remove-downloads` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | ✅ |
| `rocm storage remove-old-installs` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | ✅ |
| `rocm storage report` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm uninstall --dry-run --keep-config --keep-data --keep-cache` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm uninstall --help` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm uninstall --keep-binaries --dry-run` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm uninstall --keep-binaries --dry-run --keep-config --keep-data` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm uninstall --keep-binaries --dry-run --keep-data` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm uninstall --keep-binaries --keep-config --keep-data --keep-cache --dry-run` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | ✅ |
| `rocm uninstall --keep-binaries --keep-data --keep-cache` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | ✅ |
| `rocm uninstall --keep-binaries --keep-data --keep-cache --dry-run` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm uninstall --keep-binaries --keep-data --keep-cache --forc` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm uninstall --keep-binaries --keep-data --keep-cache --force` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm uninstall --keep-binaries --keep-data --keep-cache --yes` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm uninstall --keep-binaries --yes` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm uninstall --keep-binaries --yes --keep-cache` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm uninstall --keep-binaries --yes --keep-config --keep-data` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm uninstall --keep-binaries --yes --keep-data` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm uninstall --yes --keep-binaries` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm update` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm update --apply --dry-run --runtime release-wheel-gfx1200-7-9-0` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `n/a` | ✅ |
| `rocm update --apply --dry-run --runtime release-wheel-next-v1-gfx120x-all-9-0-0` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm update --dry-run` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm update --dry-run --json` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm update --json` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm update --json --timeout-secs 5` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm update --runtime some-runtime` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm version` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rocm what ROCm is installed on this machine?` | n/a | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | `n/a` | ✅ | ✅ | `n/a` | `n/a` |
| `rocm what is the comfyui status` | n/a | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |

<details><summary>Uncovered commands (7)</summary>

- `rocm remote doctor`
- `rocm remote attach`
- `rocm setup status`
- `rocm setup reset`
- `rocm comfyui models-path`
- `rocm automations list`
- `rocm config show`

</details>

### Scenario reference

#### A local server record held by a process rocm cannot query

##### service-unqueryable-remove-force-clears-an-unverified-record

_service-unqueryable-01 - A record whose process cannot be queried is stopped as unverified, refused by remove, and cleared by remove --force_

- Given a local server record whose recorded process cannot be queried
- When the user stops that local server while its process cannot be queried
- Then the CLI reports the stop as not confirmed because the process could not be queried
- And every file belonging to that record is still there
- When the user removes that local server record while its process cannot be queried
- Then the CLI refuses the removal and names the forced removal
- And every file belonging to that record is still there
- When the user prunes every record whatever its age while its process cannot be queried
- Then the CLI leaves the record alone and names the forced removal
- And every file belonging to that record is still there
- When the user force-removes that local server record while its process cannot be queried
- Then the CLI removes the record and says its process could not be queried
- And every file belonging to that record is gone

##### service-unqueryable-force-never-passes-a-running-process

_service-unqueryable-02 - --force is refused for a record whose process is confirmed running_

- Given a local server record whose recorded process is running and whose stop was requested
- When the user force-removes that local server record
- Then the CLI refuses the forced removal because the record does not qualify
- And every file belonging to that record is still there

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

##### automations-tolerates-torn-audit-tail

_automations-06 - Listing automations tolerates a torn audit-log tail_

- Given a fresh CLI configuration
- And the audit event log ends in a torn, unterminated line
- When the user lists automations
- Then the CLI still lists the record before the torn tail

##### automations-audit-log-rotates-at-cap

_automations-07 - A full audit log is set aside and its recent history stays visible_

- Given an audit log that has reached its size cap
- When the user selects a permissions mode
- Then the full audit log is kept aside as its first rotated generation
- And the permissions change starts a fresh audit log
- When the user lists automations
- Then the recent background activity still includes entries from before the rotation

##### automations-review-compaction-keeps-pending

_automations-08 - Approving a proposal trims old review history but keeps older pending proposals_

- Given a pending proposal queued before a long history of reviewed proposals
- When the user approves the newest pending proposal
- Then the CLI confirms the approval
- And only the most recently reviewed proposals are kept
- When the user looks up the older pending proposal
- Then the CLI shows it still pending

##### automations-rotation-chain-shifts-and-drops-oldest

_automations-09 - A further rotation shifts the whole chain and drops the oldest generation_

- Given an audit log already holding a full chain of four rotated generations
- When the user selects a permissions mode
- Then each rotated generation holds what the previous one held
- And the oldest previous generation is gone

##### automations-torn-audit-tail-repaired-when-log-cannot-be-replaced

_automations-10 - A command still records its audit event when the torn audit log cannot be replaced_

- Given the audit event log ends in a torn, unterminated line
- And the audit log's directory takes no new files
- When the user selects a permissions mode
- Then the CLI confirms the permissions mode
- And the CLI prints no warning about the audit log
- And the audit log keeps its earlier record, drops the torn line and records the permissions change

##### automations-helper-stops-when-no-watcher-is-enabled

_automations-11 - The background helper stops on its own once no watcher is enabled_

- Given no automation watcher is enabled
- When the user enables an automation watcher in observe mode
- Then the CLI reports starting the background helper and it is running
- When the user disables the watcher
- Then the CLI confirms the watcher is disabled
- And the background helper stops on its own

##### automations-thermal-stop-not-requeued-behind-newer-proposals

_automations-12 - A repeated thermal alert queues no second stop request while the first waits behind newer proposals_

- Given a fresh CLI configuration
- And the GPU thermal-protection watcher is enabled in propose mode
- And a ready managed model server
- And the automation daemon is running with its local webhook
- When a GPU thermal alert for the server reaches the daemon
- Then one stop request for the server is waiting for review
- When more proposals for other servers are queued after it than the history keeps
- And a GPU thermal alert for the server reaches the daemon again
- Then the daemon records that a stop request is already waiting for the server
- And only one stop request for the server is waiting for review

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
- And a model with tool calling enabled is served in the background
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

##### chat-freeform-yes-plans-once

_chat-10 - A vague request approved with --yes consults the planning assistant once_

- Given a local planning assistant that suggests a different plan each time it is asked
- When the user approves a vague natural-language request with --yes
- Then the planning assistant was asked exactly once
- And the plan shown is the one the planning assistant gave
- And the request is refused rather than run without review

##### chat-assistant-plan-tool-plans-once

_chat-11 - Asking the chat assistant to plan a vague request consults the planning assistant once_

- Given a local chat assistant that hands a vague request to the planning assistant, which suggests a different plan each time it is asked
- When the user asks the chat assistant in one-shot chat for help with a vague request
- Then the planning assistant was asked exactly once
- And the chat reports that the request was planned

##### chat-plan-tool-text-matches-action

_chat-12 - A client asking for a vague request to be planned gets the same plan as text and as action_

- Given a local planning assistant that suggests a different plan each time it is asked
- When a tool-using client asks the CLI to plan a vague request
- Then the planning assistant was asked exactly once
- And the plan text returned is the one the planning assistant gave
- And the action returned is the one the planning assistant gave

##### chat-planning-assistant-cpu-serve-refused

_chat-13 - A plan that serves on the CPU is refused, not shown_

- Given a local planning assistant that suggests serving a model with "--device cpu --managed"
- When the user asks the CLI to plan a vague request
- Then the planning assistant was asked exactly once
- And the CLI plans the request itself and says the planning assistant's plan "cannot request CPU execution; ROCm GPU execution is required"

##### chat-planning-assistant-public-bind-serve-refused

_chat-14 - A plan that binds the server publicly is refused, not shown_

- Given a local planning assistant that suggests serving a model with "--allow-public-bind --managed"
- When the user asks the CLI to plan a vague request
- Then the planning assistant was asked exactly once
- And the CLI plans the request itself and says the planning assistant's plan "cannot request public network binding"

##### chat-planning-assistant-non-local-host-serve-refused

_chat-15 - A plan that binds a non-local host is refused, not shown_

- Given a local planning assistant that suggests serving a model with "--host 0.0.0.0 --managed"
- When the user asks the CLI to plan a vague request
- Then the planning assistant was asked exactly once
- And the CLI plans the request itself and says the planning assistant's plan "cannot request non-local host `0.0.0.0`"

##### chat-planning-assistant-unmanaged-serve-refused

_chat-16 - A plan that serves in the foreground is refused, not shown_

- Given a local planning assistant that suggests serving a model with "--foreground"
- When the user asks the CLI to plan a vague request
- Then the planning assistant was asked exactly once
- And the CLI plans the request itself and says the planning assistant's plan "must request managed serving with --managed"

##### chat-ambiguous-tool-call-refused-before-approval

_chat-17 - A tool call carrying two sets of arguments is refused before any approval prompt_

- Given a running managed model answers a request to start a server with a tool call carrying two sets of arguments
- When the user opens interactive chat
- Then the local endpoint is shown for confirmation
- When the user accepts the local endpoint
- And the user asks the managed model to start a model server
- Then the model is told the tool call was refused
- And no tool approval prompt is displayed
- When the user quits interactive chat
- Then interactive chat exits successfully

##### chat-mcp-call-runs-a-whole-tool-call-request

_chat-18 - A whole tool-call request handed to the CLI runs the tool it names_

- When a tool-using client hands the CLI a whole tool-call request to check a path that exists
- Then the tool reports that path as an existing directory

##### chat-mcp-call-refuses-two-sets-of-arguments

_chat-19 - A direct tool request carrying two sets of arguments is refused and runs nothing_

- When a tool-using client asks the CLI to check a path with a second set of arguments nested inside the first
- Then the CLI refuses the request for its nested arguments
- And no tool result is printed

##### chat-model-question-shows-the-rocm-cli-summary

_chat-20 - Asking what models this machine can run shows the deterministic ROCm CLI summary_

- Given a local chat assistant that answers a model question in words
- When the user asks in one-shot chat which models this machine can run
- Then the chat shows a ROCm CLI summary naming the low-VRAM local assistant

##### chat-cli-reply-escapes-stripped

_chat-21 - The chat CLI shows a reply's hidden text instead of passing on its escape sequences_

- Given a local chat assistant whose reply hides part of itself with terminal escape sequences
- When the user sends a one-shot chat prompt through the CLI
- Then the CLI output carries no terminal escape sequence
- And the hidden part of the reply is shown in plain text

##### chat-assistant-value-unsafe-to-paste-refused

_chat-22 - A folder the chat assistant chose that a Windows shell would split is refused, not offered to paste_

- Given a canonical release pip index fixture and a ROCm 10 pip index fixture
- And a uv is already installed
- And a local chat assistant that asks to install ROCm into a folder whose name holds an ampersand
- When the user asks the chat assistant with ROCm tools a question in one-shot chat
- Then the CLI refuses the assistant's folder and tells the user to supply it themselves
- And no command line holding that folder is offered to paste
- When the user previews that install into the same folder themselves
- Then the dry-run command line names the folder with an ampersand as a single argument

##### chat-assistant-plan-unsafe-to-paste-refused

_chat-23 - A plan for the chat assistant's request that names a folder a Windows shell would split is refused, not shown_

- Given a local chat assistant that asks for a plan to install ROCm into a folder whose name holds an ampersand
- When the user asks the chat assistant with ROCm tools a question in one-shot chat
- Then the CLI refuses the plan for the assistant's request
- And no command line holding that folder is offered to paste

##### chat-context-overflow-is-explained-in-plain-language

_chat-24 - A request larger than the model's context window is explained in plain language_

- Given a running managed model that refuses a request larger than its context window
- When the user opens interactive chat
- Then the local endpoint is shown for confirmation
- When the user accepts the local endpoint
- And the user sends a message to the managed model
- Then the user is told the request is larger than the model's context window and what counts toward it
- And none of the provider's wire detail is shown
- When the user quits interactive chat
- Then interactive chat exits successfully

##### chat-talks-to-the-served-model-not-the-first-listed

_chat-25 - The chat talks to the served model, not the first one the server lists_

- Given a running managed model whose server lists another model first
- When the user opens interactive chat
- Then the local endpoint is shown for confirmation
- When the user accepts the local endpoint
- And the user sends a message to the managed model
- Then the chat request names the model the service was launched with
- When the user quits interactive chat
- Then interactive chat exits successfully

##### chat-local-ready-other-server-is-named

_chat-26 - A ready server that is not the built-in assistant is named, with the command that uses it_

- Given a model is being served
- And the model is registered with the CLI
- When the user sends a one-shot chat prompt through the CLI without naming a model
- Then the CLI fails and nothing is printed to standard output
- And the CLI says a local server is running and prints the chat command naming that model
- And the served model never received the prompt
- When the user runs the chat command the CLI printed
- Then the CLI prints the assistant's reply
- And the served model received the prompt

##### chat-local-no-server-fails

_chat-27 - With no local server running the chat CLI fails and says no local assistant is running_

- When the user sends a one-shot chat prompt through the CLI without naming a model
- Then the CLI fails and nothing is printed to standard output
- And the CLI says on stderr that no local assistant is running yet

##### chat-local-ready-other-server-with-tools

_chat-28 - With ROCm tools and a ready server that is not the built-in assistant, the advice drops --tools and says why_

- Given a model is being served
- And the model is registered with the CLI
- When the user sends a one-shot chat prompt with ROCm tools through the CLI without naming a model
- Then the CLI fails and nothing is printed to standard output
- And the CLI offers a chat command for that model without --tools and says why
- And the served model never received the prompt

##### chat-local-unserved-model-lists-ready-servers

_chat-29 - Naming a model no ready server serves lists the servers that are ready_

- Given a model is being served
- And the model is registered with the CLI
- When the user sends a one-shot chat prompt through the CLI naming a model no server serves
- Then the CLI fails and nothing is printed to standard output
- And the CLI says no ready server serves that model and lists the ready one
- And the served model never received the prompt

##### chat-local-tools-ignores-a-ready-model

_chat-30 - With ROCm tools and --model naming a ready server, the advice says --tools uses only the built-in assistant_

- Given a model is being served
- And the model is registered with the CLI
- When the user sends a one-shot chat prompt with ROCm tools through the CLI naming the served model
- Then the CLI fails and nothing is printed to standard output
- And the CLI says --tools uses only the built-in assistant, not that no model was given
- And the CLI offers a chat command for that model without --tools and says why
- And the served model never received the prompt

##### chat-names-the-connected-model

_chat-31 - The chat names the model it is connected to_

- Given a running managed model is available locally
- When the user opens interactive chat
- Then the local endpoint is shown for confirmation
- When the user accepts the local endpoint
- Then the chat names the model that is answering
- When the user quits interactive chat
- Then interactive chat exits successfully

##### chat-interactive-notes-unapplied-provider-flag

_chat-32 - Interactive chat says --provider is not applied and how to switch_

- Given interactive chat uses an offline assistant
- When the user opens interactive chat naming the Anthropic provider
- And the user quits interactive chat
- Then interactive chat exits successfully
- And the terminal shows that --provider was not applied and how to switch

##### chat-local-engine-switch-renames-the-tab

_chat-33 - Detecting and accepting a different local engine renames the tab to that engine's model_

- Given a running managed model is available locally
- When the user opens interactive chat
- Then the local endpoint is shown for confirmation
- When the user accepts the local endpoint
- Then the chat names the model that is answering
- Given a different local engine is now available
- When the user detects and accepts a local engine
- Then the chat names the newly connected model
- When the user quits interactive chat
- Then interactive chat exits successfully

##### chat-unreported-model-is-captioned-as-unresolved

_chat-34 - An endpoint that never reports a model is captioned as unreported_

- Given a local endpoint that never reports which model it is serving
- When the user opens interactive chat
- Then the local endpoint is shown for confirmation
- When the user accepts the local endpoint
- Then the chat captions the connection as a model the endpoint never named
- When the user shrinks the terminal until the chat title narrows
- Then the chat's caption narrows but still never names a model
- When the user quits interactive chat
- Then interactive chat exits successfully

##### chat-long-model-name-is-shortened-not-dropped

_chat-35 - A model name too long for the terminal is shortened rather than dropped_

- Given a running managed model whose name is longer than the chat panel is wide
- When the user opens interactive chat
- Then the local endpoint is shown for confirmation
- When the user accepts the local endpoint
- Then the chat names a shortened form of the model, not its full name
- When the user quits interactive chat
- Then interactive chat exits successfully

##### chat-stopped-model-reported-on-return

_chat-36 - Returning to the Chat view reports a model that stopped while the user was away_

- Given a local model server started outside the CLI
- When the user opens interactive chat
- Then the local endpoint is shown for confirmation
- When the user accepts the local endpoint
- And the served model stops
- And the user leaves the Chat view and returns to it
- Then the Chat view reports that the model is no longer served
- When the user quits interactive chat
- Then interactive chat exits successfully

##### chat-stopped-model-refuses-the-message

_chat-37 - A message to a stopped model is refused rather than failing against it_

- Given a local model server started outside the CLI
- When the user opens interactive chat
- Then the local endpoint is shown for confirmation
- When the user accepts the local endpoint
- And the served model stops
- And the user leaves the Chat view and returns to it
- And the user sends a message to the stopped model
- Then the user is told the model is no longer served and how to reconnect
- When the user quits interactive chat
- Then interactive chat exits successfully

##### chat-stopped-model-refuses-the-slash-command

_chat-38 - A /chat command to a stopped model is refused like any other message_

- Given a local model server started outside the CLI
- When the user opens interactive chat
- Then the local endpoint is shown for confirmation
- When the user accepts the local endpoint
- And the served model stops
- And the user leaves the Chat view and returns to it
- And the user sends a message to the stopped model with the /chat command
- Then the user is told the model is no longer served and how to reconnect
- When the user quits interactive chat
- Then interactive chat exits successfully

##### chat-one-shot-context-overflow-is-explained-in-plain-language

_chat-39 - A one-shot request larger than the model's context window is explained in plain language_

- Given a running managed model that refuses a request larger than its context window
- When the user sends a one-shot chat prompt through the CLI to the refusing model
- Then the CLI fails and nothing is printed to standard output
- And the one-shot chat error says the request is larger than the model's context window and what counts toward it
- And the one-shot chat error shows none of the provider's wire detail

#### ComfyUI install reports progress, makes failures actionable and preserves the runtime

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
- And rocm-cli's saved record of the ComfyUI it started cannot be parsed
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

##### comfyui-install-preserves-the-rocm-runtime

_comfyui-14 - Installing ComfyUI does not replace the ROCm runtime with a CUDA one_

- Given a machine with a managed ROCm runtime
- And the runtime has torch
- When the user installs ComfyUI without choosing a runtime
- Then the ComfyUI install succeeds
- And ComfyUI's dependencies were installed into the runtime
- And the runtime's torch stack is unchanged
- And no nvidia-* packages were added to the runtime

##### comfyui-install-finds-the-runtime-setup-created

_comfyui-15 - A ComfyUI install preview finds the runtime setup created without writing the registry_

- Given a ready ROCm runtime that setup created and the registry has forgotten
- When the user previews a ComfyUI install without choosing a runtime
- Then the preview selects that runtime
- And the runtime registry still has no entry for it

##### comfyui-install-restores-the-runtime-setup-created

_comfyui-16 - A ComfyUI install restores the registry entry of the runtime setup created_

- Given a ready ROCm runtime that setup created and the registry has forgotten
- And a ComfyUI checkout that needs nothing beyond the runtime's torch stack
- When the user installs ComfyUI without choosing a runtime
- Then the install uses the runtime setup created
- And the runtime registry has an entry for it again

##### comfyui-install-preview-command-works-as-printed

_comfyui-17 - The install command a ComfyUI install preview prints works from the state the preview left_

- Given a ready ROCm runtime that setup created and the registry has forgotten
- And a ComfyUI checkout that needs nothing beyond the runtime's torch stack
- When the user previews a ComfyUI install without choosing a runtime
- Then the runtime registry still has no entry for it
- When the user runs the install command the preview printed
- Then the install uses the runtime setup created
- And the runtime registry has an entry for it again

##### comfyui-install-reports-a-registry-it-cannot-write

_comfyui-18 - The install command a ComfyUI install preview prints reports a registry that cannot take the runtime back_

- Given a ready ROCm runtime that setup created and the registry has forgotten
- And a ComfyUI checkout that needs nothing beyond the runtime's torch stack
- And the runtime registry cannot be written
- When the user previews a ComfyUI install without choosing a runtime
- Then the preview selects that runtime
- When the user runs the install command the preview printed
- Then the install is refused because the runtime's registry entry could not be restored
- And the runtime registry is as it was

##### comfyui-install-uses-the-ready-runtime-beside-an-unusable-setup-runtime

_comfyui-19 - A setup runtime that is no longer usable does not stop a ComfyUI install that has one ready runtime_

- Given a ready ROCm runtime in the registry
- And a setup folder whose runtime is no longer usable
- When the user previews a ComfyUI install without choosing a runtime
- Then the preview selects the registered runtime
- And the runtime registry holds only the registered runtime

##### comfyui-unreadable-run-record-keeps-status-logs-and-stop-working

_comfyui-20 - ComfyUI status, logs and stop keep working when rocm-cli's record of the ComfyUI it started cannot be parsed_

- Given ComfyUI is installed into a ROCm runtime rocm-cli manages
- And a run log saved when rocm-cli started that ComfyUI
- And rocm-cli's saved record of the ComfyUI it started cannot be parsed
- And nothing answers on ComfyUI's default address
- When the user checks ComfyUI status
- Then status says it cannot tell whether the ComfyUI rocm-cli started is running
- When the user asks in plain words for ComfyUI's status
- Then the answer says it cannot tell whether ComfyUI is running and does not advise starting it
- When the user reads the ComfyUI logs
- Then the logs show that run log
- When the user runs the stop that status advised
- Then stop says it stopped nothing and set the unreadable record aside
- And ComfyUI status no longer reports an unreadable record

##### comfyui-unreadable-run-record-kept-while-something-answers

_comfyui-21 - ComfyUI stop keeps an unreadable record while something answers on ComfyUI's default address_

- Given rocm-cli's saved record of the ComfyUI it started cannot be parsed
- And something answers on ComfyUI's default address
- When the user checks ComfyUI status
- Then status says something answers there and advises stopping it before running stop again
- When the user asks the assistant about ComfyUI while no assistant model is running
- Then the assistant's summary says it cannot tell whether ComfyUI is running and why
- When the user stops ComfyUI while its record cannot be parsed
- Then stop fails, keeps the record and says to stop what answers there first
- Given what answered on ComfyUI's default address has stopped
- When the user stops ComfyUI while its record cannot be parsed
- Then stop says it stopped nothing and set the unreadable record aside
- And ComfyUI status no longer reports an unreadable record

##### comfyui-assistant-summary-running-outside-rocm-cli

_comfyui-22 - The assistant's summary calls a ComfyUI rocm-cli did not start running_

- Given something answers on ComfyUI's default address
- When the user asks the assistant about ComfyUI while no assistant model is running
- Then the assistant's summary says ComfyUI is running but was not started by rocm-cli

##### comfyui-install-keeps-the-triton-the-runtime-holds

_comfyui-23 - A ComfyUI install keeps the triton a runtime holds when torch requires another_

- Given a ready ROCm runtime with a ComfyUI checkout pending dependencies
- And the runtime holds torch 2.14.0 and a triton other than the one torch requires
- And ComfyUI's requirements ask for a triton version
- And the ComfyUI dependency install with uv records its arguments and succeeds
- When the user installs ComfyUI
- Then the CLI succeeds
- And uv was told to hold the runtime's torch stack and take its installed triton as torch's requirement
- And the install log records the requirement the override replaced

##### comfyui-runs-on-the-amd-gpu-and-draws-a-picture

_comfyui-24 - ComfyUI started on the managed ROCm runtime runs on the AMD GPU and draws a picture_

- Given a machine with a managed ROCm runtime
- When the user installs ComfyUI without choosing a runtime
- Then the ComfyUI install succeeds
- And the install output reports a ready AMD GPU and names rocm comfyui start as the next step
- When the checkpoint for the picture workflow is placed in ComfyUI's models folder
- And the user starts ComfyUI on a free local port without opening a browser
- Then the start output reports a ready AMD GPU, the address asked for and no browser opened
- And ComfyUI's HTTP endpoint answers and reports an AMD GPU rather than only a CPU
- And ComfyUI status says it is running at that address
- And ComfyUI's logs show a saved app log
- And ComfyUI lists the checkpoint the picture workflow loads
- When the user has ComfyUI draw the picture through its HTTP API
- Then ComfyUI returned a picture
- When the user stops ComfyUI
- Then ComfyUI no longer answers and rocm-cli reports it stopped

##### comfyui-gpu-check-that-never-finishes-ends-start

_comfyui-25 - A GPU check that never finishes ends `rocm comfyui start` with an error and leaves nothing running_

- Given ComfyUI is installed into a ROCm runtime rocm-cli manages
- And the Python ComfyUI runs on never finishes the GPU check
- And the GPU check is given 3 seconds to finish
- When the user starts ComfyUI on a free local port and waits for the command to end
- Then start ends with an error saying the GPU check did not finish within 3 seconds
- And the Python that was checking the GPU was ended
- And rocm-cli saved no record of a started ComfyUI and nothing answers on that port
- When the user runs the command the error named
- Then that command succeeds and says whether the AMD GPU is detected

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

##### config-unreadable-settings-not-guessed

_config-09 - A settings file the CLI cannot read stops it instead of hiding the user's runtimes_

- Given the CLI's settings file was cut short just after it recorded a custom ROCm folder holding an installed runtime
- When the user checks the CLI version without naming a data folder
- Then the CLI refuses, naming the settings file, the recorded folder and how to recover
- And the settings file is left exactly as it was
- When the user opens the CLI with the data folder the refusal suggested
- Then the CLI keeps its data in the recorded folder, on default settings
- And the settings file is left exactly as it was
- When the user changes a setting with the data folder the refusal suggested
- Then the CLI refuses to change the setting, naming the settings file to rename
- And the settings file is left exactly as it was
- When the user renames the settings file as the refusal said and opens the CLI without naming a data folder
- Then the CLI keeps its data in its default folder
- When the user lists runtimes with the data folder the refusal suggested
- Then the runtime installed in the recorded folder is listed

##### config-save-keeps-a-private-settings-file-private

_config-10 - Changing a setting keeps a private settings file private_

- Given a settings file that only its owner can read
- When the user turns telemetry off
- Then the CLI confirms the telemetry mode and states the policy
- And the settings file is still readable only by its owner
- And the settings file records telemetry as off

##### config-save-keeps-a-linked-settings-file-linked

_config-11 - Changing a setting through a linked settings file keeps the link_

- Given a settings file that is a link to a file kept elsewhere
- When the user turns telemetry off
- Then the CLI confirms the telemetry mode and states the policy
- And the settings file is still a link to that file
- And the linked-to file records telemetry as off

##### config-concurrent-changes-all-kept

_config-12 - Settings changed by commands running at the same time are all kept_

- Given a fresh CLI configuration
- When seven commands change different settings over and over at the same time
- Then every one of those commands succeeded
- And no command found a change it had made undone
- And the settings file keeps the last value each command set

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

_diagnose-34 - A tool can read the catalog without parsing prose, and the shared exit code 2 can be told apart_

- When a tool asks the CLI for its catalog in machine-readable form
- Then the catalog names every entry and what the CLI does with each
- And it gives the meaning of every exit code the CLI can return
- And asking for a fix it does not offer exits with the code the catalog describes for that
- And a malformed command line exits with that same code, as the catalog warns, and is told apart by its message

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

##### diagnose-stale-repos-advice-names-the-driver-reinstall

_diagnose-42 - Stale repo advice on Ubuntu 24.04 names the planted repo files and a driver reinstall that exists_

- Given an Ubuntu 24.04 machine with two stale ROCm repo files
- When the user diagnoses that machine with a stale repo symptom
- Then the stale repo cause names both planted repo files and the driver reinstall command
- And the advised driver reinstall command accepts the flags it is advised with

##### diagnose-msvc-verify-line-text-is-powershell-safe

_diagnose-43 - The lines printed for the MSVC runtime fix avoid the constructs known to break in Windows PowerShell, and the verify line is a PowerShell command_

- Given a user who has chosen the fix for the missing MSVC runtime
- When the user previews that fix without applying it
- Then the printed commands and verify line avoid the constructs known to break in Windows PowerShell
- And the printed verify command is a PowerShell command that selects FileVersion

##### diagnose-override-fix-lines-are-powershell-safe

_diagnose-44 - The lines printed for the GPU override fix avoid the constructs known to break in Windows PowerShell_

- Given a user who has chosen the fix for the GPU override
- When the user previews that fix without applying it
- Then the printed commands and verify line avoid the constructs known to break in Windows PowerShell
- And the printed Linux verify line reads the override without needing Python
- And the printed notes say a stock Linux install has python3 and not python

##### diagnose-path-fix-lines-are-powershell-safe

_diagnose-45 - The lines printed for the PATH fix avoid the constructs known to break in Windows PowerShell_

- Given a user who has chosen the fix for ROCm missing from PATH
- When the user previews that fix without applying it
- Then the printed commands and verify line avoid the constructs known to break in Windows PowerShell
- And the printed Linux verify line shows the GPU without needing a compiler
- And the printed notes say a runtime-only Linux install has no hipcc

##### diagnose-override-verify-line-names-python3

_diagnose-46 - The verify line printed for the GPU override cause reads the override and uses python3_

- Given a Linux machine whose shell has a GPU override set
- When the user diagnoses that machine with a page fault symptom
- Then the override cause prints a verify line that reads the override and checks torch with python3

##### diagnose-path-verify-line-is-rocminfo-alone

_diagnose-47 - The verify line printed for the PATH cause is rocminfo alone, with no hipcc_

- Given a simulated Linux machine with ROCm missing from PATH
- When the user diagnoses that machine with a rocminfo not found symptom
- Then the PATH cause prints a verify line that shows the GPU with rocminfo alone

##### diagnose-windows-hip-sdk-advice-follows-the-inspection

_diagnose-48 - On Windows the diagnosis lists the HIP SDK cause only when the inspection finds something that needs it_

- Given a machine with an AMD GPU
- When the user diagnoses this machine in machine-readable form, with no symptom
- Then the diagnosis lists the HIP SDK cause only when the inspection finds something that needs it

##### diagnose-model-gguf-is-estimated-from-its-header-not-judged

_diagnose-49 - A GGUF outside the catalog is sized from its header and reported as an estimate, not a verdict_

- Given a user asking about a small GGUF file on this machine
- When the user asks the CLI whether that file would run at 2048 tokens with a q8_0 KV cache, in machine-readable form
- Then the answer is an estimate under its own outcome, and the verdict stays undetermined
- And the estimate sizes the file's weights and its KV cache at that context
- And a machine that measured its GPU is told whether the estimate fits, and one that could not is told why

##### diagnose-model-gguf-estimate-is-labelled-in-the-text-report

_diagnose-50 - The text report labels a GGUF estimate as an estimate and never calls the file ready or blocked_

- Given a user asking about a small GGUF file on this machine
- When the user asks the CLI whether that file would run at 2048 tokens with a q8_0 KV cache, in human-readable form
- Then the report is labelled an estimate, or undetermined with the figures, and is never ready or blocked

##### diagnose-report-never-reaches-the-hub-for-a-model

_diagnose-51 - A prepared problem report never asks the hub about a model_

- Given a Hugging Face endpoint that records every request made to it
- When the user asks the CLI to prepare a problem report that names a model on that endpoint
- Then no request reached the endpoint
- And the CLI says the model was ignored rather than assessed
- When the user asks the CLI the same model question without preparing a report
- Then the endpoint was asked about the model
- And the CLI does not say the model was ignored

##### diagnose-a-projector-named-exactly-is-answered-as-a-projector

_diagnose-52 - Naming a model's multimodal projector says what it is and names the model_

- Given a Hugging Face repository that holds a model and its multimodal projector
- When the user asks the CLI whether the projector file would run, naming it exactly
- Then the CLI says the file is a multimodal projector and names the model file instead
- And the endpoint was asked only for the repository's file list

##### diagnose-context-options-need-a-model

_diagnose-53 - The context options are refused without a model to apply them to_

- When the user asks the CLI for a context size or a KV cache type without naming a model
- Then the CLI refuses each as a usage error that names --model

##### diagnose-context-options-do-not-apply-to-a-curated-model

_diagnose-54 - A curated model is told the context options do not apply to it_

- When the user asks the CLI whether the smallest curated model would run at 8192 tokens, in machine-readable form
- Then the answer says the context options do not apply to a curated recipe, and carries no estimate

##### diagnose-a-missing-gguf-path-is-a-path-to-check

_diagnose-55 - A GGUF path that does not exist is answered as a path to check, not a model to report_

- When the user asks the CLI whether a GGUF file that does not exist would run, in machine-readable form
- Then the answer says the file could not be opened and offers no upstream route
- And the plan is to ask again about that path

##### diagnose-a-bare-repository-with-a-context-size-sizes-every-quantization

_diagnose-56 - A bare repository with a context size sizes every quantization at that size_

- Given a Hugging Face repository publishing three quantizations and a multimodal projector
- When the user asks the CLI about a repository with no quantization at 8192 tokens, in machine-readable form
- Then every quantization was sized at 8192 tokens

##### diagnose-a-quantization-that-matches-nothing-lists-every-gguf

_diagnose-57 - A quantization that matches nothing lists the repository's files, projectors marked_

- Given a Hugging Face repository that holds a model and its multimodal projector
- When the user asks the CLI about a quantization the repository does not hold
- Then the CLI says nothing matches and lists the model and the projector, marked as a projector

##### diagnose-report-names-the-cli-version

_diagnose-58 - A problem report names the CLI version that rocm version prints_

- Given a simulated Linux machine whose only GPU is a released one
- When the user asks the CLI what that machine's report would carry in machine-readable form
- Then the report names the CLI version that `rocm version` leads with

##### diagnose-a-piped-paste-is-diagnosed-as-pasted

_diagnose-59 - A pasted error piped to the diagnosis is diagnosed the same as if it had been passed safely_

- Given a pasted error containing quotes, a command substitution and a leading minus sign
- When the user pipes it to the diagnosis instead of passing it as an argument
- Then the diagnosis matches the same failure modes as the same text passed safely as an argument

##### diagnose-a-paste-at-the-terminal-is-explained-and-diagnosed

_diagnose-60 - Pasting the error at the terminal is explained, and the paste is diagnosed when the user ends it_

- Given a pasted error containing quotes, a command substitution and a leading minus sign
- When the user asks to paste the error at the terminal, pastes it and ends it as told
- Then the CLI told the user how to end the paste
- And the terminal shows the whole report the same text passed safely as an argument gets

##### diagnose-an-unreadable-error-file-is-a-usage-error

_diagnose-61 - An error file that cannot be read, or is not text, is refused as a usage error_

- Given an error file that does not exist and one that is not text
- When the user asks the CLI to diagnose the error in each file
- Then each is refused as a usage error that names the file and says why
- And nothing is diagnosed

##### diagnose-json-says-which-causes-the-paste-contributed-to

_diagnose-62 - A tool can tell which causes the pasted error contributed to_

- Given a machine with a known misconfiguration in its environment
- And a pasted error that describes a different failure
- When the user asks for a diagnosis with that paste, in machine-readable form
- Then the paste is reported as not contributing to the misconfiguration on the machine
- And the paste is reported as contributing to the cause it describes

##### diagnose-text-marks-causes-the-paste-did-not-contribute-to

_diagnose-63 - The human-readable diagnosis marks a cause the pasted error did not contribute to_

- Given a machine with a known misconfiguration in its environment
- And a pasted error that describes a different failure
- When the user asks for a diagnosis with that paste
- Then the misconfiguration on the machine is marked as found from the host alone
- And the cause the pasted error describes carries no such mark

##### diagnose-without-a-paste-credits-no-cause-to-one

_diagnose-64 - Without a pasted error no cause is credited to one, and none is marked_

- Given a machine with a known misconfiguration in its environment
- When the user asks for a diagnosis without pasting an error, in machine-readable form
- Then every listed cause is reported as not contributed to by a paste
- When the user asks for a diagnosis without pasting an error
- Then no listed cause is marked as found from the host alone

##### diagnose-render-group-verify-line-shows-who-owns-the-gpu-device

_diagnose-65 - The verify line printed for the render-group fix shows who owns the GPU compute device_

- Given a user who has chosen the fix for a missing render group
- When the user previews that fix without applying it
- Then the printed verify line checks the user belongs to the group that owns the GPU compute device, and shows that group

##### diagnose-wheel-mismatch-fix-names-the-release-it-compares

_diagnose-66 - The fix for a mismatched framework wheel names the part of the version it compares_

- Given a user who has chosen the fix for a framework wheel built for another ROCm release
- When the user previews that fix without applying it
- Then the printed title names the X.Y release, not the major version

##### diagnose-wheel-mismatch-cause-names-the-release-it-compares

_diagnose-67 - Diagnosing a failed load of the ROCm runtime library names the release the framework and the system must share_

- When the user diagnoses this machine with a ROCm runtime library load failure
- Then the wheel mismatch cause and its plan name the X.Y release, not the major version

##### diagnose-fix-command-timeout-says-change-may-be-partial

_diagnose-68 - A fix whose helper command never finishes says the change may be partial and how to check it_

- Given a user who has approved a fix whose helper command never finishes
- When the user asks the CLI to apply the approved fix
- Then the CLI reports on stderr, with exit code 4, that the helper was stopped after a minute, how to check the change and which fix to re-run
- And the CLI claims neither that the change was made nor that nothing changed
- And the helper was asked to add the user to the render and video groups

##### diagnose-fix-override-aborts-on-unreadable-user-scope

_diagnose-69 - Clearing the GPU override stops when the saved value cannot be read, instead of calling it gone_

- Given a Windows host where PowerShell cannot be found
- And a user who has chosen the fix for the GPU override
- When the user asks the CLI to apply the approved fix
- Then the CLI stops with exit code 4, saying it could not read the saved override and that nothing was changed
- And the CLI does not report the override as already gone

##### diagnose-fix-igpu-aborts-on-unreadable-user-scope

_diagnose-70 - A dry run of the discrete-GPU pin that cannot read the saved device setting stops with exit code 4 and previews no change_

- Given a Windows host where PowerShell cannot be found
- And a user who has chosen the fix that hides the integrated GPU
- When the user previews that fix for the second GPU
- Then the CLI stops with exit code 4, saying it could not read the saved device setting and that nothing was changed
- And the fix's catalog entry is printed, but not the device setting it would save

##### diagnose-named-engine-matches-the-paste-unedited

_diagnose-71 - A pasted vLLM error is matched as vLLM's when the user names the engine, and not edited_

- Given a user who pasted a vLLM out-of-memory error that does not name vLLM
- When the user asks the CLI to diagnose that symptom, naming vLLM as the engine it came from
- Then the diagnosis identifies the vLLM startup OOM
- And the symptom in the report is exactly what the user pasted

##### diagnose-named-engine-is-recorded-in-the-report

_diagnose-72 - The report says which engine the user named and keeps the paste as given_

- Given a user who pasted a vLLM out-of-memory error that does not name vLLM
- When the user asks the CLI to diagnose that symptom, naming vLLM as the engine it came from
- Then the report says the user named vLLM as the source of the symptom
- And the symptom in the report is exactly what the user pasted

##### diagnose-unknown-engine-is-refused

_diagnose-73 - Naming an engine the diagnosis cannot tell apart is refused_

- Given a user who pasted a vLLM out-of-memory error that does not name vLLM
- When the user asks the CLI to diagnose that symptom, naming an engine the diagnosis does not know
- Then the CLI refuses the engine, names the ones it accepts, and diagnoses nothing

##### diagnose-named-engine-paste-stays-out-of-the-report

_diagnose-74 - A report asked for with a named engine carries nothing the user pasted_

- Given a simulated Linux machine whose only GPU is a released one
- And a user who pasted a vLLM error that names their own machine
- When the user asks the CLI what a report would carry, naming vLLM as the engine the error came from
- Then the CLI either shows the whole report or says why it will not prepare one
- And the CLI states that nothing has been sent
- And nothing the user pasted appears in what the CLI printed

##### diagnose-named-engine-takes-a-piped-paste

_diagnose-75 - A vLLM error piped to the diagnosis is taken as vLLM's when the user names the engine_

- Given a user who pasted a vLLM out-of-memory error that does not name vLLM
- When the user pipes it to the diagnosis, naming vLLM as the engine it came from
- Then the report says the user named vLLM as the source of the symptom
- And the symptom in the report is exactly what the user pasted

##### diagnose-named-engine-is-stated-in-the-text-report

_diagnose-76 - The text report names the engine and says the symptom was read as that engine's_

- Given a user who pasted a vLLM out-of-memory error that does not name vLLM
- When the user asks the CLI to diagnose that symptom as text, naming vLLM as the engine it came from
- Then the report says the symptom was read as vLLM's, and the vLLM out-of-memory cause is reported

##### diagnose-named-engine-without-an-entry-says-it-changed-nothing

_diagnose-77 - On a machine with no entry for the named engine, the text report says the flag changed nothing_

- Given a user who pasted a vLLM out-of-memory error that does not name vLLM
- When the user asks the CLI to diagnose that symptom as text, naming vLLM as the engine it came from
- Then the report says no entry for vLLM exists on this OS, and the diagnosis is the one without the flag

##### diagnose-named-engine-json-is-ascii-and-keeps-the-paste

_diagnose-78 - A pasted error with non-ASCII text is printed as ASCII JSON and reads back unchanged_

- Given a user whose pasted vLLM error contains non-ASCII text, saved to a file
- When the user asks the CLI to diagnose that file in machine-readable form, naming vLLM as the engine
- Then every byte the CLI printed is ASCII
- And the symptom in the report reads back exactly as the file held it

##### diagnose-named-engine-claims-no-match-for-an-unrelated-paste

_diagnose-79 - Naming vLLM for an error that is not vLLM's says how it was read and reports no vLLM cause_

- Given a user who pasted a Python error that has nothing to do with vLLM
- When the user asks the CLI to diagnose that symptom as text, naming vLLM as the engine it came from
- Then the report says the symptom was read as vLLM's, and no vLLM cause is reported

##### diagnose-recognises-a-vllm-extension-load-failure

_diagnose-80 - A vLLM compiled extension that failed to load is recognised from its error text_

- Given a user who hit a vLLM compiled-extension load failure
- When the user asks the CLI to diagnose that symptom in machine-readable form
- Then the CLI reports the vLLM compiled-extension load failure as an established cause
- And the CLI can act on the fix named for the vLLM compiled-extension load failure

##### diagnose-model-an-apu-is-measured-on-its-shared-pool

_diagnose-81 - An integrated GPU is judged on the pool it allocates from, not its carve-out_

- Given a machine whose only GPU shares system memory, with the pool it may use readable
- And a user asking about the smallest curated model
- When the user asks the CLI whether that model would run, in machine-readable form
- Then the memory the answer was reached against is the shared pool, not the carve-out
- And the model is reported as degraded, because the pool is shared rather than set aside

##### diagnose-model-an-unreadable-shared-pool-is-said-not-guessed

_diagnose-82 - An integrated GPU whose pool cannot be read is told so, not given a number_

- Given a machine whose only GPU shares system memory, with the pool it may use unreadable
- And a user asking about the smallest curated model
- When the user asks the CLI whether that model would run, in machine-readable form
- Then the CLI reports that it could not determine the answer
- And the reason given is that the shared pool could not be read, and no memory figure is claimed

##### diagnose-model-a-discrete-card-is-never-credited-with-the-aperture

_diagnose-83 - A discrete GPU is judged on its own VRAM, never on the system-memory aperture_

- Given a machine whose only GPU is a discrete card that also reports a system-memory aperture
- And a user asking about the smallest curated model
- When the user asks the CLI whether that model would run, in machine-readable form
- Then the memory the answer was reached against is the card's own VRAM alone

##### diagnose-model-two-amd-cards-leave-the-pool-unattributable

_diagnose-84 - An integrated GPU beside a second AMD card is credited with neither pool_

- Given a machine whose integrated GPU shares system memory beside a second AMD card
- And a user asking about the smallest curated model
- When the user asks the CLI whether that model would run, in machine-readable form
- Then the CLI reports that it could not determine the answer
- And neither card's aperture is offered as the pool the model would use

##### diagnose-model-a-cpu-only-recipe-is-not-softened-by-a-pool-it-never-uses

_diagnose-85 - A CPU-only recipe is not softened by a shared pool it never allocates from_

- Given a machine whose only GPU shares system memory, with the pool it may use readable
- And a recipe catalog offering the smallest curated model CPU-only beside a copy that needs the GPU
- When the user asks the CLI whether the CPU-only recipe would run, in machine-readable form
- Then the model is reported ready, with no GPU evidence and nothing to remediate
- When the user asks the CLI whether the copy that needs the GPU would run, in machine-readable form
- Then the model is reported as degraded, because the pool is shared rather than set aside

##### diagnose-model-a-gguf-estimate-says-its-pool-is-shared

_diagnose-86 - A GGUF estimate on an integrated GPU is told the figure is a shared ceiling, not free memory_

- Given a machine whose only GPU shares system memory, with the pool it may use readable
- And a user asking about a small GGUF file on this machine
- When the user asks the CLI whether that file would run at 2048 tokens with a q8_0 KV cache, in machine-readable form
- Then the estimate is compared against the shared pool's ceiling, and says the pool is shared

##### diagnose-model-a-gguf-text-estimate-says-its-pool-is-shared

_diagnose-87 - The text report of a GGUF estimate on an integrated GPU is labelled and says the pool is shared_

- Given a machine whose only GPU shares system memory, with the pool it may use readable
- And a user asking about a small GGUF file on this machine
- When the user asks the CLI whether that file would run at 2048 tokens with a q8_0 KV cache, in human-readable form
- Then the text report compares the estimate with the shared pool's ceiling and says the pool is shared
- And the report is labelled an estimate, or undetermined with the figures, and is never ready or blocked

##### diagnose-wsl-usual-shared-memory-is-not-reported-short

_diagnose-88 - A WSL machine with its usual shared memory is not told it is short, and the fix explains what WSL2 gives it_

- Given a WSL machine whose shared memory is the usual half of its memory
- When the user asks for a diagnosis without pasting an error, in machine-readable form
- Then the shared memory allowance is not reported as too small
- When the user asks the CLI to apply the fix for a shared memory allowance that is too small
- Then the CLI explains that it will not make the change itself
- And nothing on the machine is changed
- And this machine's shared memory allowance is what it was
- And the reason the fix gives says WSL2 normally gives half the VM's memory

##### diagnose-runs-before-a-failure-and-installs-nothing

_diagnose-89 - A user who has hit no failure is told to diagnose anyway, and the diagnosis finds a misconfiguration and installs nothing_

- Given a machine with a known misconfiguration in its environment
- When the user asks how to diagnose this machine
- Then the help says the machine can be diagnosed before anything has failed, and that only a fix changes it
- When the user diagnoses the machine without describing a failure
- Then the misconfiguration on the machine is reported, with a fix to apply
- And the CLI's own settings and installs are left as they were

##### diagnose-a-gpu-the-program-cannot-reach-is-ranked-first

_diagnose-90 - A GPU the program cannot reach is ranked first and named as the next step_

- Given a container on a WSL machine that was started without the GPU
- And a user whose vLLM server ran out of GPU memory
- When the user asks the CLI to diagnose that symptom on that machine
- Then the cause ranked first is that the GPU is not exposed to the container, above the out-of-memory finding that scores higher
- And the closing advice names that cause, and the CLI accepts the fix it names on that machine

##### diagnose-model-an-apu-with-no-memory-telemetry-is-still-measured

_diagnose-91 - An integrated GPU whose memory nothing reports is still judged on the pool it shares_

- Given a machine whose only GPU shares system memory and reports no memory telemetry
- And a user asking about the smallest curated model
- When the user asks the CLI whether that model would run, in machine-readable form
- Then the memory the answer was reached against is the pool the GPU shares
- And the model is reported as degraded, because the pool is shared rather than set aside

##### diagnose-render-group-not-offered-for-a-writable-device

_diagnose-92 - A GPU device the user can already open is not diagnosed as a group-membership problem_

- Given a machine whose GPU compute device every user can read and write, with the user in no GPU group
- When the user asks the CLI to diagnose the machine, in machine-readable form
- Then adding the user to a GPU group is not offered as a cause

##### diagnose-and-fix-propose-the-same-groups

_diagnose-93 - The diagnosis and the fix it names propose adding the user to the same groups_

- Given a machine whose GPU compute device belongs to the video group, which the user is not in
- When the user compares the diagnosis with a preview of the fix it names
- Then both propose adding the user to the device's own group, once, in the same command

##### diagnose-commands-name-a-real-group

_diagnose-94 - Every group named in a diagnosis is one the machine recognises_

- Given a machine whose GPU device belongs to a group the machine cannot name
- When the user diagnoses a device-permission failure on that machine
- Then every group named in the remedy exists on the machine

##### diagnose-recognises-a-vllm-gpu-memory-fault

_diagnose-95 - A GPU memory fault during the vLLM KV-cache fill is recognised from its log text_

- Given a user who hit a vLLM GPU memory fault while the KV cache was filled
- When the user asks the CLI to diagnose that symptom in machine-readable form
- Then the CLI reports the vLLM GPU memory fault as an established cause
- And the CLI can act on the fix named for the vLLM GPU memory fault

##### diagnose-does-not-blame-vllm-for-another-programs-gpu-fault

_diagnose-96 - A GPU memory fault with nothing identifying vLLM is not attributed to it_

- Given a user who hit a GPU memory fault in a program that is not vLLM
- When the user asks the CLI to diagnose that symptom in machine-readable form
- Then no vLLM GPU memory fault is reported

##### diagnose-named-engine-claims-a-bare-gpu-memory-fault

_diagnose-97 - A GPU memory fault is recognised as vLLM's when the user names the engine_

- Given a user who pasted a GPU memory fault that does not name vLLM
- When the user asks the CLI to diagnose that symptom, naming vLLM as the engine it came from
- Then the CLI reports the vLLM GPU memory fault as an established cause

##### diagnose-invalid-kernel-file-is-traced-to-the-build-arch-list

_diagnose-98 - An invalid kernel file error contributes to the framework-architecture cause_

- Given a pasted error saying the GPU's kernel file is invalid
- When the user asks for a diagnosis with that paste, in machine-readable form
- Then the paste is reported as contributing to the cause it describes

##### diagnose-missing-tensile-library-is-traced-to-the-build-arch-list

_diagnose-99 - A missing math-library kernel file contributes to the framework-architecture cause_

- Given a pasted error saying the math library has no kernel file for the GPU
- When the user asks for a diagnosis with that paste, in machine-readable form
- Then the paste is reported as contributing to the cause it describes

##### diagnose-arch-remedy-installs-for-the-gpus-own-target

_diagnose-100 - With no PyTorch the CLI can read, the remedy for an ISA error names a build for the GPU's own target_

- Given a simulated Linux machine whose only GPU is a Strix Halo, with no PyTorch the CLI can import
- When the user diagnoses that machine with an error saying the GPU code does not match the GPU
- Then the architecture cause names the SDK install for that GPU's own target beside a reinstall of torch
- And the named SDK install command accepts the flag it is named with

##### diagnose-arch-cause-sets-aside-the-integrated-gpu

_diagnose-101 - A PyTorch build that covers the discrete GPU is not blamed for the integrated one beside it_

- Given a simulated desktop with an integrated and a discrete AMD GPU whose PyTorch covers only the discrete one
- When the user diagnoses that desktop with no GPU hidden from the runtime
- Then the architecture cause is not reported, and the integrated-GPU cause is

##### diagnose-arch-cause-judges-every-gpu-behind-a-device-mask

_diagnose-102 - Behind a device mask, the architecture cause names the integrated GPU and runs nothing_

- Given a simulated desktop with an integrated and a discrete AMD GPU whose PyTorch covers only the discrete one
- When the user diagnoses that desktop with a device mask set
- Then the architecture cause names the integrated GPU's target and gives no command to run

##### diagnose-igpu-cause-reads-cuda-visible-devices-as-a-mask

_diagnose-103 - With a GPU picked through CUDA_VISIBLE_DEVICES, the integrated-GPU cause does not claim the runtime sees both GPUs_

- Given a simulated desktop with an integrated and a discrete AMD GPU whose PyTorch covers only the discrete one
- When the user diagnoses that desktop with the GPU picked through CUDA_VISIBLE_DEVICES
- Then the integrated-GPU cause does not claim the runtime sees both GPUs

##### diagnose-arch-remedy-installs-for-a-managed-runtime

_diagnose-104 - For a managed runtime's PyTorch, the remedy installs a build for the GPU's own target_

- Given a simulated Linux machine whose only GPU is a Strix Halo, with a managed runtime whose PyTorch lacks it
- When the user diagnoses that machine with an error saying the GPU code does not match the GPU
- Then the architecture cause tells the user to install the SDK for that GPU's own target
- And the advised SDK install command accepts the flag it is advised with

##### diagnose-igpu-isa-error-goes-to-the-igpu-cause

_diagnose-105 - An ISA error from the integrated GPU is credited to the integrated-GPU cause_

- Given a simulated desktop with an integrated and a discrete AMD GPU whose PyTorch covers only the discrete one
- When the user diagnoses that desktop with rocBLAS's error for the integrated GPU pasted
- Then the paste is credited to the integrated-GPU cause, not the architecture cause

##### diagnose-mixed-vendor-cuda-list-reaches-hip

_diagnose-106 - On a machine with AMD and NVIDIA GPUs, a CUDA device list that HIP reads is listed as advice with a plan that removes it_

- Given a machine with an AMD GPU and an NVIDIA GPU, with a CUDA device list set and no HIP one
- When the user asks the CLI to diagnose that simulated machine, in machine-readable form
- Then the CLI lists the CUDA device list reaching HIP as advice, not as a cause
- And the fix named for it prints a plan that takes the list away from ROCm programs
- And once CUDA_VISIBLE_DEVICES is unset the entry is no longer listed

##### diagnose-igpu-entry-counts-a-cuda-list-hip-reads

_diagnose-107 - With an APU, a discrete AMD GPU and an NVIDIA GPU, a CUDA device list keeps fix-9 from saying HIP sees both AMD GPUs_

- Given a machine with an AMD APU, an AMD discrete GPU and an NVIDIA GPU, with a CUDA device list set and no HIP one
- When the user asks the CLI to diagnose that simulated machine, in machine-readable form
- Then the integrated-GPU entry does not say the runtime sees both AMD GPUs

##### diagnose-mixed-vendor-vllm-refusal-is-the-cause

_diagnose-108 - On a machine with AMD and NVIDIA GPUs, vLLM's refusal of differing device lists is reported as caused by the CUDA list_

- Given a machine with an AMD GPU and an NVIDIA GPU, with a CUDA device list set and no HIP one
- When the user pastes "ValueError: Inconsistent GPU visibility env vars: HIP_VISIBLE_DEVICES='0' vs CUDA_VISIBLE_DEVICES='1'." into a diagnosis of that simulated machine, in machine-readable form
- Then the CLI reports the CUDA device list "1" as the established cause
- And the text report names its fix as the next step

##### diagnose-mixed-vendor-empty-cuda-list-is-the-cause-of-no-device

_diagnose-109 - On a machine with AMD and NVIDIA GPUs, a no-device error under an empty CUDA device list is reported as caused by it_

- Given a machine with an AMD GPU and an NVIDIA GPU, with CUDA_VISIBLE_DEVICES set empty and no HIP one
- When the user pastes "RuntimeError: No HIP GPUs are available" into a diagnosis of that simulated machine, in machine-readable form
- Then the CLI reports the CUDA device list "" as the established cause

##### diagnose-igpu-entry-counts-an-empty-hip-list

_diagnose-110 - With an APU, a discrete AMD GPU and an NVIDIA GPU, an empty HIP_VISIBLE_DEVICES keeps fix-9 from saying HIP sees both AMD GPUs_

- Given a machine with an AMD APU, an AMD discrete GPU and an NVIDIA GPU, with HIP_VISIBLE_DEVICES set empty
- When the user asks the CLI to diagnose that simulated machine, in machine-readable form
- Then the integrated-GPU entry does not say the runtime sees both AMD GPUs

##### diagnose-python-flag-reads-a-project-envs-cpu-only-torch

_diagnose-111 - Diagnosing a project's own Python environment reports its CPU-only torch and which interpreter was read_

- Given a machine with an AMD GPU planted in its kernel topology
- And a project Python environment whose torch is a CPU-only build
- And the user has activated that Python environment
- When the user diagnoses this machine for that Python environment
- Then the report opens with that environment's interpreter, named by --python, and its CPU-only torch
- And the wheel mismatch cause names the CPU-only torch and says to reinstall with the interpreter --python named
- And the CLI does not suggest diagnosing the activated environment with --python

##### diagnose-virtual-env-is-named-not-read

_diagnose-112 - Diagnosing from an activated Python environment names the command that checks it_

- Given a machine with an AMD GPU planted in its kernel topology
- And a project Python environment whose torch is a CPU-only build
- And the user has activated that Python environment
- When the user asks the CLI to diagnose that machine's state
- Then the report does not describe the activated environment as a project environment
- And the CLI names the command that diagnoses the activated environment, ready to paste

##### diagnose-python-flag-refuses-a-path-with-no-interpreter

_diagnose-113 - Naming a Python environment that holds no interpreter is refused_

- When the user diagnoses this machine for a Python environment that does not exist
- Then the CLI refuses, naming the path where it found no Python interpreter

##### diagnose-python-flag-is-refused-with-distro

_diagnose-114 - Naming a Python environment while examining another machine is refused_

- When the user names a Python environment together with --distro
- Then the CLI refuses it as a usage error naming --python and --distro, before the path is looked at

##### diagnose-python-flag-is-refused-with-report

_diagnose-115 - Naming a Python environment for a shared report is refused_

- When the user names a Python environment together with --report
- Then the CLI refuses it as a usage error naming --python and --report, before the path is looked at

##### diagnose-python-flag-reports-a-non-ascii-path-in-ascii

_diagnose-116 - Diagnosing a Python environment in a folder with a non-ASCII name prints only ASCII_

- Given a machine with an AMD GPU planted in its kernel topology
- And a project Python environment in a folder with a non-ASCII name, whose torch is a CPU-only build
- When the user diagnoses this machine for that Python environment
- Then the report names that environment's interpreter with the non-ASCII letter escaped, and prints only ASCII

##### diagnose-virtual-env-with-a-non-ascii-path-is-named-through-the-variable

_diagnose-117 - An activated environment in a folder with a non-ASCII name is named through VIRTUAL_ENV_

- Given a machine with an AMD GPU planted in its kernel topology
- And a project Python environment in a folder with a non-ASCII name, whose torch is a CPU-only build
- And the user has activated that Python environment
- When the user asks the CLI to diagnose that machine's state
- Then the CLI names the command that diagnoses the activated environment through VIRTUAL_ENV, and prints only ASCII

##### diagnose-a-fix-command-naming-a-non-ascii-folder-is-commented-out

_diagnose-118 - A fix command that names a folder with a non-ASCII name is printed commented out, and --json holds it_

- Given a simulated Linux machine with ROCm missing from PATH
- And the ROCm install it names is in a folder with a non-ASCII name
- When the user diagnoses that machine with a rocminfo not found symptom, as text and as JSON
- Then the PATH cause prints its commands naming that folder escaped and commented out, and prints only ASCII
- And the JSON from the same diagnosis holds those commands with the folder's real name

##### diagnose-python-flag-reads-a-project-envs-cuda-torch

_diagnose-119 - Diagnosing a project's own Python environment reports its CUDA torch_

- Given a machine with an AMD GPU planted in its kernel topology
- And a project Python environment whose torch is a CUDA build
- When the user diagnoses this machine for that Python environment
- Then the wheel mismatch cause names the CUDA torch and says to reinstall with the interpreter --python named

##### diagnose-python-flag-reads-a-project-envs-directml-torch

_diagnose-120 - Diagnosing a project's own Python environment reports its DirectML torch_

- Given a machine with an AMD GPU planted in its kernel topology
- And a project Python environment whose torch is a CPU-only build with torch-directml beside it
- When the user diagnoses this machine for that Python environment
- Then the wheel mismatch cause names the DirectML torch and says to reinstall with the interpreter --python named

##### diagnose-arch-fix-notes-name-the-interpreter-for-pip

_diagnose-121 - The arch fix's notes tell the user to run its pip lines as the interpreter of the environment that was diagnosed_

- Given a user who has chosen a known fix
- When the user previews that fix without applying it
- Then the printed notes say to run its pip lines as the diagnosed environment's interpreter

##### diagnose-virtual-env-in-the-data-folder-gets-no-hint

_diagnose-122 - Diagnosing from an activated environment in the CLI's own data folder does not suggest --python_

- Given a machine with an AMD GPU planted in its kernel topology
- And a project Python environment whose torch is a CPU-only build, kept in the CLI's own data folder
- And the user has activated that Python environment
- When the user asks the CLI to diagnose that machine's state
- Then the CLI does not suggest diagnosing the activated environment with --python

##### diagnose-virtual-env-under-the-engine-environments-root-gets-no-hint

_diagnose-123 - Diagnosing from an activated environment under the engine environments' root does not suggest --python_

- Given a machine with an AMD GPU planted in its kernel topology
- And a project Python environment whose torch is a CPU-only build, kept under the engine environments' root
- And the user has activated that Python environment
- When the user asks the CLI to diagnose that machine's state
- Then the CLI does not suggest diagnosing the activated environment with --python

##### diagnose-python-flag-leaves-a-cuda-torch-beside-an-nvidia-gpu-alone

_diagnose-124 - A project environment's CUDA torch is not reported as a wheel mismatch on a machine that also has an NVIDIA GPU_

- Given a machine with an AMD GPU planted in its kernel topology and an NVIDIA GPU on its PCI bus
- And a project Python environment whose torch is a CUDA build
- When the user diagnoses this machine for that Python environment
- Then the wheel mismatch cause is not reported

##### diagnose-python-flag-names-no-reinstall-behind-a-device-list-that-may-pick-an-unbuilt-gpu

_diagnose-125 - A project environment's CPU-only torch is not reported as a wheel mismatch when a device list may leave a GPU ROCm has no build for_

- Given a machine with an AMD GPU planted in its kernel topology
- And a second AMD GPU that ROCm has no build for planted beside it, with the HIP device list set to pick one
- And a project Python environment whose torch is a CPU-only build
- When the user diagnoses this machine for that Python environment
- Then the wheel mismatch cause is not reported

##### diagnose-apu-page-limit-caps-the-aperture

_diagnose-126 - An integrated GPU whose page limit undercuts its aperture is told which one decides_

- Given an integrated-GPU machine whose GTT aperture and TTM page limit disagree with each other
- When the user asks the CLI to diagnose that machine's memory limits, in machine-readable form
- Then the CLI names the page limit as the ceiling that really applies
- And the CLI offers a consistent pair sized to usable RAM, needing sudo and a reboot
- And the BIOS carve-out is given as advice rather than as a command to run
- And the report does not blame a discrete card the machine does not have

##### diagnose-apu-agreeing-limits-are-not-a-fault

_diagnose-127 - An integrated GPU whose two limits agree is not told to change them_

- Given an integrated-GPU machine whose GTT aperture and TTM page limit agree
- When the user asks the CLI to diagnose that machine's memory limits, in machine-readable form
- Then no unified-memory cause is reported for that machine

##### diagnose-apu-svm-mapping-failure-is-detected

_diagnose-128 - An SVM mapping failure in the kernel log is reported, and its absence is not over-claimed_

- Given an integrated-GPU machine whose kernel log reports an SVM mapping failure
- When the user asks the CLI to diagnose that machine's memory limits, in machine-readable form
- Then the CLI reports the kernel's own SVM mapping failure as the cause
- When that machine's kernel log no longer carries the failure, and the CLI is asked again
- Then the report says only that the recent log was read, not that the machine never failed

##### diagnose-apu-too-small-for-an-aperture

_diagnose-129 - An integrated GPU with too little RAM is told so instead of being given a figure_

- Given an integrated-GPU machine with too little RAM to be given an aperture
- When the user asks the CLI to diagnose that machine's memory limits, in machine-readable form
- Then the CLI declines to name an aperture and says the machine is too small

##### diagnose-apu-discrete-card-ambiguity-is-disclosed

_diagnose-130 - A discrete card beside the integrated one is disclosed as a possible owner of the fault_

- Given an integrated-GPU machine that also carries a discrete AMD card
- When the user asks the CLI to diagnose that machine's memory limits, in machine-readable form
- Then the CLI names the page limit as the ceiling that really applies
- And the report says the discrete card may be the one that is complaining

##### diagnose-a-bare-repository-answers-for-every-quantization

_diagnose-131 - A repository named without a quantization is answered for every quantization it publishes_

- Given a Hugging Face repository publishing three quantizations and a multimodal projector
- When the user asks the CLI whether that repository would run, in machine-readable form
- Then every quantization is answered in its own right, smallest first, and the projector is not among them
- And the endpoint was asked for the file list and one header per quantization

##### diagnose-a-repository-past-the-probe-cap-says-which-were-not-read

_diagnose-132 - A repository with more quantizations than one command reads stops asking and says which it did not read_

- Given a Hugging Face repository publishing fifteen quantizations
- When the user asks the CLI whether that repository would run, in machine-readable form
- Then the quantizations past the cap are reported as not estimated, with the reason
- And the endpoint was asked for no more headers than the cap allows

##### diagnose-a-repository-of-only-projectors-has-nothing-to-size

_diagnose-133 - A repository whose only GGUF files are multimodal projectors is told it holds no language model_

- Given a Hugging Face repository that holds only a multimodal projector
- When the user asks the CLI whether that repository would run, in machine-readable form
- Then the CLI says the repository holds no language model, and no header was read

##### diagnose-a-repository-answer-counts-and-plans-from-what-it-compared

_diagnose-134 - A repository answer on a machine with measurable memory counts and plans from what it actually compared_

- Given a Hugging Face repository publishing fifteen quantizations
- And a machine whose only GPU is a discrete card with memory of its own
- When the user asks the CLI whether that repository would run, and reads the report
- Then the heading counts the quantizations that were compared, not every row of the table
- And the plan offers the largest quantization it read that fits, and says that is what it is

##### diagnose-a-repository-with-no-gguf-file-has-nothing-to-size

_diagnose-135 - A repository that publishes no GGUF file at all is told so, rather than told it holds only projectors_

- Given a Hugging Face repository that publishes no GGUF file at all
- When the user asks the CLI whether that repository would run, in machine-readable form
- Then the CLI says the repository holds no GGUF file, and no header was read

##### diagnose-apu-unreadable-kernel-log-is-not-reported-as-clean

_diagnose-136 - A kernel log that could not be read is reported as unread rather than as clean_

- Given an integrated-GPU machine whose kernel log cannot be read at all
- When the user asks the CLI to diagnose that machine's memory limits, in machine-readable form
- Then the report says the kernel log could not be read, rather than that it was clean

##### diagnose-a-repository-answer-on-an-apu-discloses-the-shared-pool

_diagnose-137 - A repository answer on an integrated GPU says the pool it compared against is shared with the operating system_

- Given a Hugging Face repository publishing three quantizations and a multimodal projector
- And a machine whose only GPU is integrated and shares system memory
- When the user asks the CLI whether that repository would run, and reads the report
- Then the repository answer says the pool is shared with the operating system, not dedicated VRAM

##### diagnose-json-has-nothing-ahead-of-it-from-the-startup-update-check

_diagnose-138 - A startup update check that finds no usable Python leaves --json output as one document_

- Given a simulated Linux machine whose only GPU is a Strix Halo, with a managed runtime and no Python it can use
- When the user diagnoses this machine in machine-readable form with the startup update check on
- Then the startup update check ran and found no Python it could use
- And the output is a single JSON document and nothing else

##### diagnose-recognises-a-distribution-packaged-sdk

_diagnose-139 - A diagnosis report names a distribution-packaged ROCm Core SDK instead of reporting none_

- Given an Ubuntu machine with the ROCm Core SDK installed from its distribution packages
- And the machine has a GPU the compatibility matrix lists
- When the user asks the CLI what that machine's report would carry in machine-readable form
- Then the report names the distribution's ROCm release and does not say none

##### diagnose-recognises-a-distribution-packaged-sdk-beside-an-amd-repository

_diagnose-140 - A diagnosis report counts an unversioned distribution-packaged ROCm Core SDK beside AMD's driver repository_

- Given an Ubuntu machine with a ROCm Core package whose version cannot be read
- And the machine has AMD's driver repository configured
- And the machine has a GPU the compatibility matrix lists
- When the user asks the CLI what that machine's report would carry in machine-readable form
- Then the report says a ROCm release is installed without naming it, rather than none

#### Download-progress spinner under a real terminal

##### download-progress-linux-tarball-install-shows-live-progress

_download-progress-01 - The tarball download spinner renders progress and clears on completion_

- Given a paced next-layout release tarball fixture
- When the user installs the tarball SDK for arch gfx1200 under a real terminal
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
- And the driver plan installs only a package no other local user could have replaced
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

##### driver-install-bare-metal-host-plan

_driver-install-06 - Previewing the driver install on a real bare-metal host plans release-appropriate driver setup_

- When the user previews driver installation on this host
- Then the driver plan matches this host's actual Ubuntu release

##### driver-install-invalid-version-override-refused

_driver-install-07 - An invalid ROCM_CLI_AMDGPU_DRIVER_VERSION override refuses the plan_

- When the user previews driver installation with an invalid version override
- Then the driver plan refuses the invalid version override and plans no commands

##### driver-install-retired-version-variable-refused

_driver-install-08 - A retired version pin variable refuses the plan until the advised variable replaces it_

- When the user previews driver installation with a retired version pin variable
- Then the driver plan refuses the retired variable and plans no commands
- And setting the advised variable instead clears the refusal
- And approving the install with the retired variable still set fails and installs nothing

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
- When the user inspects the system in full detail
- Then the inspection reports which GPU is installed
- And the inspection names the GPU target that the kernel reports
- And the inspection reports that the driver is available

##### examine-reports-host-default-engine

_examine-05 - System inspection names the engine this machine serves on_

- When the user inspects the system in full detail
- Then the inspection names the engine this host serves on by default

##### examine-distinguishes-unmanaged-rocm

_examine-06 - System inspection distinguishes CLI-managed from pre-existing ROCm_

- Given a machine with a ROCm install that was not set up by the CLI
- When the user inspects the system in full detail
- Then the inspection reports the install as pre-existing
- And the inspection names that install's version
- And the inspection does not claim nothing is installed
- And the inspection suggests setting up a CLI-managed install

##### examine-machine-readable-report

_examine-07 - What the inspection tells a tool matches what it tells a person_

- When the user inspects the system both in full detail and for scripting
- Then the machine-readable form states everything the readable one does

##### examine-both-forms-agree-on-gpu

_examine-08 - Both forms of the inspection agree about the GPU_

- When the user inspects the system both in full detail and for scripting
- Then both reports agree on whether this machine has an AMD GPU
- And both reports agree on whether this platform is in scope

##### examine-reports-without-failing

_examine-09 - Inspecting a machine reports what it finds without failing_

- When the user inspects the system in full detail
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
- When the user inspects the system in full detail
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

- When the user inspects the system in full detail
- Then the inspection explains the default-engine marker
- And the host's default engine is marked in the inspection's engine inventory

##### examine-framework-names-the-interpreter-that-answered

_examine-15 - The framework report describes the runtime the engines will use_

- Given a managed runtime is active
- When the user inspects the system both in full detail and for scripting
- Then the framework report names the runtime's interpreter

##### examine-json-names-the-setup-runtime-folder

_examine-16 - The scripting form names the setup runtime folder unaided_

- Given setup names a runtime folder the registry has forgotten
- When the user inspects the system for scripting before reading in full detail
- Then the machine-readable form names the setup runtime folder
- And it does not pass that folder off as the active runtime's

##### examine-lists-every-gpu-with-its-address-and-target

_examine-17 - The machine-readable report lists every GPU the kernel sees_

- Given a machine with an AMD GPU
- When the user inspects the system both in full detail and for scripting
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
- And the inspection reports the distribution family "fedora"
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
- When the user inspects the system both in full detail and for scripting
- Then the inspection reports the display driver's version and date as the machine-readable form does
- And the inspection calls the driver old only when its date is before 27 July 2023

##### examine-reports-a-current-install-method-name

_examine-30 - System inspection reports a current install-method name, not the retired amdgpu-install naming_

- Given a machine with a ROCm install that was not set up by the CLI
- When the user inspects the system in machine-readable form
- Then the inspection reports a current install-method name

##### examine-telemetry-declines-an-unopenable-kfd-device

_examine-31 - An unopenable KFD device stops amd-smi being launched at all_

- Given the KFD device cannot be opened
- When the daemon gathers a bridge snapshot
- Then the snapshot says amd-smi was never launched and names the device

##### examine-rocdxg-ready-from-ld-library-path

_examine-32 - The inspection reports ROCDXG ready when the loader reaches it through LD_LIBRARY_PATH_

- Given a WSL machine whose ROCDXG library is on LD_LIBRARY_PATH but not in the linker cache
- When the user inspects that machine in machine-readable form
- Then the inspection reports the ROCDXG driver status "wsl_rocdxg_ready"
- And the inspection reports the ROCDXG library as on LD_LIBRARY_PATH and not in the linker cache
- And the inspection's driver detail does not send the user to register the library with ldconfig

##### examine-rocdxg-missing-without-loader-path

_examine-33 - The inspection reports ROCDXG missing when neither the linker cache nor LD_LIBRARY_PATH reaches it_

- Given a WSL machine whose ROCDXG library is in neither the linker cache nor LD_LIBRARY_PATH
- When the user inspects that machine in machine-readable form
- Then the inspection reports the ROCDXG driver status "wsl_rocdxg_missing"
- And the inspection reports the ROCDXG library as in neither the linker cache nor LD_LIBRARY_PATH
- And the inspection's driver detail says the library is missing from the linker cache

##### examine-rocdxg-ready-beside-runtime

_examine-34 - The inspection reports ROCDXG ready when the library sits beside the runtime that opens it_

- Given a WSL machine whose ROCDXG library sits beside the ROCm runtime but is in neither the linker cache nor LD_LIBRARY_PATH
- When the user inspects that machine in machine-readable form
- Then the inspection reports the ROCDXG driver status "wsl_rocdxg_ready"
- And the inspection reports the ROCDXG library as beside the runtime and in neither the linker cache nor LD_LIBRARY_PATH
- And the inspection's driver detail does not send the user to register the library with ldconfig

##### examine-rocminfo-on-path-is-found-by-both-reports

_examine-35 - Both reports find a rocminfo that sits in a PATH directory_

- Given a WSL machine whose rocminfo is in a PATH directory
- When the user inspects that machine in machine-readable form
- Then both reports say rocminfo is installed

##### examine-rocminfo-in-working-directory-is-not-installed

_examine-36 - Neither report reads an empty PATH entry as the working directory_

- Given a WSL machine whose only rocminfo is in the directory the command runs from, with an empty entry on PATH
- When the user inspects that machine in machine-readable form
- Then both reports say rocminfo is not installed

##### examine-rocminfo-on-a-path-that-is-not-unicode-is-found

_examine-37 - Both reports search a PATH that is not valid Unicode_

- Given a WSL machine whose rocminfo sits in a PATH directory with a name that is not valid Unicode
- When the user inspects that machine in machine-readable form
- Then both reports say rocminfo is installed

##### examine-rocminfo-in-working-directory-named-on-path-is-found

_examine-38 - Both reports find a rocminfo in the working directory when PATH names it_

- Given a WSL machine whose only rocminfo is in the directory the command runs from, with that directory named on PATH
- When the user inspects that machine in machine-readable form
- Then both reports say rocminfo is installed

##### examine-reports-kfd-built-into-the-kernel

_examine-39 - The inspection reports kfd on a machine whose module list has no amdkfd_

- Given a machine whose kernel exposes kfd but lists no amdkfd module
- When the user inspects that machine in machine-readable form
- Then the inspection reports kfd as loaded

##### examine-reports-kfd-absent-without-kfd-interfaces

_examine-40 - The inspection reports kfd as not loaded on a machine without it_

- Given a machine whose kernel has no kfd and lists no amdkfd module
- When the user inspects that machine in machine-readable form
- Then the inspection reports kfd as not loaded

##### examine-reports-amdgpu-built-into-the-kernel

_examine-41 - A built-in amdgpu is reported as loaded and diagnose finds no driver fault_

- Given a machine whose kernel has amdgpu built in and lists no amdgpu module
- When the user inspects and diagnoses that machine
- Then the inspection reports amdgpu as loaded
- And the diagnosis cites no missing amdgpu module, DKMS failure or Secure Boot evidence

##### examine-reports-drivers-from-kfd-without-a-module-list

_examine-42 - The inspection reports kfd and amdgpu from the kernel's kfd node when no module list can be read_

- Given a machine whose kernel exposes kfd but whose module list cannot be read
- When the user inspects that machine in machine-readable form
- Then the inspection reports kfd as loaded
- And the inspection reports amdgpu as loaded

##### examine-reports-one-kernel-release-in-both-forms

_examine-43 - The summary and the examination report the same kernel release_

- Given a machine whose uname reports a kernel release
- When the user inspects that machine in machine-readable form
- Then the summary and the examination report that kernel release
- And that run asked uname for the kernel release once

##### examine-reports-no-kernel-release-from-a-failing-uname

_examine-44 - Neither report keeps a kernel release from a uname that failed_

- Given a machine whose uname prints a kernel release and then fails
- When the user inspects that machine in machine-readable form
- Then neither the summary nor the examination reports a kernel release, and neither calls it a failure

##### examine-reports-one-cpu-in-both-forms

_examine-45 - The summary and the examination report the same CPU model and its vendor_

- Given a machine that is not WSL whose cpuinfo names an AMD CPU with repeated spaces in its model
- When the user inspects that machine in machine-readable form
- Then the summary and the examination report that CPU model, and the examination reports its vendor as amd

##### examine-reports-a-hardware-line-cpu-in-both-forms

_examine-46 - Both reports name a CPU that cpuinfo gives only as Hardware_

- Given a machine that is not WSL whose cpuinfo has a Hardware line and no model name
- When the user inspects that machine in machine-readable form
- Then the summary and the examination report that CPU model, and the examination reports its vendor as unknown

##### examine-reports-one-cpu-in-both-forms-on-wsl

_examine-47 - On WSL the summary and the examination report the same CPU model and its vendor_

- Given a WSL machine whose cpuinfo names an AMD CPU
- When the user inspects that machine in machine-readable form
- Then on WSL the summary and the examination report that CPU model, and the examination reports its vendor as amd

##### examine-lspci-leaving-a-background-process-does-not-hold-up-the-inspection

_examine-48 - A PCI listing tool that leaves a background process behind does not hold up the inspection_

- Given a machine whose lspci prints a GPU and leaves a background process holding its output open
- When the user inspects that machine in machine-readable form and the time it takes is measured
- Then the inspection finishes long before the background process does
- And the inspection lists the GPU that lspci printed
- And the inspection notes that the PCI list may be incomplete without reporting a failure

##### examine-lists-a-runtime-librocdxg-its-runtime-does-not-load

_examine-49 - The inspection lists a managed runtime's librocdxg that its own runtime does not load_

- Given a WSL machine with a managed runtime that ships only a versioned librocdxg
- When the user inspects that machine in machine-readable form
- Then the inspection reports the ROCDXG driver status "wsl_rocdxg_ready"
- And the inspection lists that runtime's librocdxg as one its own runtime does not load

##### examine-lists-no-runtime-librocdxg-when-the-runtime-loads-its-own

_examine-50 - The inspection lists nothing when the runtime has librocdxg.so beside its own copy_

- Given a WSL machine with a managed runtime that has librocdxg.so beside its own copy
- When the user inspects that machine in machine-readable form
- Then the inspection lists no runtime librocdxg that its own runtime does not load

##### examine-runtime-librocdxg-advice-clears-the-finding

_examine-51 - Running the command the inspection advises clears the runtime librocdxg finding_

- Given a WSL machine with a managed runtime that ships only a versioned librocdxg
- When the user runs the command the inspection advises for that runtime's librocdxg and inspects again
- Then the inspection lists no runtime librocdxg that its own runtime does not load

##### examine-lists-no-runtime-librocdxg-off-wsl

_examine-52 - The inspection lists no runtime librocdxg on a machine that is not WSL_

- Given a machine that is not WSL with a managed runtime that ships only a versioned librocdxg
- When the user inspects that machine in machine-readable form
- Then the inspection lists no runtime librocdxg that its own runtime does not load

##### examine-lists-a-dangling-runtime-librocdxg-link-and-the-advice-clears-it

_examine-53 - A dangling librocdxg.so link is listed and the advised command replaces it_

- Given a WSL machine with a managed runtime whose librocdxg.so is a link to a missing file
- When the user inspects that machine in machine-readable form
- Then the inspection lists that runtime's librocdxg as one its own runtime does not load
- When the user runs the command the inspection advises for that runtime's librocdxg and inspects again
- Then the inspection lists no runtime librocdxg that its own runtime does not load

##### examine-reports-where-the-active-runtime-came-from

_examine-54 - Examining the system says where the active runtime came from_

- Given the active runtime is a nightly runtime installed for one exact GPU
- When the user inspects the system in full detail
- Then the runtime state names the channel, package source, source layout and exact GPU target that runtime was installed from

##### examine-each-gpu-keeps-its-own-reading

_examine-55 - A GPU the ROCm runtime cannot see does not borrow another GPU's identity_

- Given a machine with two AMD GPUs of which the ROCm runtime can see only the second
- When the user inspects that machine in machine-readable form
- Then the second GPU is reported with the model name the runtime gave it, its own architecture and as a discrete GPU
- And the first GPU is reported with its own architecture, no model name and no claim about whether it is integrated

##### examine-overridden-runtime-target-keeps-native

_examine-56 - A runtime told to report a different GPU architecture does not change the architecture reported for the card_

- Given a machine whose integrated GPU the ROCm runtime is told to report as another architecture
- When the user inspects that machine in machine-readable form
- Then the integrated GPU is reported with its own architecture and as integrated
- And the integrated GPU is reported with the model name the runtime gave it

##### examine-kernel-architecture-outranks-the-name-guess

_examine-57 - The kernel's architecture is reported over one guessed from the GPU's model name_

- Given a machine whose PCI listing names a GPU model the kernel reports as another architecture
- When the user inspects that machine in machine-readable form
- Then the GPU is reported with the architecture the kernel gives it, as a discrete GPU

##### examine-kernel-architecture-fills-an-unnamed-gpu

_examine-58 - A GPU the PCI listing cannot name takes the kernel's architecture and is reported as integrated_

- Given a machine whose PCI listing cannot name its GPU and whose kernel reports an integrated architecture for it
- When the user inspects that machine in machine-readable form
- Then the unnamed GPU is reported with the kernel's architecture, as an integrated GPU

##### examine-unaddressed-runtime-readings-are-reported-not-guessed

_examine-59 - GPU readings the ROCm runtime does not tie to a card are reported, not guessed_

- Given a machine with two AMD GPUs whose ROCm runtime lists both without saying which card is which
- When the user inspects that machine in machine-readable form
- Then each GPU is reported with its own architecture and no model name
- And the inspection says the runtime's readings could not be matched to a listed GPU

##### examine-reports-this-hosts-rocm-support-level

_examine-60 - System inspection says whether this machine's GPU is supported by ROCm_

- When the user inspects the system in full detail
- Then the inspection states this host's ROCm support level
- And the support level agrees with the GPU the inspection detected
- And the support level leaves a command that fits this host

##### examine-names-the-vulkan-driver-an-unsupported-gpu-can-use

_examine-61 - A GPU the official stack rejects is told which way it can still run models_

- Given a machine whose GPU has no official support but has a working Vulkan driver
- When the user inspects that machine in full detail
- Then the inspection reports the GPU as unsupported by the official stack
- And the inspection reports that models can still run through Vulkan
- And the inspection names the Vulkan driver it found

##### examine-does-not-promise-vulkan-without-a-driver

_examine-62 - A machine with no way to run models is not told it has one_

- Given a machine whose GPU has no official support and no Vulkan driver
- When the user inspects that machine in full detail
- Then the inspection reports the GPU as unsupported by the official stack
- And the inspection does not claim models can run through Vulkan
- And the inspection says no Vulkan driver was found

##### examine-does-not-count-a-software-renderer-as-a-gpu-path

_examine-63 - A software renderer does not count as a way to run on the GPU_

- Given a machine whose GPU has no official support and only a software renderer
- When the user inspects that machine in full detail
- Then the inspection does not claim models can run through Vulkan
- And the inspection says the only renderer it found runs on the CPU

##### examine-cannot-confirm-vulkan-without-vulkaninfo

_examine-64 - A machine that cannot be checked for Vulkan is not told either way_

- Given a machine whose GPU has no official support and no way to check Vulkan
- When the user inspects that machine in full detail
- Then the inspection reports the GPU as unsupported by the official stack
- And the inspection does not claim models can run through Vulkan
- And the inspection says it could not confirm whether a Vulkan driver is there

##### examine-does-not-deny-an-installed-vulkan-driver-a-software-renderer-masks

_examine-65 - An installed GPU driver masked by a software renderer is not reported as missing_

- Given a machine whose GPU has no official support and a Vulkan driver masked by a software renderer
- When the user inspects that machine in full detail
- Then the inspection reports the GPU as unsupported by the official stack
- And the inspection does not say a Vulkan driver is missing
- And the inspection names the installed Vulkan driver it could not confirm

##### examine-names-a-non-amd-enumeration-as-such

_examine-66 - A machine whose only Vulkan device is not an AMD GPU is told exactly that_

- Given a machine whose GPU has no official support and a Vulkan driver that enumerates only non-AMD hardware
- When the user inspects that machine in full detail
- Then the inspection reports the GPU as unsupported by the official stack
- And the inspection does not say a Vulkan driver is missing
- And the inspection says none of the enumerated devices is an AMD GPU

##### examine-does-not-send-an-answered-host-after-vulkaninfo

_examine-67 - A machine whose Vulkan driver enumerates nothing is not sent to install vulkaninfo_

- Given a machine whose GPU has no official support and a Vulkan driver that enumerates nothing
- When the user inspects that machine in full detail
- Then the inspection reports the GPU as unsupported by the official stack
- And the inspection does not say a Vulkan driver is missing
- And the inspection says vulkaninfo ran and listed no device

##### examine-asks-an-unanswered-host-to-install-vulkaninfo

_examine-68 - A machine with a Vulkan driver but no vulkaninfo is asked to install it_

- Given a machine whose GPU has no official support and a Vulkan driver but no way to enumerate
- When the user inspects that machine in full detail
- Then the inspection reports the GPU as unsupported by the official stack
- And the inspection does not say a Vulkan driver is missing
- And the inspection asks for vulkaninfo to confirm

##### examine-help-serve-example-names-a-resolvable-model

_examine-69 - Every model the help offers as an example is one the CLI can resolve_

- When the user reads the serve examples the help offers
- Then every model named there is one the CLI can resolve

##### examine-help-describes-the-default-command

_examine-70 - The help tells the two ways of opening a screen apart_

- When the user asks for help
- Then running the CLI with no subcommand is not described as the dashboard command

##### examine-tells-integrated-gpus-from-discrete-ones

_examine-71 - The inspection tells integrated GPUs from discrete ones by the part they are_

- Given a machine whose PCI bus lists a Radeon RX 7900 XTX and five integrated AMD GPUs
- When the user inspects that machine in machine-readable form
- Then the inspection names each GPU's architecture and reports only the RX 7900 XTX as discrete
- And the inspection reports the machine as having both an integrated and a discrete AMD GPU

##### examine-classifies-an-igpu-from-the-kernel-topology

_examine-72 - An integrated GPU that only the kernel identifies is reported as integrated_

- Given a machine with a Raven Ridge integrated GPU and a discrete AMD GPU that only the kernel identifies
- When the user inspects that machine in machine-readable form
- Then the inspection reports the Raven Ridge GPU as an integrated gfx902 and the other card as discrete
- And the inspection reports the machine as having both an integrated and a discrete AMD GPU

##### examine-classifies-gpus-only-the-kernel-lists

_examine-73 - An integrated GPU that only the kernel lists is reported as integrated_

- Given a machine whose only list of GPUs is the kernel's, naming a Mendocino integrated GPU and a Radeon RX 9070 XT
- When the user inspects that machine in machine-readable form
- Then the inspection reports the Mendocino GPU as integrated and makes no claim about the RX 9070 XT
- And the inspection reports the machine as having an integrated AMD GPU and no discrete one

##### examine-help-wraps-long-descriptions-in-an-80-column-terminal

_examine-74 - A long command description continues under its column in an 80-column terminal_

- Given a terminal 80 columns wide
- When the user asks for help
- Then some command descriptions continue on a second line
- And every continuation line is aligned under the description column
- And no line of the help is wider than 80 columns

##### examine-help-wraps-long-descriptions-in-a-100-column-terminal

_examine-75 - A long command description continues under its column in a 100-column terminal_

- Given a terminal 100 columns wide
- When the user asks for help
- Then some command descriptions continue on a second line
- And every continuation line is aligned under the description column
- And no line of the help is wider than 100 columns

##### examine-help-leaves-descriptions-whole-in-a-200-column-terminal

_examine-76 - A wide terminal shows each command description on one line_

- Given a terminal 200 columns wide
- When the user asks for help
- Then no command description continues on a second line
- And no line of the help is wider than 200 columns

##### examine-short-report-for-a-ready-machine

_examine-77 - A machine that is ready gets its answer on one screen_

- Given a machine with a supported AMD GPU and a working driver
- When the user checks the machine
- Then the short report is printed with a successful exit
- And the report fits on one screen
- And the report says the GPU has full ROCm support
- And the report lists no per-field details

##### examine-short-report-says-what-the-driver-lacks

_examine-78 - A machine whose driver is not ready is told what is missing_

- Given a WSL machine whose ROCDXG library is in neither the linker cache nor LD_LIBRARY_PATH
- When the user checks the machine and then asks for the full report
- Then the report says the driver is not ready
- And the report says what is missing from the driver, as the full report does
- And the report fits on one screen

##### examine-short-report-keeps-the-support-verdict

_examine-79 - A GPU that ROCm cannot use is still called out without the full report_

- Given a machine whose GPU has no official support but has a working Vulkan driver
- When the user checks the machine and then asks for the full report
- Then the report says the GPU is not supported by ROCm, as the full report does
- And the report fits on one screen

##### examine-full-report-extends-the-short-one

_examine-80 - The full report is the short result followed by every detail_

- Given a machine with a supported AMD GPU and a working driver
- When the user checks the machine and then asks for the full report
- Then the full report opens with the lines the short report opens with and goes on to the details

##### examine-short-report-says-how-to-get-more

_examine-81 - The short report says how to get the full report_

- When the user checks the machine
- Then the report names how to get the full report and the machine-readable one
- And asking for the full report the way the report says gives the full report
- And asking for the machine-readable report the way the report says gives the machine-readable report

##### examine-refuses-the-full-and-machine-readable-reports-together

_examine-82 - Asking for the full report and the machine-readable report together is refused_

- When the user asks for the full report and the machine-readable report together
- Then the command is refused and the refusal names both options

##### examine-windows-listed-gpu-matches-the-reported-target

_examine-83 - On Windows the GPU the report names is listed in the machine-readable form_

- Given a machine with an AMD GPU
- When the user inspects the system both in full detail and for scripting
- Then the report names the machine's GPU target
- And the machine-readable form lists an AMD GPU with that same target

##### examine-supervisor-reports-the-cli-version

_examine-84 - The supervisor reports the same version as the CLI_

- When the user asks the CLI and the supervisor for their versions
- Then the supervisor reports the version string the CLI reports

##### examine-supervisor-examine-tool-answers-with-the-cli-report

_examine-85 - The supervisor's examine tool answers with the full report_

- When a tool-using client calls the examine tool through the supervisor
- Then the supervisor answers with the full report and no error

##### examine-blacklistamdgpu-without-whitespace-is-not-a-blacklist

_examine-86 - A modprobe line with no whitespace after the directive is not reported as a blacklist_

- Given a machine whose modprobe configuration has a real blacklist and a malformed one
- When the user inspects that machine in machine-readable form
- Then the inspection reports amdgpu as blacklisted only in the file with the real blacklist

##### examine-recognises-a-distribution-packaged-sdk-on-ubuntu

_examine-87 - A ROCm Core SDK installed from Ubuntu's packages is recognised_

- Given an Ubuntu machine with the ROCm Core SDK installed from its distribution packages
- When the user inspects that machine in full detail
- Then the inspection reports the SDK as installed from the distribution
- And the inspection shows the SDK's version
- And the inspection does not claim nothing is installed

##### examine-recognises-a-distribution-packaged-sdk-on-debian

_examine-88 - A ROCm Core SDK installed from Debian's packages is recognised_

- Given a Debian machine with the ROCm Core SDK installed from its distribution packages
- When the user inspects that machine in full detail
- Then the inspection reports the SDK as installed from the distribution
- And the inspection shows the SDK's version
- And the inspection does not claim nothing is installed

##### examine-recognises-a-distribution-packaged-sdk-on-rhel

_examine-89 - A ROCm Core SDK installed from RHEL's packages is recognised_

- Given a RHEL machine with the ROCm Core SDK installed from its distribution packages
- When the user inspects that machine in full detail
- Then the inspection reports the SDK as installed from the distribution
- And the inspection shows the SDK's version
- And the inspection does not claim nothing is installed

##### examine-recognises-a-distribution-packaged-sdk-on-fedora

_examine-90 - A ROCm Core SDK installed from Fedora's packages is recognised_

- Given a Fedora machine with the ROCm Core SDK installed from its distribution packages
- When the user inspects that machine in full detail
- Then the inspection reports the SDK as installed from the distribution
- And the inspection shows the SDK's version
- And the inspection does not claim nothing is installed

##### examine-offers-a-managed-install-beside-a-distribution-sdk

_examine-91 - A CLI-managed install is still offered beside a distribution-packaged SDK_

- Given an Ubuntu machine with the ROCm Core SDK installed from its distribution packages
- When the user inspects that machine in full detail
- Then the inspection reports the SDK as installed from the distribution
- And the inspection suggests setting up a CLI-managed install

##### examine-still-reports-no-sdk-where-none-is-installed

_examine-92 - A machine with no ROCm Core SDK is still reported as having none_

- Given a machine with no ROCm Core SDK installed
- When the user inspects that machine in full detail
- Then the inspection reports no SDK
- And the inspection reports that nothing is installed

##### examine-reports-a-distribution-sdk-beside-an-amd-driver-repository

_examine-93 - A distribution SDK is still reported on a machine with AMD's driver repository_

- Given an Ubuntu machine with the ROCm Core SDK installed from its distribution packages
- And the machine has AMD's driver repository configured
- When the user inspects that machine both in full detail and for scripting
- Then the inspection reports the SDK as installed from the distribution
- And the inspection does not claim nothing is installed
- And the inspection shows it saw AMD's driver repository
- And the inspection labels the install as AMD's repository install, as it always has

##### examine-reports-a-distribution-sdk-beside-a-path-install

_examine-94 - A distribution SDK and a pre-existing install are both reported_

- Given an Ubuntu machine with the ROCm Core SDK installed from its distribution packages
- And the machine also has a ROCm install that was not set up by the CLI
- When the user inspects that machine in full detail
- Then the inspection reports the SDK as installed from the distribution
- And the inspection reports the install as pre-existing
- And the inspection names that install's version

##### examine-does-not-take-amds-rocm-core-for-the-distributions

_examine-95 - A ROCm Core package from AMD's repository is not reported as the distribution's_

- Given a RHEL machine with the ROCm Core package installed from AMD's repository
- When the user inspects that machine in full detail
- Then the inspection reports no SDK
- And the inspection reports that nothing is installed

##### examine-version-reports-a-distribution-packaged-sdk

_examine-96 - The version command reports a ROCm Core SDK installed from the distribution's packages_

- Given an Ubuntu machine with the ROCm Core SDK installed from its distribution packages
- When the user asks that machine for its versions
- Then the version output names the SDK and its version as installed from the distribution

##### examine-version-reports-a-path-install-beside-a-distribution-sdk

_examine-97 - The version command reports a pre-existing install and the distribution's SDK together_

- Given an Ubuntu machine with the ROCm Core SDK installed from its distribution packages
- And the machine also has a ROCm install that was not set up by the CLI
- When the user asks that machine for its versions
- Then the version output names both the pre-existing install and the distribution's SDK

##### examine-version-reports-a-path-install-whose-version-is-unreadable

_examine-98 - The version command reports a pre-existing install whose version cannot be read_

- Given a machine with no ROCm Core SDK installed
- And the machine also has a ROCm install whose version cannot be read
- When the user asks that machine for its versions
- Then the version output names the install and says its version is unknown

##### examine-reports-a-distribution-sdk-whose-version-is-unreadable

_examine-99 - A distribution SDK whose version cannot be read is reported without a version_

- Given an Ubuntu machine with a ROCm Core package whose version cannot be read
- When the user inspects that machine in full detail
- Then the inspection reports the distribution's SDK without a version
- And the inspection does not claim nothing is installed

##### examine-version-reports-a-distribution-sdk-whose-version-is-unreadable

_examine-100 - The version command reports a distribution SDK whose version cannot be read_

- Given an Ubuntu machine with a ROCm Core package whose version cannot be read
- When the user asks that machine for its versions
- Then the version output names the distribution's SDK and says its version is unknown

##### examine-plain-answer-separates-the-managed-runtime-from-a-distribution-sdk

_examine-101 - A plain question about ROCm separates the managed runtime from the distribution's SDK_

- Given an Ubuntu machine with the ROCm Core SDK installed from its distribution packages
- And a ready managed ROCm runtime is active
- When the user asks in plain words what ROCm is installed
- Then the answer says the managed runtime is in use and not the distribution's SDK

##### examine-report-ends-on-the-install-for-a-ready-machine

_examine-102 - A machine that is ready but has no SDK is told to install one_

- Given a machine with a supported AMD GPU and a working driver
- When the user checks the machine and then asks for the full report
- Then the report ends by telling the user to run "rocm install sdk"
- And the full report ends by telling the user to run "rocm install sdk"

##### examine-report-ends-on-diagnose-when-the-gpu-is-out-of-reach

_examine-103 - A machine whose GPU is out of reach is told to diagnose it first_

- Given a WSL machine whose ROCDXG library is in neither the linker cache nor LD_LIBRARY_PATH
- When the user checks the machine
- Then the driver line says "WSL GPU setup incomplete: ROCm GPU library (librocdxg) missing or not usable"
- And the report ends by telling the user to run "rocm diagnose"

##### examine-report-ends-on-the-vulkan-engine-for-an-unsupported-gpu

_examine-104 - A GPU that only Vulkan can use is pointed at the Vulkan engine_

- Given a machine whose GPU has no official support but has a working Vulkan driver
- When the user checks the machine
- Then the report ends by telling the user to run "rocm serve <model> --engine lemonade"

##### examine-report-ends-on-diagnose-for-a-host-gpu-the-distro-cannot-reach

_examine-105 - A GPU the Windows host reports but the distro cannot reach is sent to diagnose, not to an install_

- Given a WSL machine whose Windows host has an AMD GPU but whose ROCDXG library is in neither the linker cache nor LD_LIBRARY_PATH
- When the user checks the machine
- Then the report says an AMD GPU was detected
- And the report does not send the user to install an SDK or serve a model
- And the report ends by telling the user to run "rocm diagnose"

##### examine-report-names-no-next-step-without-a-rocm-command

_examine-106 - A GPU with no Vulkan driver and no ROCm support gets no closing command_

- Given a machine whose GPU has no official support and no Vulkan driver
- When the user checks the machine
- Then the report names no next step

##### examine-support-level-yields-to-a-wsl-path-that-is-not-ready

_examine-107 - The support level sends a WSL host with a GPU path that is not ready to diagnose it_

- Given a WSL machine whose Windows host has an AMD GPU but whose ROCDXG library is in neither the linker cache nor LD_LIBRARY_PATH
- When the user inspects that machine in full detail
- Then the report says an AMD GPU was detected
- And the support level agrees with the GPU the inspection detected
- And the support level leaves a command that fits this host

##### examine-driver-line-says-the-wsl-setup-is-complete

_examine-108 - A WSL machine whose GPU setup is complete says so in plain words_

- Given a WSL machine whose ROCDXG library is on LD_LIBRARY_PATH but not in the linker cache
- When the user checks the machine
- Then the driver line says "WSL GPU setup complete"

##### examine-driver-line-says-the-wsl-gpu-device-or-library-is-missing

_examine-109 - A WSL machine with no GPU device or library says so in plain words_

- Given a WSL machine with no GPU device or library
- When the user checks the machine
- Then the driver line says "WSL GPU setup incomplete: GPU device or library missing"
- And the report ends by telling the user to run "rocm diagnose"

##### examine-report-ends-on-serve-when-the-sdk-is-installed

_examine-110 - A machine with the SDK for its GPU installed is told to serve a model_

- Given a machine with a supported AMD GPU, a working driver and the ROCm SDK for that GPU installed
- When the user checks the machine and then asks for the full report
- Then the report ends by telling the user to run "rocm serve <model>"
- And the full report ends by telling the user to run "rocm serve <model>"

##### examine-report-ends-on-install-with-family-for-another-gpus-sdk

_examine-111 - A machine with an SDK for a different GPU is told which family to install_

- Given a machine with a supported AMD GPU, a working driver and a ROCm SDK installed for a different GPU
- When the user checks the machine
- Then the report ends by telling the user to run "rocm install sdk --family gfx1100"

##### examine-report-ends-on-serve-for-a-gpu-this-version-does-not-recognize

_examine-112 - A GPU this version does not recognize is told to serve a model_

- Given a machine with an AMD GPU this version does not recognize and a working driver
- When the user checks the machine
- Then the report ends by telling the user to run "rocm serve <model>"

##### examine-check-fails-for-a-machine-without-a-gpu

_examine-113 - A script learns that a machine without a GPU is not ready_

- Given a machine with no AMD GPU
- When a script checks whether the machine is ready
- Then the check reports the machine as not ready, distinctly from an error
- And the report ends by telling the user to run "rocm diagnose"

##### examine-check-fails-for-a-gpu-without-a-rocm-runtime

_examine-114 - A machine with a working GPU but no ROCm runtime is not ready_

- Given a machine with a supported AMD GPU and a working driver
- When a script checks whether the machine is ready and reads the machine-readable report
- Then the check reports the machine as not ready, distinctly from an error
- And the machine-readable report says the machine is not ready
- And the machine-readable report gives the reason "runtime-missing"
- And the machine-readable report names "rocm install sdk" as the next step

##### examine-check-passes-for-a-ready-machine

_examine-115 - A machine with a GPU, its driver and a ROCm runtime for that GPU is ready_

- Given a machine with a supported AMD GPU, a working driver and a ROCm runtime installed for that GPU
- When a script checks whether the machine is ready and reads the machine-readable report
- Then the check succeeds
- And the machine-readable report says the machine is ready
- And the machine-readable report names "rocm serve <model>" as the next step

##### examine-check-fails-when-wsl-cannot-reach-the-host-gpu

_examine-116 - On WSL, a GPU the Windows host sees but the distro cannot reach is not ready_

- Given a WSL machine whose Windows host has an AMD GPU but whose ROCDXG library is in neither the linker cache nor LD_LIBRARY_PATH
- When a script checks whether the machine is ready and reads the machine-readable report
- Then the check reports the machine as not ready, distinctly from an error
- And the machine-readable report gives the reason "gpu-not-visible"
- And the machine-readable report names "rocm diagnose" as the next step

##### examine-without-check-still-succeeds-when-not-ready

_examine-117 - Without the check, a machine that is not ready is still reported without failing_

- Given a machine with no AMD GPU
- When the user checks the machine
- Then the short report is printed with a successful exit
- And the report ends by telling the user to run "rocm diagnose"

##### examine-json-without-check-still-succeeds-when-not-ready

_examine-118 - The machine-readable report of a machine that is not ready is printed without failing_

- Given a machine with no AMD GPU
- When the user inspects that machine in machine-readable form
- Then the machine-readable report is printed with a successful exit
- And the machine-readable report says the machine is not ready

##### examine-check-passes-for-a-gpu-that-only-vulkan-can-use

_examine-119 - A GPU with no ROCm build but a working Vulkan driver is ready for the Vulkan engine_

- Given a machine whose GPU has no official support but has a working Vulkan driver
- When a script checks whether the machine is ready and reads the machine-readable report
- Then the check succeeds
- And the machine-readable report says the machine is ready
- And the machine-readable report names "rocm serve <model> --engine lemonade" as the next step

##### examine-refuses-a-framework-choice-without-the-machine-readable-report

_examine-120 - Naming a framework without asking for the machine-readable report is refused_

- When the user names a framework without asking for the machine-readable report
- Then the command is refused and asking for the machine-readable report as well gives it
- And naming a framework together with the full report is refused too

##### examine-lspci-that-never-answers-is-reported-as-timed-out

_examine-121 - A PCI listing tool that never answers is reported as having timed out_

- Given a machine whose lspci never answers
- When the user inspects that machine in machine-readable form and the time it takes is measured
- Then the inspection succeeds without waiting for lspci to answer
- And the inspection reports that lspci timed out and not that it returned non-zero

#### How the daemon and an engine read each other over stdio

##### engine-ipc-reads-an-answer-printed-before-a-failing-exit

_engine-ipc-01 - An engine that answers the stop and then exits non-zero is read as having answered it_

- Given a managed server whose recorded process is running
- And the engine answers the stop request and then exits with a failing status
- When the standalone daemon's stop_server tool stops that server
- Then the engine received one stop request for that server over stdio
- And the tool reports the engine's answer to the stop, not the status it exited with
- And the recorded process is no longer running
- And the server's record reads stopped and names no process
- And the server's endpoint key file is gone

##### engine-ipc-reports-an-unreadable-answer-with-the-engines-stderr

_engine-ipc-02 - An engine that prints something unreadable and fails reports its stderr, and the stop still completes_

- Given a managed server whose recorded process is running
- And the engine prints something that is not an answer, complains on stderr and exits with a failing status
- When the standalone daemon's stop_server tool stops that server
- Then the engine received one stop request for that server over stdio
- And the tool reports the stop request failed, with the engine's exit status and stderr
- And the tool still reports the server stopped
- And the recorded process is no longer running
- And the server's record reads stopped and names no process
- And the server's endpoint key file is gone

##### engine-ipc-refuses-an-answer-in-a-protocol-it-cannot-use

_engine-ipc-03 - An engine's answer in an engine protocol this release cannot use is refused, and the stop still completes_

- Given a managed server whose recorded process is running
- And the engine answers the stop request in an engine protocol this release cannot use
- When the standalone daemon's stop_server tool stops that server
- Then the engine received one stop request for that server over stdio
- And the tool reports the engine's answer refused, naming the engine's protocol and this release's
- And the tool still reports the server stopped
- And the recorded process is no longer running
- And the server's record reads stopped and names no process
- And the server's endpoint key file is gone

##### engine-ipc-refuses-an-answer-with-other-output-on-stdout

_engine-ipc-04 - An engine's answer with a log line before it on stdout is refused, and the stop still completes_

- Given a managed server whose recorded process is running
- And the engine writes a log line on stdout before its answer to the stop request
- When the standalone daemon's stop_server tool stops that server
- Then the engine received one stop request for that server over stdio
- And the tool reports the engine's answer refused for the log line the engine wrote before it
- And the tool still reports the server stopped
- And the recorded process is no longer running
- And the server's record reads stopped and names no process
- And the server's endpoint key file is gone

##### engine-ipc-reads-an-answer-in-its-own-protocol

_engine-ipc-05 - An engine that answers in this release's engine protocol is read as having answered_

- Given a managed server whose recorded process is running
- And the engine answers the stop request in this release's engine protocol
- When the standalone daemon's stop_server tool stops that server
- Then the engine received one stop request for that server over stdio
- And the tool reports the engine's answer to the stop
- And the recorded process is no longer running
- And the server's record reads stopped and names no process
- And the server's endpoint key file is gone

##### engine-ipc-reads-an-answer-in-a-newer-compatible-protocol

_engine-ipc-06 - An engine that answers in a newer engine protocol that only adds to this release's is read as having answered_

- Given a managed server whose recorded process is running
- And the engine answers the stop request in a newer engine protocol that only adds to this release's
- When the standalone daemon's stop_server tool stops that server
- Then the engine received one stop request for that server over stdio
- And the tool reports the engine's answer to the stop
- And the recorded process is no longer running
- And the server's record reads stopped and names no process
- And the server's endpoint key file is gone

##### engine-ipc-reads-an-answer-that-names-no-protocol

_engine-ipc-07 - An engine that names no engine protocol, as one from before the field, is read as having answered_

- Given a managed server whose recorded process is running
- And the engine answers the stop request in no named engine protocol
- When the standalone daemon's stop_server tool stops that server
- Then the engine received one stop request for that server over stdio
- And the tool reports the engine's answer to the stop
- And the recorded process is no longer running
- And the server's record reads stopped and names no process
- And the server's endpoint key file is gone

##### engine-ipc-engine-refuses-a-request-in-a-protocol-it-cannot-serve

_engine-ipc-08 - An engine asked to stop a server in an engine protocol it cannot serve refuses, and leaves the server running_

- Given an engine server whose process the vllm engine recorded is running
- When the vllm engine is asked over stdio to stop that server, in an engine protocol it cannot serve
- Then the engine answers that it cannot serve that engine protocol, naming its own and the request's
- And the engine server's process is still running
- And the vllm engine's record of that server still names its process

##### engine-ipc-engine-refuses-an-unknown-method-in-a-protocol-it-cannot-serve

_engine-ipc-09 - An engine sent a method it does not have, in an engine protocol it cannot serve, refuses it for the protocol_

- When the vllm engine is sent over stdio a request for a method it does not have, in an engine protocol it cannot serve
- Then the engine answers that it cannot serve that engine protocol, naming its own and the request's

##### engine-ipc-engine-refuses-a-version-that-is-not-text

_engine-ipc-10 - An engine asked to stop a server with a protocol version that is not text refuses, and leaves the server running_

- Given an engine server whose process the vllm engine recorded is running
- When the vllm engine is sent over stdio a stop request for that server whose protocol version is not text
- Then the engine answers that it cannot read the request's protocol version
- And the engine server's process is still running
- And the vllm engine's record of that server still names its process

##### engine-ipc-engine-answers-an-unknown-method

_engine-ipc-11 - An engine sent a method it does not have, in its own engine protocol, says it has no such method_

- When the vllm engine is sent over stdio a request for a method it does not have, in its own engine protocol
- Then the engine answers that it has no such method

##### engine-ipc-engine-answers-input-that-is-not-a-request

_engine-ipc-12 - An engine sent something that is not a request says so in an answer_

- When the vllm engine is sent over stdio something that is not a request
- Then the engine answers that what it was sent is not a request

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
- When the user opens the managed services overlay
- Then the Services overlay lists the managed model with its port
- When the user asks to stop the listed service
- Then a stop approval prompt names the managed model and its port
- When the user declines the approval prompt
- And the user closes the managed services overlay
- And the user quits the dashboard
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

##### dash-reports-no-gpu-telemetry

_dash-37 - The hero shows placeholders, not fake zeros, when no GPU is detected_

- Given a machine with no GPU
- When the user opens the dashboard
- Then the dashboard home view is displayed
- And the hero reports no GPU telemetry available
- And the hero reports no generation throughput
- When the user quits the dashboard
- Then the dashboard exits successfully

##### dash-doctor-report-is-reviewed-before-sending

_dash-38 - A user reviews a Doctor report in the dashboard before anything is sent_

- When the user opens the dashboard with demo data
- And the user opens the Observe view
- And the user opens the Diagnose screen
- And the user prepares a Doctor report
- Then the report is displayed for review
- When the user leaves the report review
- Then the dashboard offers to send a report only if the CLI prepared one
- When the user asks to review the report for sending
- Then the review says the mail carries the user's own address before showing the report
- When the user declines the send
- And the user closes the Diagnose screen
- And the user quits the dashboard
- Then the dashboard exits successfully

##### dash-warning-badge-opens-the-warning

_dash-39 - A user reads the warning behind the header badge_

- When the user opens the dashboard replaying a recording that reports a warning
- Then the header shows that one warning is reported
- When the user opens the warnings
- Then the warning text is displayed
- And the backdrop behind the popup is dimmed
- When the user presses Escape
- Then the warning text is no longer displayed
- When the user quits the dashboard
- Then the dashboard exits successfully

##### dash-services-status-colored-by-state

_dash-40 - The Services manager colors each service's status by its state_

- When the user opens the dashboard replaying a recording with running, starting, stopped and failed services
- And the user opens the Observe view
- And the user opens the services manager
- Then the services manager is displayed
- And each service's status is colored by its state
- When the user quits the dashboard
- Then the dashboard exits successfully

##### dash-home-lists-starting-service

_dash-41 - Home counts a still-loading model as running and shows its stage_

- Given a managed model is still loading
- When the user opens the dashboard
- Then the Home view counts the managed model as running and shows it as loading
- When the user quits the dashboard
- Then the dashboard exits successfully

##### dash-instance-detail-recent-throughput

_dash-42 - Instance detail lists recent throughput samples for a serving model_

- Given a managed model exposes scripted serving metrics
- When the user opens the dashboard
- And the user opens the Observe view
- Then positive generation throughput is displayed for the managed model
- When the user opens instance detail
- Then instance details are displayed
- And the instance detail lists recent throughput samples
- When the user quits the dashboard
- Then the dashboard exits successfully

##### dash-managed-model-survives-unreadable-registry

_dash-43 - A managed model stays on screen while its registry cannot be read_

- Given a running managed model is available locally
- When the user opens the dashboard
- And the user opens the Observe view
- Then the managed model is displayed
- When the managed-service registry becomes unreadable
- Then the header warns that the registry is not being read
- And the managed model stays displayed
- When the user quits the dashboard
- Then the dashboard exits successfully

##### dash-new-model-appears-beside-unreadable-record

_dash-44 - A newly served model appears while another record in the registry cannot be read_

- Given a running managed model is available locally
- When the user opens the dashboard
- And the user opens the Observe view
- Then the managed model is displayed
- When the managed-service registry becomes unreadable
- And another managed model is served
- Then the other managed model is displayed
- And the managed model stays displayed
- When the user quits the dashboard
- Then the dashboard exits successfully

##### dash-serve-wizard-opens-collapsed

_dash-45 - Opening the serve wizard shows only the model, Advanced settings, and Launch_

- When the user opens the dashboard with demo data
- And the user opens the Observe view
- And the user opens the serve wizard
- Then the serve wizard shows only the model, Advanced settings, and Launch
- When the user presses Escape
- Then the serve wizard is closed
- When the user quits the dashboard
- Then the dashboard exits successfully

##### dash-serve-wizard-escape-cancels-edit-without-closing

_dash-46 - Escape cancels an in-progress host edit without closing the serve wizard_

- When the user opens the dashboard with demo data
- And the user opens the Observe view
- And the user opens the serve wizard
- And the user expands the serve wizard's Advanced settings
- And the user starts editing the serve wizard's Host field
- And the user types "nope" into the serve wizard
- And the user presses Escape
- Then the serve wizard is still open with the host unchanged
- When the user presses Escape
- Then the serve wizard is closed
- When the user quits the dashboard
- Then the dashboard exits successfully

##### dash-serve-wizard-automatic-form-stages-bare-serve

_dash-47 - An automatic serve form stages a bare serve command with an automatic port_

- When the user opens the dashboard with demo data
- And the user opens the Observe view
- And the user opens the serve wizard
- And the user types "demo-model" into the serve wizard
- And the user presses Down 2 times in the serve wizard
- And the user presses Enter in the serve wizard
- Then the serve wizard asks to approve "serve demo-model" with an automatic port
- When the user presses Escape
- Then the serve wizard approval closes and the wizard stays open
- When the user presses Escape
- Then the serve wizard is closed
- When the user quits the dashboard
- Then the dashboard exits successfully

##### dash-serve-wizard-refuses-custom-host-with-automatic-port

_dash-48 - A custom host with an automatic port is refused in the form_

- When the user opens the dashboard with demo data
- And the user opens the Observe view
- And the user opens the serve wizard
- And the user types "demo-model" into the serve wizard
- And the user presses Down 1 times in the serve wizard
- And the user presses Enter in the serve wizard
- And the user presses Down 3 times in the serve wizard
- And the user presses Enter in the serve wizard
- And the user types "localhost" into the serve wizard
- And the user presses Enter in the serve wizard
- And the user presses Down 3 times in the serve wizard
- And the user presses Enter in the serve wizard
- Then the serve wizard refuses to launch and says "set Port to Custom"
- When the user presses Escape
- Then the serve wizard is closed
- When the user quits the dashboard
- Then the dashboard exits successfully

##### dash-serve-wizard-refuses-public-host

_dash-49 - A public host is refused in the form with the CLI pointer_

- When the user opens the dashboard with demo data
- And the user opens the Observe view
- And the user opens the serve wizard
- And the user types "demo-model" into the serve wizard
- And the user presses Down 1 times in the serve wizard
- And the user presses Enter in the serve wizard
- And the user presses Down 3 times in the serve wizard
- And the user presses Enter in the serve wizard
- And the user types "0.0.0.0" into the serve wizard
- And the user presses Enter in the serve wizard
- And the user presses Down 3 times in the serve wizard
- And the user presses Enter in the serve wizard
- Then the serve wizard refuses to launch and says "Dash serves on loopback only"
- When the user presses Escape
- Then the serve wizard is closed
- When the user quits the dashboard
- Then the dashboard exits successfully

##### dash-idle-cpu-graph-is-continuous

_dash-50 - The CPU graph stays a line when the host is idle_

- When the user opens the dashboard replaying an idle host
- When the user opens the Observe view
- Then the CPU graph is drawn as a continuous line
- And the CPU box reports the host's core count
- When the user quits the dashboard
- Then the dashboard exits successfully

##### dash-cpu-boxes-side-by-side

_dash-51 - A modest core count puts the CPU graph beside the per-core strip_

- When the user opens the dashboard replaying an idle 16-core host
- When the user opens the Observe view
- Then the CPU graph and the per-core strip sit side by side
- When the user quits the dashboard
- Then the dashboard exits successfully

##### dash-lemonade-managed-inference-journey

_dash-52 - A real managed Lemonade GPU model responds to inference and appears in the dashboard_

- Given a managed runtime is active
- And the dashboard watches only managed services
- And a GGUF model is being served on lemonade
- Then the model responds to inference requests
- When the user opens the dashboard
- And the user opens the Observe view
- Then the real managed Lemonade model is displayed
- When the user opens instance detail
- Then the managed model's instance detail shows it ready on the port it was served on
- When the user closes instance detail
- And the user selects engine status in the Serving view
- Then Lemonade is shown as a managed runtime installation
- When the user quits the dashboard
- Then the dashboard exits successfully
- And the model responds to inference requests

##### dash-lemonade-external-protocol-discovery

_dash-53 - External Lemonade protocol discovery displays every loaded model without adopting the service_

- Given an external Lemonade server has two models loaded
- When the user opens the dashboard
- And the user opens the Observe view
- Then both loaded models are displayed with throughput shown as unknown
- When the user opens the managed services overlay
- Then the Services overlay has no managed servers
- When the user attempts to stop and restart the external models
- Then the Services overlay closes without an approval prompt or job
- And both loaded models are still displayed
- And the external server received no lifecycle request and no managed record exists
- When the user selects engine status in the Serving view
- Then Lemonade is shown as externally running without a managed installation
- When the user quits the dashboard
- Then the dashboard exits successfully
- And the external server received no lifecycle request and no managed record exists

##### dash-lemonade-external-protocol-transitions

_dash-54 - External Lemonade protocol models disappear on unload, return on reload, and disappear again when the server stops responding_

- Given an external Lemonade server has two models loaded
- When the user opens the dashboard
- And the user opens the Observe view
- Then both loaded models are displayed with throughput shown as unknown
- When the external Lemonade server unloads its second model
- Then only the first model is displayed, with its throughput
- When the external Lemonade server unloads every model
- Then no loaded model is displayed and none are reported as discovered
- When the external Lemonade server loads both models again
- Then both loaded models are displayed with throughput shown as unknown
- And the external server received no lifecycle request and no managed record exists
- When the external Lemonade server stops responding
- Then no loaded model is displayed and none are reported as discovered
- When the user selects engine status in the Serving view
- Then Lemonade returns to the managed installation status without external availability

##### dash-esc-menu-survives-a-short-terminal

_dash-55 - The Esc menu still shows its selected action on a terminal too short for the logo_

- When the user opens the dashboard with demo data
- Then the dashboard home view is displayed
- When the user shrinks the terminal below the Esc menu's logo layout
- And the user presses Escape
- Then the dashboard menu shows Options as the selected action
- When the user moves the dashboard menu selection down
- Then the dashboard menu shows Help as the selected action
- When the user presses Escape
- Then the dashboard menu is closed
- When the user quits the dashboard
- Then the dashboard exits successfully

##### dash-second-session-survives-first-closing

_dash-56 - Closing one dashboard leaves another open dashboard connected_

- Given a machine with no GPU
- When the user opens the dashboard
- Then the dashboard is connected to its telemetry daemon
- When the user opens a second dashboard
- Then the second dashboard is connected to its telemetry daemon
- When the user quits the first dashboard
- Then the first dashboard exits successfully
- And the second dashboard is connected to its telemetry daemon again

##### dash-reports-unusable-telemetry-socket-on-exit

_dash-57 - A dashboard whose telemetry daemon could not start says why after it closes_

- Given a machine with no GPU
- And a file that is not a socket sits where the dashboard's telemetry socket goes
- When the user opens the dashboard
- And the user quits the dashboard
- Then the dashboard exits successfully
- And the dashboard reports that its telemetry daemon could not use that file
- And that file is left in place

##### dash-handoff-lists-each-benchmark-result-once

_dash-58 - A dashboard that stays open through a hand-off lists each benchmark result once_

- Given a machine with no GPU
- And two benchmark results have been recorded
- When the user opens the dashboard
- Then the dashboard is connected to its telemetry daemon
- When the user opens a second dashboard
- And the user opens the Observe view of the second dashboard
- Then the second dashboard lists each recorded benchmark result once
- When the user quits the first dashboard
- Then the first dashboard exits successfully
- And the second dashboard is connected to its telemetry daemon again
- And the second dashboard still lists each recorded benchmark result once

##### dash-reports-telemetry-daemon-that-stopped-serving

_dash-59 - A dashboard whose telemetry daemon stopped serving says so after it closes_

- Given a machine with no GPU
- When the user opens the dashboard
- Then the dashboard is connected to its telemetry daemon
- When the folder holding the dashboard's telemetry socket stops being readable
- And the dashboard stays open until its telemetry daemon stops serving
- Then the dashboard shows it is disconnected from its telemetry daemon
- When the user quits the dashboard
- Then the dashboard exits successfully
- And the dashboard reports that its telemetry daemon stopped serving

##### dash-reports-unusable-telemetry-socket-on-ctrl-c

_dash-60 - A dashboard ended with Ctrl-C still says why its telemetry daemon could not start_

- Given a machine with no GPU
- And a file that is not a socket sits where the dashboard's telemetry socket goes
- When the user opens the dashboard
- Then the dashboard shows it is disconnected from its telemetry daemon
- When the user presses Ctrl-C in the dashboard
- Then the dashboard exits from the keystroke with code 130
- And the dashboard reports that its telemetry daemon could not use that file
- And that file is left in place

##### dash-reports-unusable-telemetry-socket-on-sigterm

_dash-61 - A dashboard ended by a SIGTERM still says why its telemetry daemon could not start_

- Given a machine with no GPU
- And a file that is not a socket sits where the dashboard's telemetry socket goes
- When the user opens the dashboard
- Then the dashboard shows it is disconnected from its telemetry daemon
- When the dashboard receives a SIGTERM
- Then the dashboard exits from the signal with code 143
- And the dashboard reports that its telemetry daemon could not use that file
- And that file is left in place

##### dash-reports-unusable-telemetry-socket-on-sigint

_dash-62 - A dashboard ended by a SIGINT still says why its telemetry daemon could not start_

- Given a machine with no GPU
- And a file that is not a socket sits where the dashboard's telemetry socket goes
- When the user opens the dashboard
- Then the dashboard shows it is disconnected from its telemetry daemon
- When the dashboard receives a SIGINT
- Then the dashboard exits from the signal with code 130
- And the dashboard reports that its telemetry daemon could not use that file
- And that file is left in place

##### dash-launcher-serve-row-opens-a-focused-window

_dash-63 - Serving a model from the launcher opens the form in its own window and Escape returns to the menu_

- When the user opens the launcher
- And the user chooses to serve a model from the launcher
- Then the serve form is shown in a window that offers the way back to the menu
- When the user presses Escape
- Then the launcher front door is displayed
- When the user quits the launcher
- Then the launcher exits successfully

##### dash-quit-confirm-survives-a-short-terminal

_dash-64 - The quit prompt still shows the stop command on a short terminal_

- Given a running managed model is available locally
- When the user opens the dashboard
- And the user opens the Observe view
- Then the managed model is displayed
- When the user shrinks the terminal to a short window
- And the user tries to quit the dashboard
- Then the dashboard asks whether to quit while a model is still being served
- And the quit prompt shows the real stop command for the managed model
- When the user declines the quit prompt
- And the user quits the dashboard
- Then the dashboard exits successfully
- And the managed model is still listed as running

##### dash-quit-confirm-overflow-names-its-keys

_dash-65 - A quit prompt too tall for the window says so and names the keys that scroll it_

- Given a running managed model is available locally
- When the user opens the dashboard
- And the user opens the Observe view
- Then the managed model is displayed
- When another managed model is served
- Then the other managed model is displayed
- When the user shrinks the terminal to a short window
- And the user tries to quit the dashboard
- Then the dashboard asks whether to quit while a model is still being served
- And the quit prompt says there is more to read and names the keys that scroll it
- When the user declines the quit prompt
- And the user quits the dashboard

##### dash-caps-lock-letter-shortcuts

_dash-66 - Letter shortcuts still work with Caps Lock on_

- When the user opens the dashboard with demo data
- And the user opens the Observe view
- And the user opens the services manager with Caps Lock on
- Then the services manager is displayed
- When the user presses Escape
- Then the services manager is closed
- When the user quits the dashboard with Caps Lock on
- Then the dashboard exits successfully

##### dash-dialog-follows-newest-output

_dash-67 - A dialog streaming a job's output opens at the newest output, not the oldest_

- Given recorded command logs with more output than a dialog window can show
- When the user opens the dashboard
- And the user opens the Observe view
- And the user opens the logs dialog
- And the user shrinks the terminal so the dialog cannot show everything
- Then the dialog is showing the end of the output rather than its beginning
- When the user scrolls the dialog back to the beginning
- Then the dialog is showing the beginning of the output
- When the user scrolls the dialog to the end
- Then the dialog is showing the end of the output rather than its beginning
- When the user quits the dashboard
- Then the dashboard exits successfully

##### dash-serve-wizard-marks-nothing-where-every-engine-runs

_dash-68 - Nothing is marked where every engine has an adapter_

- When the user opens the dashboard with demo data
- And the user opens the Observe view
- And the user opens the serve wizard
- And the user opens the model list
- Then the model list marks nothing as unavailable
- And the model list offers "Qwen/Qwen3.6-27B" normally
- When the user presses Escape
- Then the model list closes and the serve wizard stays open
- When the user presses Escape
- Then the serve wizard is closed
- When the user quits the dashboard
- Then the dashboard exits successfully

##### dash-serve-wizard-stages-a-launch-where-the-engine-runs

_dash-69 - The same keys stage a vLLM launch where vLLM has an adapter_

- When the user opens the dashboard with demo data
- And the user opens the Observe view
- And the user opens the serve wizard
- And the user types "demo-model" into the serve wizard
- And the user expands the serve wizard's Advanced settings
- And the user presses Down 1 times in the serve wizard
- And the user presses Right 2 times in the serve wizard
- And the user presses Down 5 times in the serve wizard
- And the user presses Enter in the serve wizard
- Then the serve wizard stages a launch on "vllm"
- When the user presses Escape
- Then the serve wizard approval closes and the wizard stays open
- When the user presses Escape
- Then the serve wizard is closed
- When the user quits the dashboard
- Then the dashboard exits successfully

##### dash-mouse-capture-toggle-changes-the-real-terminal-mode

_dash-70 - Releasing and restoring mouse capture changes the terminal's real tracking mode_

- When the user opens the dashboard with demo data
- Then the dashboard home view is displayed
- And the terminal's mouse-tracking mode is on
- And the footer says mouse capture is on
- When the user toggles mouse capture
- Then the terminal's mouse-tracking mode is off
- And the footer says mouse capture is off
- When the user toggles mouse capture
- Then the terminal's mouse-tracking mode is on
- And the footer says mouse capture is on
- When the user quits the dashboard
- Then the dashboard exits successfully

#### Lemonade installs on disk

##### lemonade-installs-refused-without-space

_lemonade-installs-01 - A Lemonade install the drive cannot hold is refused before downloading_

- Given the drive for a new Lemonade install cannot hold even Lemonade itself
- When the user installs the Lemonade engine
- Then the Lemonade install is refused before anything is downloaded
- And the user is told what the Lemonade install needs and where it would go

##### lemonade-installs-serve-refused-without-space

_lemonade-installs-02 - Serving with Lemonade on a drive that cannot hold it is refused before downloading_

- Given the drive for a new Lemonade install cannot hold even Lemonade itself
- When the user serves a model with Lemonade
- Then the Lemonade install is refused before anything is downloaded
- And the user is told what the Lemonade install needs and where it would go

##### lemonade-installs-storage-lists-both-copies

_lemonade-installs-03 - The disk report lists both Lemonade copies and flags the unused one_

- Given Lemonade was installed in the data folder and again inside a ROCm install
- When the user asks what ROCm CLI is keeping on disk
- Then the report lists both Lemonade installs with their sizes
- And the report flags the data folder's Lemonade install as unused

##### lemonade-installs-runtime-uninstall-clears-record

_lemonade-installs-04 - Removing the ROCm install that held Lemonade clears its install record_

- Given Lemonade was installed in the data folder and again inside a ROCm install
- When the user uninstalls the ROCm install holding Lemonade
- Then the CLI says Lemonade's install was removed with that ROCm install
- And Lemonade is no longer recorded as installed

##### lemonade-installs-dangling-record-keeps-the-survivor

_lemonade-installs-05 - A record naming a folder with no install does not make the surviving copy reclaimable_

- Given the ROCm install that held Lemonade is gone and only the data folder's copy is left
- When the user asks what ROCm CLI is keeping on disk
- Then the report does not call the surviving Lemonade copy unused or reclaimable

##### lemonade-installs-read-only-runtime-keeps-its-copy

_lemonade-installs-06 - Uninstalling a read-only ROCm install leaves its Lemonade copy, and the report says so_

- Given a read-only ROCm install holds a Lemonade copy
- When the user asks what ROCm CLI is keeping on disk
- Then the report does not say that copy is removed with its ROCm install
- When the user uninstalls the ROCm install holding Lemonade
- Then that Lemonade copy is still on disk

##### lemonade-installs-refused-on-too-old-host-libraries

_lemonade-installs-07 - A Lemonade install on a host with too old a glibc and no OpenSSL 3 is refused before downloading_

- Given this host's glibc is older than the pinned Lemonade server needs and it has no OpenSSL 3
- When the user installs the Lemonade engine
- Then the Lemonade install is refused for the host's libraries before anything is downloaded

##### lemonade-installs-host-library-check-opt-out

_lemonade-installs-08 - Turning the host-library check off lets a Lemonade install go ahead with a warning_

- Given this host's glibc is older than the pinned Lemonade server needs and it has no OpenSSL 3
- And the user has turned off the Lemonade host-library check
- And the drive for a new Lemonade install cannot hold even Lemonade itself
- When the user installs the Lemonade engine
- Then the user is warned that the host's libraries are too old and the install went ahead
- And the Lemonade install is refused before anything is downloaded

##### lemonade-installs-refused-on-too-old-host-libraries-when-installed

_lemonade-installs-09 - Re-running a Lemonade install on a host too old for it leaves the installed copy as it is_

- Given this host's glibc is older than the pinned Lemonade server needs and it has no OpenSSL 3
- And the pinned Lemonade is already installed in the data folder
- When the user installs the Lemonade engine
- Then the Lemonade install is refused for the host's libraries and the installed copy is left as it is

##### lemonade-installs-offers-the-active-sdk

_lemonade-installs-10 - A Lemonade install says the active ROCm SDK is offered to it and stages the root Lemonade accepts_

- Given a ROCm SDK is active that has the Linux wheel layout and a version file
- And the drive for a new Lemonade install cannot hold even Lemonade itself
- When the user installs the Lemonade engine
- Then the user is told the active ROCm SDK is offered to Lemonade as its ROCm runtime
- And the root staged for that SDK links to the SDK's HIP library and carries its version
- And the Lemonade install is refused before anything is downloaded

##### lemonade-installs-does-not-claim-an-sdk-it-cannot-offer

_lemonade-installs-11 - A Lemonade install does not say the active ROCm SDK is offered when its version cannot be read_

- Given a ROCm SDK is active that has the Linux wheel layout and no version file
- And the drive for a new Lemonade install cannot hold even Lemonade itself
- When the user installs the Lemonade engine
- Then the user is not told an ROCm SDK is offered to Lemonade and no root is staged
- And the Lemonade install is refused before anything is downloaded

##### lemonade-installs-offers-the-windows-sdk-as-it-is

_lemonade-installs-12 - A Lemonade install on Windows says the active ROCm SDK is offered to it and stages nothing_

- Given a ROCm SDK is active that has the Windows wheel layout and a version file
- And the drive for a new Lemonade install cannot hold even Lemonade itself
- When the user installs the Lemonade engine
- Then the user is told the active ROCm SDK is offered to Lemonade as its ROCm runtime
- And no root is staged for that SDK
- And the Lemonade install is refused before anything is downloaded

##### lemonade-installs-reinstall-refused-without-space-keeps-installed-copy

_lemonade-installs-13 - A Lemonade reinstall the drive cannot hold is refused and leaves the installed copy as it is_

- Given this host's glibc is older than the pinned Lemonade server needs and it has no OpenSSL 3
- And the pinned Lemonade is already installed in the data folder
- And the installed Lemonade is larger than the free space an install needs
- And the user has turned off the Lemonade host-library check
- And the drive for a new Lemonade install cannot hold even Lemonade itself
- When the user reinstalls the Lemonade engine
- Then the Lemonade reinstall is refused and the installed copy is left as it is

##### lemonade-installs-backend-download-shows-progress

_lemonade-installs-14 - A Lemonade backend download shows which file is arriving and how much of it has arrived_

- Given Lemonade's backend install downloads two files and does not know the size of the second
- When the user serves a model and Lemonade installs its backend
- Then the user sees the first file, which of the two it is, and how much of it has arrived with its percentage
- And the user sees the second file and how much of it has arrived, with no percentage
- And the backend install completes

##### lemonade-installs-quiet-backend-install-keeps-talking

_lemonade-installs-15 - A backend install that goes quiet still tells the user it is working_

- Given Lemonade's backend install goes quiet for several seconds after its first progress
- When the user serves a model and Lemonade installs its backend
- Then the user is told again and again that the backend install is still running, and for how long
- And no such notice comes after the install has finished

##### lemonade-installs-failed-backend-install-says-why-and-starts-over

_lemonade-installs-16 - A failed backend install says why, and its retry counts from the start_

- Given Lemonade's backend install fails once with a reason and then succeeds
- When the user serves a model and Lemonade installs its backend
- Then the user is told the reason Lemonade gave for the failure
- And Lemonade was asked to install the backend twice
- And the second attempt's progress starts from its own beginning
- And the backend install completes

##### lemonade-installs-stalled-backend-install-is-given-up-on

_lemonade-installs-17 - A Lemonade that stops answering does not hold serving forever_

- Given Lemonade's backend install stops sending anything after it starts
- When the user serves a model and Lemonade installs its backend
- Then serving stops with an error saying Lemonade sent nothing and does not ask it to install again

##### lemonade-installs-failure-after-complete-still-fails

_lemonade-installs-18 - A failure Lemonade reports after saying the install completed still fails it_

- Given Lemonade's backend install says it completed and then reports a failure
- When the user serves a model and Lemonade installs its backend
- Then serving stops with the reason Lemonade gave and does not ask it to install again
- And the backend install does not complete

##### lemonade-installs-environment-key-is-presented

_lemonade-installs-19 - A Lemonade API key in the environment is presented by the backend install_

- Given Lemonade's backend install succeeds
- And the user's environment holds a Lemonade API key
- When the user serves a model and Lemonade installs its backend
- Then Lemonade was asked to install the backend with that key
- And the backend install completes

##### lemonade-installs-unsendable-environment-key-is-refused

_lemonade-installs-20 - A Lemonade API key the install cannot send is refused without being shown or retried_

- Given Lemonade's backend install succeeds
- And the user's environment holds a Lemonade API key with a character an HTTP header cannot carry
- When the user serves a model and Lemonade installs its backend
- Then serving stops saying the Lemonade API key cannot be sent
- And Lemonade was not asked to install the backend

#### Local server record cleanup

##### service-cleanup-removes-every-file-a-record-owns

_service-cleanup-01 - Removing a stopped record deletes every file it owns_

- Given a local server record that is no longer running
- And an interrupted save left a second copy of that server's API key
- When the user removes that local server record
- Then the CLI names the log file before deleting it
- And every file belonging to that record is gone
- And the second copy of that server's API key is gone
- And the CLI counts that copy among the files it removed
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
- And an interrupted save left a second copy of that server's API key
- And an engine state file whose local server record was deleted by hand
- And an interrupted save left a copy of the API key of the record deleted by hand
- When the user previews a prune of every record that is not running
- Then the preview lists the record and the leftover file
- And the preview lists the leftover copy of the API key
- And every file belonging to that record is still there
- When the user prunes every record that is not running
- Then every file belonging to that record is gone
- And the second copy of that server's API key is gone
- And the leftover engine state file is gone
- And the leftover copy of the API key is gone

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

##### logs-follow-stopped-service-returns

_logs-04 - Following a stopped server's logs prints them and returns_

- Given a stopped local server whose log shows a download at 43 percent
- When the user follows that server's logs
- Then the CLI prints the download line, says it is not following, and exits

##### logs-follow-requires-service

_logs-05 - Following without naming a server is refused_

- When the user asks to follow logs without naming a service
- Then the CLI refuses because --follow needs --service

##### logs-services-follow-stopped-service-returns

_logs-06 - Following a stopped server's logs through the services command returns_

- Given a stopped local server whose log shows a download at 43 percent
- When the user follows that server's logs with rocm services logs -f
- Then the CLI prints the download line, says it is not following, and exits

##### logs-follow-failed-service-exits-nonzero

_logs-07 - Following a failed server's logs prints them and exits with an error_

- Given a failed local server whose log shows a download at 43 percent
- When the user follows that server's logs
- Then the CLI prints the download line, says it is not following, and exits with an error

##### logs-invalid-byte-keeps-matching-lines

_logs-08 - A log with a byte that is not valid text still yields its matching lines_

- Given recorded command logs containing several lines about a topic and one byte that is not valid text
- When the user searches the logs for that topic
- Then the CLI reports the matching recent lines

##### logs-service-log-longer-than-the-read-bound-is-not-called-empty

_logs-09 - A server log whose only line is longer than the read bound is not reported as having no output_

- Given a local server record whose log holds one line longer than the log view reads
- When the user reads that server's log
- Then the CLI says the newest line is too long to show instead of saying there is no output

##### logs-service-log-empty-says-no-output-yet

_logs-10 - An empty server log is reported as having no output yet_

- Given a local server record whose log file is empty
- When the user reads that server's log
- Then the CLI says there is no output yet

##### logs-comfyui-log-longer-than-the-read-bound-is-not-called-empty

_logs-11 - A ComfyUI log whose only line is longer than the read bound is not reported as empty_

- Given a ComfyUI log holding one line longer than the log view reads
- When the user reads the ComfyUI logs
- Then the CLI says the ComfyUI log's newest line is too long to show instead of saying it is empty

##### logs-comfyui-log-empty-says-empty

_logs-12 - An empty ComfyUI log is reported as empty_

- Given a ComfyUI log file that is empty
- When the user reads the ComfyUI logs
- Then the CLI says the ComfyUI log is empty

##### logs-service-logs-tool-longer-than-the-read-bound-is-not-called-empty

_logs-13 - The service_logs tool does not report a log with one over-long line as empty_

- Given a local server record whose log holds one line longer than the log view reads
- When a tool-using client reads that server's log through the service_logs tool
- Then the tool says the newest line is too long to show and flags it instead of returning an empty tail unexplained

##### logs-service-logs-tool-empty-says-no-output-yet

_logs-14 - The service_logs tool reports an empty log as having no output yet_

- Given a local server record whose log file is empty
- When a tool-using client reads that server's log through the service_logs tool
- Then the tool says the server has no log output yet and does not flag an over-long line

##### logs-command-log-longer-than-the-read-bound-is-not-called-absent

_logs-15 - A command log whose only line is longer than the read bound is not reported as no logs found_

- Given a recorded command log whose only line is longer than the log view reads
- When the user lists the recorded logs
- Then the CLI lists that log as having output it could not show instead of saying no logs were found

##### logs-service-logs-tool-reports-lines-returned

_logs-16 - The service_logs tool reports the lines it returned, not the number it was asked for_

- Given a local server record whose log holds three short lines
- When a tool-using client asks the service_logs tool for 50 lines of that server's log
- Then the tool reports the three lines it returned and the 50 lines it was asked for

#### Model catalog listing

##### model-catalog-lists-aim-recipe

_model-catalog-01 - Discovering available AIM images via rocm model_

- When the user asks for the model catalog in verbose detail
- Then the catalog lists an AIM engine recipe

##### model-catalog-flags-aim-unavailable-with-no-docker-daemon

_model-catalog-02 - AIM image is flagged unavailable with no Docker daemon_

- Given no Docker daemon is reachable
- When the user asks for the model catalog in verbose detail
- Then the catalog's AIM entry is flagged unavailable for lack of Docker

##### model-catalog-warns-on-stale-aim-entry

_model-catalog-03 - A stale AIM catalog entry is flagged in rocm model --verbose_

- Given a recipe catalog whose AIM entry was last verified long ago
- When the user asks for the model catalog in verbose detail
- Then the catalog warns that the AIM entry may no longer be current

##### model-catalog-tool-client-gets-the-recommendations

_model-catalog-04 - A tool-using client asking about models gets the recommendations_

- When a tool-using client asks for the model catalog
- Then the client is given the recommended models without the per-recipe diagnostics
- And what the client is given is small enough for a locally served model to read

##### model-catalog-tool-client-can-ask-for-diagnostics

_model-catalog-05 - A tool-using client can still ask for the full diagnostics_

- When a tool-using client asks for the model catalog in verbose detail
- Then the client is given the per-recipe diagnostics

##### model-catalog-recommends-only-what-this-machine-can-run

_model-catalog-06 - A small machine is recommended models it can run_

- Given a machine whose GPU has room for only the smaller models
- When the user asks which models are recommended
- Then every model offered is one this machine can run
- And the user is told the offer was narrowed to this machine
- And the user is not told anything about shared memory

##### model-catalog-says-when-nothing-fits

_model-catalog-07 - A machine too small for any curated model is told so_

- Given a machine whose GPU is too small for any curated model
- When the user asks which models are recommended
- Then the user is told none of the curated models fit
- And no model is offered

##### model-catalog-does-not-narrow-an-unmeasured-machine

_model-catalog-08 - A machine whose memory could not be read is not narrowed_

- Given a machine whose GPU memory cannot be read
- When the user asks which models are recommended
- Then the recommendations are not narrowed to this machine
- And the user is told the list is not specific to it

##### model-catalog-assistant-is-told-what-the-user-is-told

_model-catalog-09 - An assistant is told what the user is told_

- Given a machine whose GPU has room for only the smaller models
- When the user asks which models are recommended
- And an assistant on the same machine asks the same question through its tools
- Then the assistant is given the same recommendations the user saw

##### model-catalog-narrows-a-machine-whose-graphics-share-memory

_model-catalog-10 - A machine whose graphics share system memory is recommended models that fit it_

- Given a machine whose graphics share memory with the rest of the system, with room for only the smaller models
- When the user asks which models are recommended
- Then every model offered is one this machine can run
- And the offer includes a model too large for the carve-out the adapter reports
- And each offered row says the memory it was weighed against is shared
- And the user is told the offer was narrowed to this machine
- And the user is told that memory is shared with everything else running

##### model-catalog-does-not-narrow-unreadable-shared-memory

_model-catalog-11 - A machine whose shared memory cannot be read is not narrowed_

- Given a machine whose graphics share memory with the rest of the system, and that amount cannot be read
- When the user asks which models are recommended
- Then the recommendations are not narrowed to this machine
- And the user is told the list is not specific to it

##### model-catalog-narrows-shared-memory-with-no-vram-reading

_model-catalog-12 - A machine whose graphics report no memory of their own is narrowed on the shared pool_

- Given a machine whose graphics share memory with the rest of the system and report no memory of their own
- When the user asks which models are recommended
- Then every model offered is one this machine can run
- And no model too large for that pool is offered
- And each offered row says the memory it was weighed against is shared
- And the user is told that memory is shared with everything else running

##### model-catalog-detail-names-shared-memory

_model-catalog-13 - The per-recipe detail calls shared memory what it is_

- Given a machine whose graphics share memory with the rest of the system, with room for only the smaller models
- When the user asks for the model catalog in verbose detail
- Then each recipe's memory verdict names the shared pool rather than VRAM
- And the remedy it offers is one this machine can act on

#### Model serving

##### serve-short-name-expansion

_serve-01 - Short model names are expanded to their full name_

- When the user serves a model using its short name
- Then the output shows the full model name

##### serve-short-name-consistent-across-engines

_serve-02 - Every engine expands a short name rather than serving it_

- When the user serves the same short name with different engines
- Then every engine expands it to the full name of the model it will serve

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
- And the services list reports the engine's actual backend device

##### serve-large-model-inference

_serve-06 - A large platform-specific model serves and responds to inference_

- Given a managed runtime is active
- And a large model is being served on GPU

##### serve-lemonade-inference

_serve-07 - A model served on lemonade responds to inference requests_

- Given a managed runtime is active
- And a GGUF model is being served on lemonade
- When the user sends a chat completion request
- Then the response contains a model reply
- And the response identifies the correct model
- And the services list reports the engine's actual backend device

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
- And no local server was recorded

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

_Not run on any platform in this run._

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

##### serve-aim-inference

_serve-26 - A model served on AIM responds to inference requests_

- Given a managed runtime is active
- And a model is being served on aim
- When the user sends a chat completion request
- Then the response contains a model reply
- And the response identifies the correct model

##### serve-aim-lifecycle-parity

_serve-27 - A stopped AIM service can be restarted and serves inference again_

- Given a managed runtime is active
- And a model is being served on aim
- When the user stops the AIM service
- And the user serves that same model on aim again
- And the user sends a chat completion request
- Then the response contains a model reply
- And the response identifies the correct model

##### serve-reuse-exempt-from-no-gpu-refusal

_serve-28 - Reuse succeeds on a GPU-less host_

- Given a live managed vLLM serve is already running
- When the user opens its interactive serve summary
- Then the summary reflects the reused already-running service

##### serve-unrelated-live-service-still-fails-fast

_serve-29 - A live service for another model does not soften the no-GPU refusal_

- Given a live managed Lemonade serve for an unrelated model
- And setup names an unregistered runtime folder
- When the user serves a different model with Lemonade under the GPU-required default
- Then serving is refused before any engine starts
- And the user is told no AMD GPU was detected
- And no engine was prepared for GPU serving
- And no runtime registry manifest was written

##### serve-unreusable-live-service-still-fails-fast

_serve-30 - A live service this invocation cannot reuse does not soften the no-GPU refusal_

- Given a live managed vLLM serve is already running
- When the user serves that same model with --require-api-key under the GPU-required default
- Then serving is refused before any engine starts
- And the user is told no AMD GPU was detected
- And the user is not told to stop the running server

##### serve-live-reuse-candidate-does-not-preempt-gpu-validation

_serve-31 - A reusable live service does not pull engine work ahead of --gpu validation_

- Given a live managed vLLM serve is already running
- And setup names an unregistered runtime folder
- When the user serves that same model pinned to a GPU index that does not exist
- Then serving is refused before any engine starts
- And the user is told that GPU index is unavailable
- And no runtime registry manifest was written

##### serve-recipe-mismatched-live-service-still-fails-fast

_serve-32 - A live service with a different recipe does not soften the no-GPU refusal_

- Given a live managed vLLM serve is already running
- When the user serves that same model with a tool-call parser under the GPU-required default
- Then serving is refused before any engine starts
- And the user is told no AMD GPU was detected
- And the user is not told to relaunch the server with different options

##### serve-vllm-refused-on-native-windows

_serve-33 - Serving with vLLM on native Windows is refused before anything launches_

- Given a registered read-only runtime
- And the first runtime is active
- When the user serves a model with the vLLM engine
- Then serving is refused before any engine starts
- And the user is told vLLM needs WSL or Linux, or the Lemonade engine to serve
- And no local server was recorded

##### serve-vllm-install-refused-on-native-windows

_serve-34 - Installing vLLM on native Windows is refused with the platform reason_

- When the user installs the vLLM engine
- Then the install is refused
- And the user is told vLLM needs WSL or Linux, or the Lemonade engine to install

##### serve-vllm-install-with-runtime-refused-on-native-windows

_serve-35 - Installing vLLM on native Windows with an active runtime never starts the install_

- Given a registered read-only runtime
- And the first runtime is active
- And the runtime has a Python interpreter and uv is a recording stand-in
- When the user installs the vLLM engine
- Then the install is refused
- And no vLLM install was started
- And the user is told vLLM needs WSL or Linux, or the Lemonade engine to install

##### serve-gated-aim-refused-without-hf-token

_serve-36 - A gated AIM image is refused without a Hugging Face token_

- Given Docker is watched for any call
- When the user serves a gated AIM model without passing a Hugging Face token
- Then serving is refused before any engine starts
- And the CLI explains that the model needs a Hugging Face token
- And no service was started
- And Docker was never called

##### serve-gated-aim-token-remedy-clears-refusal

_serve-37 - Passing the exported Hugging Face token clears the gated AIM refusal_

- Given Docker is watched for any call
- And a host whose only GPU is an AMD Radeon PRO W7900
- When the user serves a gated AIM model with an exported Hugging Face token while every GPU is masked
- Then serving is refused before any engine starts
- And the refusal is that no usable GPU is visible
- And Docker was never called

##### serve-aim-refused-on-unsupported-gpu

_serve-38 - An AIM image is refused on a GPU it has no profile for_

- Given Docker is watched for any call
- And a host whose only GPU is an AMD Instinct MI300X
- When the user serves a Radeon-only AIM image
- Then serving is refused before any engine starts
- And the CLI says the image has no profile for this GPU and names the GPUs it supports
- And Docker was never called

##### serve-aim-refused-when-it-needs-several-gpus

_serve-39 - An AIM image that needs several GPUs is refused_

- Given Docker is watched for any call
- And a host whose only GPU is an AMD Instinct MI300X
- When the user serves an AIM image that needs eight GPUs
- Then serving is refused before any engine starts
- And the CLI says the image needs eight GPUs and multi-GPU serving is not supported
- And Docker was never called

##### serve-stop-leaves-no-background-helper

_serve-40 - Serving a model with no automation enabled starts no background helper_

- Given a managed runtime is active
- When the user serves a GGUF model on lemonade with no automation enabled
- Then serving started no background helper

##### serve-oom-launch-memory-guidance

_serve-41 - A launch that runs out of GPU memory names the memory knobs_

_Not run on any platform in this run._

##### serve-wsl-refusal-names-the-wsl-driver-status

_serve-42 - Serving on a WSL host whose ROCDXG library the loader cannot find is refused with WSL advice_

- Given a WSL machine whose ROCDXG library is in neither the linker cache nor LD_LIBRARY_PATH
- When the user serves a model under the GPU-required default on that machine
- Then serving is refused before any engine starts
- And the user is told no AMD GPU was detected
- And the refusal points the user at the WSL driver status instead of /dev/kfd
- And inspecting that machine reports the driver status as missing, which is what the refusal sends the user to check

##### serve-wait-conflicts-with-attached-modes

_serve-43 - Waiting for readiness cannot be combined with attached mode_

- When the user serves a model with both --wait and --verbose
- Then the CLI refuses and names the conflicting flags

##### serve-invalid-port-rejected

_serve-44 - Serving with an out-of-range port is refused with a clear reason_

- When the user serves a model with an out-of-range port
- Then serving is refused before any engine starts
- And the user is told the port must be between 1 and 65535

##### serve-explicit-port-reserved

_serve-45 - Serving on a port another managed service already holds is refused_

_Not run on any platform in this run._

##### serve-explicit-port-in-use-by-untracked-process

_serve-46 - Serving on a port an untracked process already holds is refused_

_Not run on any platform in this run._

##### serve-auto-port-skips-occupied

_serve-47 - Automatic serving skips an occupied default port_

_Not run on any platform in this run._

##### serve-explicit-port-refused-for-live-equivalent

_serve-48 - An explicit port that differs from a running equivalent service is refused_

- Given a managed runtime is active
- And an unauthenticated Lemonade service is already running for that model
- When the user serves that same model again on an explicit port other than the running one
- Then the CLI refuses and names the port the running service uses
- And the CLI names the exact command to stop the existing service

##### serve-restart-refused-when-port-claimed

_serve-49 - Restarting a service whose port another service holds is refused_

- Given a managed runtime is active
- And another managed service already reserves the default serve port
- And a stopped managed service is recorded on the default serve port
- When the user restarts the stopped service
- Then the restart is refused naming the service that holds the port

##### serve-anthropic-endpoint-advertised

_serve-50 - A served model advertises an Anthropic-compatible endpoint_

- Given a managed runtime is active
- And a model is being served on GPU
- When the user lists running services
- Then the service details include an Anthropic-compatible messages endpoint
- And the service details still include the existing OpenAI-compatible endpoint

##### serve-anthropic-messages-inference

_serve-51 - A served model responds to an Anthropic Messages API request_

- Given a managed runtime is active
- And a model is being served on GPU
- When the user sends a request to the Anthropic messages endpoint
- Then the response is a valid Anthropic Messages API response
- And the Anthropic response identifies the correct model

##### serve-anthropic-endpoint-readiness

_serve-52 - Readiness covers the Anthropic-compatible endpoint_

- Given a managed runtime is active
- And a model is being served on GPU
- When the CLI reports the service as ready
- Then both the OpenAI-compatible and Anthropic-compatible endpoints are reported healthy

##### serve-anthropic-messages-tool-use

_serve-53 - A served model handles tool use via the Anthropic Messages API_

- Given a managed runtime is active
- And a model with tool calling enabled is being served on GPU
- When the user sends a tool-use request to the Anthropic messages endpoint
- Then the response contains a tool_use content block
- And the tool_use block names a tool and arguments from the request

##### serve-anthropic-messages-streaming

_serve-54 - A served model streams responses via the Anthropic Messages API_

- Given a managed runtime is active
- And a model is being served on GPU
- When the user sends a streaming request to the Anthropic messages endpoint
- Then the response is delivered as Anthropic-style server-sent events
- And the streamed content reassembles into a complete reply

##### serve-small-assistant-short-name

_serve-55 - The recommended small assistant serves from its short name alone_

- Given a managed runtime is active
- And the recommended small assistant is being served by its short name
- When the user sends a chat completion request
- Then the response contains a model reply
- And the response identifies the correct model

##### serve-missing-gguf-variant-refused

_serve-56 - Serving a Hugging Face repo with no quantization variant is refused_

- When the user serves a Hugging Face repo with no quantization variant on Lemonade
- Then serving is refused before any engine starts
- And the user is told the model needs an explicit GGUF variant
- And no quantization is suggested for a repo the CLI has not inspected
- And no local server was recorded

##### serve-lemonade-complex-registered-inference

_serve-57 - A registered vision GGUF retains the Lemonade router and managed lifecycle_

- Given a managed runtime is active
- And a registered vision GGUF is being served on lemonade on its own port
- Then the managed engine state confirms the Lemonade router loaded the registered model
- When the user sends a chat completion request
- Then the response contains a model reply
- And the response identifies the correct model
- When the user stops the scenario's managed Lemonade service
- Then the managed service is stopped and its endpoint is closed

##### serve-lemonade-simple-registered-direct-route

_serve-58 - A simple registered GGUF name is served directly by the selected GPU backend_

- Given a managed runtime is active
- And a simple registered GGUF is being served on lemonade on its own port
- Then the managed engine state records direct serving by the selected GPU backend
- When the user sends a chat completion request
- Then the response contains a model reply
- And the response identifies the correct model
- When the user stops the scenario's managed Lemonade service
- Then the managed service is stopped and its endpoint is closed

##### serve-endpoint-key-readable-by-owner-only

_serve-59 - Only the user who started a key-protected server can read its key_

- Given a managed runtime is active
- When the user serves a model that requires an API key
- Then the server's API key is kept where only that user can read it

##### serve-smoke-failure-summary

_serve-60 - A launch whose first chat request fails is not presented as ready_

_Not run on any platform in this run._

##### serve-vllm-key-guards-every-route

_serve-61 - A key-protected vLLM endpoint refuses keyless requests outside the OpenAI API_

- Given a managed runtime is active
- And a model is being served on GPU behind an API key
- When a client calls the server's routes without the key
- Then every route outside the OpenAI API refuses the call as unauthorized
- And the health check answers without the key
- When the client repeats those calls with the key
- Then every one of those calls succeeds

##### serve-vllm-broken-extensions-reported-not-usable

_serve-62 - A vLLM install whose compiled extensions do not import is not reported as ready_

- Given a vLLM install whose compiled extensions do not import
- When the user lists the engines of that install
- Then vLLM is reported as installed but not usable
- And the report names the extension that failed to import

##### serve-aim-key-guards-every-route

_serve-63 - A key-protected AIM endpoint refuses keyless requests outside the OpenAI API_

- Given a managed runtime is active
- And a model is being served on aim behind an API key
- When a client calls the server's routes without the key
- Then every route outside the OpenAI API refuses the call as unauthorized
- And the health check answers without the key
- When the client repeats those calls with the key
- Then every one of those calls succeeds

##### serve-interactive-startup-progress

_serve-64 - Interactive serve shows how to follow startup and exits when the model is served_

- Given a managed runtime is active
- When the user serves a model on GPU under a real terminal
- Then the terminal names the command that follows the server's log
- And the named log command runs successfully
- And the serve exits cleanly and the endpoint lists the model

##### serve-startup-exit-names-log

_serve-65 - An engine that exits during interactive startup fails the serve and names its log_

_Not run on any platform in this run._

##### serve-vllm-extension-load-hint

_serve-66 - A launch that died on a vLLM compiled extension that did not load says so and points at diagnose_

_Not run on any platform in this run._

##### serve-scripted-death-after-startup

_serve-67 - A managed engine that dies after startup fails loudly_

- Given the scripted engine is armed to die shortly after startup
- When the user serves a model expecting the engine to crash after startup
- Then serving fails with a non-zero exit and names the crash
- And the service record and its engine state both read failed

##### serve-scripted-external-stop-while-attached

_serve-68 - An externally stopped attached serve exits cleanly, not as a crash_

- Given the scripted engine is armed to run until stopped
- When the user attaches to the scripted serve in the background
- And another shell stops that service while it is attached
- Then the attached serve exits zero and reports a stop, not a crash
- And the service record does not read failed

##### serve-managed-engine-dies-at-startup

_serve-69 - An engine that dies at startup fails the serve and names its log_

- Given the managed engine dies during startup
- When the user serves a model with Lemonade
- Then serving fails and names the engine's own log
- When the user serves the same model again
- Then that serve reaches the engine launch again and fails the same way

##### serve-accepts-an-apu-the-kernel-gives-no-compute-node

_serve-70 - Serving is not refused on a Vulkan-only APU the kernel gives no compute node_

- Given a host whose only GPU is a gfx90c Vega iGPU the kernel reports no compute node for
- When the user is told to serve on Lemonade because this GPU has no ROCm build
- Then serving got past the no-GPU pre-flight and reported this host's usable GPU

##### serve-rejects-no-advertised-device-policy

_serve-71 - Every device policy the serve command offers is one it accepts_

- When the user serves a model under each device policy the command offers
- Then no policy is refused for being that policy

##### serve-vllm-fatal-startup-error-named

_serve-72 - A launch whose engine hit a GPU fault during startup names the fault instead of blaming memory_

_Not run on any platform in this run._

##### serve-wait-fatal-startup-error-named

_serve-73 - A --wait whose engine died of a GPU fault during startup names the fault and does not advise a longer timeout_

_Not run on any platform in this run._

##### serve-startup-exit-names-fatal-error

_serve-74 - An interactive serve whose engine died of a GPU fault during startup names the fault_

_Not run on any platform in this run._

##### serve-wait-on-reused-server-names-no-cause

_serve-75 - A --wait on an already-running server that dies of a GPU fault names no cause and keeps the timeout advice_

- Given a live managed vLLM serve is already running and its engine will die of a GPU fault
- When the user serves that same model with --wait on the running server
- Then the --wait failure says the server exited and offers the longer readiness timeout
- And the --wait failure names no fatal startup error from the earlier launch's log

##### serve-apu-vllm-reserves-a-smaller-share

_serve-76 - A vLLM launch on an APU reserves a smaller share of memory and says so_

_Not run on any platform in this run._

##### serve-apu-vllm-keeps-the-users-reservation

_serve-77 - A memory reservation the user asked for is not replaced on an APU_

_Not run on any platform in this run._

##### serve-discrete-gpu-vllm-keeps-its-own-default

_serve-78 - A discrete GPU is left on vLLM's own memory reservation_

_Not run on any platform in this run._

##### serve-apu-reuses-a-server-started-without-the-default

_serve-79 - A vLLM server started without the APU memory default is still reused_

- Given a machine whose only GPU shares system memory, with the pool it may use readable
- And a live managed vLLM serve is already running
- When the user opens its interactive serve summary
- Then the summary reflects the reused already-running service

##### serve-apu-vllm-keeps-its-own-default-under-a-gpu-mask-it-cannot-read

_serve-80 - An APU launched under a GPU visibility mask naming a UUID is left on vLLM's own memory reservation_

_Not run on any platform in this run._

##### serve-apu-vllm-keeps-its-own-default-beside-a-second-gpu

_serve-81 - An APU beside a second GPU is left on vLLM's own memory reservation_

_Not run on any platform in this run._

##### serve-apu-vllm-keeps-its-own-default-when-a-mask-leaves-only-the-apu

_serve-82 - An APU beside a second GPU, with a visibility mask keeping only the APU, is left on vLLM's own memory reservation_

_Not run on any platform in this run._

##### serve-oom-on-the-apu-default-says-it-was-already-limited

_serve-83 - A launch that ran out of memory under the APU default says it was already limited_

_Not run on any platform in this run._

##### serve-apu-default-note-on-the-plain-output

_serve-84 - A piped serve on an APU prints the note about the smaller memory reservation_

_Not run on any platform in this run._

##### serve-apu-default-note-on-the-attached-output

_serve-85 - An attached serve on an APU prints the note about the smaller memory reservation_

- Given a machine whose only GPU shares system memory, with the pool it may use readable
- And the scripted engine is armed to die shortly after startup
- When the user serves the model on vLLM attached and the scripted engine crashes after startup
- Then the serve output says vLLM was given a smaller memory reservation

##### serve-apu-default-note-when-attaching-to-a-running-server

_serve-86 - Attaching to a running server that was started with the APU default says so_

- Given a machine whose only GPU shares system memory, with the pool it may use readable
- And a live managed vLLM serve that was started with the APU memory default is already running
- When the user attaches to that running serve with --verbose
- Then the serve reports the model is already being served and notes the reservation it runs with

##### serve-discrete-gpu-isolated-by-a-mask-keeps-its-own-default

_serve-87 - A discrete GPU isolated by a visibility mask beside an APU is left on vLLM's own memory reservation_

_Not run on any platform in this run._

##### serve-lemonade-backend-crash-refused

_serve-88 - Serving with a GPU backend that crashes when it is run fails at once and names the exit code_

- Given the GPU backend Lemonade would serve with crashes as soon as it is run
- When the user serves a model with Lemonade
- Then serving is refused in seconds rather than after a readiness timeout
- And the refusal reports the exit code the backend crashed with, in hexadecimal
- And the refusal names a fix, and the CLI explains that fix when it is asked for

##### serve-lemonade-backend-without-gpu-refused

_serve-89 - Serving with a GPU backend that reports no GPU device is refused rather than run on the CPU_

- Given the GPU backend Lemonade would serve with starts but reports no GPU device
- When the user serves a model with Lemonade
- Then serving is refused rather than run on the CPU
- And the user is told to look at the GPU rather than at the backend

##### serve-vllm-server-runs-in-the-managed-runtime

_serve-90 - A vLLM server runs inside the managed runtime it was started for_

- Given a managed runtime is active
- And a model is being served on GPU
- Then the vLLM server process runs in the managed runtime's SDK environment
- And the ROCm libraries the vLLM server loaded come from the managed SDK

##### serve-services-list-names-the-backend-rocm-version

_serve-91 - The services list names the ROCm version a server's backend was built for_

- Given a served model whose backend was built for ROCm 7.13.0
- When the user lists running services
- Then the list names ROCm 7.13.0 as the version of that server's backend

##### serve-services-list-omits-an-unknown-backend-rocm-version

_serve-92 - The services list names no ROCm version for a server that has not reported one_

- Given a served model that has not reported a backend ROCm version
- When the user lists running services
- Then the list names no ROCm version for that server's backend

##### serve-backend-rocm-help-points-at-the-runtime-list

_serve-93 - The help for a server's backend ROCm version says where to compare it with the active runtime_

- When the user reads the help of the serve and services list commands
- Then both helps say the backend ROCm version can differ from the active runtime's
- And both helps name the runtime list as where the active runtime is shown
- And the runtime list the helps name runs and says which runtime is active

##### serve-malformed-port-window-refused

_serve-94 - A malformed automatic port window is refused before any engine starts_

- When the user serves a model with automatic port selection and a malformed port window
- Then serving is refused before any engine starts
- And the user is told the port window must be a first and a last port
- And no local server was recorded

##### serve-auto-port-stays-inside-window

_serve-95 - Automatic serving does not leave a window whose only port is occupied_

_Not run on any platform in this run._

#### Naming a local server that does not exist

##### service-unknown-stop

_service-unknown-01 - Stopping an unknown local server says it does not exist_

- When the user runs "services stop nope --yes" naming a local server that does not exist
- Then the CLI says there is no local server named "nope" and points at the full list
- And the full list really has no local server named "nope"

##### service-unknown-restart

_service-unknown-02 - Restarting an unknown local server says it does not exist_

- When the user runs "services restart nope --yes" naming a local server that does not exist
- Then the CLI says there is no local server named "nope" and points at the full list
- And the full list really has no local server named "nope"

##### service-unknown-logs

_service-unknown-03 - Showing an unknown local server's logs says it does not exist_

- When the user runs "services logs nope" naming a local server that does not exist
- Then the CLI says there is no local server named "nope" and points at the full list
- And the full list really has no local server named "nope"

##### service-unknown-remove

_service-unknown-04 - Removing an unknown local server's record says it does not exist_

- When the user runs "services remove nope --yes" naming a local server that does not exist
- Then the CLI says there is no local server named "nope" and points at the full list
- And the full list really has no local server named "nope"

##### service-unknown-logs-service

_service-unknown-05 - `rocm logs --service` for an unknown local server says it does not exist_

- When the user runs "logs --service nope" naming a local server that does not exist
- Then the CLI says there is no local server named "nope" and points at the full list
- And the full list really has no local server named "nope"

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

##### networking-custom-host-needs-explicit-port

_networking-04 - A non-canonical host without an explicit port is refused up front_

- When the user serves a model bound to a non-canonical host without an explicit port
- Then serving is refused before any engine starts
- And the user is told to pass an explicit port for that host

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

_lifecycle-25 - Linux - uninstall that keeps the binaries keeps the shell PATH change and the fish completions_

_Not run on any platform in this run._

##### lifecycle-linux-uninstall-path-failure-keeps-binaries

_lifecycle-26 - Linux - uninstall that cannot undo the PATH change removes nothing, so it can be retried_

_Not run on any platform in this run._

##### lifecycle-linux-uninstall-follows-the-installer-record

_lifecycle-27 - Linux - uninstall undoes the PATH change in a profile it finds only through the installer's record_

_Not run on any platform in this run._

##### lifecycle-linux-install-output-banner-and-hint

_lifecycle-28 - Linux - a piped install prints the get-started block without the art, and a hint that names the installed binary, with no ANSI escapes_

_Not run on any platform in this run._

##### lifecycle-linux-install-output-no-color-env

_lifecycle-29 - Linux - NO_COLOR keeps the installer output free of ANSI escapes_

_Not run on any platform in this run._

##### lifecycle-linux-install-failure-marker

_lifecycle-30 - Linux - an installer failure is marked with the !! prefix and carries no ANSI escapes when piped_

_Not run on any platform in this run._

##### lifecycle-windows-install-output-banner

_lifecycle-31 - Windows - a piped install prints the get-started block with a hint that names the installed binary, and no ANSI escapes_

_Not run on any platform in this run._

##### lifecycle-linux-fish-configured-from-bash

_lifecycle-32 - Linux - a bash login shell on a machine with fish also gets fish's PATH and completions, and uninstall undoes both_

_Not run on any platform in this run._

##### lifecycle-linux-fish-completions-not-ours-kept

_lifecycle-33 - Linux - uninstall leaves fish completions the installer did not write, and says so_

_Not run on any platform in this run._

##### lifecycle-linux-fish-completions-removal-failure-warns

_lifecycle-34 - Linux - fish completions that cannot be removed are a warning, and the rest of the uninstall still happens_

_Not run on any platform in this run._

##### lifecycle-linux-fish-existing-completions-left-alone

_lifecycle-35 - Linux - the installer leaves a rocm.fish it did not write, says so, and uninstall leaves it too_

_Not run on any platform in this run._

##### lifecycle-linux-default-rejects-untrusted-signer

_lifecycle-36 - Linux - installing a specific version with the signature requirement turned off still checks the pinned release key and rejects an untrusted signer_

_Not run on any platform in this run._

##### lifecycle-linux-default-rejects-missing-signature

_lifecycle-37 - Linux - a release install that asks for nothing still rejects a bundle with no signature_

_Not run on any platform in this run._

##### lifecycle-linux-pr-channel-installs-ci-build

_lifecycle-38 - Linux - the pr channel installs the newest unexpired CI build of a pull request on its checksum alone_

_Not run on any platform in this run._

##### lifecycle-windows-pr-channel-installs-ci-build

_lifecycle-39 - Windows - the pr channel installs the newest unexpired CI build of a pull request on its checksum alone_

_Not run on any platform in this run._

##### lifecycle-linux-pr-channel-refuses-required-signature

_lifecycle-40 - Linux - the pr channel refuses to skip a required signature, and installs nothing_

_Not run on any platform in this run._

##### lifecycle-windows-pr-channel-refuses-required-signature

_lifecycle-41 - Windows - the pr channel refuses to skip a required signature, and installs nothing_

_Not run on any platform in this run._

##### lifecycle-linux-pr-channel-refuses-bundle-without-signature

_lifecycle-42 - Linux - the pr channel refuses an unsigned bundle when a public key is supplied, and installs nothing_

_Not run on any platform in this run._

##### lifecycle-windows-pr-channel-refuses-bundle-without-signature

_lifecycle-43 - Windows - the pr channel refuses an unsigned bundle when a public key is supplied, and installs nothing_

_Not run on any platform in this run._

##### lifecycle-linux-pr-channel-refuses-expired-builds

_lifecycle-44 - Linux - the pr channel refuses a pull request whose CI builds have all expired, and installs nothing_

_Not run on any platform in this run._

##### lifecycle-windows-pr-channel-refuses-expired-builds

_lifecycle-45 - Windows - the pr channel refuses a pull request whose CI builds have all expired, and installs nothing_

_Not run on any platform in this run._

##### lifecycle-linux-pr-channel-rejects-bad-checksum

_lifecycle-46 - Linux - the pr channel rejects a bundle whose checksum does not match, and installs nothing_

_Not run on any platform in this run._

##### lifecycle-windows-pr-channel-rejects-bad-checksum

_lifecycle-47 - Windows - the pr channel rejects a bundle whose checksum does not match, and installs nothing_

_Not run on any platform in this run._

##### lifecycle-linux-pr-channel-unknown-pull-request

_lifecycle-48 - Linux - the pr channel names a pull request GitHub does not know, and installs nothing_

_Not run on any platform in this run._

##### lifecycle-windows-pr-channel-unknown-pull-request

_lifecycle-49 - Windows - the pr channel names a pull request GitHub does not know, and installs nothing_

_Not run on any platform in this run._

##### lifecycle-linux-pr-channel-malformed-number

_lifecycle-50 - Linux - a channel that is not pr-<number> is refused before gh is called, and installs nothing_

_Not run on any platform in this run._

##### lifecycle-windows-pr-channel-malformed-number

_lifecycle-51 - Windows - a channel that is not pr-<number> is refused before gh is called, and installs nothing_

_Not run on any platform in this run._

##### lifecycle-linux-pr-channel-no-ci-run

_lifecycle-52 - Linux - the pr channel names a pull request CI has not run for, and installs nothing_

_Not run on any platform in this run._

##### lifecycle-windows-pr-channel-no-ci-run

_lifecycle-53 - Windows - the pr channel names a pull request CI has not run for, and installs nothing_

_Not run on any platform in this run._

##### lifecycle-linux-pr-channel-gh-missing

_lifecycle-54 - Linux - the pr channel names the missing GitHub CLI, and installs nothing_

_Not run on any platform in this run._

##### lifecycle-windows-pr-channel-gh-missing

_lifecycle-55 - Windows - the pr channel names the missing GitHub CLI, and installs nothing_

_Not run on any platform in this run._

##### lifecycle-linux-pr-channel-refuses-download-base

_lifecycle-56 - Linux - the pr channel refuses a download base before gh is called, and installs nothing_

_Not run on any platform in this run._

##### lifecycle-windows-pr-channel-refuses-download-base

_lifecycle-57 - Windows - the pr channel refuses a download base before gh is called, and installs nothing_

_Not run on any platform in this run._

##### lifecycle-linux-progress-single-line

_lifecycle-58 - Linux - a download draws one progress bar that stays inside the terminal_

_Not run on any platform in this run._

##### lifecycle-linux-progress-narrow-terminal

_lifecycle-59 - Linux - a terminal too narrow for a bar downloads quietly and says why_

_Not run on any platform in this run._

##### lifecycle-linux-progress-wget-fallback

_lifecycle-60 - Linux - the wget fallback keeps its progress bar inside the terminal_

_Not run on any platform in this run._

##### lifecycle-linux-progress-piped-into-shell

_lifecycle-61 - Linux - piping the installer into a shell still sizes the bar from the terminal_

_Not run on any platform in this run._

##### lifecycle-linux-progress-unsized-terminal

_lifecycle-62 - Linux - a terminal reporting no size still gets a progress bar_

_Not run on any platform in this run._

##### lifecycle-linux-progress-zero-padded-columns

_lifecycle-63 - Linux - a zero-padded COLUMNS does not abort the install_

_Not run on any platform in this run._

##### lifecycle-linux-reinstall-refuses-record-entry-outside-install-dir

_lifecycle-64 - Linux - a reinstall does not delete a file outside the install directory named by a recorded entry with .._

_Not run on any platform in this run._

##### lifecycle-linux-switch-mixed-case-requires-signature

_lifecycle-65 - Linux - a signature required as ROCM_CLI_REQUIRE_SIGNATURE=True is refused for a pull request build, as =1 is, and installs nothing_

_Not run on any platform in this run._

##### lifecycle-windows-switch-spelled-off-keeps-user-path-shell

_lifecycle-66 - Windows - ROCM_CLI_UPDATE_SHELL_PATH=Off leaves the user PATH alone_

_Not run on any platform in this run._

##### lifecycle-linux-switch-unrecognised-signature-value

_lifecycle-67 - Linux - an unrecognised ROCM_CLI_REQUIRE_SIGNATURE value is refused by name before gh is called, and installs nothing_

_Not run on any platform in this run._

##### lifecycle-windows-switch-unrecognised-signature-value

_lifecycle-68 - Windows - an unrecognised ROCM_CLI_REQUIRE_SIGNATURE value is refused by name before gh is called, and installs nothing_

_Not run on any platform in this run._

##### lifecycle-linux-switch-unrecognised-path-value

_lifecycle-69 - Linux - an unrecognised ROCM_CLI_UPDATE_SHELL_PATH value is refused by name before gh is called, and installs nothing_

_Not run on any platform in this run._

##### lifecycle-windows-switch-unrecognised-path-value

_lifecycle-70 - Windows - an unrecognised ROCM_CLI_UPDATE_USER_PATH value is refused by name before gh is called, and installs nothing_

_Not run on any platform in this run._

##### lifecycle-linux-switch-unrecognised-download-only-value

_lifecycle-71 - Linux - an unrecognised ROCM_CLI_DOWNLOAD_ONLY value is refused by name before gh is called, and installs nothing_

_Not run on any platform in this run._

##### lifecycle-windows-switch-spelled-off-keeps-user-path

_lifecycle-72 - Windows - ROCM_CLI_UPDATE_USER_PATH=False leaves the user PATH alone_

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
- When the user inspects the system in full detail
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
- And the SDK install leaves the torch the runtime held as it was
- And the install does not offer to reinstall the engine over the kept torch
- And the runtime's device health is still reported

##### runtime-update-reports-freshness

_runtime-05 - The update check reports the active runtime's freshness_

- Given a managed runtime is active
- When the user checks for runtime updates
- Then the report states the runtime's freshness against the channel index

##### runtime-install-records-the-real-folder

_runtime-06 - Previewing an install through a linked runtimes folder names the real folder_

- Given a machine whose runtimes folder is a link to somewhere else
- And a uv is already installed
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

_runtime-08 - Previewing a nightly SDK install reports the newest layout's provenance_

- Given a uv is already installed
- When the user dry-runs a nightly SDK install for a known family
- Then the SDK preview reports next-layout nightly provenance

##### runtime-resolve-canonical-release

_runtime-09 - Previewing a release SDK install resolves the newest layout's aggregate for this GPU_

- Given a machine with an AMD GPU
- And a uv is already installed
- When the user dry-runs a release SDK install for this host
- Then the SDK preview reports next-layout release provenance
- And the SDK preview requests the device payload for this host's GPU

##### runtime-rollback-help-states-single-level-limit

_runtime-10 - Stating rollback's single-level limit in --help_

- When the user asks for rollback help
- Then the help states that rollback remembers only one runtime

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

_runtime-16 - Reinstalling Lemonade pairs its ROCm backend with the active SDK_

- Given a managed runtime is active
- And the lemonade engine is installed
- And the selected Lemonade backend's llama-server binary has been deleted
- When the user reinstalls the lemonade engine
- Then Lemonade's ROCm backend is paired with the active SDK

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
- And the refusal points at examining what this host supports

##### runtime-install-preview-notes-newer-host-rocm

_runtime-20 - Previewing an install on a host with newer ROCm explains why the older SDK is selected_

- Given a release tarball catalog whose newest ROCm is older than the host's
- And a machine whose own ROCm install reports a newer version with a packaging build number
- When the user previews a tarball SDK install
- Then the preview explains that the host's newer ROCm is passed over for the selected SDK
- And the preview installed no runtime

##### runtime-install-preview-ignores-unreadable-host-rocm

_runtime-21 - Previewing an install on a host whose ROCm version cannot be read makes no newer-host claim_

- Given a release tarball catalog whose newest ROCm is older than the host's
- And a machine whose own ROCm install reports a version with an unreadable build suffix
- When the user previews a tarball SDK install
- Then the preview selects the newest SDK in the catalog
- And the preview does not claim the host's ROCm is newer
- And the preview installed no runtime

##### runtime-freeform-prefix-with-quote-is-one-argument

_runtime-22 - A natural-language install into a folder named with a quote keeps the folder one argument_

- Given the CLI cannot reach a usable Python
- When the user approves a natural-language SDK install into a folder whose name has a quote
- Then the request plan names that folder as a single argument
- And the executed command names that folder as a single argument

##### runtime-install-preview-prepares-no-python

_runtime-23 - Previewing an SDK install on a host with no usable Python prepares no Python_

- Given a canonical release pip index fixture
- And a host with no usable Python and a recording uv
- When the user previews a wheel SDK install for arch gfx1200 pinned to an earlier ROCm 7 release
- Then the preview says a real install would prepare a managed Python
- And the preview prepared no Python, as it says
- And the preview installed no runtime

##### runtime-install-preview-refuses-unusable-managed-python

_runtime-24 - Previewing an SDK install is refused when the install would refuse the managed Python version_

- Given a canonical release pip index fixture
- And a host with no usable Python and a recording uv
- And the managed Python version is overridden to 3.13
- When the user tries to preview a wheel SDK install for arch gfx1200 pinned to an earlier ROCm 7 release
- Then the install fails
- And the preview is refused because the install would refuse that Python

##### runtime-install-preview-refuses-disabled-managed-python

_runtime-25 - Previewing an SDK install is refused when managed Python is disabled and the host's Python is unusable_

- Given a canonical release pip index fixture
- And a host with no usable Python and a recording uv
- And the only Python on the host's path is not usable
- And managed Python bootstrap is disabled
- When the user tries to preview a wheel SDK install for arch gfx1200 pinned to an earlier ROCm 7 release
- Then the install fails
- And the preview is refused because managed Python is disabled, without a promise

##### runtime-adopt-outside-a-venv-asks-for-root

_runtime-26 - Adopting a Python that sits outside any environment's bin folder asks for --root_

- Given a Python interpreter that sits outside any environment's bin folder
- When the user adopts that interpreter without naming an environment folder
- Then the adoption is refused
- And the refusal asks for the environment folder with --root
- And no runtime is registered

##### runtime-install-preview-of-rocm-10-uses-the-uv-that-is-present

_runtime-27 - Previewing a ROCm 10 SDK install with a uv already present resolves the package versions with it_

- Given a canonical release pip index fixture and a ROCm 10 pip index fixture
- And a host with no usable Python and a recording uv
- And the recording uv answers uv pip compile with the ROCm 10 fixture's versions
- When the user previews a wheel SDK install for arch gfx1200 pinned to ROCm 10.0.0
- Then the preview requests the gfx1200 device extras
- And the preview resolved the versions with the uv that was present
- And the preview installed no runtime

##### runtime-install-preview-of-rocm-10-fetches-no-uv

_runtime-28 - Previewing a ROCm 10 SDK install on a host with no uv fetches none and says what it did not resolve_

- Given a canonical release pip index fixture and a ROCm 10 pip index fixture
- And a host with no uv and no usable Python
- When the user previews a wheel SDK install for arch gfx1200 pinned to ROCm 10.0.0
- Then the preview says it did not resolve the ROCm 10 package versions, as it says
- And the preview installed no runtime

##### runtime-install-preview-of-rocm-10-honours-python-version

_runtime-29 - Previewing a ROCm 10 SDK install with --python-version plans that Python and not the default_

- Given a canonical release pip index fixture and a ROCm 10 pip index fixture
- And a host with no usable Python and a recording uv
- And the recording uv answers uv pip compile with the ROCm 10 fixture's versions
- When the user previews a wheel SDK install for arch gfx1200 pinned to ROCm 10.0.0 on Python 3.12
- Then the preview plans Python 3.12 and its cp312 wheel tag and not the default

##### runtime-install-refuses-python-version-it-cannot-honour

_runtime-30 - Previewing an SDK install with a --python-version the layout is not published for is refused_

- Given a canonical release pip index fixture
- And a host with no usable Python and a recording uv
- When the user tries to preview a wheel SDK install for arch gfx1200 pinned to an earlier ROCm 7 release on Python 3.13
- Then the install fails
- And the preview is refused because the layout has no wheels for that Python, and prepared none

##### runtime-resolve-earlier-nightly

_runtime-31 - Previewing a nightly SDK install pinned to an earlier build reports the earlier stream's provenance_

- When the user dry-runs a nightly SDK install pinned to a build from the earlier stream
- Then the SDK preview reports canonical nightly provenance

##### runtime-resolve-earlier-release

_runtime-32 - Previewing a release SDK install pinned to an earlier ROCm 7 release reports the earlier stream's provenance_

- Given a machine with an AMD GPU
- When the user dry-runs a release SDK install pinned to an earlier ROCm 7 release
- Then the SDK preview reports canonical release provenance

##### runtime-lemonade-backend-alignment-failure-remembered

_runtime-33 - A Lemonade backend that could not be aligned is not retried by the next install_

- Given a managed runtime is active
- And the active ROCm version is one Lemonade publishes no backend build for
- And reinstalling Lemonade has already failed to align its backend to that version
- When the user installs the Lemonade engine
- Then the install reuses Lemonade's pinned backend without trying the alignment again
- And the user is told the alignment failed and how to try it again

##### runtime-install-preview-refused-without-a-gpu-target

_runtime-34 - Previewing an SDK install on a host with no GPU target fails the way the install would_

- Given a canonical release pip index fixture
- When the user tries to preview a wheel SDK install for family gfx120X-all pinned to an earlier ROCm 7 release
- Then the install fails
- And the preview says a real install would fail for want of a GPU target, and still shows the plan

##### runtime-install-sdk-without-gpu-names-cause

_runtime-35 - An SDK install on a host with no visible GPU says why and points at diagnose_

_Not run on any platform in this run._

##### runtime-install-preview-refusal-points-at-diagnose

_runtime-36 - A refused SDK install for want of a GPU target points at diagnose_

_Not run on any platform in this run._

##### runtime-install-sdk-without-gpu-quotes-what-diagnose-ranks-first

_runtime-37 - An SDK install with no visible GPU quotes the finding diagnose ranks first_

- Given a simulated Linux host that has no AMD GPU and is not WSL2
- When the user installs the SDK without naming a package family on that host
- Then the install is refused because no AMD GPU was detected
- And the refusal quotes what `rocm diagnose` ranks first on that host
- And the refusal asked no question and still failed

##### runtime-install-preview-quotes-what-diagnose-ranks-first

_runtime-38 - A refused SDK preview for want of a GPU target quotes the finding diagnose ranks first_

- Given a canonical release pip index fixture
- And a simulated Linux host that has no AMD GPU and is not WSL2
- When the user tries to preview a wheel SDK install for family gfx120X-all pinned to an earlier ROCm 7 release
- Then the install fails
- And the refusal says no GPU target was detected and points at `rocm diagnose`
- And the refusal quotes what `rocm diagnose` ranks first on that host
- And the refusal asked no question and still failed

##### runtime-install-sdk-leaves-a-working-sdk

_runtime-39 - A freshly installed SDK runtime resolves its libraries and records what it holds_

- Given a machine with no CLI-managed runtimes
- When the user installs the SDK
- Then the runtime's SDK reports a version and its GPU targets
- And the runtime's SDK resolves the HIP and hipBLAS libraries to files on disk
- And the runtime's manifest records a working SDK probe and the SDK distributions it installed
- And the runtime holds torch, torchvision, torchaudio and the SDK distributions

##### runtime-install-sdk-python-failure-names-the-step

_runtime-40 - An SDK install whose managed Python cannot be prepared says which step failed and leaves nothing behind_

- Given a canonical release pip index fixture
- And a host with no usable Python and a recording uv
- And the recording uv fails every command
- When the user installs a wheel SDK for arch gfx1200 pinned to an earlier ROCm 7 release
- Then the install fails
- And uv was asked to install a managed Python
- And the failure opens by saying the Python the SDK runs on could not be prepared, with the uv command beneath it
- And no managed Python was recorded and no runtime was installed

##### runtime-install-rocm-10-lookup-failure-names-the-lookup

_runtime-41 - A failed package lookup for ROCm 10 and newer says what it was looking up in words_

- Given a canonical release pip index fixture and a ROCm 10 pip index fixture
- And a host with no usable Python and a recording uv
- And the recording uv fails every command
- When the user tries to preview a wheel SDK install for arch gfx1200 pinned to ROCm 10.0.0
- Then the install fails
- And the first cause the failure lists says the package versions for ROCm 10 and newer could not be looked up
- And the recording uv was asked to compile the package versions
- And the preview installed no runtime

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
- And the registry records the import and its folder gains no manifest file
- When the user imports the same runtime again
- Then the CLI refuses because it already exists
- When the user imports it again allowing replacement
- Then the import succeeds
- And the registry records the import and its folder gains no manifest file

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

##### runtime-lifecycle-side-by-side-across-packaging-change

_runtime-lifecycle-19 - Runtimes installed before and after the ROCm 10 layout are used side by side_

- Given a ROCm 7 runtime installed before the ROCm 10 layout existed, a ROCm 10 release runtime and a ROCm 10 nightly runtime, all for one GPU family
- When the user lists the installed runtimes
- Then all three runtimes are listed as ready, each under its own key
- When the user activates each of the three runtimes in turn
- Then each one becomes the runtime in use in turn
- And none of the three runtimes' install records was rewritten

##### runtime-lifecycle-side-by-side-uninstall-keeps-the-others

_runtime-lifecycle-20 - Uninstalling one side-by-side runtime leaves the others usable_

- Given a ROCm 7 runtime installed before the ROCm 10 layout existed, a ROCm 10 release runtime and a ROCm 10 nightly runtime, all for one GPU family
- And the nightly runtime is in use after the ROCm 10 release runtime
- When the user uninstalls the ROCm 10 release runtime
- Then that runtime's folder and record are gone
- And the other two runtimes keep their folders and unchanged records
- And the nightly runtime is still in use, with no rollback target left
- When the user uninstalls the runtime in use
- Then no runtime is in use
- When the user activates the ROCm 7 runtime
- Then the ROCm 7 runtime is the runtime in use

##### runtime-lifecycle-side-by-side-shared-name-refused

_runtime-lifecycle-21 - A name shared by side-by-side runtimes is refused with each runtime named_

- Given a ROCm 7 runtime installed before the ROCm 10 layout existed, a ROCm 10 release runtime and a ROCm 10 nightly runtime, all for one GPU family
- When the user activates a runtime by the name the two release runtimes share
- Then the CLI refuses and names both release runtimes
- And no runtime is in use

##### runtime-lifecycle-list-names-runtime-provenance

_runtime-lifecycle-22 - Listing runtimes says which stream, source and GPU each runtime was installed from_

- Given a registered nightly runtime installed for one exact GPU
- And a registered runtime installed before its source layout and GPU target were recorded
- And a registered runtime adopted from an environment ROCm CLI did not install
- When the user lists the registered runtimes
- Then the nightly runtime's listing names its channel, package source, source layout and exact GPU target
- And its version shows its build date
- And the older runtime's listing says which of those facts were not recorded instead of guessing
- And the adopted runtime's listing says it has no recorded package source

##### runtime-lifecycle-list-json-marks-active-and-rollback

_runtime-lifecycle-23 - A script reads the runtime list as JSON_

- Given two registered runtimes with the second active after the first
- When the user lists the registered runtimes as JSON
- Then the output is a single JSON document and nothing else
- And the JSON lists both runtimes with their recorded values
- And the JSON marks the second runtime active and the first as the rollback target
- And the text listing marks the same runtimes as the JSON

##### runtime-lifecycle-list-json-empty-registry

_runtime-lifecycle-24 - Listing runtimes as JSON with none registered_

- Given no ROCm runtime is registered
- When the user lists the registered runtimes as JSON
- Then the output is a single JSON document and nothing else
- And the JSON lists no runtimes and no active runtime

##### runtime-lifecycle-list-json-reports-unusable-runtime

_runtime-lifecycle-25 - The JSON runtime list reports a runtime whose folder is gone as unusable_

- Given two registered runtimes with the second active after the first
- And the first runtime's folder has been deleted
- When the user lists the registered runtimes as JSON
- Then the output is a single JSON document and nothing else
- And the JSON reports the first runtime unusable because its folder is missing
- And the JSON reports the second runtime ready

##### runtime-lifecycle-list-json-reports-missing-active-manifest

_runtime-lifecycle-26 - The JSON runtime list says when the active runtime's registry entry is gone_

- Given two registered runtimes with the second active after the first
- And the second runtime's registry entry has been deleted
- When the user lists the registered runtimes as JSON
- Then the output is a single JSON document and nothing else
- And the JSON reports that the active runtime key has no registered runtime
- And the JSON marks no runtime active

##### runtime-lifecycle-list-default-id-in-other-letter-case

_runtime-lifecycle-27 - A default runtime set in other letter case is listed as active with no problem_

- Given two registered runtimes and none active
- When the user sets the default runtime to the first runtime's id in other letter case
- And the user lists the registered runtimes as JSON
- Then the output is a single JSON document and nothing else
- And the JSON shows the default runtime as typed and no active runtime key
- And the JSON marks only the first runtime active and reports no problem
- And the text listing marks the first runtime active with no active_status line

##### runtime-lifecycle-list-active-key-in-other-letter-case

_runtime-lifecycle-28 - An active runtime named in other letter case is listed as the one examine reports_

- Given two registered runtimes with the second active after the first
- And the configuration names the first runtime as active in other letter case
- When the user lists the registered runtimes as JSON
- Then the output is a single JSON document and nothing else
- And the JSON marks only the first runtime active and reports no problem
- And the text listing marks the first runtime active with no active_status line
- And examine reports the first runtime as the active one

##### runtime-lifecycle-list-dead-active-key-falls-back-to-default

_runtime-lifecycle-29 - A missing active runtime is reported while the default runtime the commands use is listed active_

- Given two registered runtimes with the second active after the first
- And the configuration names an unregistered runtime as active
- When the user lists the registered runtimes as JSON
- Then the output is a single JSON document and nothing else
- And the JSON marks only the second runtime active
- And the JSON reports that the active runtime key has no registered runtime
- And the text listing marks the same runtimes as the JSON
- And the text listing says the active runtime key has no registered runtime
- And examine reports the second runtime as the active one

##### runtime-lifecycle-list-json-failure-prints-nothing-on-stdout

_runtime-lifecycle-30 - A runtime list that cannot be read fails as JSON with nothing on stdout_

- Given two registered runtimes with the second active after the first
- And the first runtime's registry entry cannot be read
- When the user lists the registered runtimes as JSON
- Then the list fails with nothing printed on stdout
- And the error on stderr is plain text naming the unreadable registry entry

##### runtime-lifecycle-list-json-names-runtime-provenance

_runtime-lifecycle-31 - A script reads from the JSON runtime list which stream, source and GPU each runtime was installed from_

- Given a registered nightly runtime installed for one exact GPU
- And a registered runtime installed before its source layout and GPU target were recorded
- And a registered runtime adopted from an environment ROCm CLI did not install
- And ROCm CLI does not check for runtime updates when it starts
- When the user lists the registered runtimes as JSON
- Then the output is a single JSON document and nothing else
- And the JSON names the nightly runtime's channel, package source, source layout and exact GPU target
- And the JSON gives no value for each fact the older runtime did not record instead of guessing
- And the JSON gives no package source for the adopted runtime
- And the text listing names the same provenance as the JSON for every runtime

##### runtime-lifecycle-error-report-carries-no-escape

_runtime-lifecycle-32 - An error naming a runtime prints the name without its terminal escape sequences_

- Given two registered runtimes and none active
- When the user tries to activate a runtime whose name carries terminal escape sequences
- Then the activation fails naming that runtime without its escape sequences
- And the error report carries no terminal control character
- And no runtime is active

##### runtime-lifecycle-activate-warns-about-slow-sdk-on-wsl

_runtime-lifecycle-33 - Activating ROCm SDK 10.2.0 on WSL2 warns that loading a model can be slow, and activating 10.1.0 ends the warning_

- Given a WSL2 host
- And a registered ROCm SDK 10.2.0 runtime and a registered ROCm SDK 10.1.0 runtime
- When the user activates the ROCm SDK 10.2.0 runtime
- Then the activation succeeds and warns that model loading can be slow on WSL2 and names ROCm SDK 10.1.0
- When the user activates the ROCm SDK 10.1.0 runtime
- Then the activation succeeds without that warning
- And the ROCm SDK 10.1.0 runtime is the active runtime

##### runtime-lifecycle-slow-sdk-warning-is-wsl-only

_runtime-lifecycle-34 - Activating ROCm SDK 10.2.0 on a host that is not WSL2 prints no slow-loading warning_

- Given a host that is not WSL2
- And a registered ROCm SDK 10.2.0 runtime and a registered ROCm SDK 10.1.0 runtime
- When the user activates the ROCm SDK 10.2.0 runtime
- Then the activation succeeds without that warning

##### runtime-lifecycle-rollback-warns-about-slow-sdk-on-wsl

_runtime-lifecycle-35 - Rolling back to ROCm SDK 10.2.0 on WSL2 warns that loading a model can be slow_

- Given a WSL2 host
- And a registered ROCm SDK 10.2.0 runtime and a registered ROCm SDK 10.1.0 runtime
- And the ROCm SDK 10.1.0 runtime is active after the ROCm SDK 10.2.0 runtime
- When the user rolls back on that host
- Then the rollback succeeds and warns that model loading can be slow on WSL2 and names ROCm SDK 10.1.0
- And the ROCm SDK 10.2.0 runtime is the active runtime

##### runtime-lifecycle-serve-warns-about-slow-sdk-on-wsl

_runtime-lifecycle-36 - Serving with Lemonade on ROCm SDK 10.2.0 on WSL2 warns on stderr that loading a model can be slow_

- Given a WSL2 host
- And a registered ROCm SDK 10.2.0 runtime and a registered ROCm SDK 10.1.0 runtime
- And the ROCm SDK 10.2.0 runtime is active
- And the managed engine dies during startup
- When the user serves a model with Lemonade on that host
- Then the serve plan names the ROCm SDK 10.2.0 runtime and stderr warns that model loading can be slow on WSL2

##### runtime-lifecycle-uninstall-declined-at-a-terminal

_runtime-lifecycle-37 - Declining a runtime uninstall tells the caller nothing was removed_

- Given a registered read-only runtime
- When the user is asked to confirm uninstalling that runtime on a real terminal and types no
- Then the runtime uninstall is reported as cancelled
- And the command ends with the status for a declined confirmation, not the one for success
- And the runtime's registry entry is still there

##### runtime-lifecycle-install-sdk-unknown-channel-is-a-usage-error

_runtime-lifecycle-38 - An SDK install from a channel that does not exist is a usage error that lists the channels_

- Given a machine with no CLI-managed runtimes
- When the user previews an SDK install from a channel that does not exist
- Then the CLI refuses the channel as a usage error that lists release and nightly
- And no runtime is registered

##### runtime-lifecycle-adopt-unknown-channel-is-a-usage-error

_runtime-lifecycle-39 - Adopting a runtime into a channel that does not exist is a usage error that lists the channels_

- Given a machine with no CLI-managed runtimes
- When the user adopts an interpreter into a channel that does not exist
- Then the CLI refuses the channel as a usage error that lists release and nightly
- And no runtime is registered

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
- And the tool asked the engine to stop and the engine answered
- And the recorded process is no longer running
- And the server's record reads stopped and names no process
- And the server's endpoint key file is gone

##### service-stop-unconfirmed-fails-and-keeps-the-record

_service-stop-03 - A stop that cannot confirm the exit fails, keeps the server's record, and names no retry_

- Given a managed server whose recorded process is running
- And the next stop cannot confirm that process exited
- When the user stops it with --yes
- Then the CLI reports the stop as not confirmed for a process that did not exit
- And the server's record still names its process and the stop request
- And the report says the record and the endpoint key were kept, and the key file is still there

##### service-stop-unverified-fails-without-a-retry

_service-stop-04 - A stop that cannot verify its process fails, keeps the server's record, and names a check, not a retry_

- Given a managed server whose recorded process is running
- And the next stop cannot verify that process as the server's
- When the user stops it with --yes
- Then the CLI reports the stop as not confirmed for a process it could not verify
- And the server's record still names its process and the stop request
- And the report says the record and the endpoint key were kept, and the key file is still there

##### service-stop-unconfirmed-keyless-keeps-only-the-record

_service-stop-05 - An unconfirmed stop of a server without an endpoint key reports keeping only its record_

- Given a managed server without an endpoint key whose recorded process is running
- And the next stop cannot confirm that process exited
- When the user stops it with --yes
- Then the CLI reports the stop as not confirmed and names no stop command
- And the server's record still names its process and the stop request
- And the report says only the record was kept, and there is no key file

##### service-stop-cli-confirms-a-stop-and-clears-the-record

_service-stop-06 - `rocm services stop` of a running managed server confirms the stop and leaves no process in its record_

- Given a managed server whose recorded process is running
- When the user stops it with --yes
- Then the CLI reports the service as stopped
- And the recorded process is no longer running
- And the server's record reads stopped and names no process
- And the server's endpoint key file is gone

##### service-stop-takes-down-the-whole-process-tree-on-windows

_service-stop-07 - Stopping a managed server on Windows takes down its recorded process together with the process it started_

- Given a managed server whose recorded process has started another process
- When the user stops it with --yes
- Then the CLI reports the service as stopped
- And the report counts one stopped process
- And the recorded process and the process it started are no longer running
- And the server's record reads stopped and names no process
- And the server's endpoint key file is gone

##### service-stop-leaves-a-process-that-reused-the-recorded-pid-alone

_service-stop-08 - Stopping a managed server whose recorded PID now belongs to another process leaves that process running_

- Given a managed server whose recorded process id now belongs to a different process
- When the user stops it with --yes
- Then the CLI reports the service as stopped
- And the process now holding the recorded process id is still running
- And the server's record reads stopped and names no process
- And the server's endpoint key file is gone

##### service-stop-restart-refuses-a-public-server-without-its-key

_service-stop-09 - Restarting a public server whose endpoint key is gone is refused and leaves it running_

- Given a public managed server whose endpoint key is gone and whose recorded process is running
- When the user restarts it with --yes
- Then the CLI refuses the restart because it would reopen the public server without authentication
- And the refusal names a serve command that rocm accepts
- And the refusal names the stop that has to come first
- And the server is left running, with no stop recorded and no key file

##### service-stop-restart-refuses-a-loopback-server-that-required-a-key

_service-stop-10 - Restarting a loopback server that required an API key, whose key is gone, is refused and leaves it running_

- Given a loopback managed server that required an API key, whose key is gone and whose recorded process is running
- When the user restarts it with --yes
- Then the CLI refuses the restart because it would reopen the server that required an API key without authentication
- And the refusal names a serve command that asks for the key again and that rocm accepts
- And the refusal names the stop that has to come first
- And the server is left running, with no stop recorded and no key file
- And the server's record still says it required an API key

##### service-stop-the-stop-a-refusal-names-is-harmless-on-a-stopped-server

_service-stop-11 - The stop a restart refusal names succeeds on a server that is already stopped and leaves it stopped_

- Given a public managed server that is already stopped and whose endpoint key is gone
- When the user restarts it with --yes
- Then the CLI refuses the restart because it would reopen the public server without authentication
- And the refusal names the stop that has to come first
- When the user runs the stop the refusal named
- Then the CLI reports the service as stopped
- And the server's record reads stopped and names no process
- And the server's endpoint key file is gone
- And the server is not listed as running

##### service-stop-asks-first-and-a-yes-stops-it

_service-stop-12 - At a terminal, stopping a managed service asks first and a yes stops it_

- Given a managed service that is running
- When the user stops it at a terminal and answers yes
- Then the CLI asks before stopping, naming the server
- And the CLI reports the service as stopped
- And the service record on disk is marked stopped

##### service-stop-default-answer-leaves-it-running

_service-stop-13 - At a terminal, accepting the default answer leaves a managed service running_

- Given a managed service that is running
- When the user stops it at a terminal and accepts the default answer
- Then the CLI asks before stopping, naming the server
- And the CLI says nothing was stopped
- And the service record on disk is not marked stopped
- And the server is still listed as running

##### service-stop-refused-without-approval-outside-terminal

_service-stop-14 - Outside a terminal, stopping a managed service without approval in advance is refused, names the command that stops it, and that command works_

- Given a managed service that is running
- When the user stops it with no terminal and without approval in advance
- Then the CLI refuses the stop because approval in advance is required outside a terminal
- And the refusal names the command that stops it with approval given
- And the service record on disk is not marked stopped
- And the server is still listed as running
- When the user runs the command the refusal named
- Then the CLI reports the service as stopped
- And the service record on disk is marked stopped

##### service-stop-restart-default-answer-leaves-it-as-it-was

_service-stop-15 - At a terminal, accepting the default answer when asked about a restart leaves a managed service as it was_

- Given a managed service that is running
- When the user restarts it at a terminal and accepts the default answer
- Then the CLI asks before restarting, naming the server
- And the CLI says nothing was restarted
- And the service record on disk is not marked stopped
- And the service record on disk is as it was planted
- And the server is still listed as running

##### service-stop-restart-refused-without-approval-outside-terminal

_service-stop-16 - Outside a terminal, restarting a managed service without approval in advance is refused and names the command that restarts it_

- Given a managed service that is running
- When the user restarts it with no terminal and without approval in advance
- Then the CLI refuses the restart because approval in advance is required outside a terminal
- And the refusal names the command that restarts it with approval given
- And the service record on disk is not marked stopped
- And the server is still listed as running

#### Storage cleanup

##### storage-remove-downloads-refused-without-yes-outside-terminal

_storage-01 - Removing downloaded files without confirming outside a terminal is refused and removes nothing_

- Given ROCm CLI has a downloaded file on disk
- When the user removes the downloaded files without confirming
- Then the removal is refused and the user is told to confirm explicitly
- And the downloaded file is still there

##### storage-assistant-reads-the-disk-report

_storage-02 - The assistant can read what ROCm CLI keeps on disk_

- When the assistant asks what ROCm CLI is keeping on disk
- Then the report says which of its folders can be downloaded again

##### storage-report-measures-the-scenarios-own-shared-caches

_storage-03 - The disk report measures the scenario's own copies of the caches shared with other tools_

- Given the caches shared with other tools hold a file each
- When the user asks what ROCm CLI is keeping on disk
- Then the report measures the scenario's own copies of the caches shared with other tools

##### storage-remove-downloads-asks-first-and-a-yes-removes-them

_storage-04 - At a terminal, removing downloaded files asks first and a yes removes them and nothing else_

- Given ROCm CLI has a downloaded file on disk
- And ROCm CLI also has a file in its cache folder that is not a download
- When the user removes the downloaded files at a terminal and answers yes
- Then the CLI asks whether to proceed with removing the downloaded files
- And the downloaded file is gone
- And the file that is not a download is still there

##### storage-remove-downloads-default-answer-removes-nothing

_storage-05 - At a terminal, accepting the default answer when asked about removing downloaded files removes nothing_

- Given ROCm CLI has a downloaded file on disk
- And ROCm CLI also has a file in its cache folder that is not a download
- When the user removes the downloaded files at a terminal and accepts the default answer
- Then the CLI asks whether to proceed with removing the downloaded files
- And the CLI says nothing was removed
- And the command ends with the status for a declined confirmation, not the one for success
- And the downloaded file is still there
- And the file that is not a download is still there

##### storage-remove-old-installs-asks-first-and-a-yes-removes-the-oldest

_storage-06 - At a terminal, removing old installs asks first and a yes removes the oldest and keeps the two newest_

- Given three ROCm runtimes of one kind that ROCm CLI installed itself, at different times
- When the user removes the old installs at a terminal and answers yes
- Then the CLI asks whether to proceed with removing the old installs
- And the oldest runtime is gone and the two newest are kept

##### storage-remove-old-installs-default-answer-removes-nothing

_storage-07 - At a terminal, accepting the default answer when asked about removing old installs removes nothing_

- Given three ROCm runtimes of one kind that ROCm CLI installed itself, at different times
- When the user removes the old installs at a terminal and accepts the default answer
- Then the CLI asks whether to proceed with removing the old installs
- And the CLI says nothing was removed
- And the command ends with the status for a declined confirmation, not the one for success
- And all three runtimes are still installed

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

##### skill-required-contract-is-the-one-the-cli-publishes

_skill-07 - The skill requires the same catalog contract that the CLI publishes_

- Given the ROCm Doctor skill as it is published
- When a tool asks the CLI for its catalog in machine-readable form
- Then the contract the skill requires is the one the CLI publishes

##### skill-apply-replay-is-what-the-cli-prints

_skill-08 - The fix replies the skill's evals replay are what the CLI prints_

- Given the fix the skill's evals replay an agent applying
- And a machine where carrying out that fix would only be recorded
- When an agent previews that fix and then asks for it without the user's agreement
- Then each reply the evals replay is what the CLI printed, less the line naming the user
- And the fix changed nothing

#### TheRock "next" ROCm 10 install layout

##### therock-next-01-unpinned-release-reads-the-newest-layout

_therock-next-01 - An unpinned release install reads the newest layout's source_

- Given a canonical release pip index fixture and a ROCm 10 pip index fixture
- And a uv is already installed
- When the user previews a wheel SDK install for arch gfx1200 with no version pin
- Then the preview resolves the ROCm 10 pip index
- And the preview reports the next source layout generation
- And the preview never mentions the canonical release pip index

##### therock-next-02-wheel-pins-raw-device-extras

_therock-next-02 - A pinned ROCm 10 wheel install resolves the next index with raw device extras_

- Given a canonical release pip index fixture and a ROCm 10 pip index fixture
- And a uv is already installed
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
- And a uv is already installed
- When the user previews a wheel SDK install for arch gfx1200 pinned to ROCm 10.0.0 with the toolchain
- Then the preview resolves the ROCm 10 pip index
- And the preview requests the gfx1200 device extras with the toolchain

##### therock-next-11-older-pin-keeps-one-rocm-build

_therock-next-11 - A ROCm 10 wheel install pinned below the newest build installs only that build_

- Given a ROCm 10 pip index fixture that also publishes a newer ROCm 10 build
- And a uv is already installed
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
- And a uv is already installed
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

##### therock-next-15-dry-run-command-keeps-a-quoted-folder-whole

_therock-next-15 - The dry-run command line keeps an install folder named with a quote as one argument_

- Given a canonical release pip index fixture and a ROCm 10 pip index fixture
- And a uv is already installed
- When the user previews a wheel SDK install for arch gfx1200 into a folder whose name has a quote
- Then the dry-run command line names that folder as a single argument

##### therock-next-16-earlier-release-pin-reads-the-canonical-stream

_therock-next-16 - A release install pinned to an earlier ROCm 7 release reads the canonical stream_

- Given a canonical release pip index fixture and a ROCm 10 pip index fixture
- When the user previews a wheel SDK install for arch gfx1200 pinned to an earlier ROCm 7 release
- Then the preview resolves the canonical release pip index
- And the preview reports the canonical multi-arch source layout generation
- And the preview never mentions the ROCm 10 pip index

##### therock-next-17-unpinned-group-family-refused-and-the-named-pin-works

_therock-next-17 - An unpinned release install refuses a group family, and the earlier-release pin it names installs_

- Given a canonical release pip index fixture and a ROCm 10 pip index fixture
- When the user tries to preview a wheel SDK install for family gfx120X-all with no version pin
- Then the install fails
- And the failure asks for an exact GPU arch and names --family gfx1200
- When the user previews a wheel SDK install for family gfx120X-all pinned to an earlier ROCm 7 release
- Then the preview resolves the canonical release pip index

##### therock-next-18-unpinned-tarball-reads-the-newest-catalog

_therock-next-18 - An unpinned release tarball install reads the newest layout's catalog_

- Given a canonical release tarball fixture and a ROCm 10 tarball fixture with a tests sibling
- When the user previews a tarball SDK install for arch gfx1200 with no version pin
- Then the preview resolves the ROCm 10 tarball catalog
- And the preview reports the next source layout generation
- And the preview selects the real tarball artifact
- And the preview does not select the tests artifact

##### therock-next-19-earlier-release-tarball-pin-points-to-wheel

_therock-next-19 - A release tarball install pinned to an earlier ROCm 7 release points to a wheel install_

- Given a canonical release pip index fixture and a ROCm 10 pip index fixture
- When the user tries to preview a tarball SDK install for arch gfx1200 pinned to an earlier ROCm 7 release
- Then the install fails
- And the failure points to a wheel install for that earlier release

##### therock-next-20-unpinned-nightly-reads-the-newest-layout-and-skips-an-unbuilt-build

_therock-next-20 - An unpinned nightly install reads the newest layout's index at its newest installable build_

- Given an earlier nightly pip index fixture and a newest-layout nightly pip index fixture whose newest build has no PyTorch wheels yet
- And a uv is already installed
- When the user previews a nightly wheel SDK install for arch gfx1200 with no version pin
- Then the preview resolves the newest layout's nightly pip index at its newest installable build
- And the preview warns that the newest nightly build has no PyTorch wheels and installs the build before it

##### therock-next-21-earlier-nightly-pin-reads-the-canonical-stream

_therock-next-21 - A nightly install pinned to the earlier stream's last build date reads the canonical stream_

- Given an earlier nightly pip index fixture and a newest-layout nightly pip index fixture whose newest build has no PyTorch wheels yet
- When the user previews a nightly wheel SDK install for arch gfx1200 pinned to the earlier stream's last build date
- Then the preview resolves the earlier stream's nightly pip index

##### therock-next-22-newer-nightly-pin-reads-the-newest-layout

_therock-next-22 - A nightly install pinned to a build date from the newest layout reads that layout_

- Given an earlier nightly pip index fixture and a newest-layout nightly pip index fixture whose newest build has no PyTorch wheels yet
- And a uv is already installed
- When the user previews a nightly wheel SDK install for arch gfx1200 pinned to a build date from the newest layout
- Then the preview resolves the newest layout's nightly pip index for that build date

##### therock-next-23-earlier-nightly-tarball-pin-points-to-wheel

_therock-next-23 - A nightly tarball install pinned to the earlier stream's last build date points to a wheel install_

- Given an earlier nightly pip index fixture and a newest-layout nightly pip index fixture whose newest build has no PyTorch wheels yet
- When the user tries to preview a nightly tarball SDK install for arch gfx1200 pinned to the earlier stream's last build date
- Then the install fails
- And the failure names the first build date of the newer layout and points to a wheel install that resolves that earlier nightly

##### therock-next-24-tarball-catalog-is-read-through-the-configured-proxy

_therock-next-24 - A tarball SDK preview reads its catalog through the configured proxy_

- Given a canonical release tarball fixture and a ROCm 10 tarball fixture with a tests sibling
- And the ROCm 10 tarball catalog is reachable only through the HTTP proxy setting
- When the user previews a tarball SDK install for arch gfx1200 pinned to ROCm 10.0.0
- Then the preview resolves the ROCm 10 tarball catalog behind the proxy
- And the preview selects the real tarball artifact

##### therock-next-25-startup-update-check-never-downloads-uv

_therock-next-25 - A command run on a host with a ROCm 10 runtime and no uv does not wait for the startup update check to download one_

- Given a canonical release pip index fixture and a ROCm 10 pip index fixture
- And a host with no uv and no usable Python
- And a registered ROCm 10 wheel runtime with a grouped family
- When the user lists the runtimes with the startup update check on
- Then the command succeeds and lists the runtime
- And the startup update check recorded that it needs uv instead of downloading it
- And nothing was downloaded or prepared

##### therock-next-26-startup-update-check-uses-the-uv-that-is-present

_therock-next-26 - A command run on a host with a ROCm 10 runtime and a uv installed still gets the startup update check's verdict_

- Given a canonical release pip index fixture and a ROCm 10 pip index fixture
- And a host with no usable Python and a recording uv
- And the recording uv answers uv pip compile with the ROCm 10 fixture's versions
- And the recording uv downloads a Python of its own whenever it is allowed to
- And a registered ROCm 10 wheel runtime with a grouped family
- When the user lists the runtimes with the startup update check on
- Then the command succeeds and lists the runtime
- And the startup update check recorded that the runtime is behind the index, using the uv that was present
- And no Python was downloaded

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

##### uninstall-refused-without-yes-outside-terminal

_uninstall-04 - Uninstalling without confirming outside a terminal is refused and removes nothing_

- Given the config folder holds the user's files
- When the user uninstalls the config without confirming
- Then the uninstall is refused and the user is told to confirm explicitly
- And the config folder still holds the user's files

##### uninstall-moved-data-folder-keeps-its-own-cache

_uninstall-05 - With only the config and data folders set, the cache folder is the data folder's own_

- Given a default install's cache folder in the user's home holds the user's files
- And the data folder's own cache folder holds a cache file
- When the user asks what ROCm CLI keeps on disk with only the config and data folders set
- Then the storage report names the cache folder inside the data folder
- When the user uninstalls with only the config and data folders set
- Then the uninstall succeeds
- And the uninstall does not name the default install's cache folder
- And the data folder's own cache folder is gone
- And the default install's cache folder still holds the user's files

##### uninstall-dry-run-on-an-untouched-machine-creates-nothing

_uninstall-06 - A dry run on a machine ROCm CLI never touched reports nothing to remove and creates nothing_

- Given ROCm CLI has never created its folders in the user's home
- When the user dry-runs an uninstall
- Then the uninstall succeeds
- And the uninstall reports that nothing would be removed
- And ROCm CLI has still not created its folders

##### uninstall-dry-run-at-a-terminal-says-to-run-it-again-to-remove

_uninstall-07 - At a terminal, a dry run removes nothing and running it again without --dry-run removes what it listed_

- Given the config folder holds the user's files
- When the user dry-runs an uninstall of only the config at a terminal
- Then the uninstall succeeds
- And the dry run says to run it again without --dry-run
- And the config folder still holds the user's files
- When the user runs it again without --dry-run at a terminal and answers yes
- Then the uninstall succeeds
- And the config folder is gone

##### uninstall-dry-run-outside-a-terminal-offers-no-next-step

_uninstall-08 - Outside a terminal, a dry run lists what it would remove and offers no step to remove it_

- Given the config folder holds the user's files
- When the user dry-runs an uninstall of only the config
- Then the uninstall succeeds
- And the dry run lists the config folder
- And the dry run offers no step to remove anything
- And the config folder still holds the user's files

##### uninstall-dry-run-with-nothing-to-remove-offers-no-next-step

_uninstall-09 - At a terminal, a dry run with nothing to remove offers no step to remove it_

- Given the config folder holds the user's files
- When the user dry-runs an uninstall that keeps everything at a terminal
- Then the uninstall succeeds
- And the uninstall reports that nothing would be removed
- And the dry run offers no step to remove anything
- And the config folder still holds the user's files

##### uninstall-mistyped-force-is-not-answered-with-a-destructive-flag

_uninstall-10 - A mistyped --force is refused without pointing at the flag that removes development binaries_

- Given the config folder holds the user's files
- When the user uninstalls the config with --force
- Then the uninstall is refused and told to use --yes instead
- And the config folder still holds the user's files
- When the user uninstalls the config with a near miss of --force
- Then the error does not point at the flag that removes development binaries
- And the config folder still holds the user's files

##### uninstall-help-shows-a-dry-run-before-the-real-run

_uninstall-11 - The uninstall help shows a dry run before the real run_

- When the user asks for the uninstall help
- Then the help shows a dry run before the real run

##### uninstall-assistant-preview-says-removal-needs-approval

_uninstall-12 - The assistant's uninstall preview lists what it would remove, says removal needs approval, and removes nothing_

- Given the config folder holds the user's files
- When the assistant previews an uninstall
- Then the preview succeeds
- And the preview lists the config folder
- And the preview shows how much space the config folder holds
- And the preview says removal needs approval
- And the config folder still holds the user's files

##### uninstall-unrecognized-answer-is-declined-and-said-so

_uninstall-13 - An answer that is neither yes nor no is declined, and the user is told so_

- Given the config folder holds the user's files
- When the user is asked to confirm an uninstall on a real terminal and types an answer that is neither yes nor no
- Then the user is told the answer was not understood and is treated as no
- And the uninstall is reported as cancelled
- And the command ends with the status for a declined confirmation, not the one for success
- And the config folder still holds the user's files

##### uninstall-end-of-input-cancels-on-a-fresh-line

_uninstall-14 - Ending the input at the confirmation prompt cancels on a fresh line_

- Given the config folder holds the user's files
- When the user is asked to confirm an uninstall on a real terminal and ends the input instead of answering
- Then the cancellation is reported on its own line, not on the prompt line
- And the command ends with the status for a declined confirmation, not the one for success
- And the config folder still holds the user's files

##### uninstall-plain-no-is-declined-without-complaint

_uninstall-15 - Answering no is declined without any complaint_

- Given the config folder holds the user's files
- When the user is asked to confirm an uninstall on a real terminal and types no
- Then the uninstall is reported as cancelled
- And the command ends with the status for a declined confirmation, not the one for success
- And the user is not told the answer was misunderstood
- And the config folder still holds the user's files

##### uninstall-refusal-names-the-command-that-completes-it

_uninstall-16 - Running the command a refused uninstall suggests removes what was listed and keeps what was kept_

- Given the config folder holds the user's files
- And the data folder holds the user's files
- When the user uninstalls the config without confirming
- Then the uninstall is refused and the user is told to confirm explicitly
- And the refusal ends by suggesting the same uninstall, confirmed
- When the user runs the command the refusal suggests
- Then the uninstall succeeds
- And the config folder is gone
- And the data folder still holds the user's files

##### uninstall-force-refusal-names-the-command-that-completes-it

_uninstall-17 - Running the command a refused --force suggests removes the config folder and keeps the data folder_

- Given the config folder holds the user's files
- And the data folder holds the user's files
- When the user uninstalls the config with --force
- Then the uninstall is refused and told to use --yes instead
- And the refusal ends by suggesting the same uninstall, confirmed
- When the user runs the command the refusal suggests
- Then the uninstall succeeds
- And the config folder is gone
- And the data folder still holds the user's files

##### uninstall-dry-run-names-refused-remote-session-record

_uninstall-18 - A dry run names a refused remote session record that stop cannot reach_

- Given the data folder holds a session record that names a remote command this tool never writes
- When the user dry-runs an uninstall
- Then the uninstall succeeds
- And the uninstall warns about the refused remote session record

##### uninstall-filesystem-root-refused

_uninstall-19 - A data folder set to the top of the filesystem is refused_

- Given the data folder is set to the top of the filesystem
- When the user previews an uninstall
- Then the uninstall is refused because the data folder "/" is "the top of the filesystem"
- And the refusal names ROCM_CLI_DATA_DIR as where the data folder came from
- And the refusal advises re-running with --keep-data

##### uninstall-home-refused-nothing-removed

_uninstall-20 - A data folder set to the home folder is refused, nothing is removed, and the advised flag works_

- Given the data folder is set to the user's home folder, which holds the user's files
- When the user uninstalls
- Then the uninstall is refused because the data folder "<home>" is "your home folder"
- And the refusal says nothing was removed
- And the refusal says ROCm CLI never removes that folder itself
- And the refusal advises re-running with --keep-data
- And the user's files in the home folder are still there
- And the config folder is still there
- When the user uninstalls again with the flag the refusal advised
- Then the uninstall succeeds
- And the user's files in the home folder are still there
- And the config folder is gone

##### uninstall-shared-cache-inside-root-warned

_uninstall-21 - Shared caches inside the cache folder are named as deleted before anything is removed_

- Given the cache folder is set to the user's own cache folder, which holds the uv and model caches
- When the user previews an uninstall
- Then the review warns that the uv and model caches will be deleted with the cache folder
- And the uv cache is still there after the preview
- When the user uninstalls keeping the cache
- Then the uninstall succeeds
- And the uv cache is still there
- When the user uninstalls
- Then the uninstall succeeds
- And the uv cache is gone

##### uninstall-dot-from-home-refused

_uninstall-22 - A data folder of `.` run from the home folder is refused and nothing is removed_

- Given the data folder is set to `.`, and the user is in their home folder, which holds their files
- When the user uninstalls from their home folder
- Then the refusal says the data folder "." resolves to the home folder
- And the refusal says nothing was removed
- And the user's files in the home folder are still there
- And the config folder is still there

##### uninstall-unmarked-folder-refused-until-marked

_uninstall-23 - A data folder outside home without ROCm CLI's marker is refused until the advised marker exists_

- Given the data folder is a folder outside the home folder without ROCm CLI's marker
- When the user uninstalls
- Then the refusal says nothing was removed
- And the refusal does not say ROCm CLI never removes that folder
- And the data folder outside the home folder is still there
- When the user previews an uninstall
- Then the refusal advises creating the marker if the folder is ROCm CLI's
- When the user creates the marker the refusal named
- And the user previews an uninstall
- Then the preview plans to remove the data folder
- When the user uninstalls
- Then the uninstall succeeds
- And the data folder outside the home folder is gone

##### uninstall-dashboard-names-the-real-setting

_uninstall-24 - From the dashboard, a refusal names setup.therock_venv rather than a pinned variable_

- Given setup.therock_venv points at the user's home folder, which holds their files
- When the dashboard runs an approved uninstall
- Then the refusal names setup.therock_venv and advises --keep-data, not a variable the user never set
- And the user's files in the home folder are still there
- And the config folder is still there

##### uninstall-file-through-linked-folder-refused

_uninstall-25 - A data setting naming a file reached through a link to a system folder is refused_

- Given the data folder setting names a file through a link in the home folder to /proc
- When the user uninstalls
- Then the refusal says that file really is in a protected system location
- And the refusal says nothing was removed
- And the config folder is still there
- And the link in the home folder is still there

##### uninstall-leaves-python-installed-binaries-to-pip

_uninstall-26 - A binary inside a Python environment is left to its package manager_

- Given a copy of the CLI inside a Python virtual environment
- When the user dry-runs an uninstall from the copy in the Python environment
- Then the uninstall leaves the binaries to the package manager and names its commands
- And the copy in the Python environment is still there

##### uninstall-still-plans-an-ordinary-install-for-removal

_uninstall-27 - A binary in an ordinary install folder is still planned for removal_

- Given a copy of the CLI in a plain install folder with no Python environment around it
- When the user dry-runs an uninstall from the copy in the plain install folder
- Then the uninstall plans to remove the binary
- And the copy in the plain install folder is still there

##### uninstall-managed-python-lives-in-the-data-folder

_uninstall-28 - The Python uv installs goes into the data folder, which --keep-data keeps and a full uninstall removes_

- Given a canonical release pip index fixture
- And a host with no usable Python and a recording uv
- And the recording uv puts an interpreter where the CLI tells it to
- When the user installs a wheel SDK for arch gfx1200 pinned to an earlier ROCm 7 release
- Then the install fails
- And uv was asked to install a managed Python
- And the interpreter uv installed is inside the data folder and not in uv's own default folder
- When the user uninstalls keeping the data folder
- Then the uninstall succeeds
- And the interpreter uv installed is still there
- When the user uninstalls
- Then the uninstall succeeds
- And the interpreter uv installed is gone

##### uninstall-review-shows-what-each-entry-holds

_uninstall-29 - The review shows how much space an entry holds_

- Given the config folder holds a file of two mebibytes
- When the user previews an uninstall
- Then the review shows the config folder holds 2.0 MiB

##### uninstall-review-says-removal-is-permanent

_uninstall-30 - The user is told removal cannot be undone before being asked_

- Given the config folder holds the user's files
- When the user is asked to confirm an uninstall on a real terminal and types no
- Then the review says removal cannot be undone before the question is asked
- And the config folder still holds the user's files

##### uninstall-review-shows-a-link-as-a-link

_uninstall-31 - A linked cache folder is shown as a link that is unlinked, not as its target's size_

- Given the cache folder is a link to another folder holding the user's files
- When the user previews an uninstall of only the cache
- Then the review shows the cache as a link that is unlinked and not followed

##### uninstall-review-does-not-promise-a-link-target-inside-the-config

_uninstall-32 - A cache link into the config folder is not said to keep its target_

- Given the cache folder is a link to a folder inside the config folder
- When the user previews an uninstall of the config and the linked cache
- Then the review shows the linked cache as a link that is unlinked and not followed
- And the review does not say what the link points to is kept

##### uninstall-link-target-inside-the-config-goes-with-it

_uninstall-33 - A folder a cache link points to inside the config folder is removed with the config folder_

- Given the cache folder is a link to a folder inside the config folder
- When the user uninstalls the config and the linked cache
- Then the uninstall succeeds
- And the folder inside the config folder that the link pointed to is gone

##### uninstall-storage-report-names-the-default-hugging-face-hub-folder

_uninstall-34 - Without a Hugging Face setting, the storage report names the hub folder inside the user's home_

- Given a Hugging Face model cache in the user's home holds a downloaded model
- When the user asks what ROCm CLI keeps on disk with no Hugging Face cache setting
- Then the storage report names the Hugging Face model cache as the hub folder in the user's home

##### uninstall-leaves-an-entry-behind-a-planned-link

_uninstall-35 - A cache reached through a linked config folder is left in place and not reported as removed_

- Given the config folder is a link to another folder that also holds the cache
- When the user uninstalls the linked config and the cache behind it
- Then the uninstall succeeds
- And the review says the cache behind the link is left in place
- And the linked config folder is gone
- And the cache behind the link still holds its files
- And the uninstall does not report the cache as removed

##### uninstall-entry-behind-a-link-goes-with-the-folder-that-holds-it

_uninstall-36 - A cache behind a linked config folder goes with a data folder that holds it, and the review says so_

- Given the config folder is a link to another folder that also holds the cache
- When the user uninstalls the linked config with the data folder set to where it points
- Then the uninstall succeeds
- And the review says the cache goes with the data folder that holds it
- And the linked config folder is gone
- And the folder the linked config points to is gone with the cache in it

##### uninstall-run-leaves-a-cut-off-entry-in-place

_uninstall-37 - A cache the plan did not match to the linked config is reported as left in place by the run_

- Given the config folder is a link to another folder that also holds the cache
- And a plain folder in the home folder
- When the user uninstalls the linked config and the cache written with a step back out of that folder
- Then the uninstall succeeds
- And the review lists the cache for removal
- And the run says it left the cache in place where it still is
- And the linked config folder is gone
- And the cache behind the link still holds its files
- And the uninstall does not report the cache as removed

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

##### update-check-prepares-no-python

_update-09 - Checking for updates on a host with no usable Python prepares no Python_

- Given a canonical release pip index fixture
- And a host with no usable Python and a recording uv
- And a registered wheel runtime older than the index with no recorded Python
- When the user checks for updates against the pip index
- Then the report offers the newer runtime and says it would prepare a managed Python
- And the update check prepared no Python, as it says

##### update-dry-run-prepares-no-python

_update-10 - Previewing an update on a host with no usable Python prepares no Python_

- Given a canonical release pip index fixture
- And a host with no usable Python and a recording uv
- And a registered wheel runtime older than the index with no recorded Python
- When the user previews applying the update to that wheel runtime
- Then the preview says a real install would prepare a managed Python
- And the preview prepared no Python, as it says

##### update-apply-keeps-a-grouped-family-runtime-on-its-recorded-stream

_update-11 - Previewing an update of an earlier-stream runtime recorded with a family label keeps it on that stream_

- Given a canonical release pip index fixture
- And a host with no usable Python and a recording uv
- And a registered wheel runtime of the earlier release stream with a grouped family
- When the user previews applying the update to that wheel runtime
- Then the preview resolves the canonical release pip index

#### Working with GPU machines over a private network

##### remote-targets-lists-machines

_remote-01 - The user sees which machines could host a model_

- Given a private network with a GPU machine and a phone
- When the user asks which remote targets exist
- Then both machines are listed
- And the GPU machine is listed as online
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

##### remote-status-refuses-altered-record

_remote-16 - A session record altered to run something else is refused, not run_

_Not run on any platform in this run._

##### remote-status-counts-refused-record

_remote-17 - A refused session record is counted, not reported as no sessions_

- Given a session record on this machine that names a remote command this tool never writes
- When the user asks about their remote sessions
- Then the user is told the session record was refused

##### remote-stop-names-refused-record

_remote-18 - Stopping a refused session names the record instead of claiming nothing is recorded_

- Given a session record on this machine that names a remote command this tool never writes
- When the user asks to stop that session
- Then the user is told the record was refused and how to clear it
- And the session record is left in place

##### remote-status-refuses-misnamed-record

_remote-19 - A session record filed under another session's name is refused_

- Given a session record on this machine filed under a name other than its own session
- When the user asks about their remote sessions
- Then the user is told the session record is not named after its session

##### remote-serve-refuses-over-refused-record

_remote-20 - Serving over a refused session record names the record instead of offering stop_

- Given a private network with a GPU machine and a phone
- And a session record for the GPU machine that names a remote command this tool never writes
- When the user asks to serve a model on the GPU machine
- Then the user is told the session record cannot be used and `stop` cannot reach it
- And the session record is left in place

##### remote-stop-fragment-matching-a-refused-record-is-ambiguous

_remote-21 - Stopping by a name that also matches a refused record is refused and names both_

- Given a usable session record and a refused one for the same GPU machine
- When the user asks to stop the session on that machine by the name "gpu-box"
- Then the user is told "gpu-box" also matches the refused record
- And both session records are left in place

##### remote-stop-peer-name-matching-a-refused-record-is-ambiguous

_remote-22 - Stopping by the full peer name that also matches a refused record is refused and names both_

- Given a usable session record and a refused one for the same GPU machine
- When the user asks to stop the session on that machine by the name "gpu-box.example-tailnet.ts.net"
- Then the user is told "gpu-box.example-tailnet.ts.net" also matches the refused record
- And both session records are left in place

##### remote-assistant-doctor-needs-approval

_remote-23 - The assistant has to be approved before it checks a remote machine_

- When the assistant asks to check the health of a remote machine
- Then the call is refused as needing approval

##### remote-serve-refuses-funnel-exposed-port

_remote-24 - Serving over a port that Tailscale Funnel exposes publicly is refused_

_Not run on any platform in this run._

#### vLLM installs keep the wheels selected for the runtime's ROCm line through installation

##### vllm-companion-strict-recovery-rocm-10-1

_vllm-companion-01 - Plain companions stay selected and the SDK 10.1 torch stack is retained_

- Given a ROCm 10.1.0 runtime whose companion index also serves plain wheels
- When the user reinstalls vLLM against the mixed companion index
- Then the plain companion wheels are installed and the recovery is reported
- And the SDK torch stack is realigned from its recorded index

##### vllm-companion-strict-recovery-rocm-10-2

_vllm-companion-02 - Plain companions stay selected and the SDK 10.2 torch stack is retained_

- Given a ROCm 10.2.0 runtime whose companion index also serves plain wheels
- When the user reinstalls vLLM against the mixed companion index
- Then the plain companion wheels are installed and the recovery is reported
- And the SDK torch stack is realigned from its recorded index

##### vllm-companion-missing-plain-refused

_vllm-companion-03 - A cross-line companion without a plain wheel is refused before installation_

- Given a ROCm 10.2.0 runtime whose companion index has no plain wheels
- When the user reinstalls vLLM against the mixed companion index
- Then the cross-line companion is refused and no packages are installed

##### vllm-companion-steps-past-another-lines-vllm

_vllm-companion-04 - vLLM installs the runtime's own ROCm line when a newer build targets another line_

- Given a ROCm 10.2.0 runtime whose vLLM index also publishes a newer vLLM build for ROCm 10.3
- When the user reinstalls vLLM against the mixed companion index
- Then the ROCm 10.2 vLLM build is installed and the skipped ROCm 10.3 build is reported

##### vllm-companion-names-the-flash-attn-wheel

_vllm-companion-05 - The install report names the flash-attn wheel it installed_

- Given a ROCm 10.2.0 runtime whose companion index also serves plain wheels
- When the user reinstalls vLLM against the mixed companion index
- Then the report names the installed flash-attn wheel, that it has no ROCm tag, and that the smoke test passed

##### vllm-companion-flash-attn-import-failure-fails-install

_vllm-companion-06 - An installed flash-attn wheel that does not import fails the install_

- Given a ROCm 10.2.0 runtime whose flash-attn wheel does not import
- When the user reinstalls vLLM against the mixed companion index
- Then the install fails naming the flash-attn wheel and the import error

##### vllm-companion-flash-attn-failure-survives-a-second-install

_vllm-companion-07 - A second install does not report a flash-attn wheel that failed the check as installed_

- Given a ROCm 10.2.0 runtime whose flash-attn wheel does not import
- When the user reinstalls vLLM against the mixed companion index
- And the user installs vLLM again without reinstalling
- Then the second install fails naming the flash-attn wheel without installing anything

##### vllm-companion-flash-attn-without-a-gpu-warns

_vllm-companion-08 - A host with no visible GPU installs flash-attn and warns it was not exercised_

- Given a ROCm 10.2.0 runtime with no GPU visible
- When the user reinstalls vLLM against the mixed companion index
- Then the install succeeds and warns that the flash-attn wheel was not exercised on a GPU

#### vLLM's tensorizer dependency must import before an install is reported usable

##### vllm-tensorizer-upgraded-when-pin-cannot-import

_vllm-tensorizer-01 - An unimportable tensorizer pin is upgraded and reported as a deliberate divergence_

- Given a managed vLLM runtime whose pinned tensorizer cannot be imported
- When the user installs the vLLM engine from that runtime
- Then the install succeeds
- And the user is told tensorizer was upgraded to 2.12.1
- And the dependency check reports the tensorizer pin as an expected divergence
- And tensorizer 2.12.1 is what the runtime now holds

##### vllm-tensorizer-second-install-leaves-upgrade-alone

_vllm-tensorizer-02 - Installing again keeps the upgraded tensorizer and does not reinstall vLLM_

- Given a managed vLLM runtime whose pinned tensorizer cannot be imported
- And the user has installed the vLLM engine from that runtime
- When the user installs the vLLM engine from that runtime
- Then the install succeeds
- And the dependency check reports the tensorizer pin as an expected divergence
- And tensorizer was upgraded only once and vLLM was not reinstalled

##### vllm-tensorizer-warns-when-upgrade-does-not-help

_vllm-tensorizer-03 - An upgrade that does not help only warns on a runtime this run did not install into_

- Given a managed vLLM runtime whose tensorizer cannot be imported even after an upgrade
- When the user installs the vLLM engine from that runtime
- Then the install succeeds
- And the install warns that tensorizer still cannot be imported and shows the KeyError

##### vllm-tensorizer-coloured-traceback-still-upgraded

_vllm-tensorizer-04 - A coloured traceback does not hide a broken tensorizer_

- Given a managed vLLM runtime whose Python writes its tracebacks in colour
- When the user installs the vLLM engine from that runtime
- Then the install succeeds
- And the user is told tensorizer was upgraded to 2.12.1
- And tensorizer 2.12.1 is what the runtime now holds

##### vllm-tensorizer-failed-upgrade-warns-on-existing-runtime

_vllm-tensorizer-05 - A tensorizer that cannot be upgraded only warns on an existing runtime_

- Given a managed vLLM runtime whose pinned tensorizer cannot be imported and cannot be upgraded
- When the user installs the vLLM engine from that runtime
- Then the install succeeds
- And the install warns that tensorizer could not be upgraded

##### vllm-tensorizer-failed-upgrade-refuses-reinstall

_vllm-tensorizer-06 - A tensorizer that cannot be upgraded fails an install that reinstalls vLLM_

- Given a managed vLLM runtime whose pinned tensorizer cannot be imported and cannot be upgraded
- When the user reinstalls the vLLM engine from that runtime
- Then the install is refused because tensorizer could not be upgraded

##### vllm-tensorizer-probe-keeps-the-server-pythonpath

_vllm-tensorizer-07 - The probe runs with the PYTHONPATH the server launches with_

- Given a managed vLLM runtime that only imports with the server's PYTHONPATH
- When the user installs the vLLM engine from that runtime
- Then the install succeeds
- And the user is told tensorizer was upgraded to 2.12.1
- And tensorizer 2.12.1 is what the runtime now holds

##### vllm-tensorizer-library-failure-is-left-alone

_vllm-tensorizer-08 - A missing library below tensorizer does not trigger an upgrade_

- Given a managed vLLM runtime whose import fails on a missing library below tensorizer
- When the user installs the vLLM engine from that runtime
- Then the install succeeds without changing tensorizer

##### vllm-tensorizer-library-error-in-tensorizer-is-left-alone

_vllm-tensorizer-09 - A missing-library error raised by tensorizer's own code does not trigger an upgrade_

- Given a managed vLLM runtime whose tensorizer code raises a missing-library error
- When the user installs the vLLM engine from that runtime
- Then the install succeeds without changing tensorizer

##### vllm-tensorizer-non-library-error-below-tensorizer-is-left-alone

_vllm-tensorizer-10 - A non-library exception raised below tensorizer does not trigger an upgrade_

- Given a managed vLLM runtime whose import raises a non-library error in torch below tensorizer
- When the user installs the vLLM engine from that runtime
- Then the install succeeds without changing tensorizer

##### vllm-tensorizer-still-broken-after-reinstall-is-refused

_vllm-tensorizer-11 - A reinstall whose tensorizer still cannot be imported says vLLM was installed_

- Given a managed vLLM runtime whose tensorizer cannot be imported even after an upgrade
- When the user reinstalls the vLLM engine from that runtime
- Then the install is refused
- And the refusal says the install ran and tensorizer still cannot be imported after the upgrade

##### vllm-tensorizer-repair-clears-violation-and-keeps-upgrade

_vllm-tensorizer-12 - Repairing a genuine violation beside the upgraded tensorizer keeps the upgrade_

- Given a managed vLLM runtime with a genuine violation beside the upgraded tensorizer
- When the user installs the vLLM engine from that runtime
- Then the violation is cleared and tensorizer is upgraded again after vLLM was reinstalled

##### vllm-tensorizer-advised-reinstall-clears-violation

_vllm-tensorizer-13 - The advised reinstall clears a violation beside the upgraded tensorizer and keeps the upgrade_

- Given a managed vLLM runtime whose violation beside the upgraded tensorizer only a reinstall clears
- When the user installs the vLLM engine from that runtime
- Then the install reports the violation and advises reinstalling vLLM
- When the user runs the advised command
- Then the advised reinstall cleared the violation and tensorizer was upgraded after it

##### vllm-tensorizer-failed-upgrade-refuses-first-install

_vllm-tensorizer-14 - A tensorizer that cannot be upgraded fails the first install of vLLM_

- Given a managed runtime without vLLM whose pinned tensorizer cannot be imported and cannot be upgraded
- When the user installs the vLLM engine from that runtime
- Then the install is refused because tensorizer could not be upgraded

