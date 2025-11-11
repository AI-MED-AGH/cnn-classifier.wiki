# 🚀 Getting Started

This guide will walk you through setting up and running the **CNN Classifier** a multiclass image classification project built with **PyTorch** and **timm**, based on a Convolutional Neural Network (CNN) backbone such as **EfficientNet**.

---

## 🧩 Overview

The CNN Classifier is designed for **multiclass image recognition tasks**, e.g., identifying multiple heart lung diseases from medical images.  
It includes data preprocessing, model training, and evaluation steps all configurable via a simple JSON configuration file.

---

## 🐍 1. First-Time Setup

Before running the project, make sure you have **Python 3.11** installed.

### 🧠 Create a virtual environment

```bash
python3.11 -m venv venv
source venv/bin/activate        # Linux / macOS
venv\Scripts\activate           # Windows
```

---

## ⚙️ 2. Install Dependencies

### 🔥 Install PyTorch

Follow the [official PyTorch Get Started Guide](https://pytorch.org/get-started/locally/) to install the correct version for your OS, Python, and GPU type.

> 💡 **For AMD GPU users:**
> Install PyTorch with ROCm **before** installing other packages:
>
> ```bash
> pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/rocm6.3
> ```

### 📦 Install remaining dependencies

Once PyTorch is installed, install all required Python packages:

```bash
pip install -r requirements.txt
```

---

## 🧰 3. Configuration File (`config.json`)

The configuration file defines all dataset paths, model parameters, and training hyperparameters.
It **must be created manually** in the main directory (the same folder as `config.py`).

### Example configuration:

```json
{
    "dataset_path": "/home/franio/Desktop/cnn-classifier/data",
    "labels_file_path": "/home/franio/Desktop/cnn-classifier/data/small_data_entry.csv",
    "logs_path": "/home/franio/Desktop/cnn-classifier/logs",
    "save_model_path": "/home/franio/Desktop/cnn-classifier/model",
    "model_name": "tf_efficientnet_b0.in1k",
    "final_img_width": 224,
    "num_channels": 1,
    "hyperparameters": {
        "learning_rate": 0.001,
        "batch_size": 1,
        "total_epoch": 100,
        "save_every": 1,
        "weight_decay": 0.0001,
        "max_norm": 1,
        "drop_rate": 0.3,
        "num_blocks_to_unfreeze": 2,
        "scheduler_type": "ReduceLROnPlateau",
        "scheduler_params": {
            "mode": "max",
            "factor": 0.1,
            "patience": 2
        }
    },
    "classes": [
        "Cardiomegaly",
        "Emphysema",
        "Effusion",
        "Hernia",
        "Infiltration",
        "Mass",
        "Nodule",
        "Atelectasis",
        "Pneumothorax",
        "Pleural_Thickening",
        "Pneumonia",
        "Fibrosis",
        "Edema",
        "Consolidation"
    ]
}
```

---

## 🧼 4. Data Preprocessing

Before training, all images must be preprocessed.
This step:

* Resizes images to the target resolution
* Converts them into `.pth` tensor format
* Splits the dataset into **train**, **validation**, and **test** subsets

### Run preprocessing

```bash
python preprocessing.py <data_dir>
```

> 📝 **Note:**
> The script **copies** files instead of moving them — your original dataset remains unchanged.

### Directory structure after preprocessing

```
/config.dataset_path
├── train/
├── val/
└── test/
```

Each subfolder will be automatically created in the path defined in your configuration file.

---

## 🏋️ 5. Training the Model

Once your data is prepared and configuration file is ready, you can begin training:

```bash
python train.py
```

The training process will automatically:

* Log progress to `/logs`
* Save checkpoints in `/model`
* Track metrics such as **accuracy**, **ROC-AUC**, and **loss**

---

## 📊 6. Monitoring & Evaluation

During training, the console will display key metrics:

* Current epoch number
* Training and validation loss
* Accuracy and ROC-AUC score
* Learning rate and scheduler updates

You can use these logs to monitor convergence and detect overfitting.

---

## 🧠 7. Tips & Best Practices

* Use **GPU acceleration** (CUDA or ROCm) for faster training.

* Experiment with different pretrained **timm** backbones:

  ```python
  import timm
  timm.list_models(pretrained=True)
  ```

* Fine-tune the model by adjusting:

  * `learning_rate`
  * `batch_size`
  * `drop_rate`
  * `num_blocks_to_unfreeze`

* Keep your dataset **balanced** to ensure fair class predictions.

---

## ✅ Quick Summary

| Step | Description                              |
| ---- | ---------------------------------------- |
| 1️⃣  | Create a Python 3.11 virtual environment |
| 2️⃣  | Install PyTorch and dependencies         |
| 3️⃣  | Create `config.json`                     |
| 4️⃣  | Run data preprocessing                   |
| 5️⃣  | Start model training                     |
| 6️⃣  | Monitor results and evaluate metrics     |

---

## 🔗 Related Wiki Pages



---

> 🧬 *The CNN Classifier project demonstrates a full deep learning workflow — from preprocessing to model training and evaluation — built with PyTorch and timm for efficient multiclass image recognition.*
