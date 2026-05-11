# 🧠 Lab 05: RNNs vs. Transformers vs. Vision Transformers

[![PyTorch](https://img.shields.io/badge/Framework-PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)](https://pytorch.org/)
[![Hugging Face](https://img.shields.io/badge/%F0%9F%A4%97-Transformers-yellow?style=flat-square)](https://huggingface.co/)
[![NLP](https://img.shields.io/badge/Task-NLP-blue?style=flat-square)](https://github.com/)
[![CV](https://img.shields.io/badge/Task-Computer--Vision-green?style=flat-square)](https://github.com/)

## 📌 Overview
This lab provides a comprehensive hands-on comparison of sequence-based and attention-based deep learning architectures. By testing models on both text and image tasks, this project analyzes the performance, training efficiency, and architectural trade-offs between **Vanilla RNNs, LSTMs, GRUs, Transformers (DistilBERT),** and **Vision Transformers (ViT).**

The core focus is understanding the shift from **recurrence** to **attention** and how the Transformer architecture has successfully generalized from language processing into high-accuracy computer vision.

---

## 🎯 Objectives
*   **Compare** Vanilla RNN, LSTM, and GRU models for text classification.
*   **Fine-tune** a pre-trained Transformer (DistilBERT) for state-of-the-art NLP.
*   **Implement** a Vision Transformer (ViT) for image classification.
*   **Interpret** model behavior by visualizing attention maps.
*   **Analyze** the vanishing gradient problem and how gating/attention solve it.

---

## 📊 Datasets
1.  **AG News (Text):** 4-class news topic classification (World, Sports, Business, Sci/Tech).
2.  **CIFAR-10 (Images):** 10-class image classification (Airplane, Automobile, Bird, etc.).

---

## 🏗️ Models Implemented

### Text Classification
*   **Vanilla RNN:** Built from scratch to observe the limitations of simple recurrence.
*   **LSTM (Bidirectional):** Implemented to solve long-term dependency issues using gating mechanisms.
*   **GRU (Bidirectional):** A more efficient gated architecture compared to LSTM.
*   **DistilBERT:** A lightweight Transformer model leveraging self-attention and large-scale pre-training.

### Image Classification
*   **Vision Transformer (ViT):** Fine-tuned to treat image patches as "tokens," similar to words in a sentence.

---

## 📈 Performance Benchmarks

### Text Models (AG News)
| Model | Test Accuracy | Key Characteristic |
| :--- | :---: | :--- |
| Vanilla RNN | ~66% | Suffers from vanishing gradients. |
| LSTM (Bidirectional) | ~79% | Improved memory via input/output gates. |
| GRU (Bidirectional) | ~82% | Higher efficiency with fewer parameters. |
| **DistilBERT** | **~90%** | **SOTA performance via self-attention.** |

### Image Models (CIFAR-10)
| Model | Test Accuracy | Key Characteristic |
| :--- | :---: | :--- |
| **Vision Transformer (ViT)** | **~97%** | **Captures global relationships better than CNNs.** |

---

## 🔍 Interpretability: Attention Maps
A key feature of this lab is the visualization of **Attention Maps** for the Vision Transformer. Unlike CNNs, which focus on local textures, ViT attention maps demonstrate:
*   The model's ability to focus on meaningful object regions immediately.
*   How "global context" is established across image patches in the early layers.

---

## 💡 Key Takeaways
1.  **Vanishing Gradients:** Recurrence-based models struggle with long sequences, limiting Vanilla RNNs.
2.  **Gating Matters:** LSTM and GRU effectively address memory limitations but remain computationally sequential.
3.  **Attention is King:** Transformers outperform RNNs by processing tokens in parallel and focusing on relevant data via self-attention.
4.  **Generality:** Vision Transformers prove that the Transformer architecture is not just for language; it is a powerful "general-purpose" learner for vision.

---

## 🛠️ Technologies Used
*   **Python**
*   **PyTorch**
*   **Hugging Face** (Transformers, Datasets, Accelerate)
*   **NumPy / Matplotlib**
*   **Google Colab (GPU)**

---

## 🚀 How to Run
1.  Open the `.ipynb` notebook in **Google Colab**.
2.  Ensure GPU acceleration is enabled.
3.  Install dependencies:
    ```bash
    pip install transformers datasets accelerate
    ```
4.  Run all cells sequentially to view the comparative analysis and attention visualizations.

---

## 👥 Course Information
*   **Course:** ITAI 2376 – Deep Learning
*   **Term:** Spring 2026
*   **Institution:** Houston Community College

**Author:** Andres Daza Catano  
