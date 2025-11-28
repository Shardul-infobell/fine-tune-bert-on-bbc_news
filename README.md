
# 📌 BBC News Text Classification using BERT (Linear Probing)

This project applies **Transfer Learning** using **BERT (bert-base-uncased)** to classify BBC news articles into **5 categories**:

- Business  
- Entertainment  
- Politics  
- Sport  
- Tech  

The training was carried out by **freezing the BERT encoder** and training only a **Linear Classifier** on top of the CLS embedding — a method known as **Linear Probing**.

---

## 📂 Dataset

**Dataset Used**: `SetFit/bbc-news` from Hugging Face  
- Train samples: **1,225**
- Test samples: **1,000**
- Sequence length: `MAX_LEN = 128`

---

## ⚙️ Model Configuration

| Component | Description |
|----------|-------------|
| Base Model | BERT-base-uncased |
| Fine-Tuning Strategy | Freeze encoder + train classification head |
| Optimizer | Adam |
| Loss | CrossEntropyLoss |
| Learning Rate | **1e-3** |
| Batch Size | **16** |
| Epochs | **20** |
| Max Token Length | **128** |

---

## 📈 Training Results

| Metric | Value |
|--------|------|
| Final Train Accuracy | **99.10%** |
| Final Train Loss | **0.0513** |
| Validation Accuracy | **96.20%** |
| Test Accuracy | **96.10%** |

---

### 🧪 Classification Report

```

```
           precision    recall  f1-score   support
```

business         0.93       0.95      0.94       189
entertainment    0.96       0.93      0.95       224
politics         0.99       0.99      0.99       236
sport            0.96       0.97      0.96       176
tech             0.97       0.96      0.96       175

Accuracy                             0.96      1000
Macro Avg       0.96       0.96      0.96      1000
Weighted Avg    0.96       0.96      0.96      1000

```

---

## 🎯 Inference Examples

| Input Headline | Predicted Topic |
|----------------|----------------|
| New smartphone model released with amazing features. | Business |
| Local football team wins the championship. | Business |
| Government introduces new tax reforms. | Entertainment |
| BJP wins the Bihar elections... | Entertainment |

✔️ Model not correctly predicts domain-specific news on custom inputs.

---

## 📌 Insights & Analysis

- Increasing `MAX_LEN` from **64 ➝ 128** improved classification accuracy.
- Model achieved **high performance with just linear probing**, showing strong feature extraction by BERT.
- Slight Overfitting Trend:
  - Train accuracy reached **~99%**
  - Validation accuracy plateaued at **~96%**
  - Still acceptable — **Validation Loss didn’t spike**, indicating controlled generalization.
- Could improve further with:
  - Partial fine-tuning (unfreeze last 4 encoder layers)
  - Learning rate scheduling
  - Larger batch size & more epochs with early stopping
  - Data augmentation (paraphrasing)

---

## 🚀 Future Improvements

| Technique | Expected Benefit |
|----------|------------------|
| Unfreeze last 2–4 BERT layers | Better representation & context |
| Use `bert-base-cased` | Improve NER-like name handling |
| Use k-fold cross validation | More robust accuracy estimation |
| Deploy as Gradio / Streamlit app | Real-time prediction |



---