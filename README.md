# 🧠 RAG-PROJECT: Retrieval-Augmented Generation for Question Answering

This repository presents a comprehensive implementation of a Retrieval-Augmented Generation (RAG) based question-answering system. It utilizes large language models and semantic retrieval techniques to answer questions from a document corpus focused on **immigration laws and policies in Germany and the EU**.

---

## 📂 Repository Contents

### [`RAG.ipynb`](https://github.com/MuhammadGhulamAbbas/RAG-PROJECT-/blob/main/RAG%20.ipynb)
- Implements the core RAG pipeline:  
  ▪️ Document loading  
  ▪️ Text chunking  
  ▪️ Semantic indexing with FAISS  
  ▪️ Answer generation using `google/flan-t5-large`

### [`Rag_Evaluation.ipynb`](https://github.com/MuhammadGhulamAbbas/RAG-PROJECT-/blob/main/Rag_Evaluation.ipynb)
- Evaluates model answers (from `flan-t5-large` and `facebook/bart-large`) using:
  - BLEU  
  - ROUGE  
  - BERTScore  
  - Perplexity  
  - Diversity  
  - Racial Bias

---

## 📝 Abstract

This project integrates **semantic search** with **large language models** to build an intelligent, context-aware question-answering system. It retrieves the most relevant document chunks from a corpus and uses generative models to produce accurate answers to complex natural language queries. This approach is particularly well-suited for **legal, medical**, and other **knowledge-intensive domains** requiring reliable, grounded answers.

---

## 📚 Corpus

The document base includes:

- 📘 *“Laws for Legal Immigration in the 27 EU Member States”* – 640 pages  
- 📘 *“Immigration Policy”* – 8 pages  

These documents are:
- Preprocessed  
- Split into manageable chunks  
- Embedded using transformer models  
- Indexed using **FAISS** for efficient retrieval

---

## 🤖 Models & Embeddings

### ❌ Models Tested but Not Used:
- `BAAI/bge-small-en-v1.5`  
- `Alibaba-NLP/gte-Qwen2-7B-instruct`  
- `sentence-transformers/all-MiniLM-L12-v2`  
- `hkunlp/instructor-xl`  
- `mistralai/Mistral-7B` (v0.1, v0.3)  
- `EleutherAI/gpt-neo-1.3B`  

> These models were either resource-intensive or produced incoherent responses.

### ✅ Final Models:
- **Embeddings:** `sentence-transformers/all-mpnet-base-v2`  
- **Answer Generation:**
  - `google/flan-t5-large` – *Best Performing*  
  - `facebook/bart-large` – *Benchmark Model*

---

## 🔍 Retrieval Method

The system uses **semantic search** rather than keyword-based search. This enhances contextual understanding, capturing:
- Meaning
- Synonyms
- Paraphrased content

This is essential for high-quality retrieval in QA systems.

---

## 📊 Evaluation & Interpretation

### 🔝 Best Performing Model:
- `google/flan-t5-large`

### ❌ Weakest Performance:
- **Question 4** – Lowest BLEU & ROUGE

### ✅ Best Results:
- **Question 2** – High BLEU, ROUGE, BERTScore & low perplexity

### 🔄 Diversity:
- Very high: **0.89 – 0.99**

### 🧠 Racial Bias:
- Moderate: **0.46 – 0.49**

### 📉 Perplexity:
- Lowest for Questions 2 & 5 → indicates more coherent, fluent answers

---

## ✅ Conclusion

- **FLAN-T5** significantly outperforms **BART-Large** across all metrics.
- The RAG pipeline, combined with semantic retrieval and controlled generation, delivers highly effective results for **domain-specific QA tasks**.
- This architecture is **scalable** and adaptable to domains like **law**, **medicine**, and **finance**.
