# Samsung Galaxy AI Assistant – RAG-Based Question Answering System

An AI-powered assistant that answers questions about Samsung Galaxy smartphones using the official Samsung Galaxy User Guide PDF. It uses **Retrieval-Augmented Generation (RAG)** to retrieve relevant information from the manual and generate accurate, context-based answers with PDF page references.

## 🚀 Project Overview

Samsung Galaxy user manuals contain extensive information about device settings, features, applications, troubleshooting, and Galaxy AI. Finding specific instructions manually can be time-consuming.

This project solves that problem by allowing users to ask questions in natural language and receive answers based on the Samsung user guide.

**Example:**

**User:** How do I enable Power Saving Mode?

**AI Assistant:**
1. Open Settings.
2. Tap Battery.
3. Turn on Power saving.

**Source:** Samsung Galaxy User Guide – Page 128.

## 🎯 Key Features

- **PDF-Based Question Answering:** Answers questions using the Samsung Galaxy user manual.
- **Semantic Search:** Finds relevant manual content based on the meaning of a question.
- **Contextual Query Rewriting:** Understands follow-up questions using conversation history.
- **AI-Powered Responses:** Uses Gemini to generate beginner-friendly answers.
- **Source Page References:** Includes original PDF page numbers in answers.
- **Interactive Chat Interface:** Provides a conversational interface using Gradio.
- **Next.js Frontend:** Planned integration for a modern web-based chatbot.

## 🏗️ System Architecture

```text
             Samsung Galaxy User Guide PDF
                         |
                         v
                  PDF Text Extraction
                      (PyMuPDF)
                         |
                         v
                    Text Cleaning
                         |
                         v
                    Text Chunking
                         |
                         v
                 Embedding Generation
              (Sentence Transformers)
                         |
                         v
                  ChromaDB Storage
                         |
                         |
User Question ----------+
       |
       v
Contextual Query Rewriting
       |
       v
Question Embedding
       |
       v
Semantic Search (ChromaDB)
       |
       v
Relevant Document Retrieval
       |
       v
Context + User Question
       |
       v
Gemini LLM
       |
       v
Generated Answer
       |
       v
Answer with PDF Page References
```

### Full-Stack Integration (Development)

```text
Next.js Frontend
       |
       v
FastAPI Backend
       |
       v
RAG Pipeline
       |
       +---- Sentence Transformers
       |
       +---- ChromaDB
       |
       +---- Gemini API
       |
       v
Generated Answer
       |
       v
Next.js Chat Interface
```

## 🛠️ Technologies Used

| Category | Technology |
|---|---|
| Programming Language | Python |
| Frontend | Next.js, TypeScript |
| UI Styling | Tailwind CSS |
| Backend API | FastAPI |
| PDF Processing | PyMuPDF |
| Embedding Model | Sentence Transformers |
| Vector Database | ChromaDB |
| Large Language Model | Google Gemini |
| AI Framework | Retrieval-Augmented Generation (RAG) |
| Chat Interface | Gradio |
| Development Environment | Google Colab |
| API Tunneling | ngrok |

## 🧠 RAG Implementation

The project follows these steps:

**1. PDF Extraction**

Extract text from the Samsung Galaxy User Guide using PyMuPDF while preserving original page numbers.

**2. Text Cleaning**

Remove unnecessary whitespace and normalize extracted text.

**3. Text Chunking**

Split the extracted content into smaller chunks.

- Chunk size: 500 characters
- Chunk overlap: 100 characters

**4. Embedding Generation**

Use `sentence-transformers/all-MiniLM-L6-v2` to convert document chunks into numerical vector representations.

**5. Vector Database Storage**

Store document chunks, embeddings, and page-number metadata in ChromaDB.

**6. Semantic Retrieval**

Convert the user's question into an embedding and retrieve the three most relevant document chunks.

**7. Contextual Query Rewriting**

Use Gemini and conversation history to convert follow-up questions into standalone questions.

**8. Answer Generation**

Pass the retrieved document context and user question to Gemini to generate a grounded response with PDF page references.

## 📂 Project Structure

Suggested repository organization:

