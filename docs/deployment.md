// Deployment using AWS EC2 and docker:

Internet
      │
      ▼
AWS EC2
      │
Docker Compose
      │
 ┌──────────────┐
 │ Flask Server │
 └──────────────┘
      │
 ┌──────────────┐
 │ Ollama       │
 └──────────────┘
      │
SQLite + Embeddings