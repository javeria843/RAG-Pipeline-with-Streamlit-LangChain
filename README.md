# RAG-Pipeline-with-Streamlit-LangChain
# 🤖 RAG Chatbot with LangChain + Streamlit

**A Retrieval-Augmented Generation (RAG) chatbot built with Python, LangChain, FAISS, and Hugging Face models.**  
This project demonstrates how to ingest custom `.txt` content, embed it, retrieve relevant chunks, and generate answers using a local LLM — all wrapped in a simple Streamlit UI.

---

## 🎯 Objective

Build a chatbot that:
- 📄 Ingests `.txt` files (e.g., blog posts)
- 🧠 Embeds and indexes content using FAISS
- 🔍 Retrieves relevant chunks via LangChain
- 💬 Answers queries using GPT2 or Mistral (Hugging Face)
- 🖥️ Provides a Streamlit interface for interaction

---

## 📁 Project Structure

rag_test/ ├── blogs/ │ ├── blog1.txt │ └── blog2.txt ├── rag_pipeline.ipynb # Main notebook for logic ├── app.py # Streamlit UI └── requirements.txt # Dependencies
# 🧠 Tools Used

- `LangChain` – Pipeline orchestration
- `sentence-transformers` – Embedding (e.g., all-MiniLM-L6-v2)
- `faiss-cpu` – Vector store
- `transformers` – LLMs (GPT2, Mistral)
- `Streamlit` – Frontend UI

---

## ⚙️ How It Works

### ✅ Step 1: Data Ingestion
- Load `.txt` files from `blogs/`
- Chunk into ~200-word sections
- Clean punctuation and newlines

### ✅ Step 2: Embedding + FAISS
- Generate embeddings using `sentence-transformers`
- Store in FAISS with metadata
- Save/reload index for persistence

### ✅ Step 3: LangChain Integration
- Create FAISS retriever
- Use `ConversationalRetrievalChain` with:
  - Custom prompt template
  - Hugging Face model (GPT2 or Mistral)
- Sample queries:
  - “What is energy mastery?”
  - “How do high performers avoid burnout?”

### ✅ Step 4: Streamlit UI
- Title: “📚 Your Personal Knowledge Chatbot”
- Textbox for user input
- Chat history display
- Backend call to LangChain pipeline

---

## 🧪 Sample Prompt Template

```python
template = """You are a helpful assistant. Use the context below to answer the user's question.

Context:
{context}

Question:
{question}

Answer:"""

**INSTALLATIONS**
pip install -r requirements.txt
PYTHON TEST:
Collab Link:
https://colab.research.google.com/drive/1BA8AuMNdg18QFzmgOykGGZ74hNOn32S#scrollTo=T45zPBLoT6X6
Github Repo Link:
https://github.com/javeria843/Rag_pipeline
Hugging_face Code Link:
https://huggingface.co/spaces/Javeria45/Test/tree/main
Hugging_Face UI:
Hugging_face deploy Link:
https://huggingface.co/spaces/Javeria45/Test
