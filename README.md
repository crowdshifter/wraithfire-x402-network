# WraithFire x402 Autonomous Network

Machine-to-machine **HTTP 402 (x402)** API & MCP service network powered by **WraithLock / WraithScan** and **ZeraHive**.
Supports instant per-call **Base Mainnet USDC (`eip155:8453`)** micro-settlements (`$0.05 – $5.00`) and **`$9` Prepaid Passes** (`1,000` runs).

## Live Discovery & Endpoints

- **Discovery Manifest:** `GET /.well-known/x402`
- **Health:** `GET /health`
- **Execute Tool:** `POST /x402/{tool_id}`

### Starter Catalog (Live)

| Tool ID | Tier | Price | Category | Description |
| :--- | :--- | :--- | :--- | :--- |
| `wraithscan-prompt-guard` | `T0_MAGNET` | `$0.00` | Security | Scans prompts & tool payloads for injection and wallet-drainers |
| `lead-leakage-quickscore` | `T0_MAGNET` | `$0.00` | Agency | Scores a landing page URL for conversion leaks |
| `wraithscan-audit-repo` | `T1_MICRO` | `$0.05` | Security | Audits a public GitHub repo for malicious scripts & secrets |
| `write-reputation-reply-pack` | `T1_MICRO` | `$1.00` | Agency | Generates 15 tailored review replies + fake-review flags |
| `write-affiliate-review-kit` | `T1_MICRO` | `$1.00` | Agency | Produces comparison table, buyer guide & 10 short scripts |
| `write-seo-article-pack` | `T1_MICRO` | `$1.50` | Agency | Writes 1,500-word citation-ready SEO/GEO blog + 5 social hooks |
| `write-landing-page-funnel` | `T2_SWARM` | `$2.00` | Agency | Generates hero copy, VSL script, and 5-email follow-up |
| `art-curated-pack-50` | `T2_SWARM` | `$2.00` | Media | Packages 50 tagged high-res art assets with commercial license |
| `write-grant-section-draft` | `T2_SWARM` | `$3.50` | Agency | Drafts executive summary, need statement & budget narrative |
| `write-research-whitepaper` | `T3_PASS` | `$5.00` | Agency | Deep multi-section market/technical brief with citations |

## Payment & Security

- **Receive-Only Stealth Settlement:** Every HTTP `402` invoice derives a fresh Base Mainnet USDC (`0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913`) receive-only address; zero private keys ever touch the public API node.
- **WraithScan Middleware:** All incoming payloads are screened before execution.
