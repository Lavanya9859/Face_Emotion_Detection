# Face Emotion Detection

A small TensorFlow/Keras project that trains a convolutional neural network on the image folders in `happy/` and uses a webcam to predict one of five facial-expression labels: angry, happy, neutral, sad, or surprise.

## Repository contents

- `happy/` — training images, organized into one subfolder per label.
- `face_train.py` — trains the model and saves its architecture and weights.
- `cam.py` — opens the default webcam and displays predictions.

## Requirements

- Python
- A webcam for live detection

Install the Python dependencies:

```bash
python -m pip install tensorflow opencv-python numpy
```

## Train the model

Run this from the repository root:

```bash
python face_train.py
```

Training uses 20 epochs by default. To choose a different number in PowerShell:

```powershell
$env:EPOCHS = "10"
python face_train.py
```

The script saves `modelGG.json` and `model1GG.weights.h5` in the current working directory. The webcam script expects both files beside `cam.py`, so run training from the repository root.

## Run webcam detection

After training:

```bash
python cam.py
```

The program uses the default camera and opens a preview window. Press **q** to quit. Camera access and a graphical display are required.

## Notes

This is a learning/demo project. Predictions can be inaccurate and should not be treated as a reliable measure of a person's emotional state.
