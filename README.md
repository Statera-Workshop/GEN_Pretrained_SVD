# GEN_Pretrained_SVD

Part of the *Physical AI* model library of **Statera-Workshop** (PAI-SG Phase 1).

| | |
| --- | --- |
| Check level | **S - first-pass check**: the model runs and converges on a small benchmark under a short fixed budget. Not a performance claim; the detailed verification follows later. |
| What was run | public pretrained weights, inference only |
| Data | prompts / KITTI-MOTS frames |
| Verdict | **pass** - video consistent with the input |
| Metric | first-frame CLIP sim = **0.8513** (reference: chance / trivial baseline = 0.8) |
| Compute | 0.064 GPU-h on one RTX 4090, seed 777 |


## Notes

mean frame-to-frame change 25.97 (0-255)

## Method and Workshop deviations

See the docstring at the top of `code/diffgen.py`: it names the paper, what is implemented, and every simplification.

## Run

```bash
# 1. data (see code/prep_*.py where present), 2. the check:
python code/diffgen.py --model svd
python - <<'EOF'
import json; print(json.load(open("runs/dgen_svd/result.json")))
EOF
```

`code/common.py` holds the shared logger, the S pass rule and the reference metrics.

## Licence

Code of this repository: MIT (see LICENSE). Pretrained weights, datasets and third-party code that the scripts
download keep their own licences; check them before redistribution or commercial use.
