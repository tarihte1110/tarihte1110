# Yusuf Uygur

**Junior AI Engineer** · LLM agents, RAG and MCP · Türkiye

Software Engineering graduate (Fırat University, 2026). I build LLM applications in Python and measure how well they work. Before focusing on generative AI, I completed two internships at İhlas Holding (7 months in total), working with data, databases and image processing.

**Open to Junior AI Engineer roles** · [LinkedIn](https://www.linkedin.com/in/yusuf-uygur-30b035246/)

## Featured projects

### [mcp-root-cause-detective](https://github.com/tarihte1110/mcp-root-cause-detective)
An MCP server that turns raw application, Docker and Kubernetes logs into a compact root-cause report for coding agents, with secrets redacted.
- Cuts ~66,000 log tokens to ~3,200–5,400 in a 3,000-line synthetic benchmark
- Finds the true root cause in the top 3 hypotheses in 6 of 6 benchmark scenarios, and first in 4 of 6
- Tested in CI on Linux and Windows, Python 3.10–3.12

`Python` `MCP` `Drain` `Docker` `GitHub Actions`

### [PharmaTrace](https://github.com/tarihte1110/pharmatrace)
A RAG system that answers questions about official Turkish drug leaflets and cites its sources.
- Indexes 3,948 drugs as 206,335 chunks
- Combines dense and BM25 search with Reciprocal Rank Fusion
- Evaluated on a 19-question golden set covering clinical, out-of-scope and unanswerable questions

`FastAPI` `LangGraph` `Qdrant` `Redis` `React` `TypeScript`

### [Self-Healing Data Analyst](https://github.com/tarihte1110/self-healing-data-analyst_agent)
A LangGraph agent that answers natural-language questions about CSV, SQLite and DuckDB data by writing and running code. When the code fails, it uses the error to fix it.
- Scans generated code with an AST check, then runs it in a separate process with a timeout
- Tracks token usage for every run

`Python` `LangGraph` `DuckDB` `pytest`

## Other work

- [LGS question generator](https://github.com/mineekilincc/LGS-Sinav-Soru-Tahmini): team project for generating Turkish exam questions with RAG and a QLoRA fine-tuned Qwen 2.5 32B
- [newscast_ai](https://github.com/tarihte1110/newscast_ai): news analysis and headline suggestions for Turkish editors
- [bitki_tanima_mobil](https://github.com/tarihte1110/bitki_tanima_mobil): on-device recognition of 86 plant species in React Native

## Tech stack

| Area | Tools |
|---|---|
| LLM applications | LangGraph, LangChain, MCP, RAG, prompt and output evaluation |
| Machine learning | PyTorch, Transformers, QLoRA |
| Search and data | Qdrant, FAISS, ChromaDB, Redis, DuckDB, SQL |
| Backend and tooling | Python, FastAPI, Docker, GitHub Actions, pytest |
| Frontend | React, TypeScript |
