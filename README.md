This project detects Personal Protective Equipment (PPE) such as gloves, safety vests, helmets, and more using computer vision. It helps ensure workplace safety by automatically identifying whether workers are wearing the required protective gear.

The system uses YOLOv8 for object detection, providing real-time PPE detection from images, video, or a webcam.

Features

Detects multiple PPE items:

Gloves

Safety vests

Helmets

Other safety gear (expandable)

Real-time detection with webcam or video input

Trained on a custom annotated dataset using Roboflow

Project Files

Model Training: ppedetection.ipynb – contains all the steps to train YOLOv8 on your PPE dataset.

Real-time Detection: tsyp.py – a Python script that uses your laptop camera to run detection with the trained model.

Trained Model: best1.pt

Dataset

Custom images of workers with and without PPE

Annotated in Roboflow

Categories include: Gloves, Vests, Helmets, etc.

Split into training and validation sets
