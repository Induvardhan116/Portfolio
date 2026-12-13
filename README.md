# Induvardhan Reddy Panuganti — Portfolio

Static interactive portfolio for **Induvardhan Reddy Panuganti** (`Induvardhan116/Portfolio`), showcasing work across **Cybersecurity**, **AI/ML**, and **GPU Systems**.

## Highlights

- **Zero-Build Static Architecture**: Single-file HTML5 site (`index.html`) using Tailwind CSS CDN, Google Fonts (`Inter` and `JetBrains Mono`), inline SVG architecture diagrams, and dark/light theme support.
- **Interactive Project Presentations**: Filterable and searchable project showcase with modal architecture breakdowns, pipeline stages, and benchmark visualizations covering:
  - **AetherWorld** — Latent dynamics world model & GPU-accelerated MPC toolkit with fused `@triton.jit` CUDA rollouts (`8.07x` T4 Triton speedup).
  - **Sentriq** — Multi-tenant cybersecurity SaaS with web posture, repo SAST/SCA, OWASP API Top 10, and IAM scanners (`317` automated tests).
  - **AutoImmune** — Closed-loop Cilium Tetragon eBPF runtime defense & LLM patch synthesizer (`4.8s` containment-to-patch).
  - **ThreatLens** — CISA KEV vulnerability prioritization, CVE knowledge graph, and 100% browser-local log triage workbench.
  - **IncidentGraph** — Lateral movement detection with NetworkX & Graph Isolation Forest mapped to MITRE ATT&CK.
  - **Multi-Domain Advice Aggregator**, **HireMatch-AI**, and **Orbix Intelligence**.
- **Automated Deployment**: GitHub Actions workflow (`.github/workflows/deploy-pages.yml`) automatically deploys `main` to GitHub Pages.

## Local Preview

Since the site is pure static HTML/CSS/JS with no build step, you can preview it directly or serve it over HTTP:

```powershell
# Python 3 built-in HTTP server
python -m http.server 8080
```

Then open `http://localhost:8080` in your browser. Alternatively, open `index.html` directly in any modern browser.

## Deployment

Pushing to `main` (or triggering the **Deploy to GitHub Pages** workflow manually via `workflow_dispatch`) publishes the site via GitHub Pages.
