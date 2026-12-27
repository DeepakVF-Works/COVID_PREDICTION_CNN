# COVID-19 Image Classification with a CNN

A desktop app that uses a small convolutional neural network to label a chest image as **Covid** or **Normal**.

> For learning only. This is not a medical device and must not be used for diagnosis.

## How it works

- Images are resized to 128 × 128
- Five convolution blocks are followed by a dense layer and a two-class softmax output
- A PyQt5 window lets you choose an image, classify it or retrain the model

## Files

| File | Purpose |
|---|---|
| `main.py` | Desktop app, prediction and training code |
| `model.json`, `model.h5` | Saved network and weights |
| `TrainingDataset.zip` | 52 training images: 26 per class |
| `test.ui` | Qt Designer layout |

## Run it

Requires Python with PyQt5, NumPy, and a Keras/TensorFlow version that supports the older `keras.preprocessing` and `fit_generator` APIs.

```bash
python main.py
```

To retrain, first change the dataset paths in `trainingFunction` to folders on your computer.

## Limitations

The dataset is very small and no test accuracy is reported, so predictions should not be relied on.
