# 🧠 Sign Language Detection using DETR Transformers

A deep learning project focused on building a **sign language detection system** using **DETR (DEtection TRansformer)** architecture. This project explores the full pipeline from **data collection → labeling → training → real-time inference**.

---

## 🚀 Overview

This project is a hands-on implementation of **transformer-based object detection (DETR)** for recognizing sign language gestures.

Unlike traditional object detection models, DETR leverages **transformers** to directly predict object bounding boxes and classes, making the pipeline simpler and more powerful.

---

## 🧩 Features

* 📸 Custom dataset collection pipeline
* 🏷️ Annotation using Label Studio
* 🧠 Training DETR model from scratch
* 🎥 Real-time sign detection using webcam
* ⚡ End-to-end pipeline (data → model → inference)

---

## ⚙️ Setup

### 1️⃣ Install UV (fast Python package manager)

```bash
pip install uv
```

---

### 2️⃣ Clone Repository

```bash
git clone https://github.com/Gone2023/SignDETR.git
cd SignDETR
```

---

### 3️⃣ Install Dependencies

```bash
uv sync
```

---

## 📸 Data Collection

* Update classes in:

```bash
src/utils/collect_images.py
```

* Run image collection script:

```bash
uv run src/utils/collect_images.py
```

---

## 🏷️ Data Labeling

### Install Label Studio (if not installed)

```bash
uv pip list | grep label-studio
```

### Start Label Studio

```bash
uv run label-studio
```

### Labeling Tips

* `CTRL + Enter` → Submit annotation
* Use number keys for faster labeling

---

## 🦾 Training

### Create checkpoints directory

```bash
mkdir checkpoints
```

### Run training pipeline

```bash
uv run src/train.py
```

---

## 🚀 Inference

### 1️⃣ Test on Dataset

Update checkpoint path in `test.py`, then:

```bash
uv run src/test.py
```

---

### 2️⃣ Real-Time Detection

Update checkpoint path in `realtime.py`, then:

```bash
uv run src/realtime.py
```

📌 Note:
You may need to adjust camera index in:

```python
cv2.VideoCapture()
```

---

## 🧠 Key Learnings

* Understanding DETR architecture and transformer-based detection
* Building full ML pipelines from scratch
* Handling dataset collection and annotation
* Real-time computer vision deployment

---

## 📂 Project Structure

```bash
SignDETR/
│
├── src/
│   ├── train.py
│   ├── test.py
│   ├── realtime.py
│   └── utils/
│
├── checkpoints/
├── README.md
```

---

## 🔧 My Contributions

* Modified and customized SignDETR pipeline
* Built end-to-end training + inference workflow
* Improved usability and project structure
* Removed dependency on large pretrained files

---

## 💡 Why This Project

This project demonstrates practical implementation of **transformer-based object detection** for a real-world use case (sign language recognition), showcasing skills in:

* Computer Vision
* Deep Learning
* PyTorch
* Real-time ML systems

---

## 📚 Resources

* DETR walkthrough (highly recommended for understanding architecture)
* Research papers on transformer-based detection

---

## 👨‍💻 Author

**Govind Singh**

---

## 📅 Version

1.x

---

## 📜 License

This project is licensed under the **MIT License**

---

⭐ If you found this project useful, consider giving it a star!
