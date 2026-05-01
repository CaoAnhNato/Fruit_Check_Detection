# Fruit Check Detection

## Overview
This project builds an object detection system to identify 6 types of fruits and their conditions (fresh or rotten) using Deep Learning models. The supported fruits are Apple, Bell Pepper, Carrot, Cucumber, Lime, and Strawberry. In total, the system classifies 12 distinct classes (e.g., `Apple_Fresh`, `Apple_Rotten`).

To achieve high accuracy and real-time performance, two architectures are utilized:
- **YOLO26**: Used as a baseline model for fast and efficient real-time detection.
- **RF-DETR-Medium**: A fine-tuned transformer-based model used for superior bounding box precision and accuracy.

In addition, the project features a Graphical User Interface (GUI) and other capabilities like ByteTrack integration for tracking and counting fruits in a conveyor belt scenario.

## Visualizations

### Model Performance
Here is the performance of the model on the dataset:
![Model Performance](example/best_model_perform.png)

### Inference Example
Detecting fresh and rotten fruits in an image:
![Test Image](example/test_image.jpg)

### Tracking and Counting
Using ByteTrack for continuous tracking and counting:
<video controls src="example/test_image_count_fruit.webm" title="Title"></video>

## Installation
Clone the repository and install the required dependencies:

```bash
git clone https://github.com/CaoAnhNato/Fruit_Check_Detection.git
cd Fruit_Check_Detection

# Install Python dependencies
pip install -r requirements.txt
```

## Setup API Keys
Before running data loading or W&B tracking, set up your API keys using environment variables or a `.env` file. Do NOT hardcode your keys.

```bash
export ROBOFLOW_API_KEY="your_roboflow_key_here"
export WANDB_API_KEY="your_wandb_key_here"
```

## Usage

### 1. Load Data from Roboflow
Run the script to download the dataset from Roboflow using the configured API key:
```bash
python data.py
```

### 2. Train Models
You can train either the Baseline model (YOLO26) or the Fine-tuned model (RF-DETR-Medium). 

**To train YOLO26 (Baseline):**
```bash
cd train/A0
python train_yolo_wandb.py
cd ../..
```

**To train RF-DETR-Medium:**
```bash
cd train/A2
python train_rf_detr_wandb.py
cd ../..
```

### 3. Run the GUI
To interact with the model via a user-friendly interface for image, video, and camera detection, run the following command:

```bash
cd GUI
# Execute the GUI script (e.g., app.py or similar script present in your GUI folder)
```
*(Please adapt the script name in the `GUI` folder if it's named differently).*
