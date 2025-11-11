# 🧾 Logger Module

The `Logger` class is responsible for managing and visualizing training logs during model training.  
It saves metrics for each epoch, writes training progress to log files, and generates performance plots.

---

## 📦 Module Overview

**File:** `logger.py`  
**Dependencies:**  
- `datetime` — for timestamping logs  
- `os`, `sys` — for file path and system operations  
- `matplotlib.pyplot` — for plotting results  
- `config` — to access configured log directories (`config.logs_path`)

---

## 🧠 Purpose

The `Logger` module simplifies experiment tracking in the CNN Classifier project by:

- Automatically saving training and validation metrics
- Recording all console logs to a timestamped `.log` file
- Generating plots for loss, accuracy, and ROC-AUC over epochs
- Supporting easy serialization and restoration of logs between runs

---

## ⚙️ Class: `Logger`

### **Initialization**

```python
Logger()
```

#### Description

Creates a new `Logger` instance with an empty log dictionary and prepares a `.log` file for writing.

#### Example

```python
from logger import Logger

logger = Logger()
```

#### Internal attributes

| Attribute       | Type   | Description                                           |
| --------------- | ------ | ----------------------------------------------------- |
| `logs`          | `dict` | Stores all logged metrics for training and validation |
| `log_file_name` | `str`  | File path to the log file with timestamp              |
| `current_log`   | `str`  | Holds the most recent printed line (optional)         |

---

### **`__call__(self, line: str, time: bool = False) -> str`**

#### Description

Writes a single line of text to the log file and optionally appends a timestamp.

#### Parameters

| Name   | Type   | Description                             |
| ------ | ------ | --------------------------------------- |
| `line` | `str`  | The message to log                      |
| `time` | `bool` | If `True`, appends the current datetime |

#### Example

```python
logger("Training started", time=True)
```

---

### **`save_params(self, epoch: int, epoch_time: float, train_loss: float, val_loss: float, val_auc: float, val_accuracy: float) -> None`**

#### Description

Appends new training metrics for the current epoch to the `logs` dictionary.

#### Example

```python
logger.save_params(
    epoch=1,
    epoch_time=52.3,
    train_loss=0.15,
    val_loss=0.22,
    val_auc=0.91,
    val_accuracy=0.87
)
```

#### Stored keys

| Key            | Description                           |
| -------------- | ------------------------------------- |
| `epoch`        | Epoch number                          |
| `epoch_time`   | Time taken for one epoch (in seconds) |
| `train_loss`   | Training loss                         |
| `val_loss`     | Validation loss                       |
| `val_auc`      | Validation ROC-AUC                    |
| `val_accuracy` | Validation accuracy                   |

---

### **`set_logs(self, logs: dict[str]) -> dict`**

#### Description

Replaces the internal `logs` dictionary with an externally provided one (useful for restoring saved logs).

#### Example

```python
loaded_logs = {"epoch": [1, 2], "val_accuracy": [0.85, 0.88]}
logger.set_logs(loaded_logs)
```

---

### **`get_logs(self) -> dict`**

#### Description

Returns the current logs dictionary.

#### Example

```python
print(logger.get_logs())
```

---

### **`plot(self) -> str`**

#### Description

Generates `.png` plots for each metric in the logs and saves them under the directory
`<config.logs_path>/plots`.

Each plot includes:

* Metric name on Y-axis
* Epoch number on X-axis
* Automatic scaling and labeling

#### Example

```python
save_path = logger.plot()
print(f"Plots saved in: {save_path}")
```

#### Output

Each file is saved as:

```
/logs/plots/
├── train_loss.png
├── val_loss.png
├── val_auc.png
└── val_accuracy.png
```

---

## 📊 Example Workflow

```python
from logger import Logger

logger = Logger()
logger("Starting training...", time=True)

for epoch in range(10):
    # simulate training
    logger.save_params(
        epoch=epoch,
        epoch_time=30.5,
        train_loss=0.1 * epoch,
        val_loss=0.2 * epoch,
        val_auc=0.85 + 0.01 * epoch,
        val_accuracy=0.8 + 0.02 * epoch
    )

logger.plot()
```

---

## 🧾 Output Example

**Log file:**

```
training_2025-11-11 22:10:35.log
--------------------------------
Starting training...
2025-11-11 22:10:35
Epoch 1 completed
...
```

**Generated plots:**
Located in `/logs/plots/`

---

## 🧱 Summary

| Method          | Purpose                            |
| --------------- | ---------------------------------- |
| `__call__()`    | Write a log line to file           |
| `save_params()` | Save epoch metrics                 |
| `set_logs()`    | Load or replace log dictionary     |
| `get_logs()`    | Retrieve stored logs               |
| `plot()`        | Generate plots of training metrics |

---

> ✨ **Tip:**
> Integrate `Logger` directly into your training loop to keep track of progress and visualize results automatically after training.

> 🧬 *The CNN Classifier project demonstrates a full deep learning workflow — from preprocessing to model training and evaluation — built with PyTorch and timm for efficient multiclass image recognition.*
