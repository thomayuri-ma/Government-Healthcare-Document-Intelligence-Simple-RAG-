# Government-Healthcare-Document-Intelligence-Simple-RAG-

# Government & Healthcare Document Intelligence (Simple RAG)

This project demonstrates a simple Retrieval-Augmented Generation (RAG) system for querying government and healthcare documents using semantic search.  
It focuses on clarity, correctness, and real-world relevance rather than heavy frameworks.

---

## 📌 Problem
Government and healthcare organisations rely on large volumes of unstructured documents such as policies, permits, and clinical guidelines.  
Manually searching and interpreting these documents is time-consuming, error-prone, and inefficient.

---

## 💡 Solution
This project builds a lightweight document intelligence system that:
- Ingests policy and guideline documents
- Splits them into manageable text chunks
- Converts text into semantic embeddings
- Uses a vector database (FAISS) to retrieve the most relevant content for a user query

This follows the core principles of Retrieval-Augmented Generation (RAG).

---

## ⚙️ Features
- Document ingestion (TXT; PDF supported)
- Text chunking with overlap
- Semantic embeddings using Sentence Transformers
- Vector similarity search using FAISS
- Source-aware retrieval for transparency

---

## 🧰 Tech Stack
- Python  
- sentence-transformers  
- faiss-cpu  
- Google Colab  

---

## 🚀 How to Run
1. Open the notebook in Google Colab  
2. Run the single cell from top to bottom  
3. Ask questions such as:
   - “What does the policy say about patient consent?”
   - “What is the permit application process?”
   - “How should patient data be handled?”

---

## 📈 Use Cases
- Government policy lookup
- Healthcare guideline search
- Compliance and audit support
- Knowledge retrieval for public institutions

---

## 🔮 Future Improvements
- Add LLM-based answer generation with citations
- Deploy as an API or web application
- Add evaluation metrics (Precision@K, grounding checks)
- Support additional document formats

---

## 📝 Notes
This project is intentionally lightweight to clearly demonstrate RAG fundamentals and applied AI system design without unnecessary complexity.
