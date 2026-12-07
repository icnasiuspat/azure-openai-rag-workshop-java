# Copilot instructions for this repository

## Project overview
This repository is the Azure OpenAI RAG workshop sample built with Java, Quarkus, LangChain4j, and a small Vite/Lit frontend. The app demonstrates a Retrieval-Augmented Generation pipeline using Azure OpenAI and Qdrant.

The codebase is organized as a small monorepo:

- `src/backend`: Quarkus REST API that answers questions using retrieval over Qdrant and an LLM.
- `src/ingestion`: Quarkus ingestion service that parses PDFs, splits text into chunks, creates embeddings, and stores them in Qdrant.
- `src/frontend`: Vite + Lit single-page UI that talks to the backend chat API.
- `data`: sample PDF documents used for the demo.
- `infra` and `azure.yaml`: Azure deployment assets.

Use the workshop docs in `docs/sections` and the root `README.md` as the source of truth for architecture and workflows.

## Technology stack and conventions
- Java 17 with Quarkus 3.x and Maven multi-module build.
- LangChain4j for embeddings, chat models, and Qdrant integration.
- Azure OpenAI chat model with `DefaultAzureCredential` for auth in Azure; local fallback is intentionally permissive for workshop-only scenarios.
- Qdrant for vector storage.
- Vite + Lit for the frontend, no larger framework such as React or Angular is used.
- Package naming follows `ai.azure.openai.rag.workshop.*`.

## Preferred workflows
Prefer the smallest relevant validation command for the area being changed.

### Backend (Java / Quarkus)
- Run the backend from `src/backend`:
  - `./mvnw quarkus:dev`
- Build/test the module:
  - `./mvnw test`
- Keep configuration in `src/backend/src/main/resources/application.properties` and CDI producers under `src/backend/src/main/java/.../configuration`.
- When adding model configuration, prefer Quarkus `@Produces` beans and `@ConfigProperty` rather than hardcoded values.
- Do not hardcode secrets or keys. Use env vars or Azure identity.

### Ingestion service
- Run the ingestion service from `src/ingestion`:
  - `./mvnw clean quarkus:dev`
- Ingest sample PDFs with:
  - `curl -F "file=@./data/privacy-policy.pdf" -F "file=@./data/support.pdf" -F "file=@./data/terms-of-service.pdf" http://localhost:3001/ingest`
- Keep PDF parsing, chunking, embeddings, and storage logic in `DocumentIngestor` and its related config classes.

### Frontend
- Install and run from `src/frontend`:
  - `npm install`
  - `npm run dev`
- Build and lint as needed:
  - `npm run build`
  - `npm run lint`
- The frontend is a lightweight Lit SPA; keep DOM logic and API calls aligned with `src/frontend/src/api.ts`, `src/frontend/src/models.ts`, and component files.

### Full app locally
Typical local setup is:
1. `docker compose up qdrant`
2. `cd src/ingestion && ./mvnw clean quarkus:dev`
3. `cd src/backend && ./mvnw quarkus:dev`
4. `cd src/frontend && npm run dev`

Use the root `package.json` only for workspace-level scripts; do not introduce new package-manager patterns that conflict with the existing Vite workspace setup.

## Environment and deployment
- Use environment variables such as:
  - `AZURE_OPENAI_URL`
  - `AZURE_OPENAI_DEPLOYMENT_NAME`
  - `QDRANT_URL`
  - `AZURE_SEARCH_INDEX`
  - `OLLAMA_BASE_URL` and `OLLAMA_MODEL_NAME` when using local Ollama alternatives
- The project is designed to work with Azure Developer CLI (`azd`):
  - `azd auth login`
  - `azd up`
- For Azure auth, prefer `DefaultAzureCredential` and `az login`/`azd auth login` rather than secret-based credentials.

## Coding guidance
- Keep the retrieval flow simple and explicit: embed query, search Qdrant, append relevant source text to the user prompt, then call the chat model.
- Preserve the current API contract for chat requests/responses (`ChatRequest`, `ChatResponse`, and `/chat` REST resource).
- Keep source citations visible in answers when the system prompt requires them; follow the existing prompt patterns in `ChatResource`.
- Favor small, surgical edits in the appropriate module rather than broad refactors.
- When adjusting the ingestion pipeline, do not change chunk sizes or embedding semantics without considering the downstream retrieval quality.
- Keep code readable and aligned with the existing Java style in the project.

## Testing expectations
- Validate the changed module with the most focused command available.
- For Java changes, prefer `./mvnw test` in the relevant module before wider build checks.
- For frontend changes, prefer `npm run build` and, if relevant, `npm run lint` in `src/frontend`.
- Do not claim a fix is complete without running the relevant validation command for the touched area.

## Important repo-specific notes
- This is a workshop sample, not a production hardening exercise. Keep changes educational, explicit, and easy to follow.
- The repo includes both Azure OpenAI and local Ollama alternatives; preserve the ability to switch between them via Quarkus alternatives and config.
- For new features, prefer fitting with the existing architecture rather than introducing new application frameworks or layering.
