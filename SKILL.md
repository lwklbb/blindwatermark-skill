---
name: blindwatermark-skill
description: Embed, extract, verify, and troubleshoot blind image watermarks with the Python blind_watermark package, including text, image, and bit-array payloads.
tags: [python, image-processing, watermarking, opencv, dwt, dct, svd, steganography]
version: 1.0.0
---

# Blindwatermark Skill

Use this skill when the user wants help with invisible image watermarks using Python, especially when they need to embed a payload, extract a payload, create repeatable scripts, preserve extraction metadata, or test robustness after image edits.

The runtime library exposes the `blind_watermark.WaterMark` API and a `blind_watermark` command-line tool. It implements blind watermarking, so extraction does not require the original unwatermarked image.

## Core Rule

Always preserve the values needed for extraction:

- `password_img`
- `password_wm`
- `wm_shape`
- `mode`
- output image path and format
- any expected post-processing steps before extraction

If any of `password_img`, `password_wm`, `wm_shape`, or `mode` changes, extracted output may be empty, garbled, or misleading.

## When To Use

Use this workflow for:

- hidden provenance marks
- internal tracking IDs
- lightweight ownership labels
- watermark robustness experiments
- local image processing pipelines
- automated embed-and-verify scripts

Do not present this as:

- cryptographic proof
- irreversible ownership protection
- reliable DRM
- guaranteed recovery after aggressive editing or adversarial removal

## Installation Checks

Install the runtime package:

```bash
pip install blind-watermark
```

If imports or image loading fail, install the common dependencies explicitly:

```bash
python -m pip install --upgrade pip setuptools wheel
pip install blind-watermark opencv-python numpy PyWavelets
```

Quick import check:

```bash
python -c "from blind_watermark import WaterMark; print('ok')"
```

## Standard Workflow

1. Copy the source image before modifying it.
2. Choose a short payload.
3. Choose stable passwords.
4. Embed into a PNG output first.
5. Save extraction metadata.
6. Immediately extract from the fresh output.
7. Test any expected transformations one by one.
8. Report failures honestly instead of masking uncertainty.

## Text Watermarks

Text watermarks are the safest default for asset tracking because the payload can be short and easy to store.

Embed:

```python
from blind_watermark import WaterMark

password_img = 1234
password_wm = 5678
payload = "asset=photo-42"

bwm = WaterMark(password_img=password_img, password_wm=password_wm)
bwm.read_img("input.jpg")
bwm.read_wm(payload, mode="str")
bwm.embed("watermarked.png")

metadata = {
    "password_img": password_img,
    "password_wm": password_wm,
    "wm_shape": len(bwm.wm_bit),
    "mode": "str",
}
print(metadata)
```

Extract:

```python
from blind_watermark import WaterMark

bwm = WaterMark(password_img=1234, password_wm=5678)
payload = bwm.extract("watermarked.png", wm_shape=112, mode="str")
print(payload)
```

Guidance:

- Keep payloads compact.
- Use asset IDs instead of long metadata strings.
- Prefer PNG when validating the workflow.
- Save `wm_shape` from the embed step, not from a guessed string length.

## Image Watermarks

Use image watermark mode when the user needs to recover a small binary or high-contrast visual mark.

Embed:

```python
from blind_watermark import WaterMark

bwm = WaterMark(password_img=1, password_wm=1)
bwm.read_img("input.jpg")
bwm.read_wm("watermark-mask.png", mode="img")
bwm.embed("watermarked.png")
```

Extract:

```python
from blind_watermark import WaterMark

bwm = WaterMark(password_img=1, password_wm=1)
bwm.extract(
    filename="watermarked.png",
    wm_shape=(128, 128),
    out_wm_name="extracted-watermark.png",
    mode="img",
)
```

Guidance:

- `wm_shape` must match the original watermark image dimensions.
- Simple black-and-white marks extract more reliably than detailed art.
- Store the watermark image dimensions with the watermarked asset.

