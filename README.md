# BNU Student Guide Assistant (RAG)

Arabic/English question answering over university regulations.
This was the AI component of a team graduation project. This repository contains my part, built with AI coding assistance (Claude Code).

## How it works
LlamaParse → multilingual-e5-large embeddings → FAISS + BM25 → BGE reranker → gpt-4o-mini (via OpenRouter)

## Manual test
20 questions (10 Arabic, 10 English), scored by hand:
- Arabic: 9/10 correct
- English: 7–8/10 correct

## Known limitations
- Misses some rules that exist in the PDFs.
- Can return a general rule instead of an exception.
- CSV Q&A entries can crowd out PDF passages.
- Page-based evaluation is unreliable for CSV sources.

## Run
1. Open `bnu_rag.ipynb` in Google Colab.
2. Add `LLM_API_KEY` (OpenRouter) and `LLAMAPARSE_API_KEY` to Colab Secrets.
3. Put your documents in `MyDrive/GP_Project` and run the cells in order.

The university documents are not included.
