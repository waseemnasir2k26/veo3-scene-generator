# Veo-3 Scene Generator

A browser app that turns a short scene brief into a structured shot list and a copy-ready prompt for Google Veo 3. You give duration, scene type, mood and location; it returns an act and shot plan with timings, camera, lighting and sound cues.

## How it works

- The app calls the OpenAI chat API (`gpt-4o`) from your browser with a five-layer prompt: system role, Veo-3 best practices, scene architecture (acts, shots, timing), per-shot metadata, strict JSON output.
- Output tabs: storyboard, prompt, raw JSON.
- You paste your own OpenAI API key. It is kept in memory only, sent straight to OpenAI, and cleared after the request. There is no backend and nothing is written to storage.

## Run it

```bash
npm install
npm run dev
npm run build     # static output in dist/
```

Stack: React 18, TypeScript, Vite 5, Tailwind.

## Limits

- Needs an OpenAI key and spends OpenAI credits per generation.
- It writes prompts for Veo 3; it does not call Veo or render video.
- Prompt rules (shot lengths, pacing) are the author's heuristics, not a Google specification.
- No tests in the repo, and no license file yet.

For you if: you plan multi-shot Veo 3 videos and want a consistent, structured way to draft them.

---

Need this wired into your business? SkynetLabs builds voice agents, n8n back offices and sites that convert → https://skynetjoe.com
Contact: waseem@skynetjoe.com
