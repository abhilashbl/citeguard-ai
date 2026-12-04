# CiteGuard AI: RAG Hallucination & Grounding Verifier

**A practical, open-source RAG sandbox that shows its evidence, checks claims sentence by sentence, and abstains when retrieval is too weak.**

[![Next.js](https://img.shields.io/badge/Next.js-14-black?logo=next.js)](https://nextjs.org/) [![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/) [![License: Apache-2.0](https://img.shields.io/badge/License-Apache--2.0-blue.svg)](LICENSE)

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new)

## Table of Contents

- [Overview](#overview)
- [Key Features](#key-features)
- [Tech Stack](#tech-stack)
- [Installation](#installation)
- [API Integration](#api-integration)
- [Usage Guide](#usage-guide)
- [Contributing](#contributing)
- [License](#license)
- [Acknowledgments](#acknowledgments)

## Overview

CiteGuard AI is a full-stack Next.js App Router application for inspecting retrieval-augmented generation (RAG) behavior. Ask a question against an included technical corpus, inspect the ranked passages, see citations next to answer sentences, and tune a confidence guardrail that abstains when the evidence is weak.

The demo runs without credentials. It uses an in-memory hybrid retriever and deterministic extractive answer mode by default. Optionally set a server-side Groq key for model-generated answers; if that request fails, CiteGuard falls back to the deterministic engine. Custom text notes are kept in the browser's local storage and included in API requests from that browser. There is no persistent server database or file-upload pipeline.

> **Verifier scope:** sentence checks use citation presence and lexical overlap with retrieved evidence. This is an interpretable heuristic, not a natural-language entailment proof. Use human review or a stronger entailment model for high-stakes decisions.

## Key Features

1. 🧪 **Interactive RAG hallucination sandbox**
   - Search seeded technical material and browser-local notes.
   - Inspect ranked passages, retrieval scores, and query-term highlights.
   - Review inline source IDs and sentence-level **Grounded** / **Unsupported** labels.
2. 🛡️ **Weak-retrieval abstention guard**
   - Tune the minimum confidence threshold in the playground or benchmark.
   - Automatically abstain instead of answering when retrieval confidence is too low.
   - Expose the threshold and confidence so the decision is inspectable.
3. 📊 **Stress-test benchmark**
   - Run 12 fixed in-domain and out-of-domain queries in one click.
   - Compare grounding, safe abstention, false answer, and false abstention rates.
   - Filter cases and export a JSON or Markdown scorecard.
4. 📚 **Knowledge-base manager**
   - Browse and search the preloaded technical corpus.
   - Add or remove text notes stored in the current browser profile.
   - Pass custom notes to retrieval without a database or API key.
5. 🔌 **Optional Groq generation with deterministic fallback**
   - Keep the Groq credential on the server in an environment variable.
   - Use source-constrained prompting, a request timeout, and automatic local fallback.
6. 🌗 **Product-style interface**
   - Responsive split-pane evidence view, confidence gauge, dark/light theme, and toast alerts.
   - Accessible labels, keyboard shortcut (`Ctrl/Cmd + Enter`), and compact status states.

## Tech Stack

- **Frontend:** React 18, TypeScript, Tailwind CSS, shadcn/ui-compatible local primitives, Lucide icons, `next-themes`.
- **Next.js API Routes:** App Router route handlers for retrieval, answer verification, and benchmark execution.
- **Retrieval & Verification Engine:** in-memory BM25, TF-IDF weighted cosine similarity, hybrid ranking, citation-aware sentence checks, confidence thresholding, deterministic mock answers.
- **Optional model provider:** Groq OpenAI-compatible chat completions API. No key is required for the default mode.
- **Deployment:** Vercel Node.js functions; no database, external vector service, or build-time secret required.

## Installation

### Prerequisites

- Node.js 18.17 or newer (Node.js 20 LTS recommended)
- npm 9 or newer
- Optional: a Groq API key for model-generated answers

### Clone

```bash
git clone https://github.com/<your-username>/citeguard-ai.git
cd citeguard-ai
```

### Install

```bash
npm install
```

### Configure `.env.example`

Copy the sample file and optionally add a Groq key:

```bash
cp .env.example .env.local
```

```dotenv
# Leave blank to use the deterministic local engine.
GROQ_API_KEY=
GROQ_MODEL=llama-3.3-70b-versatile
```

Never expose `GROQ_API_KEY` in a `NEXT_PUBLIC_` variable or commit `.env.local`.

### Local Run

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000). For a production build:

```bash
npm run lint
npm run build
npm start
```

### Vercel Deploy

1. Push this repository to GitHub, then import it from the [Vercel New Project page](https://vercel.com/new).
2. Keep the detected **Next.js** framework preset and default build command (`next build`).
3. Deploy without environment variables for the ready-to-use deterministic demo. To enable Groq, add `GROQ_API_KEY` (and optionally `GROQ_MODEL`) in **Project → Settings → Environment Variables**, then redeploy.

The repository includes a Vercel deploy button at the top of this README. Vercel preview and production deployments both use the same API routes. Custom knowledge-base entries are browser-local, so they are not shared between users or devices.

## API Integration

All routes accept JSON `POST` requests and return JSON with `Cache-Control: no-store`. Custom `documents` are optional and limited to 100 items, 12,000 characters per item; requests accept up to 2,000 characters of query text.

### `POST /api/retrieve`

Request:

```json
{
  "query": "How does RAG reduce unsupported answers?",
  "threshold": 0.24,
  "method": "hybrid",
  "documents": []
}
```

`method` may be `hybrid`, `bm25`, or `cosine`. Response includes ranked `chunks`, `confidence`, `queryCoverage`, `threshold`, and `abstain`.

### `POST /api/verify`

Request: `{ "query": "What is BM25?", "threshold": 0.24, "documents": [] }`.

Response includes `answer`, sentence `status` and citations, `retrieval`, `confidence`, `abstained`, provider `mode` (`groq`, `mock`, or `abstain`), and `latencyMs`.

### `POST /api/benchmark`

Request: `{ "threshold": 0.24, "documents": [] }`.

Response includes aggregate `summary` metrics and the 12 labeled `rows` with each query, decision, confidence, answer, and sources.

Malformed JSON and invalid content types return a structured `{ "error": "..." }` response with an appropriate 4xx status. These demo routes have no authentication or rate limiting; add both before exposing them as a multi-tenant production service.

## Usage Guide

1. Open **RAG playground**, choose an example or enter a question, and run verification.
2. Adjust **Abstention threshold** to make the guard more or less conservative.
3. Read the answer's per-sentence status, then select passages in the evidence pane to inspect source text and highlighted query terms.
4. Open **Knowledge base** to add text notes. Notes stay in the current browser's local storage and are included in that browser's retrieval requests.
5. Open **Benchmark lab**, run the 12-case suite, filter cases, and export JSON or Markdown.
6. Add `GROQ_API_KEY` only if you want model-generated wording. The app still works without it or if the provider call fails.

## Contributing

Contributions are welcome. Open an issue for substantial changes, then submit a pull request with a concise explanation and screenshots for interface changes. Keep provider secrets server-only, preserve deterministic no-key behavior, and include both answerable and out-of-domain examples when changing retrieval or abstention logic.

## License

Distributed under the Apache License 2.0. See [LICENSE](LICENSE).

## Acknowledgments

- The Next.js team for the App Router and server route handlers.
- Groq for an optional OpenAI-compatible inference API.
- The open-source RAG, retrieval, and evaluation community for practical grounding patterns.
