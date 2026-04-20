# 🤖 QA Chatbot — Answer Questions from Loaded Documents

A **Retrieval-Augmented Generation (RAG)** web app that lets you upload any PDF and ask questions about it. Built with **LangChain**, **IBM WatsonX**, and **Gradio**.

![Demo](QA_Chatbot_for_loaded_doc_.gif)

---

## 📌 Project Overview

This project simulates a real-world AI assistant that:
- Loads PDF documents as a knowledge base
- Splits, embeds, and indexes content using a vector database
- Answers natural language questions using an LLM (IBM Granite via WatsonX)
- Serves an interactive UI via Gradio

---

## 🧱 Architecture

```
PDF File
   │
   ▼
Document Loader (PyPDFLoader)
   │
   ▼
Text Splitter (RecursiveCharacterTextSplitter)
   │
   ▼
Embedding Model (WatsonxEmbeddings — ibm/slate-125m-english-rtrvr-v2)
   │
   ▼
Vector Store (ChromaDB)
   │
   ▼
Retriever → RetrievalQA Chain (LangChain)
   │
   ▼
LLM (IBM Granite 3.3 8B Instruct via WatsonX)
   │
   ▼
Gradio Web Interface
```

---

## 🚀 Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/qa-chatbot-langchain.git
cd qa-chatbot-langchain
```

### 2. Create and activate a virtual environment

```bash
python -m venv venv
source venv/bin/activate        # On Windows: venv\Scripts\activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Set up IBM WatsonX credentials

Create a `.env` file in the root directory (this file is git-ignored for security):

```
WATSONX_APIKEY=your_ibm_watsonx_api_key
WATSONX_URL=https://us-south.ml.cloud.ibm.com
```

### 5. Run the app

```bash
python qabot.py
```

Then open your browser at: `http://localhost:7872`

---

## 🛠️ Tech Stack

| Component | Tool |
|---|---|
| LLM | IBM Granite 3.3 8B Instruct (WatsonX) |
| Embeddings | IBM Slate 125M (WatsonX) |
| Orchestration | LangChain |
| Vector Store | ChromaDB |
| PDF Parsing | PyPDFLoader |
| Frontend | Gradio |

---

## 📁 Project Structure

```
qa-chatbot-langchain/
├── qabot.py               # Main application code
├── requirements.txt       # Python dependencies
├── .gitignore             # Files excluded from git
├── QA_Chatbot_for_loaded_doc_.gif  # Demo GIF
└── README.md              # Project documentation
```

---

## 💡 How It Works

1. **Upload a PDF** using the Gradio file input
2. The PDF is loaded, split into chunks, and embedded into a ChromaDB vector store
3. **Type your question** in the text box
4. The retriever finds the most relevant chunks from the vector store
5. The LLM generates an answer grounded in the document content

---

## 📄 License

This project is for educational purposes.
