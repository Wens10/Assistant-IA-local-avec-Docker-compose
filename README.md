# Assistant IA local (Docker Compose)

Assistant de discussion qui tourne entièrement en local : une interface Streamlit (`web`) qui interroge le modèle `llama3.2:1b` servi par Ollama (`ollama`). Aucune clé API.

## Lancer le projet

```bash
docker compose up -d --build
docker compose exec ollama ollama pull llama3.2:1b
```

Interface : http://localhost:8501

Le prompt système se règle avec la variable `SYSTEM_PROMPT` dans `docker-compose.yml`.