```text
samsung-galaxy-ai-assistant/
│
├── frontend/
│   ├── app/
│   ├── components/
│   ├── public/
│   ├── package.json
│   └── README.md
│
├── backend/
│   ├── main.py
│   ├── requirements.txt
│   └── README.md
│
├── notebooks/
│   └── samsung_rag_assistant.ipynb
│
├── .gitignore
└── README.md
```

*The frontend and backend folders represent the planned repository structure. Adjust them to match your actual implementation.*

## ⚙️ Installation and Setup

### Prerequisites

- Python 3.10 or later
- Node.js and npm
- Google Colab account
- Google Gemini API key
- ngrok account for exposing a Colab-hosted backend

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/samsung-galaxy-ai-assistant.git

cd samsung-galaxy-ai-assistant
```

### 2. Install Python Dependencies

```bash
pip install pymupdf sentence-transformers chromadb google-genai gradio fastapi uvicorn pyngrok
```

### 3. Configure Gemini API Key

Create an API key using Google AI Studio:

https://aistudio.google.com/

Store the key securely in Google Colab Secrets as:

```text
GEMINI_API_KEY
```

Initialize the Gemini client:

```python
from google.colab import userdata
from google import genai

GEMINI_API_KEY = userdata.get("GEMINI_API_KEY")

gemini_client = genai.Client(
    api_key=GEMINI_API_KEY
)
```

### 4. Configure the Samsung PDF

Place the Samsung Galaxy User Guide PDF in your Google Drive.

Mount Google Drive in Colab:

```python
from google.colab import drive

drive.mount('/content/drive')
```

Update the PDF path according to your Google Drive location.

### 5. Run the RAG Pipeline

Execute the notebook cells in order:

1. Install dependencies.
2. Mount Google Drive.
3. Extract PDF text.
4. Clean and split text into chunks.
5. Generate embeddings.
6. Store embeddings in ChromaDB.
7. Implement semantic retrieval.
8. Connect Gemini for answer generation.
9. Implement conversation memory and query rewriting.
10. Launch the Gradio chatbot.

### 6. Start the Frontend

Once the Next.js frontend is implemented:

```bash
cd frontend
npm install
npm run dev
```

Open:

http://localhost:3000

The FastAPI backend must be running and accessible before the frontend can communicate with the RAG model.

## 🔐 Environment Variables

Keep API keys and credentials out of source control.

Example configuration:

```text
GEMINI_API_KEY=your_gemini_api_key
NGROK_AUTH_TOKEN=your_ngrok_auth_token
NEXT_PUBLIC_API_URL=your_backend_api_url
```

Use appropriate environment files and Colab Secrets for each environment. Never commit real credentials to GitHub.

## 📌 Current Development Status

| Module | Status |
|---|---|
| PDF text extraction | Completed |
| Text cleaning and chunking | Completed |
| Embedding generation | Completed |
| ChromaDB integration | Completed |
| Semantic retrieval | Completed |
| Gemini integration | Working |
| Answer generation with page references | Working |
| Conversation memory | Implemented |
| Contextual query rewriting | Implemented |
| Gradio chatbot | Launched |
| FastAPI integration | In development |
| Next.js frontend integration | Planned |

## 🔮 Future Enhancements

- Build a modern, responsive Next.js chatbot interface.
- Complete FastAPI integration.
- Add persistent vector database storage.
- Improve document chunking and retrieval accuracy.
- Add support for multiple Samsung device manuals.
- Implement chat history management.
- Add streaming AI responses.
- Deploy the frontend and backend to production hosting platforms.

## 🎓 Learning Outcomes

Through this project, the following concepts are demonstrated:

- Retrieval-Augmented Generation (RAG).
- Large Language Models (LLMs).
- Text embeddings and vector databases.
- Semantic search and information retrieval.
- Prompt engineering.
- Contextual query rewriting.
- Conversation memory.
- PDF processing and document ingestion.
- Full-stack AI application development.

## 👨‍💻 Author

**Hari Prasath S**

Aspiring Generative AI Developer

- GitHub: https://github.com/Hariprasath08032005
- LinkedIn: https://www.linkedin.com/in/hari-prasath-dev/

---

**Project:** Samsung Galaxy AI Assistant – RAG-Based Question Answering System

**Purpose:** Make Samsung Galaxy user-guide information easier to search, understand, and access through natural-language conversations.
