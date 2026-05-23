# MACD

Model-Aware Contrastive Decoding (MACD) is a training-free inference method for reducing hallucinations in Video-LLMs. It builds a model-aware counterfactual video by masking task-relevant objects, then contrasts the original and counterfactual video during decoding.

This release contains only the method implementation and a simple evaluation path.

## ✨ Highlights

- 🧠 Model-aware counterfactual video construction
- 🎯 Object-level mask strength optimization
- ⚡ Training-free contrastive decoding
- 🧪 One-command evaluation pipeline

## 📦 Install

Tested with Python 3.9 and `transformers==4.52.3`.

```bash
pip install -r requirements.txt
```

Required external assets:

- 🤗 Video-LLM checkpoint, e.g. Qwen2-VL / Qwen2.5-VL / Qwen3-VL.
- 🛰️ YOLO weights, e.g. `yolo11n.pt`.
- 🎞️ Benchmark videos and question JSONL files.
- 🛠️ FFmpeg for video I/O.

## 🚀 Run

Prepare:

```text
data/questions/eventhallusion_orig.jsonl
data/questions/eventhallusion_dist.jsonl
data/videos/original/
```

Then run the full MACD pipeline:

```bash
QUESTION_ORIG=data/questions/eventhallusion_orig.jsonl \
QUESTION_DIST=data/questions/eventhallusion_dist.jsonl \
ORIG_VIDEO_DIR=data/videos/original \
TASK=yesno \
bash scripts/run_macd_pipeline.sh
```

For multiple-choice QA:

```bash
RUN_NAME=mvbench \
TASK=mcqa \
QUESTION_ORIG=data/questions/mvbench_orig.jsonl \
QUESTION_DIST=data/questions/mvbench_dist.jsonl \
ORIG_VIDEO_DIR=data/videos/original \
bash scripts/run_macd_pipeline.sh
```

Common overrides:

```bash
GUIDE_MODEL_PATH=Qwen/Qwen2-VL-7B-Instruct
EVAL_MODEL_PATH=Qwen/Qwen2.5-VL-3B-Instruct
YOLO_MODEL=yolo11n.pt
CD_ALPHA=2.6
CD_BETA=0.0036
```

The script runs: object detection, mask-strength optimization, counterfactual video synthesis, MACD inference, and evaluation.

## 📝 Question Format

Yes/no:

```json
{"question_id":"demo_001","video_id":"demo_video","image":"demo_video.mp4","text":"Is there a dog in the video?","label":"yes"}
```

Multiple choice:

```json
{"question_id":"demo_002","video_id":"demo_video","image":"demo_video.mp4","text":"What is the person doing?","options":["A. running","B. cooking","C. swimming","D. reading"],"label":"B"}
```

## 📁 Outputs

Default outputs are written under `data/`:

```text
data/manifests/
data/r_values/
data/counterfactual_videos/
data/answers/
```

Generated videos, answers, logs, benchmark data, model weights, and third-party source trees are intentionally excluded from the repo.
