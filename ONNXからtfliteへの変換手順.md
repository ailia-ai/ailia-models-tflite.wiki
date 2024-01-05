# 概要

ailia-modelsのONNXからtflite (float)への変換と、tflite (int8)への量子化を行います。

# 使用するツールキット

- onnxからpbおよびtflite (float)への変換：onnx2tf (https://github.com/PINTO0309/onnx2tf)
- pbからtflite (int8)への変換 : TFLiteConverter（Google公式ツール）

# 作業手順

作業手順は下記を参照してください。

https://github.com/axinc-ai/ailia-models-tflite/issues/30