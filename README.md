# Cosmos3-Edge SFT on a single 24 GB GPU

**Live write-up:** https://linjiw.github.io/cosmos3edge-24gb/

**Code (fork branch):** https://github.com/linjiw/cosmos-framework/tree/feat/24gb-single-gpu-sft

How we fit NVIDIA's `vision_sft_edge` fine-tuning recipe (designed for 8×H100)
onto one 22 GiB A10G at stock training quality: verified memory anatomy,
zero-quality-risk levers (CPU-resident subset EMA, VAE offload, packing-cap +
grad-accum batch parity), and measured validation results.
