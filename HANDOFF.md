# Handoff

## 2026-12-13: venv also serves the algolymp-teaching lessons

* Added `ultralytics` (8.4.236) and `pandas` (3.1.2) to `pyproject.toml` / `uv.lock`, so this `.venv` can run the
  algolymp-teaching notebooks too: `ObjectDetection/YOLO_You_Only_Look_Once.ipynb`,
  `PretrainedVision/Pretrained_ResNet_and_Image_Embeddings.ipynb`, `PretrainedVision/Santa_Top5_Neighbour_Vote.ipynb`
  (all three executed with this venv's jupyter on the Mac, no errors).
* On the other laptop: `uv sync` here.
* Many notebooks / CSVs / data folders in this repo are untracked; they were left as they are.
