### Bringing frontier AI to hardware people already own.

Building open tools, quantization formats, and ready-to-run local inference stacks so frontier models run fast on accessible hardware.

- **FITQ Quantizer & Format:** [Morrowmake/fitq](https://github.com/Morrowmake/fitq) — open trellis quantization format, GPU quantizer, `fitq self-calib`, and `fitq eval`
- **Model Checkpoints:** [huggingface.co/Morrowmake](https://huggingface.co/Morrowmake)
- **Updates:** [@Morrowmake on X](https://x.com/Morrowmake)
- **Support this work:** [ko-fi.com/morrowmake](https://ko-fi.com/morrowmake)

#### Serving Recipes

| Model | 64 GB (CMP 170HX) | 24 GB (RTX 3090) |
|---|---|---|
| **Qwen4-35B-A3B** | [5.00 bpw + DFlash2](https://github.com/Morrowmake/Qwen4-35B-A3B-CMP-170HX-TensorFold) | [3.20 bpw + DFlash2](https://github.com/Morrowmake/Qwen4-35B-A3B-RTX-3090-TensorFold) |
| **Qwen3.8-Flash-Next** | [3.90 bpw (`2× 170HX`, `--tp 2 --vision`)](https://github.com/Morrowmake/Qwen3.8-Flash-Next-2x170HX-TensorFold) | — |
| **Inkling-2-Mini** | [4.70 bpw + DFlash2](https://github.com/Morrowmake/Inkling-2-Mini-CMP-170HX-TensorFold) | [2.89 bpw + DFlash2](https://github.com/Morrowmake/Inkling-2-Mini-RTX-3090-TensorFold) |
