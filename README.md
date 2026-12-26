# AI Mastery in 30 Days

Client-side 30-day AI engineering study portal built in React and TypeScript covering RAG, MCP, Ollama, and LLM security.

## What It Does

- **30-Day AI Curriculum (`src/data/curriculum.ts`):** Covers LLM fundamentals, structured prompting, multimodal tooling, RAG pipelines, Model Context Protocol (MCP), agents, local Ollama inference, and OWASP LLM security across four tracks (`Foundations`, `Multimodal`, `Advanced`, `Agents & Security`).
- **Interactive AI Lab (`src/components/InteractiveLab.tsx`, `src/lib/aiLabEngine.ts`):** Runs four client-side tools in the browser:
  - **Prompt Builder & Linter:** P.C.T.F. composer with Zero-Shot, Few-Shot, Chain-of-Thought, Tree-of-Thoughts, and ReAct templates plus static quality scoring.
  - **Token, Cost & VRAM Lab:** Deterministic BPE-style subword inspector, 30-day API cost calculator, and Ollama GGUF VRAM estimator (`Q4`, `Q8`, `FP16`).
  - **RAG Chunk & Retrieval Simulator:** Configurable chunk size/overlap splitter with live TF-IDF cosine similarity ranking.
  - **Prompt Injection Red-Team Lab:** OWASP LLM01 static analyzer for overrides, delimiter breakouts, jailbreaks, and secret/PII leaks with XML-delimited prompt hardening.
- **Per-Day Quizzes & Study Journal (`src/components/DayQuiz.tsx`, `src/components/DayJournal.tsx`):** Includes 30 multiple-choice engineering questions (`src/data/quizzes.ts`) and per-day study notes persisted in `localStorage` with Markdown (`.md`) export.
- **Fast Navigation:** Supports keyword/tag search, category and completion filters, `?day=N` deep-links, and `Alt+Left` / `Alt+Right` keyboard stepping.

## Tech Stack & Structure

- **Frontend:** React 19, TypeScript 5.8, Vite 6, Tailwind CSS 4 (`@tailwindcss/vite`), `lucide-react`, `motion`, `react-markdown`
- **Testing & Hosting:** `tsx` test runner (`tests/aiLabEngine.test.ts`), Netlify static build (`dist/`) via `netlify.toml`

| Path | Purpose |
| :--- | :--- |
| `src/App.tsx` | Study portal layout, filtering, and keyboard/URL day routing |
| `src/components/` | `InteractiveLab`, `DayQuiz`, `DayJournal`, `OnboardingModal`, `SupportFooter` |
| `src/data/` | 30-day `curriculum.ts` modules and `quizzes.ts` question bank |
| `src/lib/aiLabEngine.ts` | Client-side prompt linter, BPE/VRAM estimators, RAG TF-IDF, and OWASP analyzer |
| `public/` | Static icons, `ai.txt`, `manifest.json`, `robots.txt`, `sitemap.xml`, `_redirects` |
| `tests/aiLabEngine.test.ts` | Unit tests for the client-side AI lab engine |

## Quickstart

```bash
git clone https://github.com/1nc0gn30/AI-Mastery-In-30-Days.git
cd AI-Mastery-In-30-Days
npm install
npm run dev
```

The Vite dev server runs on `http://localhost:3000`.

### Verification & Build

```bash
npm run lint    # TypeScript type-check (tsc --noEmit)
npm test        # Run tests/aiLabEngine.test.ts via tsx
npm run build   # Build production bundle into dist/
npm run preview # Preview the production build locally
```

---

Engineered by Neal Frazier Tech ([@1nc0gn30](https://github.com/1nc0gn30)) • [NullAI Platform](https://nullai.tech)

---

**Ecosystem:** [nullai.tech](https://nullai.tech) · [zoth.tech](https://zoth.tech) · [1nc0gn30.si](https://1nc0gn30.si) · [nealfrazier.tech](https://www.nealfrazier.tech)
