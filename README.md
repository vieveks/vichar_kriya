# Vichar Kriya

**AI-powered desktop agent — watches your screen, understands your context, takes action.**

Vichar Kriya is the desktop sibling of [VicharAI](https://github.com/vieveks/VicharAI). Where VicharAI coaches you through games, Vichar Kriya coaches (and acts) across your entire desktop — IDE, browser, design tools, terminals, and more.

---

## What it does

- **Watches**: Captures your screen periodically or on demand
- **Understands**: Sends frames to a VLM to extract current app context (file open, error visible, current task, etc.)
- **Advises**: Generates contextual suggestions via LLM — next steps, shortcuts, corrections
- **Acts** *(with your confirmation)*: Executes suggested actions via keyboard/mouse automation

---

## Architecture

```
Electron shell (frontend/)
  └─ React overlay (frontend/src/)
        └─ useExplain hook → POST /explain → local FastAPI (backend/)
                                                  ├─ screen capture (mss)
                                                  ├─ app context extraction (VLM)
                                                  ├─ advice generation (LLM)
                                                  └─ action execution (pyautogui) ← new
              POST /auth/* → cloud FastAPI (cloud_backend/) → Supabase (shared with VicharAI)
```

---

## App Adapters

| Adapter | Context extracted |
|---|---|
| `vscode` | Open file, visible errors, current function, language |
| `browser` | URL, page title, visible content summary |
| `figma` | Selected layer, design context |
| `terminal` | Last command, error output |
| `generic_desktop` | Active window title + screen summary |

---

## Key differences from VicharAI

| | VicharAI | Vichar Kriya |
|---|---|---|
| Target | Gamers (FPS/RTS/Chess) | Developers, designers, knowledge workers |
| Input tracking | Screen only (anti-cheat safe) | Screen + keyboard/mouse context |
| Action execution | None | Yes — pyautogui, user-confirmed |
| Adapters | Game-specific | App/workflow-specific |
| Anti-cheat | Required | Not applicable |

---

## Shared infrastructure

Both products use the **same Supabase project**:
- Auth (`auth.users`, `profiles`)
- Billing (Stripe via `cloud_backend/billing/`)
- Model providers (OpenAI, Anthropic, Gemini, Ollama)

Vichar Kriya adds its own `desktop_events` table for training data.

---

## Setup

```bash
# Python backend
cd backend
pip install -r requirements.txt
uvicorn main:app --port 8765

# Electron frontend
cd frontend
npm install
npm run dev
```

Requires a `.env` with `OPENAI_API_KEY` / `ANTHROPIC_API_KEY` or local Ollama.

---

## Status

Early development. Core pipeline being scaffolded from VicharAI v1.3.0.

Roadmap:
- [ ] Core screen capture + VLM extraction loop
- [ ] VSCode adapter
- [ ] Browser adapter
- [ ] Action execution layer (pyautogui, user-confirmed)
- [ ] Overlay UI (fork of VicharAI overlay)
- [ ] Auth + billing integration (shared Supabase)
- [ ] `desktop_events` training data pipeline
