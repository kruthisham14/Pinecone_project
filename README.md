# Medium Article Semantic Search Engine using Pinecone

## 📘 Overview
This project builds a vector search engine that allows users to search Medium articles semantically rather than using only keyword matching.  
Using the SentenceTransformer model, each article is converted into embeddings and stored in Pinecone — a high-performance vector database.  

The project also uses Apache Airflow to automate the ETL pipeline for:
1. Downloading Medium dataset
2. Cleaning and preprocessing article text
3. Generating embeddings using Sentence Transformers
4. Storing vectors in a Pinecone index
5. Exposing the search functionality

---

## 🚀 Features
- **Semantic Search**: Finds relevant articles based on meaning, not keywords  
- **Vector Database (Pinecone)**: Stores high-dimensional article embeddings  
- **Automated ETL Pipeline** using Apache Airflow  
- **NLP Embeddings** with SentenceTransformer  
- **Supports scalable indexing and fast retrieval**  

---

## 🏗️ Tech Stack
- **Python**
- **Pinecone**
- **SentenceTransformer (HuggingFace)**
- **Apache Airflow**
- **Pandas**
- **Requests**

---

## 📥 Workflow
1. **Download dataset** of Medium posts  
2. **Generate embeddings** using `all-MiniLM-L6-v2`  
3. **Push vectors to Pinecone**  
4. **Run semantic queries** to retrieve relevant posts  

---

## 📈 Use Cases
- Article recommendation systems  
- Personalized content search  
- Knowledge base retrieval  
- Semantic document clustering  

---

## 📄 Future Enhancements
- Streamlit UI for searching posts  
- Dashboard to visualize embedding clusters  
- Add more datasets (Kaggle, news articles, blogs)
