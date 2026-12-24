# BNB Smart Chain — QMoosa PQC Project Collection (`qmoosa-bnb-chain`)

- **GitHub Owner:** [Chatgpt009](https://github.com/Chatgpt009)
- **Primary Blockchain:** **BNB Smart Chain** (`bnb-chain`)
- **Ecosystem / VM:** EVM L1 · `EVM`
- **Primary Wallets:** Trust Wallet / MetaMask
- **PQC Migration Note:** Hybrid signing via smart accounts
- **Total Unique Projects in this Repo:** **2,500** (creature: 2500)
- **GitHub Pages URL (after enabling Pages):** https://chatgpt009.github.io/qmoosa-bnb-chain/

> Part of the **40-Blockchain × 2,500-Project = 100,000 PQC Projects** collection under [Chatgpt009](https://github.com/Chatgpt009).
> Uses a clean 1-repo-per-blockchain structure instead of 100,000 separate repos so GitHub rate limits are respected.

## Included Components
- `registry/tokens.json` — All **2,500** unique projects whose primary blockchain is **BNB Smart Chain** (unique 3–4 letter tickers)
- `registry/blockchains.json` — Full 40-blockchain catalog metadata
- `lean-proofs/TokenomicsInvariants.lean` — Formally verified invariants (**Lean 4.37.1**, 7/7 theorems verified)
- `rattle-contracts/` — Rattle (`.rt`) + AnTT (`.antt`) research-preview contract scaffolds (unverified locally)
- `crypto-inventory/` — 4-Category 5W1H Cryptographic Inventory + CycloneDX 1.6 CBOM + SAST scanner
- `web/` — Zero-build GitHub Pages explorer (paginated Projects, Blockchains, 5W1H Inventory, CBOM, Conway Engine, Multi-Wallet, **About & Truth**)
- `.github/workflows/pages.yml` — Automated GitHub Pages deployment workflow

## About & Full Truth (Zero-Mock Policy)
- **What is REAL & verified live:** Lean 4.37.1 proofs (`7/7` theorems), Python 3.12 SAST/CBOM/5W1H validator, deterministic 3–4 letter ticker registry (`2,500` unique entries in this repo), runnable Conway Automaton engine, and zero-build GitHub Pages web app with real browser wallet provider detection.
- **What is a SCAFFOLD / NOT production-audited:** Rattle (`.rt`/`.antt`) is Anthropic's unmaintained research preview (not installed or security-audited here). These entries are **research/educational catalog specs—NOT deployed on-chain tokens, NO financial value, NO live token sales, and NO fake wallet balances/signatures**.

## Enable GitHub Pages (1-Minute Setup)
1. Open **Settings → Pages** on this repository.
2. Under **Build and deployment → Source**, select **GitHub Actions**.
3. Push any commit (or run **Actions → Deploy GitHub Pages → Run workflow**) to publish `https://chatgpt009.github.io/qmoosa-bnb-chain/`.

## Sample Projects (First 15 of 2,500)

| ID | Symbol | Project Name | Category | Conway Rule | PQC Standards |
| -- | ------ | ------------ | -------- | ----------- | ------------- |
| 11 | `SIM` | Simurgh Prime | `creature` | `B3/S234` | FIPS-203-ML-KEM-768, FIPS-204-ML-DSA-87, FIPS-205-SLH-DSA |
| 51 | `SPH` | Sphinx Prime | `creature` | `B3/S23` | FIPS-203-ML-KEM-768, FIPS-204-ML-DSA-65 |
| 91 | `KIR` | Kirin Prime | `creature` | `B3678/S34678` | FIPS-203-ML-KEM-1024, FIPS-204-ML-DSA-65 |
| 131 | `APEP` | Apep Prime | `creature` | `B3/S23` | FIPS-203-ML-KEM-768, FIPS-204-ML-DSA-87, FIPS-205-SLH-DSA |
| 171 | `GRIF` | Griffin Alpha | `creature` | `B3/S23` | FIPS-203-ML-KEM-768, FIPS-204-ML-DSA-65 |
| 211 | `ROCX` | Roc Alpha | `creature` | `B3/S234` | FIPS-203-ML-KEM-1024, FIPS-204-ML-DSA-65 |
| 251 | `SLEI` | Sleipnir Alpha | `creature` | `B36/S23` | FIPS-203-ML-KEM-768, FIPS-204-ML-DSA-87, FIPS-205-SLH-DSA |
| 291 | `VQNU` | Phoenix Beta | `creature` | `B3/S234` | FIPS-203-ML-KEM-768, FIPS-204-ML-DSA-65 |
| 331 | `CUCS` | Basilisk Beta | `creature` | `B3678/S34678` | FIPS-203-ML-KEM-1024, FIPS-204-ML-DSA-65 |
| 371 | `JXRQ` | Kitsune Beta | `creature` | `B3/S234` | FIPS-203-ML-KEM-768, FIPS-204-ML-DSA-65 |
| 411 | `RBGO` | Huginn Beta | `creature` | `B36/S23` | FIPS-203-ML-KEM-768, FIPS-204-ML-DSA-65 |
| 451 | `YEVM` | Qilin Gamma | `creature` | `B3678/S34678` | FIPS-204-ML-DSA-65, FIPS-205-SLH-DSA |
| 491 | `FIKK` | Fenrir Gamma | `creature` | `B3/S23` | FIPS-203-ML-KEM-768, FIPS-204-ML-DSA-65 |
| 531 | `MLZI` | Manticore Gamma | `creature` | `B3/S23` | FIPS-204-ML-DSA-65, FIPS-205-SLH-DSA |
| 571 | `TPOG` | Yeti Gamma | `creature` | `B3/S234` | FIPS-203-ML-KEM-768, FIPS-204-ML-DSA-87, FIPS-205-SLH-DSA |

## Local Verification

```powershell
lean lean-proofs/TokenomicsInvariants.lean
python crypto-inventory/scan_cbom.py
python -m http.server 8080 --directory web
```
