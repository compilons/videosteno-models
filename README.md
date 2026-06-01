# videosteno-models

Redistributable model artifacts for the **videosteno** pipeline, published here to
guarantee stable, verifiable downloads. **One folder per model** under `models/`, each
carrying its own upstream license and a provenance sidecar. Large binaries are distributed
as **release assets**, not committed to git history.

## Models

| Model | Task | Format | License | Folder |
|-------|------|--------|---------|--------|
| TransNetV2 | shot boundary detection | ONNX | MIT (© 2020 Tomáš Souček) | [`models/transnetv2/`](models/transnetv2/) |

Quick download (latest):

```bash
curl -L -o transnetv2.onnx \
  https://github.com/compilons/videosteno-models/releases/latest/download/transnetv2.onnx
```

See each model's folder for its model card, license, integrity hash, and I/O contract.

## Layout convention

```
models/<model>/
  README.md     # model card: download, integrity, I/O contract, provenance, license
  LICENSE       # the model's original upstream license
  <model>.onnx.json   # provenance sidecar (small; committed in-tree)
# the model binary lives as a GitHub release asset, tagged <model>-vN
```

Each redistributed model must keep its **original upstream license**. Models whose license
does not permit free rehosting are not added here.
