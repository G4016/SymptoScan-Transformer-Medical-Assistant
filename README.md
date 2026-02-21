# SymptoScan-Transformer-Medical-Assistant
Dual-model transformer-based medical assistant integrating fine-tuned FLAN-T5 and Qwen for symptom diagnosis and clinical Q&amp;A.


# 🩺 SymptoScan: Dual-Model Transformer-Based Medical Assistant

## 📌 Published Research

This repository contains the implementation of the published research paper:

**"Healing Through Language: Transformer-Based Gen AI Pipeline with T5 for Clinical Knowledge Extraction from EHRs"**

Authors:
Ganesh Naik et al.

---

## 🚀 Project Overview

SymptoScan is a hybrid AI-powered medical assistant that integrates:

1️⃣ Fine-tuned FLAN-T5-small for structured symptom-to-condition prediction  
2️⃣ Qwen2.5-1.5B-Instruct for open-ended medical Q&A  

The system predicts:
- Medical condition
- Recommended drug
- Alternative medication
- Possible side effects

and also supports conversational health queries.

---

## ⚠ Note on File Names

The filenames in this repository were retained from development stages for compatibility with existing notebook paths.

File Mapping:

| File Name | Actual Purpose |
|-----------|---------------|
| `HPC_implementation.ipynb` | Main SymptoScan implementation notebook |
| `last_dataset_hpc.csv` | Structured medical dataset used for training |
| `last_dataset_hpc.xlsx` | Excel version of dataset |
| `Complete_demo.mp4` | Full working system demonstration |
| `Intermediate Results.mp4` | Model outputs and training results |

Despite legacy naming, all files correspond to the SymptoScan medical assistant project described in the published paper.

---

## 🧠 Architecture

### 🔹 Structured Prediction Module
- Model: FLAN-T5-small (fine-tuned)
- Input: Body part + Symptoms
- Output:
  - Predicted condition
  - Recommended drug
  - Alternative drug
  - Side effects

### 🔹 Conversational Module
- Model: Qwen2.5-1.5B-Instruct (4-bit quantized)
- Handles free-form medical queries
- Multi-turn dialogue capability

---

## 📊 Dataset Information

- 464 medical records
- 11 structured attributes
- ~50 medical conditions
- Includes drug recommendations and side effects

---

## 🛠 Tech Stack

- Python
- Hugging Face Transformers
- FLAN-T5-small
- Qwen2.5-1.5B-Instruct
- Pandas
- Gradio
- Google Colab (GPU)

---

## ▶ How to Run

1. Install dependencies:

pip install transformers datasets pandas gradio torch accelerate

2. Open:

HPC_implementation.ipynb


3. Enable GPU and run all cells.

---

## 🎥 Demo

- `Complete_demo.mp4` – Full demonstration
- `Intermediate Results.mp4` – Model outputs

---

## ⚠ Disclaimer

This system is for research and educational purposes only.
It does NOT replace professional medical consultation.

---

## 📜 License

MIT License

