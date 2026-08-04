# Atlas Setup Log

## 2026-08-04

### Completed

- Created Atlas root folder.
- Created initial folders:
  - open-webui
  - hermes
  - docs
- Created environment files:
  - .env.example
  - .env
- Created .gitignore.
- Created README.md.
- Created initial docker-compose.yml.
- Started Open WebUI with Docker Compose.
- Created first Open WebUI admin account.
- Stopped Docker Compose after validation.

### Current Status

Open WebUI can run locally at:

http://localhost:3000

Hermes is not installed or connected yet.

### Next Step

Prepare Hermes standalone setup.

## Open WebUI + Hermes Docker Integration

### Completed

- Added Hermes Docker service to docker-compose.yml.
- Mounted Hermes runtime data at hermes/data -> /opt/data.
- Mounted Hermes workspace at hermes/workspace -> /workspace.
- Verified Open WebUI container can reach Hermes health endpoint:
  - http://hermes:8642/health
- Verified OpenAI-compatible models endpoint:
  - http://hermes:8642/v1/models
- Added Hermes connection in Open WebUI:
  - Base URL: http://hermes:8642/v1
  - Model: hermes-agent

### Current Limitation

Chat requests can reach Hermes, but the current upstream model may return HTTP 503 due to provider capacity limits.

### Next Step

Configure Atlas-specific Hermes profile and skills in the Docker runtime.