# paddle-calfa-tiny — open Armenian OCR model (PaddleOCR)

`paddle-calfa-tiny` is an open text-recognition model for **Classical, Western
and Eastern Armenian**, trained by [Calfa](https://calfa.fr). It is a
**PP-OCRv6-tiny** recognition model in PaddleOCR inference format
(`inference.json`, `inference.pdiparams`, `inference.yml` under `inference/`).
The model carries its own character dictionary.

- **Model**: `paddle-calfa-tiny` (PP-OCRv6-tiny)
- **Version**: v1.0.0
- **License**: CC BY-NC 4.0

## Use with the open pipeline

This model is used by the open Armenian OCR pipeline:

- Code & CLI: https://github.com/calfa-co/hye-open-ocr
- Web app: https://huggingface.co/spaces/calfa-ai/armenian-ocr

## Use directly with PaddleOCR

The `inference/` directory is a standard PaddleOCR text-recognition inference
model. To run it directly with PaddleOCR (as a custom `rec` model), follow the
official documentation:
[PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR).
