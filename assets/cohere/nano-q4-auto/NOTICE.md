# Third-party model notice

Original model: CohereLabs/cohere-transcribe-2.0-nano
https://huggingface.co/CohereLabs/cohere-transcribe-2.0-nano
License: Apache License 2.0.

Q4 export: Robert Wittams / rjwittams/cohere-transcribe-2-nano-onnx-q4
https://huggingface.co/rjwittams/cohere-transcribe-2-nano-onnx-q4
Revision: 9cc0018099d977756fb517f2f03c118a7661b661
Conversion and reference implementation: https://github.com/rjwittams/earshot
License: Apache License 2.0.

Token list: Cohere tokenizer as formatted for Sherpa by the Sporer community export
https://huggingface.co/Sporer/sherpa-onnx-cohere-transcribe-2.0-nano-int8
Revision: 9bff1a1247b6d156ed361deecbebbc644faeba79
License: Apache License 2.0.

Changes made for Will: changed ONNX model graph interfaces to match Sherpa ONNX 2.0.4, including encoder feature-layout transpose, cross-attention cache layout, decoder fixed-cache adapter, prompt translation, fixed automatic-language prompt, and external-data locations/offsets. The quantized weights are unchanged. Timestamp and alignment output is not exposed by this adaptation.
