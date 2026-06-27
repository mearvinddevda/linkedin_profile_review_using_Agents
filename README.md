"# Linkedin Profile Review using Agents

## Project Overview

This project extracts text from a LinkedIn resume PDF and uses OpenAI agents to analyze it for:
- resume content quality
- ATS compatibility
- grammar and language

The main workflow is implemented in `resume_analyzer.ipynb`.

## Setup

1. Create a Python environment

```bash
python -m venv .venv
.\.venv\Scripts\activate
```

2. Install dependencies

```bash
pip install -r requirements.txt
```

If `requirements.txt` is not available, install from `pyproject.toml`:

```bash
pip install .
pip install ipykernel
```

3. Create a `.env` file in the project root with the following values:

```ini
OLLAMA_API_KEY=your_api_key_here
OLLAMA_API_BASE_URL_LOCAL=http://localhost:11434
LLAMA_MODEL=your_model_name
GPT_OSS_MODEL=your_oss_model_name
```

4. Verify the environment variables are loaded and the OpenAI client can connect to your model endpoint.

## LinkedIn PDF Resume Preparation

1. Export your LinkedIn profile or resume as a PDF from LinkedIn.
2. Save the PDF in the project folder with a descriptive name, for example:

```text
arvind_linkedin_profile.pdf
```

3. Update the notebook or function call if you use a different file name.

## Running the Notebook

Open `resume_analyzer.ipynb` in Jupyter or VS Code Notebook and run the cells in order.

The notebook will:
- load the `.env` variables
- create three analysis agents
- extract text from the PDF
- run the text through resume content, ATS, and grammar reviewers

## Notes

- The current PDF extraction function is set to read a hardcoded file name. Update `pdf_to_text()` if you want to use a different PDF file.
- Use a clean, text-based PDF for the best extraction results.
 
