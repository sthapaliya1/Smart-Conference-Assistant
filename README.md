# Smart Conference Assistant
An AI-powered conference research assistant app which helps users to organize, search, and interact with research-papers using the Retrieval-Augmented Generation (RAG). The application combines sematic search and vector
embeddings and a locally hosted LLM to provide accurate and context-aware answers from uploaded research documents.

# 📖 Project Overview
Smart Conference Assistant is a web-based app designed to simplify the process of managing and exploring 
research papers for conference and academic work. Instead of manually searching through large documents, 
users can upload the research papers, perform semantic searches and ask natural language questions about
the stored content.

This application uses a Retrieval-Augmented Generation (RAG) architecture to retrieve the relevant section before
generating responses. This approach improves the accuracy of answers and reduced halluciations which are common problem in language models.

The system is built with Flask for web interface , SQLite for document and metadata storage, sentence transformers
for embedding generation and finally ollama running the qwen3 llm for local AI=powered answer generation.Docker Compose is used to containerize the app to ease the deployment process and reproduce across different environments.

# 🎯 Problem Statement
Researchers, students and conference participants often work with dozens or even hundreds of research papers. 
Traditional keyword-based search makes it difficult and slower to locate the relevant information between documents. Existing AI solution rely on cloud-based APIs introducing the privacy concerns and usage costs.

This project addresses these challenges by providing a locally deployable AI assistant capable of performing semantic document retrieval and intelligent question answering while keeping all processing on user's local machine.

# 💡 Motivation
The goal of this project is to build an intelligent assistant that improves the way users interact with conference and research documents.Rather than simply storing PDFs, the application enables users to:

- Organize research papers efficiently.
- Perform semantic searches instead of basic keyword matching.
- Ask questions in natural language.
- Receive context-aware answers generated from retrieved document content.
- Run the entire AI pipeline locally using Docker and Ollama without relying on external AI APIs.

This project helps to demonstrate the integration of modern AI tech-including Retrieval-Augmented Generation(RAG),
vector embeddings, LLMs and containerized deployment with a full-stack web app.

# ✨ Key Features

- 🔍 **Semantic Research Paper Search**
  Performs embedding-based semantic search (search which matches the meaning rather than simple keyword matching) to retrieve the research papers to respond to user queries.

- 🤖 **AI-Powered Question Answering**
  Uses RAG (Retrieval Augmented Generation) pipeline which uses Ollama and the Qwen3 language model to generate the context-based answers from the uploaded research papers.

- 📄 **Research Paper Management**
  Uploads, organizes and manages the research papers through a user-friendly web interface.

- 🧠 **Vector Embedding Generation**
   Generates embeddings (conversion of text into a list of numbers/vectors ) that captures the meaning of text 
   using the Sentence Transformers.

- 🗂️ **Metadata Storage**
  Stores information about the research paper, documents metadata and vector references using the SQLite.

- 🔐 **User Authentication**
    Implements secure Role-Based Access Control (RBAC) with separate permissions for users and administrators.

- 🐳 **Containerized Deployment**
  Eases the deployment process using the docker compose which ensures consistent deployment automatically by starting the Flask app and Ollama services.

- 💻 **Local AI Processing**
   Runs entirely on the local machine using Ollama, eliminating the dependency on external AI APIs while improving 
   the privacy.


# 🛠️ Technology Stack
| Category | Technology |
|-----------|------------|
| Backend | Flask (Python) |
| Database | SQLite |
| AI Framework | Retrieval-Augmented Generation (RAG) |
| Embedding Model | Sentence Transformers |
| Large Language Model | Qwen3 (via Ollama) |
| AI Runtime | Ollama |
| Containerization | Docker & Docker Compose |
| Programming Language | Python |
| Frontend | HTML, CSS, JavaScript |
| Version Control | Git & GitHub |


# 🧠 RAG Workflow
The application implements a Retrieval-Augmented Generation (RAG) pipeline consisting of the following stages:
1. First of all, research papers are uploaded into the system.
2. Text is extracted and preprocessed.
3. Sentence transformer generates the vector embeddings.
4. The metadata and embeddings are stored in SQLite.
5. User submits a natural language query.
6. Semantic similarity search retrieves the most relevant sections of the document.
7. The retrieved context is then combined with user query.
8. Ollama sends the prompt to locally hosted Qwen3 model.
9. Qwen3 generates a context-aware answer.
10. The generated response is then displayed to the user.


# 🗄️ Database Design
SQLite is used to store:
- User credentials
- Research paper metadata
- Document information
- Embedding references
- Search-related metadata

The use of SQLite keeps the app lighweight, portable and easy to deploy without the requirement of the external database server.


# 🐳 Docker Architecture
The application uses docker compose to handle multiple services:

Flask container:
Hosts the web app,
Handles the user requests,
Processees semantic search queries,
Communicates with the ollam service

Ollama container:
Hosts the local Qwen3 language model,
Performs AI inference,
Generates responses for the RAG pipeline.

Docker compose automatically creates a shared network which allows both containers to communicate in a secure manner.

# 🚀 Installation
Clone the repo:
git clone https://github.com/sthapaliya1/Smart-Conference-Assistant.git


Navigate to the project:
cd SE-project/Admin-app

Build the docker containers:
docker compose up --build

pull the qwen3 model (at the first time)
docker exec -it admin_app-ollama-1 ollama pull qwen3:1.7b

# ▶️ Running the Application
After running of the docker container:
Open your browser and navigate to https://localhost:5000

The web-app will start automatically and communicate with the Ollama container for AI-powered question answering.

To stop the app:
docker compose down

# ☁️ Deployment

This application was successfully deployed on an AWS EC2 Ubuntu virtual machine using Docker Compose.

Deployment stack:

- AWS EC2
- Ubuntu Linux
- Docker
- Docker Compose
- Flask
- Ollama
- Qwen3
- SQLite

The deployment was verified by successfully serving the application through the EC2 public IP address.


# 👩‍💻 Author

**Shristi Thapaliya**