# Mistral-Document-QA-with-KV-Caching
A document-based question answering system using Mistral-7B-Instruct with Hugging Face integration, dynamic KV caching, and GPU-accelerated inference on Kaggle.
# Mistral Document QA with KV Caching

## 🧠 Overview
This repository demonstrates a **document-based Question Answering (QA)** system powered by the **Mistral-7B-Instruct** model from Hugging Face.  
The notebook shows how to load and interact with large language models (LLMs) in a **Kaggle GPU environment** while efficiently handling long-context queries using **key-value (KV) caching**.

The system reads text from uploaded `.docx` files, processes them as background knowledge, and allows users to ask context-based questions interactively.

---

## 🚀 Features
- Integration of **Mistral-7B-Instruct** via Hugging Face
- Secure token handling using `.env` for authentication
- **Document-based QA** using uploaded `.docx` context
- **KV caching** for optimized inference and faster multi-query responses
- Dynamic GPU memory handling for large models
- Reusable cache management utilities

---

## 📂 Project Structure
Mistral-Document-QA-with-KV-Caching/
│
├─ Mistral_Document_QA.ipynb # Main Kaggle notebook
├─ README.md # Project documentation
├─ requirements.txt # Optional dependencies
├─ .env # Hugging Face token (not to be uploaded)
└─ data/
└─ ppart.docx # Example document for QA


---

## ⚙️ Installation
1. Clone this repository:
```bash
git clone https://github.com/<your-username>/Mistral-Document-QA-with-KV-Caching.git
cd Mistral-Document-QA-with-KV-Caching
pip install torch transformers accelerate python-docx python-dotenv
HUGGINGFACE_TOKEN=your_token_here
Usage

Launch the notebook Mistral_Document_QA.ipynb in Kaggle or Jupyter.

Upload a .docx file (e.g., ppart.docx) that contains the document context.

Run the setup cells to:

Load the Mistral-7B-Instruct model

Initialize token, device, and cache utilities

Use the function ask_question() to query the document:

ask_question("What is the Labour Party?")


The system generates a context-aware answer grounded in the document.

***Technologies Used***

Python 3.x

PyTorch

Transformers (Hugging Face)

Accelerate

Python-docx

dotenv

🧠** Research Relevance**

This implementation demonstrates the use of Mistral-based LLMs for document-grounded question answering with memory-efficient inference.
It can serve as a foundation for:

Retrieval-Augmented Generation (RAG) pipelines

Multi-agent knowledge systems

Document summarization or legal/academic assistants

**👨‍💻 Author**
**Adnan Karamat**
Lecturer & Researcher — Artificial Intelligence, NLP, and Deep Learning
Capital University of Science and Technology (CUST), Islamabad
