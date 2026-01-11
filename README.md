# 📚 LLM RAG Chatbot

A conversational AI chatbot built using **LangChain**, **OpenAI GPT-4o**, and **ChromaDB** that answers questions based on the contents of *War and Peace* by Leo Tolstoy.

This project uses **Retrieval-Augmented Generation (RAG)** with vector similarity search and maintains **chat history** for context-aware conversations.

---

## 🚀 Features

- 🔍 **Semantic Search**: Retrieves relevant text chunks using OpenAI embeddings and ChromaDB.
- 💬 **Context-Aware Chat**: Remembers previous questions and answers for follow-up queries.
- 🧠 **GPT-4o Powered**: Uses OpenAI’s GPT-4o for answering queries and summarization.
- 📚 **Large Document QA**: Answers questions from a full-length novel (`war_and_peace.txt`).
- ✨ **Chat Summarization**: Summarizes entire conversations on command.

---

## 🛠️ Tech Stack

- [LangChain](https://www.langchain.com/)
- [OpenAI API (GPT-4o, Embeddings)](https://platform.openai.com/)
- [ChromaDB](https://www.trychroma.com/)
- [dotenv](https://pypi.org/project/python-dotenv/)
- Python 3.10+

---

## 📦 Installation

1. **Clone the Repository**
   ```bash
   git clone https://github.com/yourusername/war-and-peace-rag-chatbot.git
   cd war-and-peace-rag-chatbot

2. **Install Dependencies**
   ```bash
   pip install -r requirements.txt
   
3. **Set up Environment Variables**
   Create a .env file with your OpenAI credentials:
   ```bash
   OPENAI_API_KEY=your-openai-api-key

4. **Add Book File**
   Place war_and_peace.txt inside the books/ directory.

## 🧠 How It Works
1. Document Loading: Loads and parses war_and_peace.txt.

2. Embedding: Converts text chunks into vectors using text-embedding-3-small.

3. Vector Storage: Stores or loads these vectors from ChromaDB.

4. Query Handling:

    Retrieves semantically similar chunks.

    Reformulates vague queries using chat history.

    Answers questions using GPT-4o and retrieved context.

5. Interactive Chat: Terminal-based chatbot that supports ongoing conversations and summaries.
