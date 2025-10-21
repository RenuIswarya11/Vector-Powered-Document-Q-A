# Vector Powered Document-Q&A

An **AI-powered PDF chatbot** built with **Streamlit**, leveraging **Large Language Models (LLMs)** and **Retrieval-Augmented Generation (RAG)** to answer questions from multiple PDF documents. The system uses **HuggingFace embeddings** for semantic search and **Google Gemini API** for conversational AI responses.

---

## 🚀 Features

- Upload and process multiple PDF files simultaneously.
- Extract text from PDFs and split it into chunks for efficient retrieval.
- Semantic search using **HuggingFace MiniLM embeddings**.
- Conversational AI powered by **Google Gemini API (Gemini-2.5-flash)**.
- Implements **RAG (Retrieval-Augmented Generation)** to answer queries using retrieved context.
- Memory-based conversation to maintain chat history across multiple queries.
- Streamlit interface with a clean chat UI and sidebar file uploader.

---

## 🛠 Tech Stack

- **Frontend & Framework**: [Streamlit]
- **PDF Handling**: [PyPDF2]
- **Embeddings & Vector Store**: [HuggingFace Embeddings], [FAISS]
- **Conversational AI / LLM**: [Google Gemini API]
- **RAG Architecture**: Combines embeddings-based retrieval with LLM generation.
- **Python Libraries**: `langchain`, `dotenv`, `asyncio`

---

## 📂 Project Structure

Chat-with-Multiple-PDFs/
│
├── app.py                  
├── htmlTemplates.py         
├── docs/                    
│   └── Screenshot1.png
├── .env                     
├── requirements.txt        
├── README.md                
├── venv/                   
│
└── .gitignore              


---

## 🖼️ Project Preview

Here’s a quick look at the **Vector Powered Document-Q&A** Streamlit app in action:

<p align="center">
  <img src="docs/Screenshot1.png" alt="Vector Powered Document-Q&A Preview" width="800">
</p>


