# AI-Powered Document Intelligence Systems 📊🗣️🌐

An advanced Document Intelligence and Retrieval-Augmented Generation (RAG) system built to parse, index, search, and translate complex financial and policy documents. Using **Google Gemini**, **LangChain**, and **Pinecone Vector Database**, this repository offers three different modes of interaction with documents (such as the Indian Budget 2024-25): a standard Q&A chatbot, a voice-enabled assistant, and a multilingual voice-to-voice chatbot.

---

## 🌟 Features

### 1. 📊 Indian Budget Q&A Chatbot (`stremlit_app.py`)
*   **PDF Ingestion**: Upload any budget speech or financial PDF.
*   **Chunking & Embedding**: Splitting documents using `RecursiveCharacterTextSplitter` and embedding them using `GoogleGenerativeAIEmbeddings`.
*   **Vector Search**: Uses Pinecone to perform fast, semantic similarity searches.
*   **Intelligent Retrieval**: Leverages a `MultiQueryRetriever` to generate multiple perspectives of the query to fetch the most relevant context.
*   **Source Verification**: Expandable source panels showing the exact chunks used to construct the answer.

### 2. 🗣️ Voice-Enabled Budget Chatbot (`streamlit_app_voice.py`)
*   **Hands-Free Speech Input**: Speak your questions directly through your microphone using the Google Speech Recognition API.
*   **Audio Responses (TTS)**: Text-to-Speech generation via `gTTS` to read answers back to you automatically.
*   **Text Fallback**: Seamless fallback to standard text input when needed.

### 3. 🌐 Multilingual Voice Chatbot & Translator (`streamlit_app_transaltor.py`)
*   **Native Language Support**: Interact in your preferred language! Supports **10 major languages**:
    *   *English, Hindi, Telugu, Tamil, Kannada, Marathi, Gujarati, Bengali, Punjabi, and Malayalam.*
*   **Bidirectional Translation**: Uses `deep-translator` to translate native language queries to English (matching the PDF language), run semantic search, and translate English responses back to the target language.
*   **Multilingual Text-to-Speech**: Plays back translated answers in the selected language's accent and voice profile.

### 4. 📓 Jupyter Notebook Walkthrough (`RAG_GEMINI_PINECONE_PDF.ipynb`)
*   A step-by-step developmental guide for setting up the RAG pipeline.
*   Shows raw API connections, index creation, embedding calculations, and QA chain configurations.

---

## 🏗️ System Architecture

The following diagram illustrates the data flow of the **Multilingual Voice Chatbot**:

```mermaid
graph TD
    A[User PDF Upload] -->|Load & Chunk| B[LangChain PyPDFLoader]
    B -->|Generate Embeddings| C[Google Generative AI Embeddings]
    C -->|Upsert Vectors| D[(Pinecone Vector DB)]
    
    E[User Audio Query in Native Lang] -->|Microphone| F[Speech-to-Text]
    F -->|Transcribed Text| G[deep-translator: To English]
    G -->|English Query| H[MultiQueryRetriever]
    D -.->|Semantic Context Search| H
    H -->|Context + Query| I[Gemini 2.0 Flash LLM]
    I -->|English Answer| J[deep-translator: To Native Lang]
    J -->|Native Text Answer| K[Google Text-to-Speech]
    K -->|Audio Output| L[Auto-play Audio Element]
```

---

## 🛠️ Installation & Setup

### Prerequisites
Make sure you have **Python 3.9+** and PyAudio's system dependencies installed. 

> [!NOTE]
> For Windows users, `pyaudio` may require building tools or pre-built wheels if it fails during `pip install`. If you run into issues, try installing via `pip install pipwin` then `pipwin install pyaudio`.

### 1. Clone the Repository
```bash
git clone https://github.com/sonamsultana/AI-Powered-Document-Intelligence-Systems.git
cd AI-Powered-Document-Intelligence-Systems
```

### 2. Install Dependencies
Install all the required Python packages:
```bash
# Core RAG dependencies
pip install langchain langchain-community langchain-google-genai google-generativeai langchain-pinecone pypdf python-dotenv

# Streamlit App Web Framework
pip install streamlit

# Speech and Translation dependencies
pip install speechrecognition pydub gtts pyaudio deep-translator
```

### 3. Set Up Environment Variables
Create a `.env` file in the root directory:
```env
GEMINI_API_KEY=your_google_gemini_api_key_here
PINECONE_API_KEY=your_pinecone_api_key_here
```

### 4. Set Up Pinecone Index
Create an index in your Pinecone Console:
*   **Index Name**: `langchain-rag-gemini`
*   **Dimension**: `768` (Matching `models/embedding-001`)
*   **Metric**: `cosine`

---

## 🚀 How to Run

### Run the Standard Chatbot
```bash
streamlit run stremlit_app.py
```

### Run the Voice-Enabled Chatbot
```bash
streamlit run streamlit_app_voice.py
```

### Run the Multilingual Translation Chatbot
```bash
streamlit run streamlit_app_transaltor.py
```

### Run the Jupyter Notebook
Start Jupyter Lab/Notebook and open `RAG_GEMINI_PINECONE_PDF.ipynb`:
```bash
jupyter notebook
```

---

## 📂 File Structure

```hl
├── budget_speech.pdf                # Reference document (Indian Budget 2024-25 Speech)
├── RAG_GEMINI_PINECONE_PDF.ipynb     # Step-by-step Jupyter Notebook tutorial
├── stremlit_app.py                  # Core Streamlit application (Text Q&A)
├── streamlit_app_voice.py           # Voice-enabled Q&A application
├── streamlit_app_transaltor.py      # Multilingual translation voice-to-voice app
├── readme.txt                       # Initial setup reference file
└── README.md                        # Project documentation
```

---

## 🧰 Tech Stack
*   **LLM API**: Google Gemini 2.0 Flash
*   **Embedding Model**: Google GenAI `models/embedding-001`
*   **Vector Database**: Pinecone
*   **Orchestration Framework**: LangChain
*   **UI Framework**: Streamlit
*   **Translation Engine**: Deep Translator (Google API wrapper)
*   **Speech Services**: Google Speech Recognition & Google Text-to-Speech (gTTS)

---

## 📜 License
This project is licensed under the MIT License - see the LICENSE file for details.
