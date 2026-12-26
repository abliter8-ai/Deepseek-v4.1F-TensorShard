# Working on TensorShard

Read [the README](./README.md) and [the project record](./docs/abliter8/repo.json). The evidence applies to revision 2121244f06660e164a2f0abab07e0d3bc597396e. Check the current revision and the working tree before you edit.

## What this repository holds

- A recorded serving recipe, integration notes and measurements for two DGX Sparks. The engine build, the deployment launcher and the model weights are not here. Never write a step that implies a reader can rebuild the engine from this repository alone.
- `work_shards.py`, a preparation helper that uses the Python standard library only, with its tests in `test_work_shards.py`.

## Verify the baseline

Use Python 3.10 or newer. No model, GPU or application is needed. The tests use a temporary fixture in place of the application.

```sh
git clone https://github.com/abliter8-ai/Deepseek-v4.1F-TensorShard.git
cd Deepseek-v4.1F-TensorShard
git checkout --detach 2121244f06660e164a2f0abab07e0d3bc597396e
python3 -m unittest -v test_work_shards.py
```

The run ends with `Ran 13 tests` and `OK`. This checks profile selection, session and workspace continuity, timeouts, failures and receipts. It sends no model request. [Check the source](https://github.com/abliter8-ai/Deepseek-v4.1F-TensorShard/blob/2121244f06660e164a2f0abab07e0d3bc597396e/docs/setup-and-usage.md#L71-L80)

`python3 work_shards.py --help` lists the commands. `check --dry-run` validates a selection without starting an application.

## Rules for the helper

- Keep it free of third-party dependencies. Keep Python 3.10 compatibility.
- Private profiles live in `work-shards.local.json` and receipts in `.work-shards/`. Git ignores both. Never commit a real workspace path, session ID or provider configuration. The public example uses environment placeholders only.
- `check` must never send a model prompt. `prepare` sends one real application turn, appends to the saved conversation and can incur a full prefill.
- A workspace mismatch must fail before the prompt. Never move or replace a session silently.
- The command adapter runs an argv array without a shell. Do not add shell execution or invented resume flags.
- A receipt records the last operation. Never present it as proof that a context is still cached.
- Add a test for each behaviour change. Run the full test file before you report.

## Rules for the evidence

- Do not change a measured figure without a new run. Keep the workload limits beside each result: number of agents, context size, thinking off, and what the timed window includes.
- The 196k first-token comparison is historical C8 evidence. Do not present it as a C12 result, an end-to-end productivity gain or a restore-time guarantee.
- The stock C4 comparison is a modelled counterfactual. It is not a measured comparison.
- Keep `docs/evidence-summary.json`, `docs/evidence.md`, the README and `docs/abliter8/repo.json` in step in the same change.
- Evidence files hold curated numbers and content hashes. Do not add raw transcripts, machine names, addresses or private paths.

## Model and runtime work

A successful load is the baseline. Match the exact device, workload, required features, input length, reply reserve and concurrency to the engine and weight format. Count shared memory once. Check revisions, hashes, tokenizer, draft heads and licence terms before downloading.

- Reproduce benchmark controls for comparisons. For normal use, verify the release card’s sampling, stopping rules, chat template and actual server behaviour. Keep supported tools, reasoning, audio and vision available. Test each through the intended interface.
- Evaluate credible hardware-specific engines alongside general runtimes. Separate engine gains from changes in quantisation. If a kernel is missing, identify the operation, shape, type, dispatch and build target. Check flags, drivers and upstream patches. When in scope, build or tune it, verify dispatch and compare correctness and speed to a reference.
- Inspect cache and recurrent state layout. Reserve working buffers, other requests and headroom. Test Q8 or FP8 cache against a reference where viable. Separate allocated capacity, actual input and tested recall. A short launch test sets no context ceiling.
- For mixtures of experts, measure routing during prompt processing and generation before fixing placement. Check how many fit, transfers, hit rates, stalls and contention. Consider CPU, GPU and NPU splits including their transfer costs.
- Compare plain decoding with supported multi-token prediction (MTP) and compatible draft heads such as DFlash or DSpark. Inspect the checkpoint, conversion and tokenizer first. Record acceptance, output agreement, memory and end-to-end speed.
- Repeat close results. Retest the best combination with required features together. Report time to first token, prompt and generation rates separately, peak memory, useful context and quality. For concurrent users, include queueing and latency per user alongside aggregate throughput.

## Report the result

Give the commands you ran, what you observed, the source revision, outstanding risks and skipped tests. Separate first-token wait, prompt reading, output rate and time to a checked outcome. Preserve useful capabilities. If a change risks quality or retained capacity, explain what the user gains and loses and let them decide.

**What useful capability or performance did we leave on the table, and what evidence justifies that choice?**
