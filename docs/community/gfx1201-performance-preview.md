# Dynamic Hyper Connection v2 community performance preview

Experimental source preview based on amdgpu-server
2bb943241852201af0318d776cd4f118fd4a2fa5. Pairs with the darkvalley/hip-ep
RC3 community performance preview (AMD Radeon AI PRO R9700/gfx1201,
native Windows, ROCm 10). Not an official release or a universal optimization.

The first commit preserves the local build/test baseline: ONNX Runtime GenAI
0.20.0, disable persistent KV reuse in the text paths, and the zero-temperature
sampling fix already submitted separately as upstream PR #8. Disabling reuse
was a local diagnostic/benchmark workaround, NOT a proposed general default.
The second commit contains Dynamic HC v2. No model modification or weights.

## API

For a compatible HIP-EP kernel library, `hc_prefill` and `hc_decode` can
independently select HC32..HC1024 (steps of 32), HC2048_SPLIT, HC4096_SPLIT,
HC_VECTOR, HC_FUSED, HC_AUTO. Explicit phase AUTO selects HC1024 prefill
and HC736 decode; omitted phase defaults to HC1024. Nondefault experimental
kernels require `HIPDNN_EP_HC_EXPERIMENTAL=1`. Legacy `hc_variant` retains
v1 semantics; combining legacy and phase fields returns HTTP 400. Legacy
AUTO is variant 0. Non-streaming `hc_dispatch` contains per-phase selected
variant, hits and fallbacks; streaming emits counters to the server log.
A selected ID does not imply use. The phase switches after the first
GenerateNextToken, which belongs to prefill accounting. Request mutex and
fallbacks are retained. One-token output has no decode phase.

## Prior validation

On the stated stack the v2 API checks passed 6/6 and 30/30 benchmark requests
completed across nominal 25K/100K prompt configurations. Selected prefill
variants showed fallback rather than hardware hits; HC736 decode recorded
10,033 hits and 0 fallbacks in the corresponding test. Peak measured short
prompt decode was 46.86 tok/s, not a sustained guarantee. Shared-JIT combined
runtime passed 6/6 A/B/A starts with identical generated text; startup
56.81 -> 32.41 s and JIT initialization 29.54 -> 8.79 s. The companion HIP-EP
preview contains the kernel/JIT work and numerical-test details.

A separate context-allocation mitigation was tested with community PR #4's
strict-prefix change (not authored here) on a true 178,981-token prompt,
configured context 180,000; all three runs finished (TTFT 152.35/64.80/49.60 s).
Prefix-reuse count was zero. This is not a full context-limit or KV-reuse
validation; boundary, streaming and multimodal cases remain open. See issue #6.
It is intentionally not folded into the Dynamic HC preview.

## Reproduction and compatibility

Use the repository's Windows build instructions and compatible AMDGPU package
root and OGA 0.20.0. Build against the paired HIP-EP candidate. Compare exact
outputs and dispatch counters in fresh and warmed requests, leaving shared JIT
off or on explicitly in separate processes. Patches extracted for upstream
review are narrower than the integrated test configuration and require
independent build/runtime/regression validation before merge.
