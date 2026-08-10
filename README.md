# RAG-Document-AI-Assistant
# 📄 Multi-Format Corporate AI Document Assistant

An enterprise-grade, end-to-end **Retrieval-Augmented Generation (RAG)** application built to process, index, and query multi-format corporate documents using **LangChain**, **ChromaDB**, and open-source **Large Language Models (LLMs)** via Hugging Face.

---

## 🌟 Key Features

* **Multi-Format Ingestion:** Seamlessly load and extract content from **PDF**, Word (**DOCX**), Text (**TXT**), **CSV**, and Excel (**XLSX**) spreadsheets.
* **Semantic Vector Search:** High-dimensional vector search powered by `sentence-transformers/all-MiniLM-L6-v2` and **ChromaDB** for fast, precise retrieval.
* **Open-Source LLM Integration:** Contextual Q&A using **Mistral-7B-Instruct** via Hugging Face Inference API.
* **Streamlit Web UI:** Clean, intuitive chat interface featuring real-time file upload, session configuration, and responsive responses.
* **Production Tunneling:** Exposes local Streamlit instances securely using **Cloudflare Tunnels**.

---

## 🛠️ Architecture & Tech Stack

```text
  [ User Document ]  ──►  [ Multi-Format Loader ] 
                                  │
                                  ▼
[ ChromaDB / Vectors ] ◄── [ Chunking & Embeddings ]
          │
          ▼
[ Top-K Retrieval ]  ──►  [ Mistral-7B Prompt ]  ──►  [ Streamlit UI Response ]

Frontend / UI: Streamlit

Orchestration: LangChain Core & Community

Embeddings: HuggingFace Sentence-Transformers (all-MiniLM-L6-v2)

Vector Store: ChromaDB

Model Inference: Hugging Face Hub API (Mistral-7B-Instruct-v0.2)

📂 Project Structure
Plaintext
├── app.py              # Main Streamlit application entry point
├── requirements.txt    # Application dependencies
└── README.md           # Project documentation

⚙️ Installation & Setup
Prerequisites
Python 3.9+

A free Hugging Face User Access Token (Read permissions)

1. Clone the Repository
Bash
git clone [https://github.com/shoaibunbnk-ops/RAG-Document-AI-Assistant.git](https://github.com/shoaibunbnk-ops/RAG-Document-AI-Assistant.git)
cd RAG-Document-AI-Assistant
2. Create and Activate Virtual Environment
Bash
# On Linux/macOS
python3 -m venv venv
source venv/bin/activate

# On Windows
python -m venv venv
venv\Scripts\activate
3. Install Dependencies
Bash
pip install -r requirements.txt
4. Launch Application
Bash
streamlit run app.py
💻 Usage Instructions
Open your browser and navigate to http://localhost:8501.

Enter your Hugging Face API Token in the left sidebar.

Upload any supported document (PDF, DOCX, TXT, CSV, or XLSX).

Enter your question in the text prompt to retrieve contextual answers grounded directly in your uploaded file.

🛡️ License
Distributed under the MIT License. See LICENSE for more information.
