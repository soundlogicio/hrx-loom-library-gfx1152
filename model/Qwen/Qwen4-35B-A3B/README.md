# Qwen4-35B-A3B

This package enables Qwen4-35B-A3B on AMD gfx1152 through Loom. It contains
the skills-generated Loom programs and preparation metadata; checkpoint,
projector, MTP, and tokenizer assets remain external acquisition inputs
described by `model.json`.

The package passes the repository's format, source-policy, model-card, and
provider-composition checks. The local generated artifact passed 252/252
kernel tests and the gfx1152 correctness and service checks recorded in the
working fork. Those checks do not replace a full publication qualification
campaign.

The tested API model name is `qwen4-35b-a3b`; the card's chat preset declares a
1,048,576-token context and 4,096 default output tokens.
