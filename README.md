# RAG-Resume-Screener

An AI-powered resume screening web application built with Streamlit, LangChain, OpenAI, and ChromaDB. Upload a resume, enter job requirements, and receive a structured suitability analysis with an extracted percentage score.

[![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Streamlit](https://img.shields.io/badge/Streamlit-App-FF4B4B?logo=streamlit&logoColor=white)](https://streamlit.io/)
[![LangChain](https://img.shields.io/badge/LangChain-RAG-1C3C3C)](https://python.langchain.com/)
[![OpenAI](https://img.shields.io/badge/OpenAI-API-412991)](https://platform.openai.com/)

## Features

- Upload resume files in PDF, DOCX, or TXT format
- Compare resume content against user-defined job requirements
- Generate structured recruiter-style analysis
- Extract and display a suitability score from 0-100%
- Download the complete AI-generated analysis
- Store analysis content in a persistent ChromaDB vector store
- Configure the OpenAI chat and embedding models through environment variables
- Keep API credentials outside the source code

## How It Works

1. Streamlit collects job requirements and an uploaded resume.
2. PyPDFLoader, Docx2txtLoader, or TextLoader extracts resume text.
3. LangChain sends the resume and requirements to an OpenAI chat model.
4. The model returns a structured analysis and suitability score.
5. The analysis is split into chunks and embedded with an OpenAI embedding model.
6. ChromaDB stores the chunks with persistent metadata for later retrieval.

```text
Job Requirements + Resume
             |
             v
   Resume Text Extraction
             |
             v
 OpenAI Chat Completion
             |
             v
 Structured Analysis + Score
             |
             v
 Text Chunking + Embeddings
             |
             v
       ChromaDB Storage
```

## Tech Stack

| Component | Technology |
| --- | --- |
| User interface | Streamlit |
| AI orchestration | LangChain LCEL |
| Text generation | OpenAI Chat Completions |
| Embeddings | OpenAI `text-embedding-3-small` |
| Vector database | ChromaDB |
| Document loaders | LangChain Community |
| Configuration | python-dotenv |
| Resume formats | PDF, DOCX, TXT |

## Project Structure

```text
RAG-Resume-Screener/
├── app.py                 # Streamlit application
├── requirements.txt       # Python dependencies
├── .env.example           # Environment variable template
├── .gitignore             # Files excluded from Git
└── README.md              # Project documentation
```

## Prerequisites

- macOS, Linux, or Windows
- Python 3.10 or newer
- An active OpenAI API key with access to the configured models

## Installation

Clone the repository and enter the project directory:

```bash
git clone <your-repository-url>
cd RAG-Resume-Screener
```

Create and activate a virtual environment:

```bash
python3 -m venv venv
source venv/bin/activate
```

Install dependencies:

```bash
python -m pip install -r requirements.txt
```

Create `.env` from the example:

```bash
cp .env.example .env
```

Set your API key and optionally change the models:

```env
OPENAI_API_KEY=your_openai_api_key_here
OPENAI_CHAT_MODEL=gpt-4o-mini
OPENAI_EMBED_MODEL=text-embedding-3-small
```

Never commit `.env` or expose your API key in source code, screenshots, logs, or public issues.

## Running the Application

From the activated virtual environment:

```bash
streamlit run app.py
```

Open the URL printed by Streamlit, usually `http://localhost:8501`.

1. Enter the target job requirements.
2. Upload a PDF, DOCX, or TXT resume.
3. Select **Analyze**.
4. Review or download the generated report.

## Configuration

| Variable | Required | Default | Purpose |
| --- | --- | --- | --- |
| `OPENAI_API_KEY` | Yes | - | Authenticates requests to OpenAI |
| `OPENAI_CHAT_MODEL` | No | `gpt-4o-mini` | Model used for resume analysis |
| `OPENAI_EMBED_MODEL` | No | `text-embedding-3-small` | Model used to embed stored analysis |

Model availability and pricing can vary. Check the OpenAI platform for the models available to your account.

## Data Storage

ChromaDB data is stored in `chroma_store/`. This directory is generated locally and intentionally excluded from Git. It contains derived vector data rather than source code.

Uploaded resume text is extracted to a temporary file for loading and removed after processing.

## Limitations

- AI output is assistive and should not make final hiring decisions.
- PDF extraction quality depends on the resume's layout and embedded text.
- Suitability analysis is not a substitute for human recruiter review.
- API usage may incur OpenAI charges.
- Stored vector data is local and not a production multi-user database.

## Troubleshooting

### Missing API key

Confirm `.env` exists in the project directory and contains a valid `OPENAI_API_KEY`.

### Module not found

Ensure the virtual environment is activated, then reinstall dependencies:

```bash
python -m pip install -r requirements.txt
```

### Unsupported resume format

Only `.pdf`, `.docx`, and `.txt` files are accepted.

### Temporary file or permission error

Run Streamlit from a writable project directory and confirm the app process can create files beside `app.py`.

## Security

- Keep `.env` private and excluded by `.gitignore`.
- Use separate API keys for development and production.
- Rotate an API key immediately if it is exposed in chat, logs, source control, or screenshots.
- Add authentication before deploying to a public or shared environment.

## Future Improvements

- Add multiple resume comparison
- Add batch resume processing
- Show resume-to-job skill matching details
- Add semantic retrieval of previous analyses
- Add source citations and explainability
- Add automated tests
- Add Docker support
- Add Streamlit Community Cloud deployment configuration

## License

License terms are not currently specified. Add a license file if you intend to distribute or reuse this project.
