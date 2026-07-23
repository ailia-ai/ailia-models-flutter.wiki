# EXEのインストール

[リリースページ](https://github.com/ailia-ai/ailia-models-flutter/releases/tag/v260722)からzipをダウンロードし、解凍します。

# アプリの使用方法

アプリの使用方法は下記のページを参照してください。

https://github.com/ailia-ai/ailia-models-flutter/wiki/EXE

# モデル選択

モデルをクリックで選択します。QNNマークがあるものがQNNに対応したモデルです。

<img width="627" height="336" alt="demo1" src="https://github.com/user-attachments/assets/934627c4-d115-4fab-b31f-ad5bfc57e244" />

# バックエンド切り替え

モデル選択後、右上のバックエンドからQnnDNN-HTP_QTI_AISWを選択することで、NPUでONNXを実行することができます。

```
QnnDNN-HTP_QTI_AISW (FP16) : QNNのNPU実装
CPU : ailiaのリファレンス実装
```

<img width="627" height="336" alt="demo2" src="https://github.com/user-attachments/assets/9cc19861-df9f-4547-b9cb-91d9622c488c" />

# QNN対応モデルの動作速度

Surface Pro 12での計測結果です。FP16で実行しています。

|Category|Model|CPU (ms)|NPU (ms)|
|-----|-----|-----|-----|
|PoseEstimation|lw-human-pose|65ms|15ms|
|ObjectDetection|yolox-s|128ms|18ms|
|Classification|resnet50|75ms|23ms|
|Classification|vit-B/16|166ms|62ms|
|BackgroundRemoval|u2net|435ms|182ms|

(*) Imageの場合、初回推論は遅いので、2回、RUNを押してください。