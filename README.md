# HR Assistant

HR Assistant è un'applicazione RAG sviluppata con Chainlit, ChromaDB e OpenAI.

L'app permette di cercare il profilo professionale più adatto tra diversi CV in formato `.txt`.

## Tecnologie usate

- Python
- Poetry
- Chainlit
- ChromaDB
- OpenAI
- python-dotenv

## Come funziona

Il sistema legge i CV presenti nella cartella `resumes`, divide ogni file in sezioni, crea embeddings con OpenAI e salva i contenuti in ChromaDB.

Quando l'utente scrive una richiesta, il sistema cerca il CV più rilevante e genera una risposta con il profilo più adatto.

## Struttura del progetto

```text
    hr-assistant/
    app.py
    pyproject.toml
    poetry.lock
    README.md
    resumes/
        cv_marketing.txt
        cv_cybersecurity.txt
        cv_web_developer.txt
        cv_data_analyst.txt
        cv_project_manager.txt
```

## Configurazione

Crea un file `.env` nella root del progetto.

```env
OPENAI_API_KEY=la_tua_chiave_openai