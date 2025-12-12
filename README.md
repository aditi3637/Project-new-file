# LungAI — Lung Cancer Detection Model

A **deep learning model** that detects lung cancer from CT scan images and classifies between cancerous and non-cancerous cases, as well as multiple cancer types.


## 🚀 Project Overview

LungAI is built using **PyTorch** and trained to perform **multi-class lung cancer detection** from medical imaging data. It can:

* Distinguish **cancerous vs. non-cancerous** lung CT scans.
* Classify images into specific categories such as:

  * **Adenocarcinoma**
  * **Large Cell Carcinoma**
  * **Squamous Cell Carcinoma**
  * **Normal (Non-cancerous)**
  



## 📈 Model Performance

| Task                                                                     | Metric                    |
| ------------------------------------------------------------------------ | ------------------------- |
| Cancerous vs. Non-Cancerous                                              | **98% accuracy**          |
| Multi-Class Classification                                               | **~83% overall accuracy** |
| Adenocarcinoma F1-Score                                                  | **82%**                   |
| Large Cell Carcinoma F1-Score                                            | **85%**                   |
| Normal (Non-cancerous) F1-Score                                          | **98%**                   |
| Squamous Cell Carcinoma F1-Score                                         | **76%**                   |                           |

---

## 📁 Repository Structure

```
LungAI/
├── Architecture/
│   ├── architecture.py        # Defines model architecture
│   ├── preprocess.py         # Dataset preprocessing
│   ├── run.py                # Inference runner
│   └── test.py               # Evaluation and testing
├── Model/
│   ├── lung_cancer_detection_model.onnx  # Exported ONNX model
│   └── lung_cancer_detection_model.pth   # PyTorch model weights
├── assets/                    # Project assets (e.g., images)
├── requirements.txt           # Python dependencies
└── README.md                  # Project documentation
```

> Note: Folders like `Data/` and `Processed_Data/` containing datasets are **not included in the repository**. 

---

## 🧠 Dataset

The primary dataset used in this project is available on **Hugging Face**:
👉 [https://huggingface.co/datasets/dorsar/lung-cancer](https://huggingface.co/datasets/dorsar/lung-cancer) ([GitHub][1])

Place the raw and processed image files under the `Processed_Data/` directory in the expected format for training and evaluation scripts.

---

## 🛠 Setup & Installation

### 1. Clone the Repository

```bash
git clone https://github.com/DorsaRoh/LungAI.git
cd LungAI
```

### 2. Create & Activate Environment

*(Recommended)* Use a virtual environment:

```bash
python3 -m venv venv
source venv/bin/activate      # macOS/Linux
venv\Scripts\activate         # Windows
```

### 3. Install Python Dependencies

```bash
pip install -r requirements.txt
```

---

## 📊 Usage

### 🧪 Train the Model (Optional)

If you want to train from scratch:

```bash
python Architecture/architecture.py
```

This trains the model and saves weights in the `Model/` directory as:

* `lung_cancer_detection_model.pth` (PyTorch)
* `lung_cancer_detection_model.onnx` (ONNX)

---

### ▶️ Run/Infer on Images

```bash
python Architecture/run.py
```

Make sure your **Processed_Data/** folder has the correct structure before running inference.

---

## 🧰 Contributions

We welcome contributions! Here’s how to contribute:

1. ⭐ **Star** the repo
2. 🔀 **Fork** the repository
3. Create your feature branch:

   ```bash
   git checkout -b feature/my-new-feature
   ```
4. Make changes & commit
5. Open a **Pull Request**

Please follow best practices and include tests where applicable. ([GitHub][1])

---

## 📫 Contact & Support

Questions, ideas, or feedback? You can reach out via:

* GitHub Issues
* Pull Requests

Stay tuned for updates and improvements!

---

## 📄 License

This project is licensed under the **MIT License** *(add if applicable — adjust based on real repo license)*.

---




