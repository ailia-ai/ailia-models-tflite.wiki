# 概要

ailia-modelsのONNXからtflite (float)への変換と、tflite (int8)への量子化を行います。

# 使用するツールキット

- onnxからpbおよびtflite (float)への変換：onnx2tf (https://github.com/PINTO0309/onnx2tf)
- pbからtflite (int8)への変換 : TFLiteConverter（Google公式ツール）

# 作業手順

全体の作業手順は下記となります。

1. onnx (float)をtflite (float)に変換 (onnx -> openvino2tensorflow -> keras saved model -> tflite float)
2. onnx版のailia-modelsのサンプルをコピペしてサンプル作成（poseresnetの場合は https://github.com/axinc-ai/ailia-models/tree/master/pose_estimation/pose_resnet）
4. TFLiteConverterで量子化してtflite (int8)を作成 (keras saved model -> tflite int8)
5. サンプルのint8対応

AIモデルの推論には、適切な前処理と後処理が必要なので、ailia-modelsを参考に、前処理と後処理を書く必要があります。
サンプルの最終目的は、下記のように、モデルをリポジトリに登録することです。
https://github.com/axinc-ai/ailia-models-tflite/tree/main/object_detection/yolov3-tiny

登録するためにやらないといけないことは下記です。
・tflite (float)への変換
・tflite (int8)への変換
・推論用のPythonスクリプトの作成
・READMEの作成

onnx版のposeresnetのサンプルをコピーしてきて、推論部分を、ailiaからtensorflowに置き換えるのが、一番、楽だと思います。tensorflowの使い方は、ailia-models-tfliteの既存コードを確認するといいと思います。

poseresnetの前処理のyoloはこのリポジトリにある変換済みのモデルを使ってください。変換は骨格推定モデルだけで問題ありません。

# 関連情報

作業手順は下記を参照してください。

https://github.com/axinc-ai/ailia-models-tflite/issues/30