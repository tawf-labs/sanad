<div align="center">

![sanad](https://raw.githubusercontent.com/tawf-labs/.github/main/profile/tawf-logo.png)

# سَنَد · Sanad

*Traced to Source. Trusted Everywhere.*

**Halal Supply Chain Trust Infrastructure — Verified Compliance at Every Link**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Solidity](https://img.shields.io/badge/Solidity-0.8.31-363636?logo=solidity)](https://soliditylang.org/)
[![React](https://img.shields.io/badge/React-19-61DAFB?logo=react)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript)](https://www.typescriptlang.org/)
[![Built on TawfPassport](https://img.shields.io/badge/Built_on-TawfPassport_ERC--5192-0F3D30)](https://github.com/tawf-labs/tawf-gov)
[![W3C Verifiable Credentials](https://img.shields.io/badge/VC-W3C_Verifiable_Credentials-4B0082)](https://www.w3.org/TR/vc-data-model/)

</div>

---

## About

**Sanad** (سَنَد — "chain of transmission") is a neutral halal supply chain trust infrastructure that extracts and cryptographically verifies halal compliance at every link in the supply chain — from farm to table — and makes that verification shareable, trustable, and actionable across certifiers, regulators, financial institutions, and consumers.

The global halal market is valued at over **$2 trillion**. Yet the infrastructure that verifies halal integrity remains fragmented across 100+ certification bodies with no mutual recognition. Certificates are PDFs, not cryptographic proofs. Consumers trust a printed logo, not a verifiable chain. Fraudulent halal claims are structurally enabled by the absence of shared infrastructure.

Sanad solves this. It is not a halal certifier. It is not a platform. It is **neutral infrastructure** — the protocol layer that makes any certifier's attestation portable, verifiable, and trusted by every other certifier, without re-auditing.

### Why Sanad?

In Islamic scholarship, a **sanad** is the authenticated chain of narrators that verifies the truth of a hadith — each link traced to its source, each transmission attested by qualified scholars. The sanad protocol applies this same principle to the halal supply chain: every ingredient, every process, every certifier is a link in the chain, and every link must be verified.

Sanad is a sub-project of the [**Tawf Foundation**](https://tawf.foundation), governed by the [tawf-gov](https://github.com/tawf-labs/tawf-gov) on-chain DAO with Sharia Council oversight. It is inspired by [5am.earth](https://5am.earth/)'s agricultural trust architecture, adapted for the Islamic ethical supply chain.

---

## The Sanad Loop

A closed-loop verification architecture where halal compliance is verified once at the infrastructure layer — then trusted everywhere.

```
┌─────────────────────────────────────────────────────────────────────┐
│                      THE SANAD LOOP                                  │
│                                                                      │
│   Step 01                Step 02                Step 03              │
│   Producer Submits  →    Verified at       →    All Parties Trust   │
│   Halal Evidence         Protocol Layer          Everywhere          │
│                                                                      │
│   ┌──────────────┐    ┌──────────────┐      ┌──────────────┐       │
│   │ TawfPassport │    │ Passport-    │      │ W3C VCs      │       │
│   │ Organization │───▶│ Gated        │─────▶│ Portable      │       │
│   │ + Metadata   │    │ Attestation  │      │ Credentials   │       │
│   │ (IPFS)       │    │ + Multi-     │      │ Trusted by    │       │
│   └──────────────┘    │ Source Check │      │ All Parties   │       │
│                       └──────────────┘      └──────────────┘       │
│                                                                      │
│   Producer wallet       Protocol attests      Certifiers, banks,     │
│   submits evidence      once-and-forever      regulators, consumers  │
│   via passport auth     at infra layer        trust without re-audit │
└─────────────────────────────────────────────────────────────────────┘
```

| Stage | Description |
|---|---|
| **01 · Producer Submits** | A producer holding an Organization TawfPassport submits halal compliance evidence: ingredient sourcing records, lab test results, auditor reports, and supplier credentials. Every submission is authenticated via passport and recorded on-chain. |
| **02 · Verified at Protocol** | The sanad protocol attests each data point at the infrastructure level. Multi-source convergence rules apply: at least two independent signals (lab + auditor + supplier credential) must agree. A ShariaCouncil passport holder with `verified = true` must countersign. One verification, trusted forever. |
| **03 · All Parties Trust** | Certifiers, Islamic banks, regulators, and consumers read verified halal credentials via open APIs or consumer scan-to-verify. A consumer in Jakarta scans a QR code on a package and traces it to the farm in Java — every link attested on sanad. No re-audit. No duplicated cost. |

---

## The Four-Layer Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│ LAYER 04 · APPLICATION LAYER                                        │
│ ┌──────────────────┐ ┌──────────────────┐ ┌──────────────────┐     │
│ │ Producer Console │ │ Consumer Verify  │ │ Institutional API│     │
│ │ Halal compliance │ │ Scan → Trace →   │ │ Certifier access  │     │
│ │ dashboard,       │ │ Trust. QR-based  │ │ Regulator portal  │     │
│ │ credential wallet│ │ supply chain view│ │ Islamic bank API  │     │
│ └──────────────────┘ └──────────────────┘ └──────────────────┘     │
├─────────────────────────────────────────────────────────────────────┤
│ LAYER 03 · ANALYSIS LAYER                                           │
│ ┌──────────────────┐ ┌──────────────────┐ ┌──────────────────┐     │
│ │ AI Halal Scoring │ │ Cross-Contam Risk│ │ Compliance        │     │
│ │ Machine learning │ │ Ingredient +     │ │ Readiness Score   │     │
│ │ over multi-source│ │ process conflict │ │ Structured output │     │
│ │ compliance signals│ │ detection        │ │ for finance       │     │
│ └──────────────────┘ └──────────────────┘ └──────────────────┘     │
├─────────────────────────────────────────────────────────────────────┤
│ LAYER 02 · TRUST LAYER                                              │
│ ┌──────────────────┐ ┌──────────────────┐ ┌──────────────────┐     │
│ │ TawfPassport     │ │ W3C Verifiable   │ │ Blockchain Audit  │     │
│ │ ERC-5192         │ │ Credentials      │ │ Immutable record  │     │
│ │ Soulbound NFT    │ │ Issued by        │ │ of all halal      │     │
│ │ 4 role types     │ │ ShariaCouncil    │ │ attestations      │     │
│ │ + verified flag  │ │ passport holders │ │                   │     │
│ └──────────────────┘ └──────────────────┘ └──────────────────┘     │
├─────────────────────────────────────────────────────────────────────┤
│ LAYER 01 · INTELLIGENCE LAYER                                       │
│ ┌──────────────────┐ ┌──────────────────┐ ┌──────────────────┐     │
│ │ Lab Testing      │ │ Certifier        │ │ Supplier          │     │
│ │ Ingredient       │ │ Attestations     │ │ Credentials       │     │
│ │ composition,     │ │ Auditor field    │ │ Upstream halal    │     │
│ │ contaminant      │ │ reports,         │ │ certs, farm-to-   │     │
│ │ analysis         │ │ scholar review   │ │ processor trace   │     │
│ └──────────────────┘ └──────────────────┘ └──────────────────┘     │
├─────────────────────────────────────────────────────────────────────┤
│ ROOT · IDENTITY LAYER — TAWFPASSPORT (ERC-5192 + W3C VC)            │
│ ┌──────────────────────────────────────────────────────────────┐   │
│ │ 1 wallet = 1 passport = 1 role = 1 verified identity          │   │
│ │ Muzakki │ Mustahik │ Organization │ ShariaCouncil             │   │
│ │ (Consumer)(Recipient)(Producer/Inst)(Certifier/Regulator)     │   │
│ │ IPFS metadata URI · verified flag · W3C VC issuance           │   │
│ │ on-chain credentialHash anchoring · isCredentialValid()      │   │
│ └──────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────┘
```

### Layer 01 · Intelligence
Multi-source halal compliance signals converge into a single verified stream. Lab testing for ingredient composition, certifier field reports from ShariaCouncil passport holders, and upstream supplier credentials. No single channel is trusted alone — at least two independent signals must agree for a sanad-verified insight.

### Layer 02 · Trust
TawfPassport (ERC-5192) provides the identity root. W3C Verifiable Credentials are issued natively on-chain by ShariaCouncil passport holders — stored on IPFS with `credentialHash` anchoring for tamper-proof verification. On-chain `isCredentialValid()` enables instant revocation checking by any relying party.

### Layer 03 · Analysis
AI-powered halal compliance scoring over multi-source signals. Cross-contamination risk detection, ingredient conflict analysis, and financial readiness scoring for Islamic trade finance underwriting. Continuous anomaly detection flags single-source claims and supplier credential degradation.

### Layer 04 · Application
Producer console for halal evidence submission and credential management. Consumer verify app: scan a QR code, trace to source. Institutional API for certifiers, Islamic banks, regulators, and takaful providers.

---

## The TawfPassport Identity System

Every actor in the sanad ecosystem holds exactly one **TawfPassport** — an ERC-5192 soulbound NFT deployed on Ethereum Sepolia. The passport is the structural foundation of the trust model.

```
┌─────────────────────────────────────────────────────────────────────┐
│                    TAWFPASSPORT ROLE MAP                             │
│                                                                      │
│   PassportType 0              PassportType 1                         │
│   MUZAKKI                     MUSTAHIK                               │
│   ┌─────────────────┐        ┌─────────────────┐                    │
│   │ Consumer         │        │ Smallholder      │                    │
│   │ • Scan to verify │        │ Farmer/Worker    │                    │
│   │ • Trust scoring  │        │ • Zakat eligible │                    │
│   │ • Community rep  │        │ • Aid recipient  │                    │
│   └─────────────────┘        │ • DID for welfare│                    │
│                               └─────────────────┘                    │
│   PassportType 2              PassportType 3                         │
│   ORGANIZATION                SHARIACOUNCIL                          │
│   ┌─────────────────┐        ┌─────────────────┐                    │
│   │ Producer/        │        │ Halal Certifier  │                    │
│   │ Manufacturer     │        │ • Auditor        │                    │
│   │ • Submit evidence│        │ • Scholar        │                    │
│   │ • Issue product  │        │ • Regulator      │                    │
│   │   credentials    │        │ • Issue VCs      │                    │
│   │ • Trade finance  │        │ • Verify claims  │                    │
│   └─────────────────┘        └─────────────────┘                    │
└─────────────────────────────────────────────────────────────────────┘
```

### W3C Verifiable Credential Support

The TawfPassport contract natively issues and revokes **W3C Verifiable Credentials** — no separate DID registry or ZK circuit needed.

```solidity
// Configure the credential issuer's DID
setIssuerDID("did:ethr:0x68A39923A1b80F3d48B4bd60FBe4187Ff2B0a38e");

// Issue a halal compliance credential to a producer
issueCredential(producer, credentialHash, "ipfs://vc-halal-compliance-2026");

// Relying parties verify credential validity on-chain
isCredentialValid(producer, credentialHash); // true — not revoked

// Revoke a credential
revokeCredential(producer, credentialHash);
isCredentialValid(producer, credentialHash); // false — revoked
```

Each VC follows the W3C VC Data Model:

```json
{
  "@context": ["https://www.w3.org/2018/credentials/v1"],
  "type": ["VerifiableCredential", "TawfHalalComplianceCredential"],
  "issuer": "did:ethr:0x68A39923A1b80F3d48B4bd60FBe4187Ff2B0a38e",
  "credentialSubject": {
    "id": "did:ethr:0x...producerAddress",
    "passportType": "Organization",
    "halalComplianceStatus": "certified",
    "certifierDID": "did:ethr:0x...certifierAddress",
    "halalStandard": "LPPOM-MUI-2026",
    "productHash": "0x...",
    "supplyChainDepth": 5
  },
  "proof": {
    "type": "EcdsaSecp256k1Signature2019",
    "proofPurpose": "assertionMethod",
    "verificationMethod": "did:ethr:0x68A39923...#controller"
  }
}
```

### Access Control Matrix

| Action | Muzakki (0) | Mustahik (1) | Organization (2) | ShariaCouncil (3) |
|---|---|---|---|---|
| Scan & verify products | ✓ | ✓ | ✓ | ✓ |
| Contribute trust scores | ✓ | — | — | ✓ |
| Submit halal evidence | — | — | ✓ | — |
| Issue halal VCs | — | — | — | ✓ |
| Create governance proposals | — | — | ✓ | ✓ |
| Vote on proposals | ✓ | — | ✓ | ✓ |
| Access institutional API | — | — | ✓ | ✓ |
| Receive zakat distribution | — | ✓ | — | — |
| Update halal standards | — | — | — | ✓ |

---

## Design Principles

Seven non-negotiable principles govern every architecture and partnership decision.

| # | Principle | Meaning |
|---|---|---|
| I | **Producer data sovereignty. Always.** | Halal compliance data cannot be shared without explicit producer consent. Producers hold their own credentials. No platform can revoke or share data unilaterally. |
| II | **Certify once. Trust everywhere.** | The same verified halal credential is trusted by every certifier, regulator, bank, and consumer. No duplication. No re-audit. |
| III | **Open standards, interoperable by design.** | W3C Verifiable Credentials, DIDs, and ERC-5192 throughout. Any compliant system globally can read a sanad credential. No vendor lock-in. |
| IV | **Neutral infrastructure stewardship.** | Sanad is not a halal certifier and not a platform. It provides the infrastructure that enables certifiers — it does not compete with them. |
| V | **Auditor-and-scholar-in-the-loop.** | Technology augments halal certifiers and Sharia scholars; it does not replace them. Human scholarly judgment is irreplaceable and non-automatable. |
| VI | **Tayyib, not just halal.** | Sanad verifies not only permissibility (halal) but goodness and integrity (tayyib). Ethical labor, environmental stewardship, and fair trade are verification signals. |
| VII | **Long-term resilience.** | Built for decades, not quarters. No financial extraction from the halal ecosystem. Patient, non-extractive growth mandate under Tawf Foundation stewardship. |

---

## Stakeholder Ecosystem

### Primary: Producers & Manufacturers

Food producers, manufacturers, slaughterhouses, and ingredient suppliers — from smallholder farmers to multinational food corporations — hold **Organization** passports. They submit halal evidence, manage credentials, and control who accesses their compliance data.

| Core Value | Description |
|---|---|
| Portable halal compliance profile | Certify once, trusted by every certifier and market globally |
| Passport-gated consent | Granular control over who sees which credentials, for how long |
| Halal supply chain financing | Verified compliance data unlocks Islamic trade finance eligibility |
| Consumer-facing verification | QR codes trace products from shelf to source |

### Operators: Halal Certifiers & Auditors

Halal certification bodies (LPPOM MUI, JAKIM, MUIS, GAC), independent auditors, Sharia scholars, and laboratory testing facilities hold **ShariaCouncil** passports. They are the only entities authorized to issue halal Verifiable Credentials on the protocol.

| Core Value | Description |
|---|---|
| Cryptographic attestation issuance | Issue W3C VCs, not PDFs — portable across all compliant institutions |
| Reduced audit duplication | Trust upstream sanad attestations — no need to re-verify |
| Continuous compliance monitoring | Real-time alerts on supplier credential expiry and anomalies |
| Expanded market reach | Credentials trusted globally by all compliant certifiers |

### Consumers & Community

Muslim consumers, community organizations, mosques, and diaspora communities hold **Muzakki** passports. They scan QR codes to verify halal claims, trace supply chains, and contribute community trust scores.

| Core Value | Description |
|---|---|
| Independent halal verification | Scan a QR code — see the full attested supply chain |
| Cryptographic trust | Not blind faith in a logo — cryptographic proof of every link |
| Community contributions | Rate products, report suspicious claims, build collective trust |
| Offline verification | Cached verifications accessible without internet connection |

### Partners: Financial Institutions & Regulators

Islamic banks providing trade finance, takaful (Islamic insurance) providers, government halal authorities (BPJPH, JAKIM), and zakat/waqf institutions accessing compliance data for underwriting and oversight.

| Core Value | Description |
|---|---|
| 60–80% cost reduction | Eliminate redundant halal compliance verification |
| Verified producer access | Millions of halal producers via a single trusted API |
| Pre-structured compliance data | Halal score, supply chain integrity, producer reliability |
| On-chain revocation awareness | `isCredentialValid()` — trust a credential or know instantly if revoked |

---

## Technology Stack

| Layer | Technology |
|---|---|
| **Identity & VC** | TawfPassport (ERC-5192, Solidity 0.8.31, Ethereum Sepolia) |
| **VC Format** | W3C Verifiable Credentials Data Model v1.1 · EcdsaSecp256k1Signature2019 |
| **VC Storage** | IPFS (JSON-LD) + on-chain `credentialHash` (keccak256 anchoring) |
| **VC Revocation** | On-chain `isCredentialValid()` — single RPC call, no off-chain lists |
| **Blockchain** | EVM (Ethereum Sepolia) + SVM-ready (Solana Anchor via tabah-protocol) |
| **Governance** | tawf-gov DAO · ProposalManager · TawfReputation · VotingNFT |
| **Smart Contracts** | Solidity (Foundry + Hardhat) |
| **Frontend** | React 19 + TypeScript · Vite · Tailwind CSS v4 · Framer Motion |
| **Auth & Wallet** | RainbowKit + wagmi + viem |
| **API Backend** | Hono (Bun) |
| **Package Manager** | pnpm + Turborepo monorepo |
| **CI/Security** | ESLint 9 · Aderyn (Cyfrin) · fuzz + invariant testing |
| **Deployment** | Vercel · Foundry scripts |
| **Multi-Language** | EN · ID · AR · MS |

### Ecosystem Dependencies

| Component | Repo | Role in Sanad |
|---|---|---|
| TawfPassport | [tawf-gov](https://github.com/tawf-labs/tawf-gov) | Identity root + W3C VC issuance/revocation |
| ProposalManager | [tawf-gov](https://github.com/tawf-labs/tawf-gov) | Certifier accreditation, halal standard updates |
| TawfReputation | [tawf-gov](https://github.com/tawf-labs/tawf-gov) | Certifier scoring, trust metrics |
| VotingNFT | [tawf-gov](https://github.com/tawf-labs/tawf-gov) | Tiered governance voting |
| tawf-finance | [tawf-finance](https://github.com/tawf-labs/tawf-finance) | Halal supply chain financing |
| tabah-protocol | [tabah-protocol](https://github.com/tawf-labs/tabah-protocol) | Supply chain emergency response |
| Sharia-Capital-Standard | [Sharia-Capital-Standard](https://github.com/tawf-labs/Sharia-Capital-Standard) | AAOIFI-aligned compliance primitives |

---

## Geographic Scope

| Region | Context |
|---|---|
| **Indonesia** | Primary market. World's largest Muslim population. BPJPH halal mandate (Law 33/2014). High SME producer density. |
| **Malaysia** | Core market. JAKIM certification — global gold standard. Advanced Islamic finance sector. |
| **Southeast Asia** | Singapore (MUIS), Brunei, Thailand (CICOT), Philippines. Growing halal export markets. |
| **Middle East** | GCC import market. UAE, Saudi Arabia. Large import-dependent halal consumer base. |
| **South Asia** | India, Pakistan, Bangladesh. Large Muslim populations. Significant producer base. |
| **Global** | $2T+ halal economy. Export-oriented producers needing multi-certifier portability. |

---

## Key Terminology

| Term | Arabic | Definition |
|---|---|---|
| **Sanad** | سَنَد | Chain of transmission; authenticated lineage. The verifiable chain of halal compliance from source to consumption. |
| **Isnad** | إسناد | The act of establishing a sanad — attributing a claim to its source through a verified chain. |
| **Matn** | متن | The content or substance of what is transmitted. The actual halal compliance data being verified. |
| **Tayyib** | طَيِّب | Good, pure, wholesome. The ethical quality standard beyond mere permissibility (halal). |
| **TawfPassport** | — | ERC-5192 soulbound NFT. 1:1 wallet binding. 4 role types. Native W3C VC issuance and revocation. |
| **Verifiable Credential** | — | W3C standard for cryptographically signed, portable digital credentials. A halal certificate as data, not paper. |
| **credentialHash** | — | `keccak256(VC JSON-LD)` stored on-chain for tamper-proof anchoring of off-chain IPFS credential documents. |
| **Sanad Loop** | — | Producer Submits → Verified at Protocol → All Parties Trust Everywhere. |
| **Multi-Source Convergence** | — | At least two independent verification signals must agree for a sanad-verified insight. |

---

## Repository Structure

```
sanad/
├── PRD.md                     # Full product requirements document (16 sections)
├── README.md                  # This file
├── contracts/                 # Smart contracts (coming soon)
│   └── src/
│       └── HalalComplianceVerifier.sol
├── frontend/                  # Web application (coming soon)
│   ├── src/
│   │   ├── components/
│   │   │   ├── ProducerConsole.tsx
│   │   │   ├── ConsumerVerify.tsx
│   │   │   └── InstitutionalDashboard.tsx
│   │   └── App.tsx
│   ├── package.json
│   └── vite.config.ts
├── api/                       # Hono API backend (coming soon)
│   └── src/
│       └── index.ts
└── LICENSE
```

---

## Getting Started

### Prerequisites

- **Node.js** 18+
- **pnpm** (or npm)
- **Foundry** (for smart contract development)

### Installation

```bash
git clone https://github.com/tawf-labs/sanad.git
cd sanad

# Install frontend dependencies (when frontend is scaffolded)
cd frontend
pnpm install

# Start development server
pnpm dev
```

### Smart Contracts

Sanad's identity and credential layer is provided entirely by [tawf-gov](https://github.com/tawf-labs/tawf-gov)'s TawfPassport contract:

```bash
# Clone and build tawf-gov
git clone https://github.com/tawf-labs/tawf-gov.git
cd tawf-gov/gov
forge build
```

The TawfPassport is deployed on **Ethereum Sepolia** at:
```
0x68A39923A1b80F3d48B4bd60FBe4187Ff2B0a38e
```

### Verifying a Halal Credential

Any application can verify a sanad halal credential with a single on-chain call:

```typescript
import { TawfPassport } from "@tawf-gov/identity/TawfPassport";

const passport = TawfPassport.attach("0x68A39923A1b80F3d48B4bd60FBe4187Ff2B0a38e");

// Verify the credential is valid and the certifier is authorized
const isValid = await passport.isCredentialValid(producerAddress, credentialHash);
const certifierType = await passport.getPassportType(certifierAddress);
const certifierVerified = await passport.isVerified(certifierAddress);

// Trustworthy if: isValid && certifierType === ShariaCouncil && certifierVerified
```

---

## Target Metrics

| Metric | Target |
|---|---|
| TawfPassports Issued | 10,000+ |
| Halal Verifiable Credentials Issued | 50,000+ |
| Supply Chain Links Attested | 100,000+ |
| Certified Halal Products (QR-enabled) | 20,000+ |
| Protocol Trust Score | 99.2% |
| Verification Cost Reduction | 60–80% |
| Certifier Partners | 10+ |
| Producer Organizations | 50+ |

---

## Partner Intake

Sanad takes on a limited number of implementation and technology partners each year through the Tawf Foundation partner intake process.

| Inquiry Type | For |
|---|---|
| **For Certifiers** | Halal certification bodies seeking to issue portable credentials on sanad |
| **For Producers** | Producer organizations seeking portable halal compliance profiles |
| **For Institutions** | Islamic banks, takaful, regulators seeking API access to verified compliance data |
| **For Data Contributors** | Labs, auditors, logistics providers contributing verification signals |
| **For Funders** | Organizations supporting sanad infrastructure development |

Submit a one-page brief to **sanad@tawf.foundation**. Response within 14 business days.

---

## Governance

Sanad is governed by the [Tawf Foundation](https://tawf.foundation) through the [tawf-gov](https://github.com/tawf-labs/tawf-gov) on-chain DAO with explicit Sharia Council oversight.

- **Sharia Council** — Reviews halal standards, adjudicates disputes, approves protocol upgrades
- **ProposalManager** — Certifier accreditation, halal standard updates, protocol improvements
- **TawfReputation** — On-chain certifier scoring based on audit quality and anomaly rates
- **VotingNFT** — Tiered governance (1/2/3 votes) based on participation metrics
- **Community DAO** — Muzakki passport holders participate in trust scoring and governance

---

## License

Licensed under the [MIT License](LICENSE).

---

## Links

- **PRD**: [PRD.md](./PRD.md)
- **Website**: [sanad.tawf.foundation](https://sanad.tawf.foundation)
- **Parent**: [Tawf Foundation](https://tawf.foundation)
- **Identity**: [tawf-gov](https://github.com/tawf-labs/tawf-gov)
- **Finance**: [tawf-finance](https://github.com/tawf-labs/tawf-finance)
- **Emergency**: [tabah-protocol](https://github.com/tawf-labs/tabah-protocol)
- **Standards**: [Sharia-Capital-Standard](https://github.com/tawf-labs/Sharia-Capital-Standard)
- **Contact**: sanad@tawf.foundation

---

<div align="center">

**Traced to Source. Trusted Everywhere.**

*Built on TawfPassport · Governed by tawf-gov · Under Tawf Foundation stewardship*

</div>
