# Website & Document Intelligence with Gemini

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0F172A,35:1D4ED8,70:7C3AED,100:DB2777&height=190&section=header&text=Website+%26+Document+Intelligence&fontSize=34&fontColor=FFFFFF&fontAlignY=38&animation=fadeIn" alt="Website & Document Intelligence banner" width="100%">
</p>

<p align="center">
  <a href="https://github.com/aditya25bcy10173-a11y/RAG-website-data-scrape"><img src="https://img.shields.io/github/stars/aditya25bcy10173-a11y/RAG-website-data-scrape?style=for-the-badge&logo=github&label=STARS&color=F59E0B" alt="GitHub stars"></a>
  <a href="https://github.com/aditya25bcy10173-a11y/RAG-website-data-scrape/fork"><img src="https://img.shields.io/github/forks/aditya25bcy10173-a11y/RAG-website-data-scrape?style=for-the-badge&logo=github&color=0EA5E9" alt="GitHub forks"></a>
  <a href="https://github.com/aditya25bcy10173-a11y/RAG-website-data-scrape/issues"><img src="https://img.shields.io/github/issues/aditya25bcy10173-a11y/RAG-website-data-scrape?style=for-the-badge&color=8B5CF6" alt="Open issues"></a>
</p>


A Python prototype that extracts text from a website or PDF and sends the extracted content to Google Gemini through LangChain to generate a summary. The repository currently contains separate website and PDF summarization scripts; a persistent vector-store retrieval workflow is a planned extension, not yet the main implemented path.

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.11%2B-3776AB?logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Google%20Gemini-LLM-4285F4?logo=google&logoColor=white" alt="Gemini">
  <img src="https://img.shields.io/badge/LangChain-orchestration-1C3C3C?logo=chainlink&logoColor=white" alt="LangChain">
  <img src="https://img.shields.io/badge/ChromaDB-planned-orange" alt="ChromaDB planned">
</p>

## What it does today

- Loads a website with LangChain's `WebBaseLoader` in `page.py`.
- Extracts page text and passes it to a Gemini chat model for summarization.
- Loads a local PDF with `PyPDFLoader` in `main.py`.
- Summarizes PDF pages individually.
- Reads the Gemini API key from an environment variable.

## Current processing flow

### Website summarization

```mermaid
flowchart TD
    A[Website URL] --> B[WebBaseLoader]
    B --> C[Extract page text]
    C --> D[LangChain prompt template]
    D --> E[Google Gemini chat model]
    E --> F[Printed summary]
```

### PDF summarization

```mermaid
flowchart TD
    A[Local PDF] --> B[PyPDFLoader]
    B --> C[Page documents]
    C --> D[Summarize each page]
    D --> E[Print page summaries]
```

## Repository structure

```text
.
├── main.py          # PDF loading and page-by-page summarization
├── page.py          # Website extraction and summarization
├── requirements.txt # Python dependencies
└── README.md
```

## Setup

### 1. Clone the repository

```bash
git clone https://github.com/aditya25bcy10173-a11y/RAG-website-data-scrape.git
cd RAG-website-data-scrape
```

### 2. Create and activate a virtual environment

**Windows PowerShell**
```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
```

**macOS / Linux**
```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### 4. Configure Gemini

Create a `.env` file in the project root:

```env
GEMINI_API_KEY=your_gemini_api_key
USER_AGENT=WebsiteIntelligenceDemo/1.0
```

Get an API key from [Google AI Studio](https://aistudio.google.com/apikey). Never commit the `.env` file or share your key in screenshots, logs, or issue reports.

## Run the scripts

### Summarize the configured website

```bash
python page.py
```

The URL is currently configured inside `page.py`. Edit the `url` variable to choose another website.

### Summarize a PDF

Place the PDF at the path expected by `main.py` (`document_loaders/GRU.pdf`), or update the loader path in the script, then run:

```bash
python main.py
```

The PDF script prints the number of pages and generates a summary for each page.

## Planned RAG extension

The dependency list includes ChromaDB and sentence-transformers, but the current two entry-point scripts do not yet implement a complete persistent retrieval-augmented generation loop. A future implementation could add:

```mermaid
flowchart TD
    A[Source documents] --> B[Chunking]
    B --> C[Embedding model]
    C --> D[(ChromaDB)]
    E[User question] --> F[Query embedding]
    F --> D
    D --> G[Relevant chunks]
    G --> H[Gemini answer with context]
```

## Notes and limitations

- Website extraction depends on the target site's HTML structure, access rules, and network availability.
- Large pages may exceed a model's context window; chunking and token budgeting are needed for robust handling.
- Model names and provider SDKs can change; verify the configured Gemini model is available to your API account.
- Summaries can omit details or misinterpret source text. Verify important claims against the original source.

## License

No license file was identified during this README refresh.