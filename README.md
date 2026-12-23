# airCFO RAG demo

Ask a question about a startup's money, such as why a cost went up, and get an answer that points to the exact transactions and invoices behind it.

[Live demo](https://aircfo-rag-demo.vercel.app). This is a demonstration with invented data. It was built by an outsider after reading a job post by airCFO: it is not an airCFO product and has no connection with the company.

## How it works

1. A script turns sample transactions, invoices, monthly results and two contracts into searchable text.
2. You type a question in the web chat.
3. The program picks a tool: search the records, compare a month with the one before, or look for duplicate and overdue invoices.
4. The answer lists its sources row by row, for example `TXN-1036`.
5. The same tools can be used from Claude Desktop or Claude Code through MCP, a standard way to connect tools to an AI assistant.

## Try it

```bash
pip install -r requirements.txt
python data/generate_dataset.py
python ingest/ingest.py
cd mcp_server && python -m uvicorn api:app --port 8000
```

In a second terminal, from the project folder:

```bash
cd frontend && npm install && npm run dev
```

## Built with

Python, FastAPI, scikit-learn, SQLite, MCP, React and Vite.

## What works and what doesn't

- Works: record search, month comparison, duplicate and overdue invoice checks, sources for every result.
- The live demo has no AI model key. Keywords choose the tool and the answer is a list of the data found, marked `[degraded mode]`. With an `ANTHROPIC_API_KEY`, Claude chooses the tools and writes the answer.
- Without a key, a month comparison needs the full date in the question: "March 2026", not "March".
- Search matches words, not meaning, so it misses synonyms.
- The PostgreSQL version is written but does not work yet.
- No login and no automated tests: not for real financial data.

More: [technical details](docs/DETAILS.md).
