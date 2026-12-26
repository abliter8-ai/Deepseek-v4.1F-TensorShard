**Agents** · Read [AGENTS.md](./AGENTS.md) before setup. [Project data](./docs/abliter8/repo.json)

![TensorShard on two DGX Sparks. RAM resumes recent agent histories and NVMe restores older ones.](./docs/abliter8/hero.png)

# TensorShard

Keep a team of local agents ready to resume on **two DGX Sparks**. TensorShard is a serving recipe for DeepSeek-V4.1-Flash that keeps more agent history in memory and restores older history from NVMe. It includes a small helper that prepares your saved sessions before the working day.

A returning 196k-token history gave its first token in **1.28 seconds from RAM** and **5.19 seconds from NVMe**. Computing it again took **88.37 seconds**. The first preparation still costs the full time. This repository publishes the recipe, the helper and the measurements. It does not distribute the engine build, the launcher or the model weights.

[Source](https://github.com/abliter8-ai/Deepseek-v4.1F-TensorShard/tree/2121244f06660e164a2f0abab07e0d3bc597396e) · [Recorded recipe](https://github.com/abliter8-ai/Deepseek-v4.1F-TensorShard/blob/2121244f06660e164a2f0abab07e0d3bc597396e/docs/recorded-recipe.yaml) · [Methods and limits](https://github.com/abliter8-ai/Deepseek-v4.1F-TensorShard/blob/2121244f06660e164a2f0abab07e0d3bc597396e/docs/evidence.md) · [Upstream two-Spark recipe](https://github.com/MiaAI-Lab/DeepSeek-v4.1-Flash-1017-2x-DGX-Sparks/tree/f424dfe3b14ac9f02fe12f5777c852dba967a79a)

## Who this is for

TensorShard is for people who spend a working day in **a couple of code repositories or a handful of recurring agent profiles**. Your agent may carry a large instruction set, tool schemas, project documents and hours of conversation. You want to make an edit, run tests, switch projects, ask an assistant something, then return to the same work without repeatedly rebuilding that history.

A working agent carries more than the latest question. Before it can answer, the model must read everything it was given. That reading stage is called **prefill**, and for a long history it can take more than a minute. Repeating it for the same history adds waiting and uses capacity that could serve useful work.

The useful cycle is **prepare → work → append → retain or save → return and resume**. Preparing a saved set before the working day moves the first cost away from the moment you need an answer. Tools and human pauses leave generation slots free. A dormant history need not occupy a slot to remain cached. This buys less waiting and more time doing useful generation, rather than a proportional increase in raw writing speed.

You will benefit most when you revisit substantial, mostly stable contexts across many turns or project switches. Short one-off questions, unrelated prompts and workloads dominated by a single long generation benefit less.

## How long before the first word?

A saved agent history of 196,106 tokens returned to two DGX Sparks in three ways. Each run measured the wait before the first token of the reply. The NVMe restore ran while four other agents were active. This test used the earlier C8 configuration, not the adopted C12 one.

![A 196,106-token history gave its first token in 1.28 seconds from RAM, 5.19 seconds from NVMe and 88.37 seconds when computed again.](./docs/abliter8/return.png)

| Return path | First token (seconds) | Condition |
| --- | --- | --- |
| Resumed from RAM | 1.28 | Prefix still in memory |
| Restored from NVMe | 5.19 | Four other agents active |
| Computed again | 88.37 | Cold prefill |

Restoring from NVMe was about 17 times faster than computing the history again. Output hashes matched. This is one first-token comparison. It is not a 17× gain in finished work and it does not guarantee a restore time for other histories. [Historical storage evidence](https://github.com/abliter8-ai/Deepseek-v4.1F-TensorShard/blob/2121244f06660e164a2f0abab07e0d3bc597396e/docs/evidence.md#L16-L18)

The aim is to pay the large preparation cost **once per compatible retained history**, then pay for appended material and any required restoration. It is not a promise that a session will never prefill again. Early prompt edits, compaction, changed tools, incompatible configuration or eviction from both tiers can require recomputation.

## What changes from the original recipe?

The concrete baseline is the original **C4 / 1,048,576-position deployment**, not a claim about every upstream recipe. Upstream already supplies caching and sharding mechanisms. TensorShard integrates and configures them for a larger retained working set.

| Working-day concern | Original C4 / 1M deployment | Adopted TensorShard configuration |
| --- | --- | --- |
| Room for returning histories | One shared 1M-position pool | **4.20M positions**, with more placed on the worker |
| Active requests | Four generation slots | **Twelve slots**. Retained histories can outnumber active turns |
| An older history leaves RAM | A cache miss requires preparation again unless another compatible tier is available | **Integrated NVMe return path** for retained, committed checkpoints |
| Preparing recurring work | Each application pays preparation when requested | **Work Shards** selects saved profiles and prepares them in sequence |

## How it works

The serving state for a history is its key-value (KV) cache. The head Spark has more model and runtime responsibilities, so unequal KV placement uses the worker's greater remaining memory: **1,050,624 positions on the head** and **3,147,776 on the worker**. This improves usable retained capacity. It adds no physical bandwidth and removes no compute, communication or thermal limit.

When a turn returns, the engine looks for a compatible prefix in RAM, then for a committed checkpoint on NVMe, and computes only what is missing.

```mermaid
flowchart LR
    A[Returning application turn] --> B{Compatible prefix available?}
    B -->|RAM| C[Reuse resident KV]
    B -->|Committed NVMe checkpoint| D[Admit and restore on owning ranks]
    B -->|Cache miss| E[Compute missing prefix]
    C --> F[Process new suffix]
    D --> F
    E --> F
    F --> G[Generate and use application tools]
```

The **4.20M pool**, the **1M request limit** and the **12 active sequences** answer different questions. Twelve generation slots are not a twelve-history retention limit. Dormant retained contexts use cache capacity while slots serve other work. Growth, allocation overhead and the active working set still need headroom.

The **1 GiB prompt-state cache** has a different role from the KV arena. Their sizes are not interchangeable token capacity. NVMe holds compatible checkpoints subject to commit, retention, quota and configuration limits. It is not a conversation backup or an unlimited archive. Saved conversations remain distinct from the cached computation used to serve them.

### What the adopted configuration records

The configuration uses two 128 GB GB10-class DGX Sparks, TensorFold, and DeepSeek-V4.1-Flash-1017 with the pinned Mia EXL3 EAQ 2.9 bpw checkpoint and the Keys attention overlay. The project owner selected it for continued use on **4 November 2026**, following the recorded qualification.

| Recorded capability | Configuration | Working-day benefit |
| --- | --- | --- |
| Shared KV arena | **4,198,400 logical positions** | A larger working set of retained histories |
| Unequal ownership | **513 head / 1,537 worker blocks**, 2,048 positions per block | Places more KV on the worker, which has more spare memory |
| Active generation | **Up to 12 concurrent sequences** | Slots for competing active turns |
| Per-request context | **1,048,576 tokens** | A separate limit for one request |
| Persistent spill | **4 GiB NVMe store per rank** | A return path for compatible committed checkpoints beyond RAM |
| Restore handling | Bounded admission and corrected first-request context binding | Capacity contention can wait and retry instead of immediately triggering cold prefill |

Exact model, image, patch and environment pins are in the [recorded recipe](https://github.com/abliter8-ai/Deepseek-v4.1F-TensorShard/blob/2121244f06660e164a2f0abab07e0d3bc597396e/docs/recorded-recipe.yaml). The [implementation notes](https://github.com/abliter8-ai/Deepseek-v4.1F-TensorShard/blob/2121244f06660e164a2f0abab07e0d3bc597396e/docs/implementation.md) explain the integration and its inherited mechanisms.

**The engine build, the deployment launcher and the model weights are not distributed here.** The image digests in the recipe identify the measured builds. They are not download locations. Applying only TensorShard's environment values to an unmodified upstream build does not reproduce the unequal-owner integration.

## Work Shards

A **Work Shard** is a named agent, project or workspace context you want prepared. It is a logical preparation profile, separate from a physical tensor shard or a rank's KV ownership.

Select named profiles or a saved set and prepare them in sequence with the included [Work Shards helper](./work_shards.py). The adapter for DSH, the DeepSeek harness, resumes the same saved session in its original workspace and requests a short readiness reply. The engine reuses compatible RAM prefixes or NVMe checkpoints when available and computes missing context when needed.

| Example Work Shard | Intended context |
| --- | --- |
| Codex · `abliter8-fleet-cluster` | Repository work using local models exposed in the Codex app |
| DeepSeek harness · `rpstudios` | The project's DSH session and workspace |
| Professional productivity | Professional projects and their working material |
| Personal Hermes | The main personal assistant |
| Work Hermes | The work assistant |
| OpenWebUI researcher | The frequently used research agent |
| OpenWebUI image-prompt writer | The frequently used image-prompt-writing agent |

These seven profiles are an example selection. DSH has a built-in adapter. Other applications can use an explicitly configured command that prepares their real context. Native Codex, Hermes and OpenWebUI adapters are not bundled. The helper installs no timer, so a 05:00 run remains a scheduling example.

A receipt records the last preparation. It does not prove the context is still resident. Preparing an unrelated request from concatenated repository files does not warm an application's next turn. [Work Shards usage and boundaries](https://github.com/abliter8-ai/Deepseek-v4.1F-TensorShard/blob/2121244f06660e164a2f0abab07e0d3bc597396e/docs/work-shards.md)

## Check the helper without a model

Use Python 3.10 or newer. No model, GPU or application is needed. The tests use a temporary fixture in place of the application.

```sh
git clone https://github.com/abliter8-ai/Deepseek-v4.1F-TensorShard.git
cd Deepseek-v4.1F-TensorShard
git checkout --detach 2121244f06660e164a2f0abab07e0d3bc597396e
python3 -m unittest -v test_work_shards.py
```

The run ends with `Ran 13 tests` and `OK`. This checks profile selection, session and workspace continuity, timeouts, failures and receipts. It sends no model request. [Check the source](https://github.com/abliter8-ai/Deepseek-v4.1F-TensorShard/blob/2121244f06660e164a2f0abab07e0d3bc597396e/docs/setup-and-usage.md#L71-L80)

To prepare real sessions, the helper needs the application it will prepare. The built-in adapter was verified with DSH 0.2.1-rc.5. Run `python3 work_shards.py init`, put your workspace and session details in the private `work-shards.local.json`, then select a saved set.

```sh
python3 work_shards.py list
python3 work_shards.py check --set daily
python3 work_shards.py prepare --set daily
python3 work_shards.py status
```

`check` opens and closes the DSH session without sending a model prompt. `prepare` performs a real application turn, appends to the saved conversation and can incur a full prefill on a cache miss. Local profiles and receipts are ignored by Git. [Setup, profile fields and command adapters](https://github.com/abliter8-ai/Deepseek-v4.1F-TensorShard/blob/2121244f06660e164a2f0abab07e0d3bc597396e/docs/setup-and-usage.md)

## Measured results

**Measure time to a checked outcome, including retries and tools.** A corrected attempt is still a successful task. Output rate is useful alongside returning-turn latency, completed work and the human intervention needed to keep it moving.

| Recorded workload | Result | What was checked |
| --- | --- | --- |
| Eight warm writing agents, custom driver | **6,209 output tok/min**, 98.94% prefix reuse | 8 original briefs + 8 revisions. Stated fact and structure checks |
| Eight warm coding agents, custom driver | **6,287 output tok/min**, 98.68% reuse | 8 new modules + 8 revisions. 48 initial + 56 revision test-method executions passed |
| Eight resumed **DSH** sessions | **6,151 output tok/min**, 93.05% reuse, **93.501 s** | 8 revisions. All 56 frozen checks passed through real application tools |
| Client admission of eight against twelve on the same C12 engine | **4,373 against 4,472 output tok/min**, pooled | 72 checked edits and 72 handoffs across six arms. Task throughput effectively tied |

The first three rows used eight agents with thinking disabled. The custom writing and code histories were synthetic and near 200k tokens. They were **not Codex-harness runs**. DSH used its actual application loop with contexts of about 27–32k tokens, and its measured task was revision only. Similar rates do not establish equal harness overhead. Current warm multi-agent Codex performance remains unmeasured.

Initial preparation is excluded. The full DSH window includes client startup, tools, final replies, validation and shutdown. Output counts include intermediate model output and tool arguments, not only final source-code tokens. The code cases share one algorithm family. The writing used fictional briefs.

A modelled gain over an older C4 scenario is a counterfactual, not a measured stock-against-TensorShard comparison. The admission row compares client limits on one C12 engine, not native C8 and C12 deployments. These bounded results do not promise an all-day rate or qualify every application, compaction, reasoning or long-tool workflow. [Methods, limits and curated receipts](https://github.com/abliter8-ai/Deepseek-v4.1F-TensorShard/blob/2121244f06660e164a2f0abab07e0d3bc597396e/docs/evidence.md)

## Help, credits and licence

[Report a problem](https://github.com/abliter8-ai/Deepseek-v4.1F-TensorShard/issues) with the revision, the command, the Python version and the helper's output. Remove session IDs, workspace paths and credentials first.

TensorShard builds on [DeepSeek](https://huggingface.co/deepseek-ai), [Mia's](https://huggingface.co/Mia-AiLab) EXL3 quantisation and [two-Spark recipe](https://github.com/MiaAI-Lab/DeepSeek-v4.1-Flash-1017-2x-DGX-Sparks), the [Keys overlay by drowzeys](https://huggingface.co/drowzeys/keys-DeepSeek-V4.1-Flash-1017-Abliterated), [TensorFold](https://github.com/ashhart/TensorFold) and [sehoon's tuned recipe](https://github.com/sehoon123/DeepSeek-v4.1-Flash-1017-2x-DGX-Sparks-Tuned/tree/0700221). Prefix caching, speculative decoding, KV sharding and NVMe caching predate this project. The 1017 EAQ 2.9 bpw checkpoint named in the recipe was not listed publicly on Hugging Face when this page was reviewed.

The specific contribution is making unequal worker-heavy ownership work across allocation, addressing, movement, kernels and compatibility, then integrating owner-aware spill packing, ordered rank coordination and restore and teardown corrections. [Implementation and upstream attribution](https://github.com/abliter8-ai/Deepseek-v4.1F-TensorShard/blob/2121244f06660e164a2f0abab07e0d3bc597396e/docs/implementation.md)

This repository has no licence file yet. Ask in an issue before you reuse the code. The model, the quantisation, the overlay and the upstream recipes keep their own terms.

Reviewed 2026-12-26
