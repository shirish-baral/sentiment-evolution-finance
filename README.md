# Sentiment Evolution in Financial News  
**From Lexicon-Based Models to Large Language Models**

## 📌 Overview
This repository implements an explainable, generation-wise comparison of sentiment modeling approaches for **stock market news analysis**, tracing the evolution from traditional lexicon-based methods to domain-specific transformers and modern large language models (LLMs).

Rather than focusing solely on predictive accuracy, this project investigates **how sentiment model advancement changes model behavior, explainability, confidence, and failure awareness** in downstream stock market prediction tasks.

---

## 🚀 Research Motivation
Most financial sentiment studies ask:
> *Which sentiment model achieves the highest accuracy?*

This project instead asks:
> **How does the advancement of sentiment modeling—from VADER to FinBERT to LLMs—alter predictive behavior, explainability, and reliability in stock market forecasting?**

This framing emphasizes **understanding over optimization**, aligning with modern expectations in applied AI research.

---

## 🧠 Sentiment Model Generations
We study three generations of sentiment modeling:

### 🟡 Generation 1 — Lexicon-Based
- **Model:** VADER  
- Rule-based, fast, and interpretable  
- No financial domain adaptation  
- No contextual reasoning  

### 🔵 Generation 2 — Domain-Specific Transformers
- **Model:** FinBERT  
- Trained on financial corpora  
- Context-aware classification  
- Limited explainability  

### 🔴 Generation 3 — Large Language Models
- **Model:** LLM-based sentiment extraction  
- Context + reasoning capabilities  
- Provides sentiment, confidence, and explanations  
- Explicit uncertainty awareness  

---

## 🔬 What We Compare (Beyond Accuracy)

| Dimension | VADER | FinBERT | LLM |
|--------|-------|---------|-----|
| Predictive Accuracy | Low | Medium | Variable |
| Context Understanding | ❌ | Partial | ✅ |
| Explainability (SHAP) | Weak | Medium | Strong |
| Confidence Awareness | ❌ | ❌ | ✅ |
| Failure Transparency | ❌ | ❌ | ✅ |

> **Key Insight:**  
> Sentiment advancement often changes **model reasoning and feature attribution more than raw accuracy**.

---

## 🧪 Experiments Conducted

### 1️⃣ Accuracy & Stability Analysis
- Same dataset  
- Same prediction pipeline  
- Only sentiment source changes  

**Goal:** Measure whether sentiment advancement consistently improves predictive performance.

---

### 2️⃣ SHAP Attribution Shift (Core Contribution)
- Compare feature importance across sentiment generations  
- Analyze how sentiment evolution reshapes model decision logic  

**Key Question:**  
> Does advanced sentiment alter *how* the model reasons, even when accuracy remains similar?

---

### 3️⃣ Confidence-Aware Evaluation (LLM Advantage)
- Evaluate predictions under **high-confidence sentiment only**  
- Measure selective reliability of LLM-based sentiment  

---

### 4️⃣ Failure Mode Analysis
- Identify scenarios where all sentiment models fail  
- Analyze whether LLMs acknowledge uncertainty  

**Important Finding:**  
> Advanced sentiment models do not eliminate uncertainty — they expose it.

---

## 🏗️ Repository Structure
