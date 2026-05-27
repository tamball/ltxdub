# LTX LipDub App

This repository now contains a local app for video dubbing using:

- `ltx_pipelines.lipdub` (LTX-2 LipDubPipeline)
- Distilled checkpoint
- Exactly one LipDub IC-LoRA
- A reference video plus target audio

## What this app does

- Preserves the speaker identity from the reference clip
- Matches lip motion to new target audio
- Runs the official LipDub pipeline through the LTX CLI module

## Project files

- `app.py`: Gradio UI for uploading reference video/audio and running dubbing
- `lipdub_runner.py`: CLI wrapper that builds and runs `python -m ltx_pipelines.lipdub`
- `.env.example`: environment variable template for model paths

## 1) Install prerequisites

You need a Python environment with LTX-2 installed (from the upstream repository), plus this app's UI dependencies.

Example flow:

```bash
# inside your LTX-2 environment
pip install -r requirements.txt

# if ltx_pipelines is not already importable in this environment,
# install LTX-2 packages according to upstream docs first.
```

## 2) Configure model paths

Create a `.env` file (copy from `.env.example`) and set your real local paths.

Required artifacts:

- Distilled checkpoint (`--checkpoint-path`)
- Distilled LoRA (`--distilled-lora` path + strength)
- Spatial upsampler (`--spatial-upsampler-path`)
- Gemma text encoder root (`--gemma-root`)
- LipDub IC-LoRA (`--lora` exactly once)

LipDub-specific note:

- Frame count and FPS come from the reference video
- Do not pass `--num-frames` or `--frame-rate`

## 3) Run the UI app

```bash
python app.py
```

Open the Gradio URL (typically `http://127.0.0.1:7860`).

## 4) Run from CLI (no UI)

```bash
python lipdub_runner.py \
  --checkpoint-path /path/to/checkpoint.safetensors \
  --distilled-lora-path /path/to/distilled_lora.safetensors \
  --distilled-lora-strength 0.8 \
  --spatial-upsampler-path /path/to/upsampler.safetensors \
  --gemma-root /path/to/gemma \
  --lipdub-lora-path /path/to/LTX-2.3-22b-IC-LoRA-LipDub.safetensors \
  --lipdub-lora-strength 1.0 \
  --reference-video /path/to/reference.mp4 \
  --audio-path /path/to/target_audio.wav \
  --prompt "Person speaking naturally in a studio interview" \
  --output-dir outputs
```

Optional tuning:

- `--reference-strength`
- `--seed`
- `--num-inference-steps`
- `--quantization fp8-cast|fp8-scaled-mm`
- `--chunk-seconds` and `--chunk-overlap-seconds` for chunked processing
- `--no-concat-chunks` to keep chunk outputs on disk without creating a merged file

## Concatenate chunks later

If you run chunk mode with `--no-concat-chunks` (or disable auto-concatenate in UI),
you can merge the saved chunk files later:

```bash
python concat_chunks.py \
  --chunks-dir outputs/lipdub_20260520_181329_chunks \
  --output-path outputs/lipdub_20260520_181329_merged.mp4
```

If stream-copy concat fails due to container/codec edge cases, use re-encode mode:

```bash
python concat_chunks.py \
  --chunks-dir outputs/lipdub_20260520_181329_chunks \
  --output-path outputs/lipdub_20260520_181329_merged.mp4 \
  --reencode
```

For BF16 checkpoints, use `fp8-cast`. The `fp8-scaled-mm` policy only works with pre-quantized checkpoints that already contain `F8_E4M3` weight and weight-scale tensors.

## Troubleshooting

- If command-line arguments change upstream, run:

```bash
python -m ltx_pipelines.lipdub --help
```

Then adjust `build_lipdub_command()` in `lipdub_runner.py`.
# ltxdub
