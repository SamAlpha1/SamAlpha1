<p align="center">
  <img src="./assets/profile-banner.svg" width="100%" alt="SamAlpha1 — security engineering, AI agent safety, and Web3 infrastructure">
</p>

<p align="center">
  <a href="https://samalpha1.github.io/GitHubTrustAuditor/"><img src="https://img.shields.io/badge/Live-GitHub_Trust_Auditor-0969da?style=for-the-badge&logo=github" alt="Live GitHub Trust Auditor"></a>
  <a href="https://x.com/samalpha_"><img src="https://img.shields.io/badge/Follow-@samalpha__-111111?style=for-the-badge&logo=x" alt="X @samalpha_"></a>
</p>

# SamAlpha1

I build practical developer tools across **security engineering, AI-agent safety, and Web3 infrastructure**. My focus is on software that is inspectable, reproducible, conservative with permissions, and useful in real workflows.

## Featured projects

| Project | What it does | Start here |
|---|---|---|
| **[GitHub Trust Auditor](https://github.com/SamAlpha1/GitHubTrustAuditor)** | Defensive GitHub repository and account auditing with evidence, coverage reporting, and local repeat-audit comparisons. | [Live scanner](https://samalpha1.github.io/GitHubTrustAuditor/) · [CLI](https://github.com/SamAlpha1/GitHubTrustAuditor#cli) · [GitHub Action](https://github.com/SamAlpha1/GitHubTrustAuditor/blob/main/GITHUB_ACTION.md) |
| **[ActionCage](https://github.com/SamAlpha1/ActionCage)** | Deterministic policy firewall that decides whether an AI-agent tool call is allowed, needs review, or must be denied; includes standalone policy validation for CI. | [README and demo](https://github.com/SamAlpha1/ActionCage#readme) |
| **[ProvenanceLint](https://github.com/SamAlpha1/ProvenanceLint)** | Static security checks and integrity manifests for agent instructions, skills, and MCP configuration. | [README and demo](https://github.com/SamAlpha1/ProvenanceLint#readme) |
| **[SideEffectMap](https://github.com/SamAlpha1/SideEffectMap)** | Deterministic before/after filesystem snapshots that reveal what a command actually changed. | [README and demo](https://github.com/SamAlpha1/SideEffectMap#readme) |
| **[EVM Contract Inspector](https://github.com/SamAlpha1/EVMContractInspector)** | Read-only EVM bytecode and proxy inspection, including optional SHA-256 pin verification and machine-readable output. | [Repository](https://github.com/SamAlpha1/EVMContractInspector) |
| **[RPC Health Monitor](https://github.com/SamAlpha1/RPCHealthMonitor)** | Measures EVM JSON-RPC latency, block freshness, and endpoint availability with bounded, sanitized reports. | [Repository](https://github.com/SamAlpha1/RPCHealthMonitor) |

## Recently expanded capabilities

- **[CryptoPriceAlertCLI](https://github.com/SamAlpha1/CryptoPriceAlertCLI):** monitor multiple CoinGecko assets in one threshold-alert watch loop, with one JSON record per asset.
- **[XGrowthIntelligence](https://github.com/SamAlpha1/XGrowthIntelligence):** route generated metrics and upstream snapshots into a chosen output directory without changing the default workflow.
- **[AbstractContractLab](https://github.com/SamAlpha1/AbstractContractLab):** validates deployment configuration and verifies the connected chain ID before deployment.
- **[GitHubTrustAuditor](https://github.com/SamAlpha1/GitHubTrustAuditor):** export repeat-audit comparisons as copy-ready Markdown or machine-readable JSON.

## Layered AI-agent security workflow

The three agent-safety projects address different stages of the same workflow:

```text
Agent instructions / MCP config
        │
        ▼
ProvenanceLint — inspect instruction supply-chain integrity
        │
        ▼
ActionCage — allow / review / deny proposed tool calls
        │
        ▼
SideEffectMap — measure filesystem changes during controlled tests
```

They are complementary controls, not a sandbox. Run untrusted code with OS/container isolation, least-privilege credentials, and network restrictions.

## Project portfolio

### AI-agent and software supply-chain security
- [ActionCage](https://github.com/SamAlpha1/ActionCage) — tool-call policy enforcement.
- [ProvenanceLint](https://github.com/SamAlpha1/ProvenanceLint) — instruction and MCP configuration integrity.
- [SideEffectMap](https://github.com/SamAlpha1/SideEffectMap) — filesystem side-effect auditing.

### GitHub and developer security
- [GitHubTrustAuditor](https://github.com/SamAlpha1/GitHubTrustAuditor) — repository trust and security analysis.
- [Activity-Archive](https://github.com/SamAlpha1/Activity-Archive) · [Activity-Archive-V2](https://github.com/SamAlpha1/Activity-Archive-V2) — preserved historical text archives with read-only integrity checks; not live contribution records.

### Web3 and blockchain tooling
- [EVMContractInspector](https://github.com/SamAlpha1/EVMContractInspector) — read-only contract inspection.
- [RPCHealthMonitor](https://github.com/SamAlpha1/RPCHealthMonitor) — RPC endpoint health.
- [ArbitrageEngine](https://github.com/SamAlpha1/ArbitrageEngine) — cross-exchange spread research; dry-run only.
- [WalletActivityReporter](https://github.com/SamAlpha1/WalletActivityReporter) — wallet activity reporting.
- [CryptoPriceAlertCLI](https://github.com/SamAlpha1/CryptoPriceAlertCLI) — market alert CLI.
- [EthereumFaucet](https://github.com/SamAlpha1/EthereumFaucet) · [AbstractContractLab](https://github.com/SamAlpha1/AbstractContractLab) — testnet contract experiments.
- [eclipse-bridge](https://github.com/SamAlpha1/eclipse-bridge) · [sonic-transaction-runner](https://github.com/SamAlpha1/sonic-transaction-runner) — controlled bridge and transaction tooling.

### Infrastructure and ecosystem tools
- [CryptoNodeToolkit](https://github.com/SamAlpha1/CryptoNodeToolkit) · [NodeHealthToolkit](https://github.com/SamAlpha1/NodeHealthToolkit) · [RPCHealthMonitor](https://github.com/SamAlpha1/RPCHealthMonitor).
- [RivalzCLI](https://github.com/SamAlpha1/RivalzCLI) — Ubuntu install and launch helper.
- [Swiss-tronik-Proxy-Deployer](https://github.com/SamAlpha1/Swiss-tronik-Proxy-Deployer) · [Swiss-tronik-NFT-Minter](https://github.com/SamAlpha1/Swiss-tronik-NFT-Minter).
- [SamAlpha-Base-Creator](https://github.com/SamAlpha1/SamAlpha-Base-Creator) — illustrative, non-official creator preview · [XGrowthIntelligence](https://github.com/SamAlpha1/XGrowthIntelligence).
- [pons-media](https://github.com/SamAlpha1/pons-media) — media asset archive.

## Engineering principles

- **Evidence over claims:** findings should be reproducible and explainable.
- **Least privilege:** read-only by default; explicit boundaries for sensitive actions.
- **Determinism:** stable output, bounded retries, and testable behavior.
- **Honest scope:** research tools are labeled as such; no claim of guaranteed security or profitability.
- **Open development:** issues, tests, and documented limitations are part of the product.

## Technology

`Python` · `JavaScript` · `Solidity` · `GitHub Actions` · `Static Analysis` · `AI Agent Security` · `EVM / JSON-RPC`

## Connect

- **GitHub:** [SamAlpha1](https://github.com/SamAlpha1)
- **X:** [@samalpha_](https://x.com/samalpha_)
- **Live application:** [GitHub Trust Auditor](https://samalpha1.github.io/GitHubTrustAuditor/)
- **Security reporting:** [Profile security policy](SECURITY.md) · [Auditor feedback and feature requests](https://github.com/SamAlpha1/GitHubTrustAuditor/issues/6)

<sub>Project status, limitations, and setup instructions are documented in each repository. Stars and usage are earned through useful software and community trust—not artificial activity.</sub>
