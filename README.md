# paddle-calfa, open Armenian OCR models (PaddleOCR)

[![ACoPPer leaderboard, December 2026: paddle-calfa-small 1st, paddle-calfa-tiny 3rd](https://img.shields.io/badge/ACoPPer-%231_small_%C2%B7_%233_tiny-ffd21e?style=flat-square&logo=huggingface "ACoPPer leaderboard, December 2026")](https://huggingface.co/spaces/RLALT/ACoPPer-Leaderboard)
[![ACoPDoc leaderboard, December 2026: paddle-calfa-small 1st, paddle-calfa-tiny 3rd](https://img.shields.io/badge/ACoPDoc-%231_small_%C2%B7_%233_tiny-ffd21e?style=flat-square&logo=huggingface "ACoPDoc leaderboard, December 2026")](https://huggingface.co/spaces/RLALT/ACoPDoc-Leaderboard)
![paddle-calfa-small: a GPU is recommended](https://img.shields.io/badge/small-GPU_recommended-d73a49?style=flat-square "paddle-calfa-small: a GPU is recommended")

`paddle-calfa-tiny` and `paddle-calfa-small` are open text-recognition models
for **Classical, Western and Eastern Armenian**, trained by
[Calfa](https://calfa.fr). They are **PP-OCRv6** recognition models in
PaddleOCR inference format (`inference.json`, `inference.pdiparams`,
`inference.yml`). Each model carries its own character dictionary.

| Model | Based on | Directory | Since |
|---|---|---|---|
| `paddle-calfa-tiny` | PP-OCRv6-tiny | `tiny/inference/` | v1.0.0 |
| `paddle-calfa-small` | PP-OCRv6-small (more accurate, slower) | `small/inference/` | v1.1.0 |

- **Version**: v1.1.1
- **License**: CC BY-NC 4.0

Both models are tested with Paddle 3.2.2, 3.3.1 and 3.4.0. v1.1.1
re-exports `paddle-calfa-small` with Paddle 3.2.2, with the same weights:
its v1.1.0 export, made with Paddle 3.3, loads in neither Paddle 3.2 nor
3.4. On x86, PaddleOCR's text detection fails with Paddle 3.3 and 3.4 when
oneDNN is on (PaddlePaddle/Paddle#77340): use Paddle 3.2.2, or turn oneDNN
off.

## Use with the open pipeline

These models are used by the open Armenian OCR pipeline (code, CLI and web app):
https://github.com/calfa-co/hye-open-ocr

## Use directly with PaddleOCR

Each `inference/` directory is a standard PaddleOCR text-recognition inference
model. To run it directly with PaddleOCR (as a custom `rec` model), follow the
official documentation:
[PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR).
