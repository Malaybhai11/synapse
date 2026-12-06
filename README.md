# Synapse

Self-hosted AI research notebooks for searching, chatting with, and taking notes on your sources.

- Import PDFs, web pages, audio, and video into a notebook.
- Ask questions about your sources, search by meaning, and turn findings into notes.
- Generate podcast episodes from your research.
- Connect a hosted AI provider or run models locally with Ollama.

## Run from source with Docker

1. Clone this repository.

   ```bash
   git clone https://github.com/Malaybhai11/synapse.git
   cd synapse
   ```

2. Replace `change-me-to-a-secret-string` in [docker-compose.yml](docker-compose.yml) with a unique encryption key for your provider credentials.
3. Start the app.

   ```bash
   docker compose up -d --build
   ```

4. Open [the notebook UI](http://localhost:8502), configure a provider under **Settings → API Keys**, and add a source to your first notebook. The [API docs](http://localhost:5055/docs) are available on port 5055.

## Documentation

- [Installation options](docs/1-INSTALLATION/index.md) and [AI providers](docs/4-AI-PROVIDERS/index.md)
- [User guide](docs/3-USER-GUIDE/index.md) and [security configuration](docs/5-CONFIGURATION/security.md)
- [Architecture](docs/7-DEVELOPMENT/architecture.md) and [technical reference](docs/7-DEVELOPMENT/technical-reference.md)

Synapse is based on [Open Notebook](https://github.com/lfnovo/open-notebook) and distributed under the [MIT License](LICENSE).
