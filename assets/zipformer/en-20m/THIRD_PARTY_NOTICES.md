# Third-Party Model Notices

## Whisper Tiny (Multilingual INT8)

### Original model

* Developer: OpenAI
* Copyright: Copyright (c) 2022 OpenAI
* Licence: MIT
* Source: https://github.com/openai/whisper
* Original model: Whisper Tiny (multilingual)

### ONNX conversion and quantization

* Conversion project: Sherpa-ONNX
* Source: https://github.com/k2-fsa/sherpa-onnx
* Conversion tooling licence: Apache License 2.0
* Export script: scripts/whisper/export-onnx.py

The distributed model files were generated locally by Will
using the original OpenAI Whisper Tiny model weights and
the Sherpa-ONNX export script.

The model was converted to ONNX format and quantized to INT8.

### Distributed model files

* tiny-encoder.int8.onnx
* tiny-decoder.int8.onnx
* tiny-tokens.txt

### Model provenance

Conversion dependencies, source information, upstream
revision and generated file checksums are recorded in:

* provenance/whisper/tiny/source.json
* provenance/whisper/tiny/manifest.json
* provenance/whisper/tiny/requirements.txt
* provenance/whisper/tiny/sherpa-revision.txt

### Included licence documents

* assets/whisper/tiny/LICENSE.txt
* assets/whisper/tiny/LICENSE-APACHE.txt

### Ownership and usage

These model files are intended to provide local speech
recognition within Will.

The original model and upstream conversion tooling remain
subject to their respective licences.

Will does not claim ownership of the original model or
upstream conversion tooling.

The third-party licences do not, by themselves, license
Will's independently developed application code.

\## Zipformer 20M (English, INT8)



\- Model family: Zipformer

\- Framework: Icefall / k2-fsa

\- Original model publisher: desh2608

\- ONNX model publisher: csukuangfj

\- Licence: Apache License 2.0

\- Runtime: Sherpa-ONNX



\### Original model



https://huggingface.co/desh2608/icefall-asr-librispeech-pruned-transducer-stateless7-streaming-small



\### Distributed ONNX model



https://huggingface.co/csukuangfj/sherpa-onnx-streaming-zipformer-en-20M-2023-02-17



Upstream revision:

d42f2d9f7ca24806fb667456a18a9f1b60f70d16



Will distributes the original INT8 ONNX files and tokenizer

without modification.



The licence is included in:

assets/zipformer/en-20m/LICENSE-APACHE.txt



Model provenance and integrity checksums are recorded in:

provenance/zipformer/en-20m/

