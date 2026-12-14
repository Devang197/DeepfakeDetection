# 🎭 Deepfake Video Detection System

An AI-powered deepfake video detection system that identifies whether a video is **Authentic or Manipulated** using deep learning, facial feature extraction, and temporal attention mechanisms.

## 📌 Project Overview

With the rapid advancement of Generative AI, deepfake technology has made it increasingly difficult to distinguish between real and manipulated video content.

This project aims to develop an intelligent deepfake detection system that analyzes facial features and temporal information across video frames to identify manipulated content.

The system combines **EfficientNet-based feature extraction** with a **Temporal Attention mechanism** to capture spatial and sequential inconsistencies that may indicate deepfake manipulation.

## 🎯 Objectives

- Detect manipulated and AI-generated videos.
- Extract facial regions from video frames.
- Identify visual inconsistencies using deep learning.
- Analyze temporal patterns across consecutive video frames.
- Improve detection through attention-based feature aggregation.
- Classify videos as Authentic or Deepfake.

## 🧠 Model Architecture

The proposed system consists of the following components:

### 1. Video Frame Extraction
- Extract frames from the input video.
- Sample frames at uniform intervals.
- Prepare frames for facial analysis.

### 2. Face Detection – MTCNN
- Detect human faces in video frames.
- Extract facial regions.
- Resize face crops to the required input dimensions.

### 3. Feature Extraction – EfficientNet
- Utilize EfficientNet as a pretrained feature extractor.
- Apply transfer learning to capture facial characteristics.
- Extract spatial features from individual frames.

### 4. Temporal Attention Mechanism
- Analyze extracted features across multiple frames.
- Assign attention weights to important frames.
- Capture temporal inconsistencies associated with manipulated videos.

### 5. Classification
- Aggregate spatial and temporal features.
- Pass the resulting representation through a classification layer.
- Predict whether the video is Authentic or Deepfake.

## 🏗️ System Workflow

```text
        Input Video
             |
             v
      Video Frame Extraction
             |
             v
       Face Detection
           (MTCNN)
             |
             v
      Facial Preprocessing
             |
             v
    EfficientNet Feature Extraction
             |
             v
      Temporal Attention
             |
             v
       Feature Aggregation
             |
             v
       Classification Layer
             |
             v
       Final Prediction
          /       \
         /         \
    Authentic    Deepfake
```

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Deep Learning | PyTorch |
| CNN Architecture | EfficientNet |
| Face Detection | MTCNN |
| Video Processing | OpenCV |
| Data Processing | NumPy |
| Model Training | Transfer Learning |
| Attention Mechanism | Temporal Attention |

## ✨ Key Features

- **Video Analysis:** Processes video files for deepfake detection.
- **Facial Feature Extraction:** Identifies and extracts facial regions using MTCNN.
- **Deep Learning:** Uses EfficientNet for spatial feature extraction.
- **Temporal Analysis:** Uses attention mechanisms to analyze information across frames.
- **Binary Classification:** Categorizes videos as Authentic or Deepfake.
- **AI-Based Detection:** Combines spatial and temporal information for classification.

## 📂 Dataset

The system is designed to work with deepfake detection datasets containing both authentic and manipulated videos.

Potential datasets include:

- [FaceForensics++](https://github.com/ondyari/FaceForensics)
- [Celeb-DF](https://github.com/yuezunli/celeb-deepfakeforensics)

*Update this section with the dataset actually used for training and evaluation.*

## ⚙️ Installation and Setup

### Prerequisites

- Python 3.9+
- pip
- Git
- CUDA-compatible GPU (optional)

### 1. Clone the Repository

```bash
git clone <YOUR_REPOSITORY_URL>
cd deepfake-video-detection
```

### 2. Create a Virtual Environment

```bash
python -m venv venv
```

Activate the environment:

**Windows**
```bash
venv\Scripts\activate
```

**Linux / macOS**
```bash
source venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the Project

```bash
python main.py
```

*Replace the entry-point command with the actual execution command used in your implementation.*

## 📊 Model Evaluation

The model can be evaluated using the following performance metrics:

- Accuracy
- Precision
- Recall
- F1-Score
- ROC-AUC Score
- Confusion Matrix

Actual evaluation results should be added after model testing.

## 🔬 Research and Future Enhancements

Potential improvements include:

- Integration of advanced transformer-based architectures.
- Improved temporal feature learning.
- Real-time deepfake video detection.
- Explainable AI integration for model predictions.
- Development of a web-based detection interface.
- Evaluation against diverse deepfake generation techniques.

## 🚀 Future Scope

The project can be extended into a comprehensive deepfake detection platform capable of analyzing videos in real time and providing interpretable predictions to help users identify AI-manipulated media.

## 👨‍💻 Author

**Your Name**

Computer Science and Engineering | Artificial Intelligence & Machine Learning

GitHub: [Your GitHub Profile](YOUR_GITHUB_URL)

---

⭐ If you find this project interesting, consider giving the repository a star!

**Note:** This project is intended for research and educational purposes.
