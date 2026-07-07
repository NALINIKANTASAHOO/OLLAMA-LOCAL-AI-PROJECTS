Local LLM Study Assistant
A command-line tool that summarizes lecture PDFs and generates practice multiple-choice questions (MCQs) — entirely locally, using Ollama to run the LLM on your own machine (no API keys, no data leaving your computer).

How it works
Extracts text from the PDF page by page (pdfplumber).
Splits long lectures into chunks and summarizes each chunk with the local model.
Merges the chunk summaries into one clean, organized summary.
Generates practice MCQs (with an answer key) from that summary.
Writes two files: <name>_summary.md and <name>_mcqs.md.
Setup
Install Ollama: https://ollama.com/download (Mac, Windows, Linux)
Pull a model (one-time download):
ollama pull llama3.1
Any Ollama model works — try mistral or phi3 for a smaller/faster option.
Install Python dependencies:
pip install pdfplumber requests
Ollama runs its local server automatically after install. If it's not running, start it with ollama serve in a terminal (leave it running)
Options:

Flag	Default	Description
--model	llama3.1	Any model name you've pulled with ollama pull
--num-questions	8	Number of MCQs to generate
--output-dir	.	Where to save the output files
Notes / limitations
Works on text-based PDFs. Scanned/image-only PDFs need OCR first (not included here).
Quality of the summary and MCQs depends on the model you choose — larger models (e.g. llama3.1:70b if your hardware supports it) generally do better.
Everything runs locally: your lecture content never leaves your machine.
<img width="1885" height="1068" alt="Screenshot 2026-07-07 212108" src="https://github.com/user-attachments/assets/1d9ac4c8-10a7-4f0e-ba38-745dcdd278eb" />
