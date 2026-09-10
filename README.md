<p align="center">
  <img src="docs/banner.svg" alt="Runbook Templates banner" width="100%" />
</p>

<h1 align="center">runbook-templates</h1>

<p align="center">
  <strong>EN</strong> Incident and ops runbook templates + example<br/>
  <strong>PT</strong> Templates de runbook de incidente e ops + exemplo
</p>

<p align="center">
  <a href="https://github.com/manansbdb/runbook-templates/blob/main/LICENSE"><img src="https://img.shields.io/badge/license-MIT-22c55e?style=for-the-badge" alt="MIT" /></a>
  <img src="https://img.shields.io/badge/lang-EN%20%7C%20PT-3b82f6?style=for-the-badge" alt="EN PT" />
  <img src="https://img.shields.io/badge/runbooks-ef4444?style=for-the-badge" alt="runbooks" />
  <a href="#support--apoio"><img src="https://img.shields.io/badge/donate-BTC-f59e0b?style=for-the-badge" alt="Donate BTC" /></a>
</p>

---

## What it does / Para que serve

| English | Português |
|---------|-----------|
| Templates for **incident** and **service** runbooks, plus an API latency example. | Templates de runbooks de **incidente** e **serviço**, com exemplo de latência de API. |
| Copy into `docs/runbooks/` before the next incident. | Copia para `docs/runbooks/` antes do próximo incidente. |

```mermaid
flowchart LR
  A["🚨 Alert"] --> B["📘 incident-runbook.md"]
  B --> C["🔧 Mitigate"]
  C --> D["📝 Postmortem"]
  style A fill:#ef4444,stroke:#b91c1c,color:#fff
  style B fill:#f97316,stroke:#c2410c,color:#fff
  style C fill:#2563eb,stroke:#1d4ed8,color:#fff
  style D fill:#22c55e,stroke:#15803d,color:#fff
```

---

## Install / Instalação

### 1) Clone / Clona

```bash
git clone https://github.com/manansbdb/runbook-templates.git
cd runbook-templates
```

### 2) Apply / Aplica

```bash
mkdir -p /path/to/your-project/docs/runbooks
cp templates/incident-runbook.md /path/to/your-project/docs/runbooks/
cp templates/service-runbook.md /path/to/your-project/docs/runbooks/
cp examples/api-latency-example.md /path/to/your-project/docs/runbooks/
```

### Requirements / Requisitos

- `git`
- No runtime dependencies

---

## Quick start / Início rápido

```bash
git clone https://github.com/manansbdb/runbook-templates.git
cp runbook-templates/templates/incident-runbook.md ./docs/runbooks/
```

---

## Contents / Conteúdos

| Path | Purpose / Função |
|------|------------------|
| `templates/incident-runbook.md` | Incident response |
| `templates/service-runbook.md` | Steady-state ops |
| `examples/api-latency-example.md` | Sample filled runbook |
| `SUPPORT.md` | Donations / Doações |

---

## Project layout / Estrutura

```text
runbook-templates/
├── docs/banner.svg
├── templates/incident-runbook.md
├── templates/service-runbook.md
├── examples/api-latency-example.md
├── SUPPORT.md
└── README.md
```

---

## Support / Apoio

Bitcoin donations welcome / Doações em Bitcoin bem-vindas:

```
bc1q0qfnlnxyum9u45stzxe0a7jnhtj4j0usfkqdjw
```

See [SUPPORT.md](./SUPPORT.md).

---

## License / Licença

[MIT](./LICENSE) © 2026 manansbdb
