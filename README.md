# videosteno-models

Redistributable model artifacts for the **videosteno** pipeline, published here to
guarantee stable, verifiable downloads. Each model ships with a provenance sidecar
and its upstream license. Large binaries are distributed as **release assets** (not
committed to the git history).

## Available models

### TransNetV2 — shot boundary detection (ONNX)

ONNX re-encoding of the official TransNetV2 weights, numerically equivalent to the
upstream TensorFlow SavedModel (output parity ~3e-6). Drop-in for ONNX Runtime — no
TensorFlow or PyTorch needed at inference time.

| | |
|---|---|
| Latest release | [`transnetv2-v1`](../../releases/tag/transnetv2-v1) |
| Model | `transnetv2.onnx` — sha256 `43d4e5c4…77b436`, 29.8 MiB |
| Provenance | `transnetv2.onnx.json` (source commit, opset, parity, weight hashes) |
| Bundle | `transnetv2-onnx-43d4e5c4.zip` (model + sidecar + README + license) |

**Download (always latest):**

```bash
curl -L -o transnetv2.onnx \
  https://github.com/compilons/videosteno-models/releases/latest/download/transnetv2.onnx
shasum -a 256 transnetv2.onnx   # expect 43d4e5c4...77b436
```

**I/O contract** — input `frames`: `uint8` `[1,100,27,48,3]` (NTHWC, raw RGB 0-255,
preprocessing baked into the graph). Outputs `single_frame_predictions` and
`all_frame_predictions`: `float32` `[1,100,1]` **logits** (apply `sigmoid`). Frame prep:
resize to `48x27` (aspect ratio ignored), slide a `100`-frame window with stride `50`.

## Licensing

Model weights are the work of their upstream authors and keep their upstream license:

- **TransNetV2** — MIT, © 2020 Tomáš Souček. See [`LICENSE-TransNetV2`](LICENSE-TransNetV2)
  and <https://github.com/soCzech/TransNetV2>.

ONNX conversion, the pinned I/O contracts, and packaging in this repository are produced
by Compilons. Format conversion does not alter the upstream weights' license or authorship.
