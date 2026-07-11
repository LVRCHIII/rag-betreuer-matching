# BHT Betreuer-Matching (RAG)

Ein Retrieval-Augmented-Generation-System, das Studierende der **Berliner Hochschule für Technik (BHT)** dabei unterstützt, passende Betreuende für ihre Abschlussarbeit zu finden. Statt sich durch verstreute Fachbereichs-Seiten zu klicken, beschreibt man sein Thema in natürlicher Sprache und bekommt konkrete, mit Quellen belegte Betreuungs-Vorschläge.

Studienprojekt, Gruppe 02 · Fachbereich I.

---

## Was es kann

- **Chat-basiertes Matching** — Thema eingeben, 3–5 passende Betreuende als knappe, gegroundete Antwort mit Quellenangaben erhalten.
- **Mehrere Wissensbasen (Collections)** — Dokumente (PDF, XLSX, DOCX, TXT, CSV) hochladen, chunken, einbetten und durchsuchbar machen.
- **Mehrere Bereiche (Workspaces)** — abgetrennte RAGs auf derselben Infrastruktur, z. B. `g02` (Betreuer-Matching) und `g03` (Auflagen-Finder), je mit eigenem System-Prompt, Akzentfarbe und Texten.
- **Quellen-Transparenz** — aufklappbares Quellen-Panel unter jeder Antwort (Datei, Relevanz-Score, Snippet, „Echt/Synthetisch"-Tag).
- **Chat-Anhänge** — Zeugnis / Exposé beilegen; der Text fließt in Retrieval und Kontext ein.
- **Editierbare Darstellung** — Titel, Untertitel, Begrüßung, Vorschläge und System-Prompt pro Bereich in den Einstellungen anpassbar.
- **Automatisiertes Eval-Tool** (`benchmark/`) — Matching-Trefferquote (Top-k, MRR), RAGAS-Metriken und Robustheits-Checks.

## Architektur

**Single-Origin:** Das Backend serviert das gebaute Frontend statisch aus — ein Prozess, ein Port (`:8000`).

```
┌──────────────────────────────────────────────┐
│  FastAPI (:8000)                               │
│  ├─ /api/*        REST + SSE-Streaming         │
│  └─ /             frontend/dist (React SPA)    │
│                                                │
│  Ingestion:  Parser → Chunker → Embedder       │
│  Retrieval:  ChromaDB (Vektorsuche) → Kontext  │
│  LLM:        Ollama (lokal) | OpenAI           │
└──────────────────────────────────────────────┘
```

**Stack**

| Ebene      | Technologie |
|------------|-------------|
| Backend    | Python 3.11, FastAPI, Uvicorn |
| Vektor-DB  | ChromaDB (persistent, Collection-Prefix pro Workspace) |
| Embedding  | `intfloat/multilingual-e5-small` (sentence-transformers) |
| LLM        | Ollama (`llama3.1:8b`) — optional OpenAI |
| Frontend   | React 19, Vite, TypeScript, Tailwind |
| Eval       | RAGAS, eigenes Benchmark-Paket |

## Schnellstart

**Voraussetzungen:** Python 3.11, Node.js (für den Frontend-Build), [Ollama](https://ollama.com).

```bash
# 1. Repo klonen
git clone https://github.com/LVRCHIII/rag-betreuer-matching.git
cd rag-betreuer-matching

# 2. Ollama-Modelle laden
ollama pull llama3.1:8b
ollama pull nomic-embed-text   # optional

# 3. Frontend bauen (erzeugt frontend/dist)
cd frontend && npm install && npm run build && cd ..

# 4. Backend starten (venv, .env und data/ werden automatisch angelegt)
./start.sh
```

Danach im Browser: **http://localhost:8000** · API-Docs: **http://localhost:8000/docs**

> `start.sh` legt beim ersten Lauf ein `.venv`, kopiert `.env.example` → `.env` und erstellt die `data/`-Verzeichnisse. Konfiguration bei Bedarf in `.env` anpassen.

**Windows:** siehe `windows/install.bat` und `windows/start.bat` (bündelt venv-Setup, Abhängigkeiten und Start).

## Daten indexieren

Dokumente lassen sich per Upload-Seite hochladen — oder ein Datensatz kann per Skript eingelesen werden:

```bash
python -m scripts.ingest_lehrende "<pfad/zur/lehrenden.xlsx>" lehrende g02
```

Die saubere Ingestion erzeugt **einen kompakten Chunk pro Lehrendem** aus den Kernfeldern (Name, Professur, Forschungsgebiete, Module, Studiengänge), um Rauschen zu vermeiden.

## Konfiguration (`.env`)

| Variable | Default | Bedeutung |
|----------|---------|-----------|
| `LLM_BACKEND` | `ollama` | `ollama` oder `openai` |
| `LLM_MODEL` | `llama3.1:8b` | Sprachmodell |
| `OLLAMA_BASE_URL` | `http://localhost:11434` | Ollama-Endpoint |
| `OPENAI_API_KEY` | – | optionaler Fallback |
| `EMBEDDING_MODEL` | `intfloat/multilingual-e5-small` | Embedding-Modell |
| `CHROMA_PERSIST_DIR` | `./data/chroma` | Vektor-DB-Verzeichnis |
| `PORT` | `8000` | Server-Port |

Vollständige Referenz: siehe `.env.example`.

## Projektstruktur

```
backend/
  main.py              FastAPI-App, statisches Frontend, Startup-Hooks
  config.py            Settings (pydantic-settings + .env)
  workspaces.py        Workspace-Config & Prefix-Helfer
  ingestion/           parser · chunker · embedder
  retrieval/           vectorstore (ChromaDB) · query-Pipeline
  llm/                 client (Ollama/OpenAI) · prompts
  api/                 routes: chat · upload · collections · settings · workspaces · models
frontend/              React + Vite SPA (Chat / Collections / Upload / Settings)
benchmark/             automatisiertes Eval-/Benchmark-Tool (RAGAS + Matching-Metriken)
scripts/               Ingestion-Skripte
windows/               Windows-Installer
```

## Evaluierung

```bash
python -m benchmark.run --collection lehrende --n-matching 300 --n-ragas 100
```

Ausgabe in `benchmark/results/`: Excel (Zusammenfassung, Pro-Frage, Verteilungen) + Markdown-Summary + JSON. Details in `benchmark/README.md`.

## Weitere Dokumentation

- `SETUP.md` — ausführliche Einrichtung
- `INSTALLER.md` — Bau des gebündelten Installers
- `benchmark/README.md` — Eval-Konzept und -Aufruf

## Hinweise

- Kein zentrales `.env`, `data/` und `benchmark/results/` im Repo — sie werden lokal erzeugt (siehe `.gitignore`).
- Synthetische Testdaten sind in den Quellen als solche gekennzeichnet.
