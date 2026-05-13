# 3D Printing Failure Detection

This repository contains the work I developed for my thesis project on **image-based failure detection in FDM 3D printing**.  
The main goal of the project was to detect early-stage **“spaghetti” failures** during printing and stop the process before more material, time, and energy are wasted.

## Project Overview

Fused Deposition Modelling (FDM) 3D printers can fail when the printed part loses adhesion to the bed or to previous layers. When this happens, the printer may continue extruding filament into the air, creating a tangled structure commonly known as a **spaghetti failure**.

In this project, I designed and tested a monitoring system that uses a camera and an object detection model to recognize this failure automatically.

The system was built around:

- A Creality Ender-3 V2 Neo 3D printer
- A Raspberry Pi 4
- A Raspberry Pi Camera Module 3
- A YOLOv8 object detection model
- A custom image dataset collected from real failed prints

## Motivation

The motivation behind this work was to reduce the waste caused by failed 3D prints.  
A spaghetti failure usually makes the printed part unusable, and if it is not detected early, the printer can continue running for hours while wasting filament and energy.

Instead of detecting the failure only after it becomes large and obvious, I focused on detecting the failure at an early stage, when corrective action is still possible.

## Dataset

At first, I explored existing online datasets, but they were not suitable for this project because most of the images showed spaghetti failures only in their final stage. When trained on those images, the model confused printer cables and other thin objects with spaghetti.

Because of this, I created my own dataset using the experimental setup.

The dataset included:

- Normal print images
- Early-stage spaghetti failure images
- Different lighting conditions
- Different filament colors
- Different print positions and camera angles

A total of **649 original images** were captured.  
After augmentation, the dataset was expanded to improve the robustness of the model.

Augmentation included:

- Image resizing
- Horizontal and vertical flipping
- Exposure adjustment
- Brightness adjustment
- Saturation adjustment
- Color channel shifting

The images were then labeled using bounding boxes in YOLO format.

## Model Training

The main model used in this project was **YOLOv8**.

YOLO was selected because it is fast, accurate, and suitable for real-time object detection.  
The model was trained to detect one class:

```text
Spaghetti

