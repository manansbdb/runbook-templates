<p align="center">
  <img src="docs/banner.svg" alt="Runbook Templates banner" width="100%" />
</p>

<h1 align="center">runbook-templates</h1>

<p align="center">
  <strong>EN</strong> Incident and operations runbook templates<br/>
  <strong>PT</strong> Templates de runbook de incidentes e operações
</p>

<p align="center">
  <a href="https://github.com/manansbdb/runbook-templates/blob/main/LICENSE"><img src="https://img.shields.io/badge/license-MIT-22c55e?style=for-the-badge" alt="MIT" /></a>
  <img src="https://img.shields.io/badge/lang-EN%20%7C%20PT-3b82f6?style=for-the-badge" alt="EN PT" />
  <img src="https://img.shields.io/badge/Runbooks-f97316?style=for-the-badge" alt="Runbooks" />
  <a href="#support--apoio"><img src="https://img.shields.io/badge/donate-BTC-f59e0b?style=for-the-badge" alt="Donate BTC" /></a>
</p>

---

## What it does / Para que serve

| English | Português |
|---------|-----------|
| Incident and operations runbook templates. | Templates de runbook de incidentes e operações. |
| Free templates/checklists you copy into your own docs — no paid services. | Templates/checklists gratuitos para copiares — sem serviços pagos. |

```mermaid
flowchart LR
  A["🚨 Incident"] --> B["📘 Incident runbook"]
  C["🛠️ Day-2 ops"] --> D["📗 Service runbook"]
  B --> E["✅ Mitigate / resolve"]
  D --> F["✅ Steady operations"]
  style A fill:#ef4444,stroke:#b91c1c,color:#fff
  style B fill:#f97316,stroke:#c2410c,color:#fff
  style C fill:#3b82f6,stroke:#1d4ed8,color:#fff
  style D fill:#0ea5e9,stroke:#0369a1,color:#fff
  style E fill:#22c55e,stroke:#15803d,color:#fff
  style F fill:#22c55e,stroke:#15803d,color:#fff
```

---

## Install / Instalação

### 1) Clone / Clona

```bash
git clone https://github.com/manansbdb/runbook-templates.git
cd runbook-templates
```

### 2) Copy a template / Copia um template

```bash
cp templates/incident-runbook.md /path/to/your-docs/RUNBOOK-incident.md
cp templates/service-runbook.md /path/to/your-docs/RUNBOOK-service.md
# optional filled example
cp examples/api-latency-example.md /path/to/your-docs/
```

### Requirements / Requisitos

- `git`
- No runtime dependencies

---

## Quick start / Início rápido

```bash
git clone https://github.com/manansbdb/runbook-templates.git
cd runbook-templates
cp templates/incident-runbook.md ./MY-INCIDENT-RUNBOOK.md
```

---

## Contents / Conteúdos

| Path | Purpose / Função |
|------|------------------|
| `templates/incident-runbook.md` | Incident response / Resposta a incidentes |
| `templates/service-runbook.md` | Day-2 ops / Operações day-2 |
| `examples/api-latency-example.md` | Filled example / Exemplo preenchido |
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
