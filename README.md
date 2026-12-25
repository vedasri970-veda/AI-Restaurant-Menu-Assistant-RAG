# AI-Restaurant-Menu-Assistant-RAG
# 🍽️ AI Restaurant Menu Assistant – RAG

An AI-powered restaurant menu assistant that answers customer questions using information retrieved from a restaurant menu PDF.

This project uses **Retrieval-Augmented Generation (RAG)** to provide relevant, context-based responses about menu items, prices, categories, and descriptions.

## 🚀 Project Overview

The AI Restaurant Menu Assistant allows users to interact with a restaurant menu through a chatbot.

Instead of manually searching through a menu, users can ask questions in natural language and receive answers based on the uploaded menu PDF.

## ✨ Features

- PDF-based menu information extraction
- Text splitting and chunking
- Semantic embeddings using Sentence Transformers
- FAISS vector similarity search
- Context retrieval using RAG
- AI-powered responses using Qwen 2.5 7B Instruct
- Flask-based backend
- Interactive restaurant chatbot interface
- Public access using ngrok

## 🛠️ Technologies Used

- Python
- Google Colab
- Sentence Transformers
- FAISS
- Hugging Face Transformers
- Qwen 2.5 7B Instruct
- Flask
- HTML, CSS and JavaScript
- PyPDF
- ngrok

## ⚙️ Project Workflow

1. Upload the restaurant menu PDF.
2. Extract text from the PDF.
3. Split the extracted text into smaller chunks.
4. Generate embeddings using Sentence Transformers.
5. Store and index embeddings using FAISS.
6. Retrieve relevant menu information based on the user's question.
7. Pass the retrieved context to the Qwen language model.
8. Generate a context-based answer.
9. Display the answer through the restaurant chatbot interface.

## 📂 Repository Structure

```text
AI-Restaurant-Menu-Assistant-RAG/
│
├── AI_Restaurant_Menu_Assistant_RAG.ipynb
├── README.md
├── requirements.txt
├── .gitignore
└── Royal_Spice_Menu.pdf
```

*The PDF listed above is a sample menu file, if included in the repository.*

## ▶️ How to Run

1. Open the notebook using Google Colab.
2. Install the required Python libraries.
3. Upload the restaurant menu PDF using the filename expected by the notebook.
4. Run the notebook cells in sequence.
5. Allow the embedding model, FAISS index and language model to initialize.
6. Start the Flask application.
7. Run the ngrok cell to obtain a public URL.
8. Open the URL and interact with the AI Restaurant Menu Assistant.

## 🎯 Project Objective

The objective of this project is to demonstrate how Retrieval-Augmented Generation can be used to build an intelligent restaurant menu assistant that retrieves relevant information from PDF documents and generates useful responses.

## 👩‍💻 Developed With

Python | RAG | FAISS | Sentence Transformers | Hugging Face | Flask
