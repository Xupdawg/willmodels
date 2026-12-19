# Third-Party Model Notices

## Whisper Tiny (Multilingual INT8)

### Original model

- Developer: OpenAI
- Copyright: Copyright (c) 2022 OpenAI
- Licence: MIT
- Source: https://github.com/openai/whisper
- Original model: Whisper Tiny (multilingual)

### ONNX conversion and quantization

- Conversion project: Sherpa-ONNX
- Source: https://github.com/k2-fsa/sherpa-onnx
- Conversion tooling licence: Apache License 2.0
- Export script: scripts/whisper/export-onnx.py

The distributed model files were generated locally by Will
using the original OpenAI Whisper Tiny model weights and
the Sherpa-ONNX export script.

The model was converted to ONNX format and quantized to INT8.

### Distributed model files

- tiny-encoder.int8.onnx
- tiny-decoder.int8.onnx
- tiny-tokens.txt

### Model provenance

Conversion dependencies, source information, upstream
revision and generated file checksums are recorded in:

- provenance/whisper/tiny/source.json
- provenance/whisper/tiny/manifest.json
- provenance/whisper/tiny/requirements.txt
- provenance/whisper/tiny/sherpa-revision.txt

### Included licence documents

- assets/whisper/tiny/LICENSE.txt
- assets/whisper/tiny/LICENSE-APACHE.txt

### Ownership and usage

These model files are intended to provide local speech
recognition within Will.

The original model and upstream conversion tooling remain
subject to their respective licences.

Will does not claim ownership of the original model or
upstream conversion tooling.

The third-party licences do not, by themselves, license
Will's independently developed application code.
