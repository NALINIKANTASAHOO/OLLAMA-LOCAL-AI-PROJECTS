# Local LLM Study Assistant

A command-line tool that summarizes lecture PDFs and generates practice
multiple-choice questions (MCQs) — entirely locally, using [Ollama](https://ollama.com)
to run the LLM on your own machine (no API keys, no data leaving your computer).

## How it works

1. Extracts text from the PDF page by page (`pdfplumber`).
2. Splits long lectures into chunks and summarizes each chunk with the local model.
3. Merges the chunk summaries into one clean, organized summary.
4. Generates practice MCQs (with an answer key) from that summary.
5. Writes two files: `<name>_summary.md` and `<name>_mcqs.md`.

## Setup

1. **Install Ollama**: https://ollama.com/download (Mac, Windows, Linux)
2. **Pull a model** (one-time download):
   ```bash
   ollama pull llama3.1
   ```
   Any Ollama model works — try `mistral` or `phi3` for a smaller/faster option.
3. **Install Python dependencies**:
   ```bash
   pip install pdfplumber requests
   ```
4. Ollama runs its local server automatically after install. If it's not running,
   start it with `ollama serve` in a terminal (leave it running)

Options:

| Flag | Default | Description |
|---|---|---|
| `--model` | `llama3.1` | Any model name you've pulled with `ollama pull` |
| `--num-questions` | `8` | Number of MCQs to generate |
| `--output-dir` | `.` | Where to save the output files |

## Notes / limitations

- Works on text-based PDFs. Scanned/image-only PDFs need OCR first (not included here).
- Quality of the summary and MCQs depends on the model you choose — larger models
  (e.g. `llama3.1:70b` if your hardware supports it) generally do better.
- Everything runs locally: your lecture content never leaves your machine.
