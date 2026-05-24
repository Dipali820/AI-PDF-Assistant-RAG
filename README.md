# 🤖 AI PDF Assistant - RAG Based Document Chatbot

An AI-powered Retrieval-Augmented Generation (RAG) chatbot that allows users to upload PDF documents and ask questions based on the uploaded content.

This project combines FastAPI, Streamlit, LangChain, Vector Databases, and Large Language Models (LLMs) to create an intelligent document assistant.

---

# 🚀 Features

* 📄 Upload PDF documents
* 💬 Ask questions from uploaded PDFs
* 🧠 Context-aware AI responses
* 🔍 Semantic search using vector embeddings
* ⚡ FastAPI backend
* 🎨 Streamlit frontend
* 🗂️ Document chunking and vector storage
* 🤝 LLM integration
* 📚 Retrieval-Augmented Generation (RAG)
* 🔐 Modular and scalable architecture

---

# 🛠️ Tech Stack

## Frontend

* Streamlit

## Backend

* FastAPI
* Python

## AI / LLM Frameworks

* LangChain
* Sentence Transformers

## Vector Database

* ChromaDB

## Document Processing

* PyPDFLoader

## Other Tools

* Uvicorn
* Requests
* Virtual Environment (venv)

---

# 🧠 Project Workflow

1. User uploads PDF document
2. PDF content gets extracted
3. Text is divided into chunks
4. Embeddings are generated
5. Embeddings stored in vector database
6. User asks question
7. Relevant chunks retrieved using semantic search
8. LLM generates contextual response
9. Answer displayed in chatbot UI

---

# 🏗️ Project Architecture

```text
User → Streamlit UI → FastAPI Backend → LangChain Pipeline
                                   ↓
                            Vector Database
                                   ↓
                              LLM Response
```

---

# 📂 Project Structure

```text
rag-bot-fastapi/
│
├── client/
│   ├── app.py
│   ├── components/
│   ├── pages/
│   └── utils/
│
├── server/
│   ├── api/
│   ├── core/
│   ├── main.py
│   └── requirements.txt
│
├── venv/
├── .gitignore
└── README.md
```

---

# ⚙️ Installation & Setup

## 1️⃣ Clone Repository

```bash
git clone https://github.com/Dipali820/AI-PDF-Assistant-RAG.git
```

```bash
cd AI-PDF-Assistant-RAG
```

---

# 🐍 Create Virtual Environment

```bash
python -m venv venv
```

## Activate venv (Windows)

```bash
venv\Scripts\activate
```

---

# 📦 Install Backend Dependencies

```bash
cd server
pip install -r requirements.txt
```

---

# 📦 Install Frontend Dependencies

```bash
cd ../client
pip install -r requirements.txt
```

---

# ▶️ Run Backend Server

```bash
cd server
python -m uvicorn main:app --reload --host 127.0.0.1 --port 8000
```

Backend URL:

```text
http://127.0.0.1:8000
```

---

# ▶️ Run Frontend

```bash
cd client
python -m streamlit run app.py --server.port 8501
```

Frontend URL:

```text
http://localhost:8501
```

---


# 🔥 Future Enhancements

* 🌙 Dark mode support
* 🗣️ Voice assistant integration
* 📑 Multi-PDF support
* ☁️ Cloud deployment
* 🔒 User authentication
* 🧾 Chat history storage
* 📊 Admin dashboard
* 🤖 Gemini / OpenAI API integration
* 🐳 Docker support

---

# 💡 Learning Outcomes

Through this project, I learned:

* FastAPI backend development
* Streamlit frontend development
* RAG architecture
* LangChain integration
* Vector embeddings and semantic search
* PDF processing pipeline
* Git & GitHub workflow
* Virtual environments
* API integration
* AI application development

---

# 👩‍💻 Author

## Dipali Tompe

* Python Developer
* AI/ML Enthusiast
* GenAI & RAG Learner

GitHub: [https://github.com/Dipali820](https://github.com/Dipali820)


