# 🧠 AyurRAG-X — Panchakarma Decision Support System

An evidence-based clinical decision support application for Panchakarma therapy, built to assist Ayurveda doctors. AyurRAG-X uses Retrieval-Augmented Generation (RAG) over classical Ayurveda texts to generate recommendations grounded in source passages, rather than relying on the language model's memory alone.

<!-- TODO: Add 2–3 screenshots of the Streamlit app and a sample recommendation here.
     Example: ![AyurRAG-X Streamlit UI](docs/screenshot-ui.png) -->

---

## 🚀 Features

- **Evidence-based recommendations** grounded in classical Ayurveda sources
- **Retrieval-Augmented Generation (RAG)** architecture for source-backed answers
- **FAISS vector database** for fast semantic search over indexed texts
- **MiniLM embeddings** for converting text passages into searchable vectors
- **Llama 3.1 via Groq** for fast LLM inference
- **Explainable outputs** — recommendations are shown with their supporting passages
- **Streamlit web interface** for doctors/users
- **FastAPI backend** for developers who want to integrate the system via API

---

## 🏗️ How It Works

```text
Classical Ayurveda texts (PDFs)
        │
        ▼
Text extraction & chunking          (build_db.py)
        │
        ▼
MiniLM embeddings
        │
        ▼
FAISS vector index                  (vector_db/classical_db)
        │
        ▼
Patient details entered by user     (age, gender, Prakriti, medical history, symptoms)
        │
        ▼
Semantic retrieval of relevant passages from the classical texts
        │
        ▼
Llama 3.1 (via Groq) generates a recommendation
grounded in the retrieved passages  (rag_pipeline.py)
        │
        ▼
Recommendation + supporting evidence shown to the user
```

The key idea: the model does not answer from memory. It first retrieves the most relevant passages from the classical texts, then generates a recommendation based on those passages — and shows the passages, so a doctor can verify the reasoning.

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Language | Python 3.10+ |
| RAG framework | LangChain |
| Embeddings | MiniLM |
| Vector database | FAISS |
| LLM | Llama 3.1 via Groq |
| Frontend | Streamlit |
| Backend / API | FastAPI |

---

## 🧑‍⚕️ How to Use the Application

1. Enter patient information:
   - Age
   - Gender
   - Prakriti (Vata / Pitta / Kapha)
   - Medical history
   - Symptoms
2. Click **Submit**
3. Review the recommendation and the supporting evidence retrieved from the classical texts

---

## 💻 Running the Application Locally

### Prerequisites

- Python 3.10 or later
- Git
- An API key from [Groq Cloud](https://console.groq.com)

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/SamarthSingh296/AyurRAG-X.git
cd AyurRAG-X
```

### 2️⃣ Create and Activate a Virtual Environment

**Windows (PowerShell)**

```powershell
python -m venv rag_env
.\rag_env\Scripts\Activate.ps1
```

**macOS / Linux**

```bash
python3 -m venv rag_env
source rag_env/bin/activate
```

### 3️⃣ Install Dependencies

```bash
pip install -r requirements.txt
```

### 4️⃣ Configure Environment Variables

Create a `.env` file in the project root and add your Groq API key:

```text
GROQ_API_KEY=your_groq_api_key_here
```

> See `.env.example` for the expected format. Never commit your real API key.

### 5️⃣ Build the Vector Database (first run)

```bash
python build_db.py
```

This processes the PDFs in `data/classical/` and builds the FAISS index in `vector_db/classical_db/`.

### 6️⃣ Run the Application

**Option A: Streamlit UI (recommended for users)**

```bash
streamlit run app.py
```

**Option B: FastAPI backend (for developers)**

```bash
python api.py
```

Once running, the API documentation is available at `http://127.0.0.1:8000/docs`, and the health status at `http://127.0.0.1:8000/health`.

---

## 📁 Project Structure

```text
AyurRAG-X/
│
├── app.py                # Streamlit frontend
├── api.py                # FastAPI backend
├── build_db.py           # Script to process PDFs and build the vector DB
├── rag_pipeline.py       # Core RAG logic and LLM integration
├── requirements.txt      # Python dependencies
├── .env.example          # Example environment variables
├── .gitignore            # Git ignore rules
│
├── data/                 # Source medical texts (PDFs)
│   └── classical/
│
└── vector_db/            # Generated FAISS vector database
    └── classical_db/
```

---

## 🔭 Future Improvements

- Add a live deployed demo
- Expand the classical text corpus
- Add retrieval/generation quality evaluation
- Add user authentication and patient record history

---

## ⚠️ Disclaimer

This system is for **educational and decision-support purposes only**.

**It is NOT a substitute for professional medical advice, diagnosis, or treatment.** Recommendations must be reviewed by a qualified Ayurveda practitioner before any clinical use.

---

✨ Built with RAG + AI for Healthcare Innovation ✨
