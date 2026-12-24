# Multimodal RAG AI Assistant

A notebook-based AI assistant that searches uploaded documents and datasets, retrieves relevant evidence, and generates grounded answers through a local Flask web interface.

> **Project status:** Development prototype. Document retrieval and selected tabular calculations are implemented. Image, audio and video support, automatic evaluation, and general-purpose numerical query routing may require further development.
![Uploading faru7670-Multimodal-RAG-A-diagram (1).png…]()

## Highlights

- **Document retrieval:** Extract text from supported documents and search relevant passages.
- **Semantic search:** Sentence Transformers embeddings and FAISS similarity search.
- **Dataset questions:** Selected exact record lookups and calculations using Pandas.
- **AI generation:** Groq-hosted language model.
- **Web interface:** Local Flask application for asking questions and uploading files.
- **Evaluation:** Test datasets and RAGAS-based evaluation experiments.

## Project structure

```text
.
├── multimodelrag.ipynb
├── requirements.txt
├── .env.example
├── .gitignore
└── evaluation/
    ├── pdf_test_dataset.csv
    └── rag_test_dataset.csv
```

## Supported input formats

| Format | Extension | Support |
|---|---|---|
| PDF | `.pdf` | Text extraction; scanned PDFs require OCR |
| Word | `.docx` | Text and table extraction |
| Text | `.txt` | Text extraction |
| CSV | `.csv` | Tabular retrieval and selected calculations |
| Excel | `.xlsx` | Tabular retrieval and selected calculations |
| JSON | `.json` | Structured record retrieval |
| Images | `.jpg`, `.jpeg`, `.png` | OCR or multimodal processing requires verification |
| Audio | — | Not documented as fully implemented |
| Video | — | Not documented as fully implemented |

A file picker accepting an extension does not guarantee that the backend can process it.

## How it works

```text
Upload documents
       ↓
Extract text and structured records
       ↓
Split documents into chunks
       ↓
Generate embeddings
       ↓
Store vectors in FAISS
       ↓
Ask a question
       ↓
Exact dataset lookup OR semantic retrieval
       ↓
Generate a grounded answer with source references
```

## Installation

### 1. Clone the repository

```bash
git clone https://github.com/faru7670/Multimodal-RAG-A.git
cd Multimodal-RAG-A
```

If the repository is renamed, replace the URL with the new GitHub URL.

### 2. Create a virtual environment

**Windows PowerShell**

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
```

**macOS / Linux**

```bash
python3.12 -m venv .venv
source .venv/bin/activate
```

### 3. Install Python dependencies

```bash
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python -m pip install notebook ipykernel
python -m ipykernel install --user --name multimodal-rag --display-name "Python (Multimodal RAG)"
```

If `jupyter` is already listed in `requirements.txt`, installing it again is harmless. Use the same virtual environment for Jupyter and the notebook kernel.

### 4. Configure your Groq API key

Create a `.env` file in the project directory. Use the following content:

```dotenv
GROQ_API_KEY=your_actual_groq_api_key
```

Get your own API key from the [Groq Console](https://console.groq.com/).

Never commit your real API key or share it publicly. If an API key was previously exposed, revoke or rotate it.

### 5. Make the project work from your own folder

The notebook was originally developed in `D:\\CVIP\\proj`. That path will not exist on most computers. **Before running the notebook, replace hardcoded local paths with the portable configuration below.** The README cannot change the notebook automatically.

Open `multimodelrag.ipynb` in Jupyter or VS Code. Add or replace the project-path configuration cell near the beginning with:

```python
from pathlib import Path
import os

# Start Jupyter from the cloned repository folder.
PROJECT_DIR = Path.cwd().resolve()

# If Jupyter starts in another folder, replace the line above with:
# PROJECT_DIR = Path.home() / "Multimodal-RAG-A"

if not (PROJECT_DIR / "multimodelrag.ipynb").is_file():
    raise RuntimeError(
        "Project folder not found. Set PROJECT_DIR to the folder "
        "containing multimodelrag.ipynb."
    )

DATA_FOLDER = PROJECT_DIR / "uploads" / "documents"
MODEL_DIR = PROJECT_DIR / "models"
VECTOR_DIR = PROJECT_DIR / "vector_db"
EVALUATION_DIR = PROJECT_DIR / "evaluation"
TEMP_DIR = PROJECT_DIR / "temp"
LOG_DIR = PROJECT_DIR / "logs"
PROCESSED_DIR = PROJECT_DIR / "processed"

for folder in (
    DATA_FOLDER, MODEL_DIR, VECTOR_DIR, EVALUATION_DIR,
    TEMP_DIR, LOG_DIR, PROCESSED_DIR,
    PROJECT_DIR / "uploads" / "images",
    PROJECT_DIR / "uploads" / "audio",
    PROJECT_DIR / "uploads" / "videos",
):
    folder.mkdir(parents=True, exist_ok=True)

