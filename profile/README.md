# FormaTeX

**LaTeX platform for developers.** REST API, browser editor, and AI that fixes compilation errors — no TeX Live, no Docker, no infrastructure.

---

## Quick Start

```bash
curl -X POST https://api.formatex.io/v1/compile \
  -H "X-API-Key: fx_your_key" \
  -H "Content-Type: application/json" \
  -d '{"latex": "\\documentclass{article}\\begin{document}Hello, PDF.\\end{document}"}' \
  --output output.pdf
```

Free tier at [formatex.io](https://formatex.io) — no credit card required.

---

## SDKs & Integrations

| Repository | Description | Language |
|---|---|---|
| [npm-sdk](https://github.com/formatexio/npm-sdk) | Official Node.js / TypeScript SDK | TypeScript |
| [python-sdk](https://github.com/formatexio/python-sdk) | Official Python SDK | Python |
| [github-action](https://github.com/formatexio/github-action) | Compile LaTeX in CI/CD pipelines | YAML |
| [zapier-app](https://github.com/formatexio/zapier-app) | Zapier integration | — |
| [n8n-nodes-formatex](https://github.com/formatexio/n8n-nodes-formatex) | n8n automation node | TypeScript |

---

## What FormatEx Does

- **REST API** — POST LaTeX, GET a PDF. Four engines: pdflatex, xelatex, lualatex, latexmk.
- **Smart Compile** — auto-detects the right engine, auto-fixes LLM-generated LaTeX errors.
- **Browser Editor** — collaborative LaTeX editor with real-time preview and AI assistance.
- **Templates** — define a LaTeX template with variables, send JSON, receive a typeset PDF.
- **Async Queue + Webhooks** — fire-and-forget compilation for large documents.

---

## Links

[Website](https://formatex.io) · [Documentation](https://formatex.io/docs) · [API Reference](https://formatex.io/docs/api) · [Status](https://formatex.io/status) · [Dashboard](https://app.formatex.io)
