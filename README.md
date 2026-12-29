# ScamShield Jobs — Final Live Demo

A browser-based job-scam screening demo. The app combines a weighted rule engine, heuristic ML-style score, domain checks, OCR-assisted text extraction, PII masking, local scan history, and a Gemini-compatible AI Copilot integration point with a local fallback.

## Project structure

```text
scamshield-jobs-final/
├── index.html
├── README.md
└── .gitignore
```

## Run locally in VS Code

1. Extract the project ZIP.
2. Open the `scamshield-jobs-final` folder in VS Code.
3. Install the **Live Server** extension (or use another static HTTP server).
4. Right-click `index.html` and choose **Open with Live Server**.

You can also open `index.html` directly in a modern browser. A local HTTP server is recommended for a more consistent development experience.

The application loads Tailwind CSS, Three.js, Tesseract.js, and the Inter font from public CDNs, so an internet connection is needed for those libraries. Scan history is stored in the browser's `localStorage` on that device.

## Push to GitHub

Open the VS Code terminal in the project folder and run:

```bash
git init
git add .
git commit -m "Initial ScamShield Jobs live demo"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/scamshield-jobs-final.git
git push -u origin main
```

Replace the remote URL with your own GitHub repository URL. If the repository already has a remote, check it with `git remote -v` rather than adding a duplicate.

## Gemini API configuration

Inside `fetchAiCopilotInsights`, the API key is intentionally blank:

```js
const apiKey = "";
```

No secret is bundled in this repository. With the key blank, the application uses its built-in local Copilot fallback and does not attempt a Gemini request.

For deployment with live Gemini responses, **do not put a private API key in this client-side file**. Add a backend endpoint/proxy that reads the key from a server-side environment variable, validates requests, applies rate limits, and returns the structured JSON expected by the UI. The browser should call that endpoint instead of calling Gemini with a key embedded in the page.

## Notes

- The scam score is a demo heuristic, not a guarantee that a job or employer is legitimate.
- Domain checks are format/shortener heuristics; they do not perform authoritative DNS, WHOIS, certificate, or company verification.
- OCR quality depends on image clarity and the language selected in Tesseract.js.
- PII masking is a best-effort client-side convenience. Review extracted text before sharing it.
- Recent scans and repeat-scam memory remain local to the browser and can be cleared with **Clear History**.
