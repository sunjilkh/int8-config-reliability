# Export configuration, not calibration luck, dominates INT8 regional-response fidelity

Code and summary-results deposit for Sunzil Khandaker's manuscript
(preregistered reliability study of INT8 calibration and quantization choices;
target journal Neurocomputing).

Static INT8 post-training quantization exports (560 preregistered builds:
ResNet-18/MobileNetV2, Imagenette/Imagewoof; 186 post-hoc Stage D builds) are
audited by scale-normalised regional-response contrast error on a held-out
audit set. Export configuration swings audit error over an order of magnitude
(0.130 to 2.058) while clean FP32 agreement stays 0.82-0.92 and fails to flag
catastrophes. Min-max calibration with per-tensor weights is best in every
cell; ONNX Runtime 1.32's public `quantize_static` "entropy" path is exactly
min-max (diagnosed in Stage D). A paired-intervention selection panel ties
equal-cost clean-logit matching (preregistered kill gate, reported plainly).

## Contents

- `PREREGISTRATION.md` - protocol locked internally 16 December 2026, dated
  amendments in file; not publicly registered at lock time.
- `kernel/` - self-contained experiment kernels originally run on Kaggle
  (pilot, Stages A-D).
- `analysis/` - analysis scripts, stage reports and derived summary results.
- `results/` - per-run summary JSON/CSV for the runs used in the manuscript.
  Per-image arrays (`.npz`), datasets and model binaries are not redistributed.
- `manuscript/` - manuscript source, references and highlights. The Data
  Availability statement in `main.tex` is completed with this deposit's
  repository URL/DOI at submission.
- `tests/` - unit tests for the statistical core.
- `CHECKSUMS.sha256` - SHA-256 for every file in this deposit except itself.

## Data sources (not redistributed)

Imagenette/Imagewoof (fastai): https://github.com/fastai/imagenette
Download under the original providers' terms. Pretrained weights via
torchvision/timm under their licences.

## Licence

MIT (see LICENSE).
