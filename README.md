# Virtual Sign Language Translator (HMI)

This project implements a **real-time sign language recognition system** that detects hand gestures through a webcam and translates them into text.

It acts as an interactive **Human–Machine Interface (HMI)** and uses a custom **Convolutional Neural Network (CNN)** to interpret gestures in real time.

---

## Features

### Real-Time Gesture Recognition

The model currently recognizes **14 classes**, including common expressions such as:

- Hello
- Thank You
- Perfect

as well as the **letters A–H**.

---

### Hand Tracking with MediaPipe

To improve accuracy and remove background noise, the system uses **MediaPipe** to detect and isolate the hand region before classification.

---

### Robust Model Training

The CNN was trained with **data augmentation techniques**, including:

- Random rotation
- Zooming
- Image transformations

This helps the model remain reliable under **different lighting conditions and camera angles**.

---

### Model Evaluation & Visualization

The project includes scripts that automatically generate:

- Confusion Matrix
- Accuracy graphs
- Training performance visualization

These tools help evaluate the model's performance after training.

---

## Tech Stack

**Programming Language**

- Python

**Machine Learning**

- TensorFlow
- Keras

**Computer Vision**

- OpenCV
- MediaPipe

**Visualization**

- Matplotlib
- Seaborn

---

## Project Structure

```
project/
│
├── train.py        # Trains the CNN model
├── predict.py      # Runs real-time webcam predictions
├── evaluation.py   # Evaluates model performance and generates graphs
├── one.py          # Tests prediction on a single image
└── README.md       # Project documentation
```