# Optional: keep model caches and temporary files inside the project.
os.environ["HF_HOME"] = str(MODEL_DIR / "huggingface")
os.environ["SENTENCE_TRANSFORMERS_HOME"] = str(
    MODEL_DIR / "sentence_transformers"
)
os.environ["TORCH_HOME"] = str(MODEL_DIR / "torch")
os.environ["TEMP"] = str(TEMP_DIR)
os.environ["TMP"] = str(TEMP_DIR)

print("Project folder:", PROJECT_DIR)
```

Next, search the notebook for `D:\\CVIP\\proj`, `D:\\Tesseract-OCR` and `D:\\ffmpeg` and replace any remaining hardcoded paths with `Path` variables or executable names. For example:

```python
from dotenv import load_dotenv

load_dotenv(PROJECT_DIR / ".env")

# Use these paths when saving or loading evaluation files:
pdf_tests = EVALUATION_DIR / "pdf_test_dataset.csv"
rag_tests = EVALUATION_DIR / "rag_test_dataset.csv"
```

If you use Tesseract or FFmpeg, install them on your own computer and make them available through your system `PATH`. Do not copy another person's Windows executable path.

Run the path configuration cell **before** the cells that load files, download models or create indexes. Some notebook cells may redefine these variables; update those cells too. Avoid adding a new portable cell while leaving an old hardcoded path later in the notebook.

### 6. Launch Jupyter Notebook

From the repository root:

```bash
jupyter notebook multimodelrag.ipynb
```

Select the **Python (Multimodal RAG)** kernel, then run the notebook cells in order using **Run → Run All Cells**. On the first run, models may need to download and the vector index may need to be built. Keep an internet connection available for model downloads and Groq API calls.

If the notebook expects files in `uploads/documents`, place your own supported documents there or use the upload interface after the server starts. The evaluation CSVs are test questions, not automatically a replacement for source documents.

### 7. Open the web interface

Once the Flask server starts, open the URL printed in the notebook. The latest development version used:

```text
http://127.0.0.1:5002
```

Your version may use another port. Follow the notebook output rather than assuming a specific port.

`127.0.0.1` is a local address: it works on the computer running the server. Publishing this repository does not automatically deploy the web application to the internet.

## Using the assistant

1. Open the Flask interface.
2. Upload one or more supported files.
3. Wait for the application to finish processing and indexing.
4. Enter a question in the chat.
5. Review the answer and its source references.
6. Verify important answers against the original documents or datasets.

Example questions:

```text
What is the ChestX-ray8 dataset?
```

```text
Who was Titanic passenger number 1?
```

```text
How many Iris Setosa records are there?
```

```text
What is the average age of Titanic passengers?
```

Some numerical questions require explicit Pandas calculations. Semantic search alone cannot guarantee exact totals or averages.

## Evaluation

The `evaluation/` directory contains reference questions and expected answers for testing the retrieval and generation pipeline.

Potential evaluation metrics include:

- **Context precision:** Are relevant retrieved passages ranked highly?
- **Context recall:** Does the retrieved evidence cover the reference answer?
- **Faithfulness:** Is the generated answer supported by retrieved evidence?
- **Answer relevancy:** Does the answer address the question?
- **Exact match:** Does a supported exact-answer comparison match the reference?

Evaluation metrics may require additional API calls and configuration. A failed or unavailable metric should not be interpreted as a zero score or a perfect score. RAGAS scores are automated estimates, not guarantees of correctness.

## External tools

Install these separately if your notebook uses the corresponding features:

- [Tesseract OCR](https://github.com/tesseract-ocr/tesseract) — OCR for scanned documents and images.
- [FFmpeg](https://ffmpeg.org/download.html) — audio and video processing.

Ensure their executables are available in your system `PATH`, or configure the paths in the notebook. Python package installation does not install these executables.

## Troubleshooting

| Problem | Solution |
|---|---|
| `GROQ_API_KEY not found` | Create `.env` in the project root and check the variable name. |
| `ModuleNotFoundError` | Select the correct notebook kernel and install dependencies into its environment. |
| Localhost connection refused | Run the Flask startup cell and open the exact URL it prints. |
| Model unavailable | Check the model configured in the notebook and your Groq account access. |
| No results from uploaded files | Check whether the format is supported and whether indexing completed. |
| Incorrect numerical answer | Verify the answer with a full-dataset Pandas calculation. |
| Windows path error | Replace hardcoded `D:` paths with paths relative to the cloned repository. |
| Port already in use | Stop the previous Flask server or configure a different port. |

## Privacy and limitations

- Do not upload sensitive documents to a public repository.
- Queries and retrieved context sent to Groq may contain information from your documents. Review the provider's privacy and data-handling policies before processing confidential data.
- AI-generated answers can be incomplete or incorrect. Verify important information against the original sources.
- The current notebook is a prototype and has not been verified on every operating system or browser.
- Local models and indexes may need to be downloaded or rebuilt during setup.

---

Built with Python, Flask, FAISS, Sentence Transformers, Groq, Pandas and RAGAS.