## Bit-Array Watermarks

Use bit mode for compact machine-readable flags.

Embed:

```python
from blind_watermark import WaterMark

bits = [True, False, True, True, False, True]

bwm = WaterMark(password_img=1, password_wm=1)
bwm.read_img("input.jpg")
bwm.read_wm(bits, mode="bit")
bwm.embed("watermarked.png")
```

Extract:

```python
from blind_watermark import WaterMark

bwm = WaterMark(password_img=1, password_wm=1)
values = bwm.extract("watermarked.png", wm_shape=6, mode="bit")
bits = [bool(v >= 0.5) for v in values]
print(bits)
```

Guidance:

- The extracted values can behave like confidence scores.
- Threshold at `0.5` unless the user has calibration data.
- Record the exact number of bits as `wm_shape`.

## CLI Usage

The command line is useful for quick text watermark checks.

Embed:

```bash
blind_watermark --embed --pwd 1234 input.jpg "watermark text" watermarked.png
```

Extract:

```bash
blind_watermark --extract --pwd 1234 --wm_shape 111 watermarked.png
```

CLI notes:

- `--pwd` maps to `password_img`.
- The CLI is best for string watermarks.
- Save the watermark size printed during embedding.
- Use the Python API for image payloads, bit arrays, or separate `password_wm`.

## Capacity Planning

Every payload must fit into the host image. If the payload is too large, embedding can fail.

Reduce risk by:

- using a larger source image
- shortening text
- embedding an ID instead of full metadata
- using a smaller image watermark
- validating before batch processing

When capacity errors occur, do not retry with random settings. Reduce payload size or use a larger host image.

## Output Format Guidance

Use PNG while developing and verifying:

```python
bwm.embed("watermarked.png")
```

Use JPEG only after confirming extraction still works:

```python
bwm.embed("watermarked.jpg", compression_ratio=90)
```

Format notes:

- JPEG compression can damage recovery.
- PNG compression is usually safer for validation.
- Repeated editing, screenshotting, upload recompression, and resizing can reduce reliability.

## Robustness Testing

For production-like workflows, create a test matrix:

- untouched watermarked output
- resized output
- cropped output
- brightness-adjusted output
- mildly compressed JPEG output
- platform-exported or social-media-processed output, if relevant

For each test, record:

- input file
- transformation
- extracted payload
- exact match, partial match, or failure
- library/runtime versions

## Common Failure Modes

If text extraction is garbled:

- verify `password_img`
- verify `password_wm`
- verify `wm_shape`
- verify `mode="str"`
- test against the unmodified watermarked PNG
- check whether the file was recompressed or resized

If image extraction is blank or noisy:

- verify the original watermark dimensions
- use a simpler high-contrast watermark
- avoid tiny host images
- test with PNG output

If OpenCV cannot read a file:

- use an absolute path
- verify the file exists
- check file extension and codec support
- avoid non-image files with image extensions

If embedding fails because the payload is too large:

- shorten the text
- reduce the watermark image dimensions
- use a larger host image
- store full metadata outside the watermark and embed only a lookup ID

## Assistant Behavior

When helping a user:

- Prefer a small reproducible script over one-off shell commands for important assets.
- Never overwrite the only copy of an input image.
- Store metadata in JSON beside the output when practical.
- Run immediate extraction verification whenever dependencies and files are available.
- Be clear that watermark recovery is probabilistic under transformations.
- Avoid inventing hidden guarantees or unsupported security claims.

## Metadata Template

Use this shape when saving extraction metadata:

```json
{
  "watermarked_file": "watermarked.png",
  "mode": "str",
  "password_img": 1234,
  "password_wm": 5678,
  "wm_shape": 112,
  "payload_hint": "asset id",
  "created_by": "blindwatermark-skill workflow"
}
```

Do not store sensitive secrets in plaintext metadata if the project treats passwords as confidential.
