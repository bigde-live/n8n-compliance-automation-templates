# n8n Compliance & Regulatory Automation Templates (EN / ES)

Production-ready **n8n** workflow templates powered by **[Apify Actors (`yoggu/*`)](https://apify.com/yoggu)** and the **[BIGDE Compliance Suite](https://bigde.live)** for EU Customs (ICS2 / NCTS / ASYCUDA), e-Invoicing (Peppol BIS 3.0, UAE PINT-AE, Poland KSeF), EU EPR (LUCID & SYDEREP), Maritime Sanctions KYC, Spain BOE Auctions + Catastro, and Spain CNMV IP/OIR & Short Positions.

> **Español:** Plantillas de automatización en **n8n** listas para producción conectadas a **[Actors de Apify (`yoggu/*`)](https://apify.com/yoggu)** y la **[Suite BIGDE](https://bigde.live)** para Aduanas UE (ICS2 / NCTS), Facturación Electrónica (Peppol, PINT-AE, KSeF), EPR (LUCID / SYDEREP), Sanciones Marítimas KYC, Subastas BOE + Catastro y alertas CNMV.

---

## Live SaaS & Regulatory Ecosystem

- **Universal Customs XML Bridge:** [https://customs.bigde.live](https://customs.bigde.live)
- **European Accessibility Act (EAA 2025) Auditor:** [https://eaa.bigde.live](https://eaa.bigde.live)
- **AUSTRAC AML/CTF Tranche 2 Compliance:** [https://austrac.bigde.live](https://austrac.bigde.live)
- **EU GPSR & Digital Product Passport Suite:** [https://bigde.live](https://bigde.live)
- **AgentTrustLabs MCP Security & Trust Registry (667+ Servers):** [https://agenttrustlabs.com](https://agenttrustlabs.com)
- **MCP Rug-Pull & Tool-Poisoning Sentinel:** [https://rugpull.bigde.live](https://rugpull.bigde.live)
- **EU AI Act Article 50 Provenance & C2PA Engine:** [https://aiact.bigde.live](https://aiact.bigde.live)
- **EU Cyber Resilience Act (CRA) ENISA & SBOM Hub:** [https://cra.bigde.live](https://cra.bigde.live)
- **EU Customs €3 De Minimis & IOSS Duty Calculator:** [https://duty.bigde.live](https://duty.bigde.live)
- **Odoo Human-in-the-Loop MCP Safeguard:** [https://safeguard.bigde.live](https://safeguard.bigde.live)
- **WooCommerce EU GPSR & Digital Product Passport Plugin:** [https://wordpress.org/plugins/bigde-gpsr-passport-for-woocommerce/](https://wordpress.org/plugins/bigde-gpsr-passport-for-woocommerce/)
- **Apify Compliance Actors Hub:** [https://apify.com/yoggu](https://apify.com/yoggu)

---

## Included n8n Workflows (`workflows/`)

| # | Workflow Template | Trigger | Apify Actor / Endpoint | Setup Guide |
|---|---|---|---|---|
| 1 | `workflows/boe-subastas-catastro-radar.n8n.json` | Schedule (6h) | [`yoggu/spain-boe-auctions-cadastre-enricher`](https://apify.com/yoggu/spain-boe-auctions-cadastre-enricher) | [Guide](docs/boe-subastas-catastro-radar.md) |
| 2 | `workflows/cnmv-posiciones-cortas-alertas.n8n.json` | Schedule (30m) | [`yoggu/spain-cnmv-filings-short-positions`](https://apify.com/yoggu/spain-cnmv-filings-short-positions) | [Guide](docs/cnmv-posiciones-cortas-alertas.md) |
| 3 | `workflows/eu-epr-lucid-syderep-onboarding.n8n.json` | Webhook | [`yoggu/eu-epr-lucid-syderep-verifier`](https://apify.com/yoggu/eu-epr-lucid-syderep-verifier) | [Guide](docs/eu-epr-lucid-syderep-onboarding.md) |
| 4 | `workflows/peppol-pintae-ksef-preflight.n8n.json` | Webhook | [`yoggu/einvoice-peppol-pintae-ksef-validator`](https://apify.com/yoggu/einvoice-peppol-pintae-ksef-validator) | [Guide](docs/peppol-pintae-ksef-preflight.md) |
| 5 | `workflows/shadow-fleet-imo-sanctions-kyc.n8n.json` | Webhook | [`yoggu/shadow-fleet-imo-sanctions-screener`](https://apify.com/yoggu/shadow-fleet-imo-sanctions-screener) | [Guide](docs/shadow-fleet-imo-sanctions-kyc.md) |
| 6 | `workflows/universal-customs-xml-bridge.n8n.json` | Webhook | [`yoggu/eu-ics2-stopwords-hs6-eori-validator`](https://apify.com/yoggu/eu-ics2-stopwords-hs6-eori-validator) + [`customs.bigde.live/v1/audit-transit`](https://customs.bigde.live) | [Guide](docs/universal-customs-xml-bridge.md) |
| 7 | `workflows/agenttrustlabs-mcp-drift-alert.n8n.json` | Schedule (24h) | [`agenttrustlabs.com/api/v1/verify?target=...`](https://agenttrustlabs.com/docs) + [`agenttrustlabs.com/api/v1/benchmark`](https://agenttrustlabs.com/guides/state-of-mcp-security-2027) | [Guide](docs/agenttrustlabs-mcp-drift-alert.md) |

---

## Architecture & Workflow Diagrams (Mermaid)

### 1. Scheduled Intelligence Radars (BOE Auctions & CNMV Filings)

```mermaid
flowchart LR
  A["Schedule Trigger<br/>(6h BOE / 30m CNMV)"] --> B["HTTP Request<br/>Apify Run-Sync Actor"]
  B --> C{"Condition Check<br/>Discount >= 35% / New Filing"}
  C -->|Yes| D["Slack / Discord Webhook<br/>Real-Time Alert"]
  C -->|No| E["End / No Alert"]
```

### 2. Marketplace & ERP Compliance Webhooks (EPR, e-Invoice, Customs, Maritime KYC)

```mermaid
flowchart LR
  W["ERP / Marketplace<br/>Webhook"] --> A["Apify Actor<br/>Run-Sync Validation"]
  A --> G{"Compliance Gate<br/>Pass / Critical Hit?"}
  G -->|Pass| OK["Respond 200 OK<br/>Approved / Valid XML"]
  G -->|Fail / Critical| ERR["Respond 422 or<br/>Slack Compliance Desk Alert"]
  A -.->|Customs Bridge| CB["https://customs.bigde.live/v1/audit-transit<br/>T1 Transit & Double-Duty Audit"]
```

---

## Quick Start (EN / ES)

### English
1. **Import Workflow:**
   - In n8n, open **Workflows → Import from File** and select any `.n8n.json` file from `workflows/`.
2. **Connect Native Credentials:**
   - Attach an **HTTP Bearer Auth** credential (your Apify API token) to the Apify HTTP Request node (not required for the AgentTrustLabs template).
   - Connect your native **Slack** and **Telegram** credentials to the alert nodes and update the configuration Set node (`slack_channel`, `telegram_chat_id`, targets/watchlist).
3. **Test & Activate:**
   - Click **Execute Workflow** to test with the preloaded sample/live data and toggle the workflow **Active**.

### Español
1. **Importa el Workflow:**
   - En n8n, ve a **Workflows → Import from File** y selecciona cualquiera de los archivos `.n8n.json` de `workflows/`.
2. **Conecta Credenciales Nativas:**
   - Asocia una credencial **HTTP Bearer Auth** (tu token de API de Apify) al nodo HTTP Request de Apify (no hace falta en la plantilla de AgentTrustLabs).
   - Conecta tus credenciales nativas de **Slack** y **Telegram** en los nodos de alerta y ajusta el nodo Set de configuración.
3. **Prueba y Activa:**
   - Pulsa **Execute Workflow** para probar con los datos de ejemplo/en vivo y activa el workflow.

---

## License

MIT License — see [LICENSE](LICENSE).
