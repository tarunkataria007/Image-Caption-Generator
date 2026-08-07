# 🚀 Image Caption Generator

A deep learning-based **Image Caption Generator** that automatically generates natural language descriptions for images using **Transfer Learning (VGG16)** and an **LSTM-based decoder**. The project uses the **Flickr8k dataset** and demonstrates the complete pipeline from image preprocessing to caption generation.

**Python • TensorFlow • Keras • VGG16 • LSTM • Computer Vision • NLP**

---

## ⭐ Features

- ✅ Image Caption Generation
- ✅ Transfer Learning with VGG16
- ✅ CNN + LSTM Architecture
- ✅ Caption Cleaning & Preprocessing
- ✅ Tokenization & Sequence Padding
- ✅ Feature Extraction
- ✅ Training Loss & Accuracy Visualization
- ✅ Caption Prediction on Unseen Images
- ✅ Flickr8k Dataset Support

---

## 🏗️ Architecture

```text
               Flickr8k Dataset
                      │
                      ▼
          Image & Caption Loading
                      │
                      ▼
          Caption Preprocessing
      (Cleaning • Tokenization)
                      │
                      ▼
      VGG16 Feature Extraction
                      │
                      ▼
          CNN + LSTM Network
                      │
                      ▼
         Image Caption Generation
```

---


## 📸 Project Screenshots

### 🖼 Sample Images with Captions

<p align="center">
<img src="images/sample-images.png.png" width="900">
</p>

---

### 📊 Caption Length Distribution

<p align="center">
<img src="images/caption-length.png.png" width="700">
</p>

---

### 📚 Vocabulary Analysis

<p align="center">
<img src="images/top-words.png.png" width="700">
</p>

---

### 🏗️ Model Architecture

<p align="center">
<img src="images/model-architecture.png.png" width="650">
</p>

---

### 📉 Training Performance

| Training Loss | Training Accuracy |
|---------------|-------------------|
| <img src="images/training-loss.png.png" width="430"> | <img src="images/training-accuracy.png.png" width="430"> |

---

### 🚀 Training Progress

<p align="center">
<img src="images/training-progress.png.png" width="650">
</p>

---

### 🖼 Generated Caption Results

<p align="center">
<img src="images/prediction-demo.png.png" width="900">
</p>
---

## 🛠️ Tech Stack

| Category | Technologies |
|----------|--------------|
| Language | Python |
| Deep Learning | TensorFlow, Keras |
| CNN | VGG16 |
| Sequence Model | LSTM |
| Data Processing | NumPy, Pandas |
| Visualization | Matplotlib |
| Image Processing | Pillow |
| Dataset | Flickr8k |

---

## ⚡ Quick Start

```bash
# Clone repository
git clone https://github.com/tarunkumar1767/Image-Caption-Generator.git

# Navigate to project
cd Image-Caption-Generator

# Create virtual environment
python -m venv venv

# Activate environment

# Windows
venv\Scripts\activate

# Linux/macOS
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt

# Launch Jupyter Notebook
jupyter notebook
```

---

## 📂 Dataset

This project uses the **Flickr8k Dataset**.

> The dataset is not included in this repository due to its size.

Download it from:

https://www.kaggle.com/datasets/adityajn105/flickr8k

Organize it as:

```text
dataset/
├── Images/
└── captions.txt
```

---

## 📁 Project Structure

```text
Image-Caption-Generator/
│
├── dataset/
│   └── README.md
│
├── images/
│   ├── sample-images.png.png
│   ├── caption-length.png.png
│   ├── top-words.png.png
│   ├── model-architecture.png.png
│   ├── training-loss.png.png
│   ├── training-accuracy.png.png
│   └── prediction-demo.png.png
│
├── Image Caption Generator.ipynb
├── README.md
├── requirements.txt
├── LICENSE
└── .gitignore
```

---

## 📈 Results

- Image features extracted using **VGG16**
- Caption generation using **CNN + LSTM**
- Training loss decreases consistently across epochs
- Training accuracy improves steadily during training
- Generates captions for unseen test images

---

## 🔮 Future Improvements

- Beam Search Decoding
- Attention Mechanism
- Transformer-based Image Captioning
- BLEU, METEOR, and CIDEr evaluation
- Streamlit or Flask deployment
- Support for custom image uploads

---

## 👨‍💻 Author

**Tarun Kataria**

If you found this project helpful, consider giving it a ⭐ on GitHub!
