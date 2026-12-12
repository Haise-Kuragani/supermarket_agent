# Campus Mart Assistant

- Name: Daniyal Shahid Janjua
- Roll number: <your roll number>
- Class: HCCDA-AI, Batch : 2

A customer assistant for Campus Mart. It answers store-policy questions with RAG
(`search_policy` over `data/store_policy.txt`) and stock/price questions with an
MCP tool (`check_stock` served by `stock_server.py`). If neither tool has the
answer, it replies: "I don't know. Please ask at the customer counter."

## Run
```
ollama pull nomic-embed-text
ollama pull qwen3.5:4b
python agent.py
```

Screenshots of the 5 test questions are in `screenshots/`.
