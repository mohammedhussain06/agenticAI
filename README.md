# Agentic AI

A workspace for building, experimenting with, and learning Agentic AI workflows using **LangChain** and modern Python tooling (**uv**).

## Project Structure

```text
langchainhoo/
├── langchain/
│   └── intro.ipynb       # LangChain v1 exploration & experiments
├── .env                  # Local API keys & environment variables (gitignored)
├── .gitignore            # Git ignore rules
├── .python-version       # Pinned Python version for uv
├── main.py               # Entry point script
├── pyproject.toml        # Project metadata & dependencies
├── requirements.txt      # Exported dependency list
├── uv.lock               # Locked dependency versions
└── README.md             # Project documentation
```

## Prerequisites

- **Python** (version specified in `.python-version`)
- **[uv](https://docs.astral.sh/uv/)** (fast Python package and project manager)
- API keys for your chosen LLM provider (e.g., OpenAI, Anthropic, Google Gemini, Groq)

## Setup & Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/<your-username>/<your-repo-name>.git
   cd <your-repo-name>
   ```

2. **Install dependencies with `uv`:**
   ```bash
   uv sync
   ```
   This automatically creates the `.venv` virtual environment and installs all packages locked in `uv.lock`.

3. **Configure environment variables:**
   Create a `.env` file in the root directory and add your API keys:
   ```env
   OPENAI_API_KEY=your_openai_api_key_here
   # Add other provider keys as needed (e.g., GROQ_API_KEY, GOOGLE_API_KEY)
   ```

## Usage

- **Running Python scripts:**
  ```bash
  uv run python main.py
  ```

- **Running Jupyter Notebooks (`intro.ipynb`):**
  1. Open `langchain/intro.ipynb` in VS Code / Antigravity IDE.
  2. Click the kernel selector in the top-right corner and select the **`.venv`** Python interpreter.
  3. Run the cells using `Shift + Enter`.

## Roadmap

- [x] Project initialization with `uv` and LangChain environment setup
- [ ] Basic LLM calls, prompt templates, and chains
- [ ] Tool calling and custom tools
- [ ] Memory and state management
- [ ] Multi-step autonomous agents (LangGraph / Agentic workflows)
- [ ] Evaluation and observability

## Security Note

Never commit your `.env` file or API keys to GitHub. Ensure `.env` and `.venv/` remain listed in your `.gitignore`.