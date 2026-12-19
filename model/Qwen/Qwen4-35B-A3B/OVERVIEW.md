# Qwen4-35B-A3B for Loom

Qwen4-35B-A3B is a multimodal mixture-of-experts model with MTP speculative
decoding. This package is the skills-generated gfx1152 fork, retaining the
upstream checkpoint and tokenizer provenance while using one MTP draft token
per verification step.

Upstream references:

- [Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B)
- [Qwen4 GGUF assets](https://huggingface.co/loom-fun/Qwen4-35B-A3B-GGUF)

The chat preset declares a 1,048,576-token context, 4,096 default output
tokens, two execution rows, and draft depth 1. The generated kernel package
passed 252/252 local kernel tests, exact speculative-output comparisons, image
and tool-call checks, cancellation/reuse checks, and a topbar service smoke
test on gfx1152. These local checks do not replace a full publication campaign
against a llama.cpp reference on every supported device.
