# BiRefNet lite — ONNX

ONNX export of [BiRefNet lite](https://huggingface.co/ZhengPeng7/BiRefNet_lite)
(background removal). Weights: official `ZhengPeng7/BiRefNet_lite`,
Hugging Face commit `aa62cd87eafb9cc43056d08ef3615a14628b831d`.

## Files

| Release | File | Input | Weights | SHA-256 |
|---|---|---|---|---|
| v1 | `birefnet-lite-384.onnx` | 384 × 384 | float32 | `ce5dd7c713f4573b0a7a6ea7abb8aca6728eb585b5fe0f38a6f3ae0eee44f2ba` |
| v1 | `birefnet-lite-1024-fp16.onnx` | 1024 × 1024 | float16 (float32 inputs/outputs) | `945ef7bcca23823f823ca00a22c1c08fedd9391bff8620658dfe292dfcea0a22` |

## Usage

`S` is the input size of the file: 384 or 1024.

- Input `image`: `[1, 3, S, S]` float32, RGB, divide by 255, then normalize with
  mean `[0.485, 0.456, 0.406]` and std `[0.229, 0.224, 0.225]`.
- Output `alpha`: `[1, 1, S, S]` float32, foreground probability (sigmoid applied).

In the float16 file, the pixel indices of the deformable convolutions are computed in
int64, not in float16. Older float16 exports of this model computed them in float16, which
is exact only up to 2048, and gave degraded masks on GPUs.

## License

MIT, same as the original weights. See [LICENSE](LICENSE).
