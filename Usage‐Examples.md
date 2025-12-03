# Usage Examples

## AmaniQuery Python Client

Basic usage (standard query):

```python
import requests

response = requests.post("http://localhost:8000/query", json={
    "query": "What does the Constitution say about freedom of expression?"
})
print(response.json())
```

Streaming (real-time token-by-token):

```python
response = requests.post(
    "http://localhost:8000/query/stream",
    json={
        "query": "What are Parliament’s powers on the budget?",
        "top_k": 5,
        "include_sources": True
    },
    stream=True
)
for line in response.iter_lines():
    if line:
        print(line.decode('utf-8'))
```

Hybrid RAG (enhanced retrieval):

```python
response = requests.post(
    "http://localhost:8000/query/hybrid",
    json={
        "query": "Explain Article 35 on access to information",
        "top_k": 5,
        "use_hybrid": True
    }
)
print(response.json())
```

## cURL Example

```bash
curl -X POST http://localhost:8000/query \
  -H "Content-Type: application/json" \
  -d '{"query": "What is the new Finance Bill impact on VAT?"}'
```

## Sample Agent Utilities

In Python:
```python
from Module4_NiruAPI.agents.sheng_translator import (
    translate_to_formal, detect_sheng
)

is_sheng, conf, terms = detect_sheng("Kanjo wameamua nini?")
formal = translate_to_formal("Kanjo wameamua nini?")
```

## More code and real-world pipeline demos can be found in the [`examples/`](https://github.com/Benaah/amaniquery/tree/main/examples) folder.