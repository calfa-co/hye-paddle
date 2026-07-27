# hye-paddle

Open PaddleOCR text-recognition model for printed Armenian (Classical, Western
and Eastern), trained by Calfa. Part of the open Armenian OCR release.

## Model

- Architecture: `PP-OCRv6_tiny_rec`, fine-tuned on synthetic Armenian data.
- Format: PaddleOCR inference model (`inference.json`, `inference.pdiparams`,
  `inference.yml`) under `inference/`.
- The model carries its own character dictionary; no language flag is required.

## Usage

The pipeline downloads this model automatically on first use (cached locally);
just select the Paddle recognizer:

```bash
hyocr page.png --recognizer paddle
```

To use a local copy instead of the automatic download, point
`ARMENIAN_OCR_PADDLE_REC_DIR` at the `inference/` directory:

```bash
export ARMENIAN_OCR_PADDLE_REC_DIR=/path/to/hye-paddle/inference
```

## License

CC BY-NC 4.0.
