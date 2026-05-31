# sanad.tawf.foundation — Product Requirements Document

**Traced to Source. Trusted Everywhere.**
Halal Supply Chain Trust Infrastructure · Verified Compliance Layer

| Field | Detail |
|---|---|
| Version | 1.0 — Foundation Charter 2026 |
| Date | May 2026 |
| Owner | Tawf Foundation |
| Status | Active · Internal draft |
| Contact | sanad@tawf.foundation |
| Parent | tawf.foundation · github.com/tawf-labs |

> This PRD defines sanad, the halal supply chain trust infrastructure operated as a sub-project of the Tawf Foundation. It adapts the 5am.earth agricultural trust architecture to the Islamic ethical supply chain domain. This document is intended for product teams, implementation partners, halal certification bodies, and institutional stakeholders.

---

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [Problem Statement](#2-problem-statement)
3. [Vision, Mission & Strategic Positioning](#3-vision-mission--strategic-positioning)
4. [Target Users & Stakeholder Ecosystem](#4-target-users--stakeholder-ecosystem)
5. [Product Architecture](#5-product-architecture)
6. [Core Features & Functional Requirements](#6-core-features--functional-requirements)
7. [Design Principles](#7-design-principles)
8. [Technology Stack](#8-technology-stack)
9. [Founding Ecosystem & Partners](#9-founding-ecosystem--partners)
10. [Geographic Scope & Market Focus](#10-geographic-scope--market-focus)
11. [Value Propositions by Stakeholder](#11-value-propositions-by-stakeholder)
12. [Success Metrics & KPIs](#12-success-metrics--kpis)
13. [Non-Functional Requirements](#13-non-functional-requirements)
14. [Governance & Organizational Structure](#14-governance--organizational-structure)
15. [Open Questions & Gap Analysis](#15-open-questions--gap-analysis)
16. [Appendix](#16-appendix)

---

## 1. Executive Summary

Sanad (سَنَد — "chain of transmission") is a neutral halal supply chain trust infrastructure that extracts and cryptographically verifies halal compliance at every link in the supply chain — from farm to table — and makes that verification shareable, trustable, and actionable across certifiers, regulators, financial institutions, and consumers.

Operating as a closed-loop verification architecture within the Tawf Foundation ecosystem, sanad enables every producer and manufacturer to prove halal integrity once at the infrastructure layer, with every downstream party — halal certification bodies, Islamic banks, government regulators, and end consumers — trusting that verification without re-auditing.

The infrastructure is built on the **TawfPassport** (ERC-5192 soulbound NFT), which serves as the universal identity root for every actor in the halal ecosystem. Each participant — producer, certifier, regulator, consumer — holds exactly one passport whose type determines their role, permissions, and verification capacity within the trust network. The passport's ERC-5192 soulbound design ensures non-transferable, cryptographically enforced identity binding. Privacy is enforced through passport-gated consent-based data sharing: producers control exactly which credentials are shared, with whom, and at what granularity — without exposing proprietary supply chain data.

Sanad is not a halal certifier. It is not a platform. It is neutral infrastructure governed by the Tawf Foundation, designed to eliminate the structural fragmentation that enables fraudulent halal claims and prevents trusted end-to-end traceability.

> **Tagline:** "Traced to Source. Trusted Everywhere."
>
> **Mission:** Sanad extracts and cryptographically verifies halal compliance at every link in the supply chain — from farm to table — so producers can prove integrity, certifiers can trust once, and consumers can verify independently.

### 1.1 Platform Identity

| Element | Value |
|---|---|
| Arabic Name | سَنَد (Sanad) |
| Meaning | Chain of transmission; authenticated lineage |
| Domain | sanad.tawf.foundation |
| Parent Organization | Tawf Foundation (tawf.foundation) |
| Governance | Tawf Foundation · Sharia Council oversight · tawf-gov on-chain DAO |
| Identity Layer | TawfPassport (ERC-5192 soulbound NFT) |
| Credential Layer | TawfPassport W3C Verifiable Credentials (native on-chain issuance + IPFS storage) |
| Privacy Layer | TawfPassport consent-based data sharing · Passport-gated access control |

### 1.2 Key Performance Benchmarks

| Metric | Value | Notes |
|---|---|---|
| Identity Root | TawfPassport | ERC-5192 soulbound NFT; 4 role types; 1:1 address binding |
| VC Format | W3C Verifiable Credentials | Native on-chain issuance; IPFS storage; `did:ethr` issuer; EcdsaSecp256k1Signature2019 proof |
| Credential Anchoring | On-chain `credentialHash` | `keccak256(VC)` stored on passport contract; on-chain `isCredentialValid()` revocation check |
| Trust Score Target | 99.2% | Protocol-layer accuracy benchmark (mirrors 5am.earth) |
| Verification Cost Reduction | 60–80% | Eliminating redundant halal audits across certifiers |
| Privacy Model | Consent-based | Compliance data shared only via passport-gated consent; producer controls all disclosure |
| Governance Model | DAO + Sharia Council | tawf-gov on-chain governance with scholarly oversight |

---

## 2. Problem Statement

The global halal market is valued at over $2 trillion and growing. Yet the infrastructure that verifies halal integrity — the certification, traceability, and trust mechanisms that underpin the entire market — remains fragmented, proprietary, and structurally incapable of providing end-to-end trust.

### 2.1 Core Problems

- **Halal certification fragmentation.** Over 100 halal certification bodies operate globally with no mutual recognition framework. A product certified halal by one body is not automatically trusted by another. Every new market requires re-certification — redundant, costly, and slow.

- **End-to-end traceability does not exist.** A consumer buying halal chicken cannot trace it back to the slaughterhouse. A manufacturer sourcing halal gelatin cannot verify it was processed in a halal-compliant facility. The supply chain consists of isolated attestation points — never a continuous chain.

- **Fraudulent halal claims are structurally enabled.** Without a shared verification infrastructure, fraudulent "halal" labels proliferate. Estimates suggest billions of dollars in fake halal products circulate annually. Bad actors exploit the fragmentation: no single certifier has visibility across the full chain.

- **Certification is extractive, not empowering.** Producers pay for certification but do not own the credential. If they switch certifiers, they start from zero. The data they generate during audits becomes the certifier's intellectual property — not the producer's portable asset.

- **Consumers cannot independently verify.** A halal logo on a package is a claim, not a proof. Consumers — including the 1.8 billion Muslims globally — must trust the certifier, the manufacturer, and every intermediary. There is no consumer-facing verification mechanism that traces a claim to its cryptographic root.

- **Islamic financial institutions lack verified supply chain data.** Islamic banks financing halal producers, takaful providers insuring halal supply chains, and zakat institutions verifying mustahik eligibility all require trusted supply chain data that does not exist in portable, verifiable form today.

### 2.2 Root Cause Analysis

| Root Cause | Description |
|---|---|
| No shared trust infrastructure | Every halal certifier operates an independent trust silo. No protocol connects them. No infrastructure verifies claims across certifier boundaries. |
| Proprietary certification systems | Existing halal certification is vendor-locked. Certificates are PDFs, not cryptographically verifiable credentials. No interoperability. |
| No portable producer identity | A producer has no universal, cryptographically verified halal identity. Every certifier creates a new record from scratch. |
| Audit duplication as business model | Certification bodies are incentivized to require their own audit — re-verification is revenue, not waste. |
| Absence of cryptographic proofs | Halal claims are asserted, not proven. No zero-knowledge infrastructure exists to prove compliance while protecting proprietary supply chain data. |
| Consumer verification gap | The end consumer has zero technical capability to verify a halal claim. The trust chain terminates at a printed logo on packaging. |

---

## 3. Vision, Mission & Strategic Positioning

### 3.1 Vision

A world where every halal claim — from a grain of rice to a packaged meal — is cryptographically traceable to its source, verifiable by any consumer with a phone, and trusted by every certifier, regulator, and financial institution without re-verification. A world where halal integrity is infrastructure, not marketing.

### 3.2 Mission

Sanad extracts and cryptographically verifies halal compliance at every link in the supply chain — from farm to table — and makes that verification shareable, trustable, and actionable. Producer data sovereignty is non-negotiable. Halal trust is the output.

### 3.3 Strategic Positioning

| What We Are | What That Means |
|---|---|
| Not a halal certifier | Sanad does not issue halal certificates. It provides the infrastructure that makes any certifier's attestation portable, verifiable, and trustable by every other certifier. |
| Not a platform | Sanad builds infrastructure. It does not operate end-consumer apps or compete with certification bodies. It enables them. |
| A Tawf Foundation sub-project | Governed by and accountable to the Tawf Foundation and its Sharia Council. Not controlled by any single certifier, government, or commercial interest. |
| Open protocol | Built on open standards (W3C VCs, DIDs, ERC-5192 soulbound NFTs). Any compliant certifier, regulator, or consumer app can read a sanad credential. No vendor lock-in by design. |
| Identity-rooted | Every actor in the ecosystem — producer, certifier, auditor, consumer, regulator — is rooted in the TawfPassport. One identity. One role. Trust flows from the identity layer upward. |
| Privacy-preserving | Halal compliance data is shared only through passport-gated consent. A producer's TawfPassport controls all data disclosure — certifiers and institutions see only what the producer has explicitly released. No trade secret exposure. No backend data leaks. |

---

## 4. Target Users & Stakeholder Ecosystem

Sanad serves four distinct user groups, each mapped to a TawfPassport type that defines their role, permissions, and verification capabilities within the trust network.

### 4.1 Primary Users: Producers & Manufacturers

**Profile**
- Food producers, manufacturers, slaughterhouses, ingredient suppliers
- Range from smallholder farmers to multinational food corporations
- Subject to halal certification requirements across multiple markets
- Currently manage multiple certifier relationships with duplicated audits

**TawfPassport Role:** Organization (PassportType 2)

**Jobs to Be Done**
- Build a portable, cryptographically verified halal compliance profile
- Prove halal integrity once and have it trusted by every certifier and market
- Control who can see supplier data and proprietary process information
- Access Islamic trade finance and halal supply chain financing
- Generate consumer-facing verification that traces product to source

**Core Value Delivered**
- Portable halal compliance credentials — certify once, trusted everywhere
- Passport-gated consent-based sharing — no trade secret exposure
- Market access unlocked — one verification, all markets
- Halal supply chain financing eligibility via verified compliance data

### 4.2 Operators: Halal Certifiers & Auditors

**Profile**
- Halal certification bodies (LPPOM MUI, JAKIM, MUIS, GAC, etc.)
- Independent halal auditors and inspectors
- Sharia scholars conducting compliance review
- Laboratory testing facilities verifying ingredient composition

**TawfPassport Role:** ShariaCouncil (PassportType 3)
Certifiers hold ShariaCouncil passports, reflecting their role as trusted scholarly verifiers. The passport's `verified` flag indicates active accreditation status.

**Jobs to Be Done**
- Issue cryptographically verifiable halal attestations that are portable
- Reduce redundant audit work by trusting upstream attestations
- Access producer compliance history without starting from zero
- Monitor ongoing compliance via continuous verification signals
- Provide consumer-facing verification credentials

**Core Value Delivered**
- Reduced audit duplication — trust upstream attestations on the sanad protocol
- Cryptographic issuance tools — W3C Verifiable Credentials, not PDFs
- Continuous compliance monitoring dashboard
- Expanded market reach — credentials trusted by all compliant institutions

### 4.3 Consumers & Community

**Profile**
- Muslim consumers seeking to verify halal claims independently
- Community organizations and mosques making bulk purchasing decisions
- Muslim travelers and diaspora communities navigating unfamiliar markets
- Zakat institutions verifying mustahik eligibility through supply chain data

**TawfPassport Role:** Muzakki (PassportType 0)
Consumers hold Muzakki passports, which authenticate their right to query and verify halal claims. The passport gates access to the consumer verification application and enables trust-score contributions.

**Jobs to Be Done**
- Scan a product and verify its halal claim to the source
- View the full attested supply chain from farm to table
- Report suspicious claims and contribute to trust scores
- Make informed purchasing decisions backed by cryptographic proof

**Core Value Delivered**
- Independent halal verification — scan a QR code, see the full chain
- Cryptographic trust, not blind faith in a logo
- Ability to contribute to community trust scores

### 4.4 Partners: Financial Institutions & Regulators

**Profile**
- Islamic banks providing trade finance and supply chain financing
- Takaful (Islamic insurance) providers covering halal supply chains
- Government halal regulatory authorities (BPJPH, JAKIM, etc.)
- Import/export authorities requiring halal compliance verification
- Zakat institutions and waqf endowments funding halal supply chains

**TawfPassport Role:** Organization (PassportType 2) or ShariaCouncil (PassportType 3)
Financial institutions hold Organization passports. Government regulators hold ShariaCouncil passports with elevated verification privileges.

**Jobs to Be Done**
- Access verified halal compliance data via API without re-auditing
- Reduce KYC and compliance costs on halal trade finance
- Monitor regulatory compliance at scale across supply chains
- Identify halal-compliant producers for financing and insurance
- Verify zakat and waqf fund eligibility through supply chain data

**Core Value Delivered**
- Risk reduction through multi-source verified halal compliance data
- 60–80% reduction in redundant compliance verification costs
- Access to verified halal producers via a single trusted API
- Regulatory oversight without operational burden on producers

---

## 5. Product Architecture

Sanad is a four-layer open infrastructure stack built on the TawfPassport identity root. Each layer is independently adoptable and composes upward. No layer is proprietary; every layer is verifiable.

### 5.1 The Sanad Loop — Core Product Flow

The platform operates as a continuous closed loop with three primary steps, anchored by the TawfPassport at every stage:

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
│   Producer wallet       Protocol attests      Certifiers, banks,     │
│   submits evidence      once-and-forever      regulators, consumers  │
│   via passport auth     at infra layer        trust without re-audit │
└─────────────────────────────────────────────────────────────────────┘
```

| Loop Stage | Description |
|---|---|
| Step 01 — Producer Submits Halal Evidence | Via the producer dashboard, a producer holding an Organization TawfPassport submits halal compliance evidence: ingredient sourcing records, slaughterhouse attestations, lab test results, and processing audit data. Each submission is authenticated via the producer's passport and cryptographically linked to their identity on-chain. |
| Step 02 — Verified at Protocol | The sanad protocol layer attests each data point at the infrastructure level. Multi-source convergence rules apply: at least two independent signals (lab test + auditor attestation + supplier credential) must agree for a verified insight. Passport-gated attestation ensures every verification is anchored to an accountable identity — a ShariaCouncil passport holder (certifier) with `verified = true` must countersign. One verification is trusted by every downstream participant forever. |
| Step 03 — All Parties Trust | Certifiers, Islamic banks, government regulators, and consumers read verified halal credentials instantly via open APIs or consumer scan-to-verify. No re-audit. No duplicated certification cost. No data silos. A consumer in Jakarta scans a QR code on a package and traces it to the farm in Java — every link attested on the sanad protocol. |

### 5.2 The Four-Layer Stack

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
│ ROOT · IDENTITY LAYER — TAWFPASSPORT (ERC-5192)                     │
│ ┌──────────────────────────────────────────────────────────────┐   │
│ │ 1 wallet = 1 passport = 1 role = 1 verified identity          │   │
│ │ Muzakki │ Mustahik │ Organization │ ShariaCouncil             │   │
│ │ (Consumer)(Recipient)(Producer/Inst)(Certifier/Regulator)     │   │
│ │ IPFS metadata URI · verified flag · immutable audit trail     │   │
│ └──────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────┘
```

**Layer 01 · Intelligence Layer**
- Lab Testing: ingredient composition analysis, contaminant screening, alcohol/gelatin/emulsifier source verification. Laboratory results cryptographically signed and timestamped.
- Certifier Attestations: halal auditor field reports, slaughterhouse inspection records, processing facility audits. Each attestation signed by a ShariaCouncil-passport-holding certifier.
- Supplier Credentials: upstream halal certifications, farm-level attestations, raw material provenance records. Each link in the supply chain contributes a verifiable credential to the chain.
- Design principle: No single channel is trusted alone. At least two independent verification signals must converge for a sanad-verified insight.

**Layer 02 · Trust Layer**
- TawfPassport: ERC-5192 soulbound NFT. The identity root for every ecosystem participant. Passport type determines role-based access. `verified` flag gates credential issuance privileges. The passport itself is the DID — each holder's wallet address is their decentralized identifier, with identity data stored in the passport's IPFS metadata.
- W3C Verifiable Credentials: issued by ShariaCouncil passport holders (certifiers) with `verified = true`. Standard format portability. Any compliant institution globally can verify a sanad credential without calling back to the protocol. Credentials are anchored to both the issuer's passport and the subject producer's passport.
- Blockchain Audit: immutable on-chain record of all halal attestations, credential issuances, and verification events. Full data lineage from raw signal to issued credential. Every event is traceable to the passport that authorized it.

**Layer 03 · Analysis Layer**
- AI Halal Compliance Scoring: machine learning models over multi-source compliance signals. Ingredient conflict detection, process adherence scoring, cross-contamination risk assessment.
- Financial Readiness Scoring: structured data for Islamic trade finance and supply chain financing underwriting. Halal compliance score + supply chain integrity score + producer reliability score.
- Continuous Anomaly Detection: real-time monitoring of compliance signals. Flags single-source claims, detects degradation in supplier compliance, alerts certifiers to audit triggers.

**Layer 04 · Application Layer**
- Producer Console: halal compliance dashboard, credential wallet, evidence submission interface. Mobile-optimized for SME producers. Offline-capable.
- Consumer Verify App: QR code scan → full supply chain trace → cryptographic trust verification. Shows attested chain from source to shelf. Available as standalone PWA or embeddable widget.
- Institutional API: certifier portal for credential issuance, regulator dashboard for oversight, Islamic bank API for compliance data access. All access via documented open APIs.

### 5.3 TawfPassport: The Universal Identity Root

The TawfPassport is not merely an authentication mechanism — it is the structural foundation of the sanad trust model. Every actor, every credential, every verification event is anchored to a passport.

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
│                                                                      │
│   ┌─────────────────────────────────────────────────────────────┐   │
│   │ TAWFPASSPORT CONTRACT (ERC-5192 + W3C VC)                     │   │
│   │ Ethereum Sepolia: 0x68A39923A1b80F3d48B4bd60FBe4187Ff2B0a38e│   │
│   │ • 1 passport per address (soulbound, non-transferable)        │   │
│   │ • issuePassport(addr, type, metadataURI) → ISSUER_ROLE       │   │
│   │ • setVerified(addr, bool) → ADMIN_ROLE                       │   │
│   │ • updateMetadata(tokenId, ipfsUri) → holder or admin         │   │
│   │ • renouncePassport() → holder self-burn                      │   │
│   │ • revokePassport(tokenId) → ADMIN_ROLE                       │   │
│   │                                                               │   │
│   │ W3C Verifiable Credential Support:                            │   │
│   │ • setIssuerDID(did) → ADMIN_ROLE (e.g. did:ethr:0x...)      │   │
│   │ • issueCredential(holder, hash, vcIPFSUri) → ISSUER_ROLE    │   │
│   │ • revokeCredential(holder, hash) → ADMIN_ROLE                │   │
│   │ • isCredentialValid(holder, hash) → on-chain revocation check│   │
│   │ • getCredentialCount(holder) → number of VCs issued          │   │
│   └─────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────┘
```

**Passport as Supply Chain Identity**

In the sanad model, every link in the halal supply chain holds a TawfPassport:

| Supply Chain Actor | PassportType | Role in Sanad |
|---|---|---|
| Farmer / Raw Material Producer | Organization (2) | Submits farm-level halal evidence; receives upstream credential |
| Slaughterhouse / Processor | Organization (2) | Submits processing compliance data; chains to upstream credential |
| Manufacturer / Brand | Organization (2) | Submits ingredient and process data; issues product-level VCs |
| Halal Certifier | ShariaCouncil (3) | Issues cryptographically signed halal attestations; audits supply chain |
| Government Regulator | ShariaCouncil (3) | Verifies regulatory compliance; elevated credential access |
| Islamic Bank / Takaful | Organization (2) | Accesses compliance data for financing and insurance underwriting |
| Consumer | Muzakki (0) | Scans and verifies halal claims; contributes community trust scores |
| Smallholder Farmer / Worker | Mustahik (1) | Zakat-eligible identity; welfare and aid distribution verification |

**Passport Metadata (IPFS)**

Each passport's `metadataURI` points to an IPFS document containing:
- Legal entity name / individual identity
- Physical address / operational location
- Supply chain role description
- Accreditation and certification history
- Public key for DID resolution
- Optional: business license, halal certification history, audit trail

The IPFS metadata is extensible — new fields can be added without contract migration. The `updateMetadata` function allows credential renewal without re-issuing the passport.

**Verified Flag as Trust Gate**

The passport's `verified` flag is the trust on/off switch:

| State | Meaning | Effect |
|---|---|---|
| `verified = true` | Identity has been KYC'd and approved | Can issue credentials (ShariaCouncil), can submit evidence (Organization), can verify claims (Muzakki) |
| `verified = false` | Identity pending or suspended | Read-only access; cannot issue credentials or submit new evidence |

This enables graceful suspension without passport revocation — a certifier under investigation can be temporarily un-verified while maintaining their identity record.

### 5.4 Passport-Gated Privacy & Consent Architecture

Sanad enforces data privacy at the identity layer — through the TawfPassport itself — rather than through a separate ZK protocol. The passport's ERC-5192 soulbound design, combined with its role-based access control and consent-gated sharing, provides a simpler and more auditable privacy model.

```
┌─────────────────────────────────────────────────────────────────────┐
│           PASSPORT-GATED PRIVACY & CONSENT FLOW                      │
│                                                                      │
│   PRODUCER                            CONSUMING PARTY               │
│   ┌──────────────────┐               ┌──────────────────┐           │
│   │ TawfPassport     │               │ TawfPassport     │           │
│   │ Organization (2) │               │ ShariaCouncil(3) │           │
│   │ verified = true  │               │ or Organization  │           │
│   │                  │               │                  │           │
│   │ Consent Grant:   │               │ Request Access:  │           │
│   │ "Share halal     │──────────────▶│ "Read compliance │           │
│   │  compliance      │   On-chain    │  credential for  │           │
│   │  credential      │   consent     │  product X"      │           │
│   │  with certifier  │   record      │                  │           │
│   │  Y for 90 days"  │               │ Access Granted:  │           │
│   │                  │◀──────────────│ Only if consent  │           │
│   └──────────────────┘               │ exists on-chain  │           │
│                                       └──────────────────┘           │
│                                                                      │
│   WHAT IS SHARED (per consent scope):                                 │
│   ✓ Halal compliance status (compliant / non-compliant)               │
│   ✓ Certifier identity and accreditation status                       │
│   ✓ Supply chain link attestations (as consented)                     │
│   ✓ Credential issuance and expiry dates                              │
│                                                                      │
│   WHAT REMAINS PRIVATE (never shared):                                │
│   ✗ Supplier identities (unless explicitly consented)                 │
│   ✗ Proprietary formulations and ratios                               │
│   ✗ Full supply chain graph structure                                 │
│   ✗ Internal process documentation                                    │
│   ✗ Producer passport metadata beyond what is consented               │
└─────────────────────────────────────────────────────────────────────┘
```

**Passport-Based Consent Model**

The TawfPassport's on-chain architecture enables cryptographically enforceable consent:

| Consent Dimension | Mechanism |
|---|---|
| **Who can access** | Gated by consuming party's passport type and verified status. Only verified ShariaCouncil or Organization passports can request credential access. |
| **What is shared** | Producer specifies credential scope at time of consent grant — which credentials, which fields, which supply chain links. |
| **How long** | Consent grants are time-bound. Producer sets an expiry (e.g., 90 days). After expiry, access is automatically revoked at the protocol level. |
| **Revocability** | Producer can revoke consent at any time. Revocation is recorded on-chain and enforced immediately at the API gate. |
| **Auditability** | Every consent grant, access request, and credential read is recorded on-chain. Full audit trail of who accessed what, when, and under whose consent. |

**Identity Binding via TawfPassport**

```
┌──────────────────────────────────────────────────────┐
│         PASSPORT AS IDENTITY & PRIVACY ROOT          │
│                                                      │
│  1 Wallet Address = 1 Passport = 1 Identity          │
│                                                      │
│  ┌─────────────────────────────────────────────┐    │
│  │ TawfPassport Contract (ERC-5192)            │    │
│  │                                             │    │
│  │ • passportType → Role in ecosystem          │    │
│  │ • verified → Trust status                  │    │
│  │ • metadataURI → IPFS identity document      │    │
│  │ • tokenId → Immutable on-chain identifier   │    │
│  │                                             │    │
│  │ Combined, these 4 fields create a            │    │
│  │ complete, portable, verifiable identity      │    │
│  │ that requires no separate DID registry.      │    │
│  └─────────────────────────────────────────────┘    │
│                                                      │
│  Identity Data (IPFS via metadataURI):               │
│  • Legal entity name / individual identity           │
│  • Operational location & contact                    │
│  • Accreditation / certification history             │
│  • Public key for off-chain message signing          │
│  • Credential index (links to issued VCs)            │
└──────────────────────────────────────────────────────┘
```

**How Passport Replaces the Legacy ZK DID Model**

| Legacy (tawf-id) | Modern (TawfPassport) |
|---|---|
| Separate DID Registry contract for identity resolution | Passport contract IS the identity registry — `getPassportType(addr)` and `isVerified(addr)` resolve identity in one call |
| Groth16 ZK proofs for privacy-preserving compliance | Consent-gated access control for privacy — compliance data shared only with explicitly authorized parties |
| Nullifier scheme (η = Poseidon(sk_did, cycle_id)) for anti-double-claim | ERC-5192 soulbound (1:1 wallet binding) prevents Sybil and double-identity natively |
| Client-side WASM proof generation in browser | Server-side consent validation at API gate — no browser computation required |
| Separate circuit compilation and trusted setup | No circuits, no trusted setup — simpler, faster, auditable |
| ~192 byte proofs, ~230k gas verification | On-chain consent records + off-chain credential storage (IPFS) — lower gas, simpler architecture |

---

## 6. Core Features & Functional Requirements

### 6.1 Producer Halal Compliance Console

| Feature | Requirement |
|---|---|
| TawfPassport-Linked Login | Producer authenticates via wallet holding an Organization passport. Passport type and verified status determine access level. |
| Halal Evidence Submission | Submit ingredient sourcing records, lab test results, auditor reports, and supplier credentials. Each submission authenticated via the producer's TawfPassport and recorded on-chain. |
| Credential Wallet | View and manage all issued halal compliance Verifiable Credentials. Export for sharing with certifiers, regulators, and buyers. |
| Supply Chain Builder | Define and attest supply chain links — raw material → processing → manufacturing → distribution. Each link references upstream sanad credentials. |
| Consent Management | Granular permission management: producer decides which certifier or buyer sees which credentials, for how long, and at what granularity. Consent grants recorded on-chain via TawfPassport. |
| Compliance Dashboard | Real-time view of halal compliance status, pending verifications, credential expiry warnings, and audit triggers. |
| Offline-First Design | Mobile-optimized for SME producers in low-connectivity environments. Data synced when connection available. |

### 6.2 Halal Certifier & Auditor Tools

| Feature | Requirement |
|---|---|
| Passport-Gated Credential Issuance | Only ShariaCouncil passport holders (certifiers, auditors) with `verified = true` can issue halal attestations on the protocol. |
| Cryptographic Attestation Issuance | Issue halal compliance Verifiable Credentials in W3C VC format. Cryptographically signed by certifier DID. Portable across all compliant institutions. |
| Multi-Source Verification Dashboard | View all evidence streams for a producer: lab tests, supplier credentials, field audit reports. Anomaly detection highlights conflicting signals. |
| Once-and-Forever Attestation | Each halal attestation verified once at protocol layer. Downstream certifiers and regulators inherit trust without re-auditing. |
| Audit Trail Access | Full immutable lineage for every attested credential: raw data sources, verification events, issuer identity. Auditable by any party. |
| Continuous Compliance Monitoring | Real-time alerts on supplier credential expiry, ingredient source changes, or flagged anomalies — enabling proactive re-audit, not reactive crisis response. |
| Consumer Verification QR Generation | Generate consumer-facing QR codes linked to product-level halal credentials. Consumer scans → traces to source. |

### 6.3 Consumer Verification Application

| Feature | Requirement |
|---|---|
| QR Code Scan-to-Verify | Consumer scans product QR code → sees full attested halal supply chain: farm → processor → manufacturer → certifier. |
| Cryptographic Trust Display | Shows verification status: ✓ independently attested by [certifier] on [date] · ✓ supply chain complete · ✓ no anomalies detected. |
| Supply Chain Visualization | Interactive view of the halal supply chain: each link, each attestation, each certifier. Tappable for details. |
| Community Trust Scoring | Muzakki passport holders can rate and report. Community trust scores supplement protocol trust scores. |
| Report Suspicious Claims | Flag products with potentially fraudulent halal claims. Reports feed into the anomaly detection layer. |
| Offline Verification | Previously scanned and cached verifications accessible without connection. Consumer not dependent on live connectivity at point of purchase. |

### 6.4 Institutional Access Interface

| Feature | Requirement |
|---|---|
| API-First Design | All institutional access via open, documented REST and GraphQL APIs. No closed data portal. |
| Passport-Gated Access | Institutional API access requires an Organization or ShariaCouncil passport. Access tier determined by passport type and verified status. |
| Zero Re-Audit | Institutions trust the sanad credential as-issued. No additional halal verification workflows required. |
| Halal Supply Chain Financing Data | Pre-structured data outputs for Islamic trade finance: halal compliance score, supply chain integrity rating, producer reliability metrics. |
| Takaful Risk Assessment Data | Supply chain data formatted for halal supply chain insurance underwriting: risk factors, compliance history, supplier stability. |
| Regulatory Oversight Dashboard | Government halal authorities access aggregated compliance data, anomaly reports, and market-wide halal integrity metrics. |
| Zakat & Waqf Eligibility Verification | Verified supply chain data enables zakat institutions to verify mustahik farmers, and waqf endowments to verify halal project compliance. |

### 6.5 Trust & Verification Protocol

| Feature | Requirement |
|---|---|
| TawfPassport Identity Root | Every verification event is anchored to the passport of the submitting party. No anonymous attestations. Full accountability. ERC-5192 soulbound design prevents Sybil attacks — one address, one identity, one role. |
| Multi-Source Convergence | Verified halal compliance requires agreement across at least two independent signals: lab test + auditor attestation, or supplier credential + lab test, etc. Single-source claims are flagged as unverified. |
| Once-and-Forever Attestation | Each halal compliance data point verified once at infrastructure level. All downstream parties inherit trust without re-running verification. |
| Immutable Audit Trail | Every attestation recorded on-chain. Full lineage from raw evidence to issued credential auditable by any party with passport access. |
| Consent-Gated Privacy | Compliance data shared only through explicit on-chain consent grants. Producer passport controls who sees what and for how long. Consent can be revoked at any time. |
| Passport-Based Anti-Fraud | ERC-5192 soulbound design (1:1 wallet binding) prevents duplicate identities and Sybil attacks. The `verified` flag provides a trust gate that can be suspended without revoking the passport — enabling graceful enforcement. |
| Trust Score Protocol | Protocol-layer trust score calculated from: multi-source convergence rate, certifier reputation history (via TawfReputation), anomaly frequency, community trust signals. Published and continuously monitored. |

---

## 7. Design Principles

Seven foundational principles govern every product, architecture, and partnership decision at sanad. These are derived from 5am.earth's six principles, extended with the Islamic ethical dimension from Tawf Foundation's charter.

| # | Principle | Application |
|---|---|---|
| I | **Producer data sovereignty. Always.** | Halal compliance data cannot be shared without explicit producer consent. Producers hold their own credentials via their DID. No platform — including sanad — can revoke or share producer data unilaterally. Certifiers attest; they do not own. |
| II | **Certify once. Trust everywhere.** | The same verified halal credential is trusted by every certifier, regulator, bank, and consumer. No duplication. No re-audit. This is both a cost reduction principle and a market access principle. |
| III | **Open standards, interoperable by design.** | W3C Verifiable Credentials, Decentralized Identifiers (DIDs), and ERC-5192 soulbound tokens are used throughout. Any compliant system globally can read a sanad credential. No certifier lock-in. No proprietary formats. |
| IV | **Neutral infrastructure stewardship.** | Sanad is not a halal certifier and not a platform. It does not compete with certification bodies. It governs the verification infrastructure that enables them. Certifiers are partners, not competitors. |
| V | **Auditor-and-scholar-in-the-loop.** | Technology augments halal certifiers and Sharia scholars; it does not replace them. Cryptographic proofs verify data integrity; scholars verify halal compliance. The human judgment of qualified certifiers is irreplaceable and non-automatable. |
| VI | **Tayyib, not just halal.** | Sanad verifies not only permissibility (halal) but goodness and integrity (tayyib). Ethical labor, environmental stewardship, and fair trade are verification signals alongside ritual compliance. The Islamic ethical standard is the ceiling, not the floor. |
| VII | **Long-term resilience over short-term extraction.** | Built for decades, not quarters. No financial engineering that extracts value from the halal ecosystem. Patient, non-extractive growth mandate. Part of the Tawf Foundation's long-horizon stewardship. |

---

## 8. Technology Stack

### 8.1 Identity & Passport
- **TawfPassport** (ERC-5192 soulbound NFT) — universal identity root
  - Deployed on Ethereum Sepolia: `0x68A39923A1b80F3d48B4bd60FBe4187Ff2B0a38e`
  - 4 role types: Muzakki, Mustahik, Organization, ShariaCouncil
  - 1:1 address binding, globally locked, non-transferable
  - IPFS metadata URI for extensible off-chain identity data
  - RBAC: ISSUER_ROLE and ADMIN_ROLE via OpenZeppelin AccessControl
- **TawfReputation** — on-chain reputation scoring linked to passport
- **VotingNFT** — tiered governance voting power (1/2/3) based on participation metrics

### 8.2 Passport-Powered Identity & W3C Verifiable Credentials
- **TawfPassport** (ERC-5192 soulbound NFT) — serves as both identity layer and W3C VC issuance/revocation anchor
  - 1:1 wallet binding replaces separate DID registries
  - 4 role types (Muzakki, Mustahik, Organization, ShariaCouncil) define ecosystem permissions
  - `verified` flag gates credential issuance and evidence submission
  - IPFS metadata URI stores identity documents, accreditation records, and credential indices
  - On-chain consent records for producer data sharing authorization
  - Role-based access control at the protocol level — no separate access management system needed
- **Native W3C VC Issuance** — built directly into the passport contract
  - `setIssuerDID(did)` — configure the VC issuer's DID (e.g., `did:ethr:0x68A39923...`)
  - `issueCredential(holder, credentialHash, vcIPFSUri)` — ISSUER_ROLE records `keccak256(VC)` on-chain with IPFS URI
  - `revokeCredential(holder, credentialHash)` — ADMIN_ROLE invalidates a VC; `isCredentialValid()` returns false
  - `getCredentialCount(holder)` — query how many VCs a holder has received
  - `CredentialIssued` / `CredentialRevoked` events — full audit trail of VC lifecycle
- **W3C VC Format** — compliant with W3C Verifiable Credentials Data Model v1.1
  ```json
  {
    "@context": ["https://www.w3.org/2018/credentials/v1"],
    "type": ["VerifiableCredential", "TawfPassportCredential"],
    "issuer": "did:ethr:0x68A39923A1b80F3d48B4bd60FBe4187Ff2B0a38e",
    "credentialSubject": {
      "id": "did:ethr:0x...holderAddress",
      "passportType": "ShariaCouncil",
      "verified": true,
      "reputation": 150
    },
    "proof": { "type": "EcdsaSecp256k1Signature2019", ... }
  }
  ```
- **On-Chain Revocation** — relying parties call `isCredentialValid(holder, credentialHash)` to verify a VC has not been revoked; no off-chain revocation list needed

### 8.3 Blockchain & Audit
- **Ethereum Sepolia** — TawfPassport deployment (identity + W3C VC issuance/revocation)
- **Blockchain-agnostic** — sanad protocol designed for multi-chain deployment (EVM + SVM via Solana Anchor support from tabah-protocol)
- On-chain record of all halal attestations, credential issuances (`credentialHash`), and verification events
- Immutable audit trail: full lineage from raw evidence to issued credential
- On-chain revocation: `isCredentialValid(holder, credentialHash)` — verifiable by any relying party without trust assumptions

### 8.4 DID & Credentials
- W3C Decentralized Identifiers (DIDs) — `did:ethr` method; each wallet address = DID
- Identity resolution via TawfPassport: `getPassportType(addr)`, `isVerified(addr)`
- W3C Verifiable Credentials (VCs) — issued natively by the passport contract; IPFS storage with on-chain hash anchoring
- `setIssuerDID(did)` — passport contract stores the credential issuer's DID for VC issuance
- EcdsaSecp256k1Signature2019 proof type for VC signing
- DID Document referenced via passport's IPFS `metadataURI`: public keys, service endpoints, credential indices

### 8.5 AI & Analysis
- AI-powered halal compliance scoring engine
- Cross-contamination risk detection: ingredient conflict analysis
- Financial readiness scoring: structured data for Islamic trade finance underwriting
- Multi-source convergence validation: flags single-source claims
- Anomaly detection: real-time supplier credential degradation monitoring

### 8.6 Application & Integration

| Component | Technology |
|---|---|
| Frontend Framework | React 19 + TypeScript |
| Build Tool | Vite |
| Styling | Tailwind CSS v4 |
| Auth & Wallet | RainbowKit + wagmi + viem |
| API Backend | Hono (Bun) |
| Smart Contracts | Solidity (Foundry + Hardhat) |
| ZK Circuit Compilation | Circom 2.1.6 + snarkjs |
| Package Manager | pnpm + Turborepo monorepo |
| Deployment | Vercel |
| Multi-Language | EN · ID · AR · MS |

### 8.7 Existing Tawf Ecosystem Components Leveraged

| Tawf Component | Role in Sanad |
|---|---|
| **tawf-gov / TawfPassport** | Universal identity root AND W3C VC issuance/revocation anchor. Every actor's role, permissions, and trust status flow from passport type and verified flag. Native `issueCredential()` / `revokeCredential()` for halal compliance VCs. |
| **tawf-gov / ProposalManager** | Certifier accreditation proposals, halal standard updates, protocol upgrades. Organization passport required for creation; ShariaCouncil for review. |
| **tawf-gov / TawfReputation** | Certifier reputation scoring. Audit history, credential issuance quality, anomaly rate. Feeds into trust score protocol. |
| **tawf-gov / VotingNFT** | Tiered governance. Pipeline for protocol governance: certifier voting on halal standard updates, community voting on trust signals. |
| **tawf-finance** | Halal supply chain financing integration. Verified compliance data feeds into ethical MSME investment platform. |
| **tabah-protocol** | Supply chain emergency response. Climate disaster detection → verified halal supply chain aid campaigns. |
| **Sharia-Capital-Standard** | AAOIFI-aligned compliance primitives. SCS-3 Vault Engine for halal supply chain investment pools. |

---

## 9. Founding Ecosystem & Partners

Sanad is incubated within the Tawf Foundation ecosystem, inheriting its existing infrastructure, governance model, and Sharia compliance framework. The founding ecosystem consists of the following partner categories.

### 9.1 Core Infrastructure Partners (Existing)

| Partner | Contribution |
|---|---|
| **Tawf Foundation** | Parent organization. Provides governance, Sharia Council oversight, and long-horizon stewardship mandate. Operates the TawfPassport identity infrastructure and tawf-gov on-chain governance. |
| **tawf-gov** | On-chain governance backbone. TawfPassport (ERC-5192), ProposalManager, TawfReputation, VotingNFT. Provides the identity, reputation, and governance layer for the entire sanad ecosystem. |
| **tawf-id** | Zero-knowledge DID protocol. Provides the privacy-preserving verification layer: Groth16 proofs, nullifier scheme, W3C VCs, DID Registry. |
| **tawf-finance** | Ethical DeFi infrastructure. Halal supply chain financing, Baitul Tamwil cooperatives on-chain, MSME purchase order funding. |
| **tabah-protocol** | AI emergency response module. Supply chain disruption detection, verified aid distribution, ziswaf campaign creation. |

### 9.2 Halal Certification Partners (Proposed)

| Partner Category | Role |
|---|---|
| **National Halal Certification Bodies** | Primary credential issuers. LPPOM MUI (Indonesia), JAKIM (Malaysia), MUIS (Singapore), GAC (Gulf), etc. Hold ShariaCouncil passports with credential issuance privileges. |
| **Independent Halal Auditors** | Field auditors and inspectors. Conduct on-site verification, submit attested audit reports to the Intelligence Layer. |
| **Halal Testing Laboratories** | Ingredient analysis and contaminant testing. Lab results cryptographically signed and submitted as verification signals. |
| **Sharia Scholar Networks** | Scholarly review of halal standards, dispute resolution on contested claims, protocol governance participation. |

### 9.3 Supply Chain Partners (Proposed)

| Partner Category | Role |
|---|---|
| **Producer Cooperatives & Associations** | Farmer groups, manufacturer associations, halal industry bodies. Onboarding channel for producers. |
| **Halal Ingredient Suppliers** | Raw material and ingredient suppliers. Contribute upstream halal credentials to the supply chain. |
| **Halal Logistics Providers** | Transport and warehousing with halal-compliant segregation. Contribute logistics attestations to prevent cross-contamination. |
| **Retail & E-Commerce Platforms** | Consumer-facing distribution. Embed sanad QR verification on halal product listings. |

### 9.4 Financial & Regulatory Partners (Proposed)

| Partner Category | Role |
|---|---|
| **Islamic Banks** | Halal trade finance, supply chain financing. Consume sanad compliance data for underwriting. |
| **Takaful Providers** | Halal supply chain insurance. Consume sanad risk assessment data. |
| **Government Halal Authorities** | Regulatory oversight. BPJPH (Indonesia), JAKIM (Malaysia), etc. Hold ShariaCouncil passports with elevated access. |
| **Zakat Institutions** | Mustahik farmer verification, halal supply chain zakat distribution. |
| **Waqf Endowments** | Halal infrastructure investment, supply chain development funding. |

### 9.5 Partner Intake Policy

Sanad takes on a limited number of implementation and technology partners each year through the Tawf Foundation partner intake process. Qualified organizations submit a one-page brief to sanad@tawf.foundation. The foundation responds within 14 business days.

| Inquiry Type | Description |
|---|---|
| For Certifiers | Halal certification bodies seeking to issue portable credentials on the sanad protocol |
| For Producers | Producer organizations seeking to build portable halal compliance profiles |
| For Institutions | Islamic banks, takaful, regulators seeking API access to verified compliance data |
| For Data Contributors | Labs, auditors, logistics providers contributing verification signals |
| For Funders | Organizations supporting sanad infrastructure development |

---

## 10. Geographic Scope & Market Focus

| Region | Context |
|---|---|
| **Indonesia** | Primary market. World's largest Muslim population. BPJPH halal certification mandate (Law 33/2014). LPPOM MUI existing infrastructure. High SME producer density. Deep tawf-gov existing community presence. |
| **Malaysia** | Core market. JAKIM halal certification is global gold standard. Advanced halal ecosystem infrastructure. Strong Islamic finance sector. |
| **Southeast Asia (Broader)** | Singapore (MUIS), Brunei, Thailand (CICOT), Philippines. Growing halal export markets. Regional halal hub ambitions. |
| **Middle East** | GCC halal import market. GAC (Gulf Accreditation Center). UAE, Saudi Arabia halal ecosystem. Large import-dependent halal consumer base. |
| **South Asia** | India, Pakistan, Bangladesh. Large Muslim populations. Growing halal certification infrastructure. Significant producer base. |
| **Global Halal Market** | $2T+ global halal economy. Europe, Africa, Americas halal consumer markets. Export-oriented producers needing multi-certifier portability. |

### 10.1 Language Support

| Language | Rationale |
|---|---|
| English (EN) | Global lingua franca; international trade and certification |
| Indonesian (ID) | Primary market; 230M+ population |
| Arabic (AR) | Islamic scholarly language; GCC market access |
| Malay (MS) | Malaysia, Singapore, Brunei markets |

---

## 11. Value Propositions by Stakeholder

### 11.1 Producers & Manufacturers
- Build a portable, cryptographically verified halal compliance profile for the first time
- Certify once — trusted by every certifier and market globally
- Retain full control over supply chain data — no institution accesses proprietary data without consent
- Access Islamic trade finance and halal supply chain financing enabled by verified compliance data
- Publish consumer-facing halal verification that traces product to source
- Privacy-preserving compliance proofs via zero-knowledge — no trade secret exposure

### 11.2 Halal Certifiers & Auditors
- Issue cryptographically verifiable halal attestations — W3C VCs, not PDFs
- Reduce redundant audit work by trusting upstream sanad attestations
- Access producer compliance history without starting from zero
- Real-time continuous compliance monitoring — proactive re-audit, not reactive response
- Cryptographic issuance tools with full audit trail
- Expanded market reach — credentials trusted by all compliant institutions globally

### 11.3 Consumers
- Scan a product QR code and trace its halal compliance to the source — farm to table
- Cryptographic trust verification — not blind faith in a logo
- View the full attested supply chain: every link, every certifier, every verification event
- Contribute to community trust scores and report suspicious claims
- Make informed halal purchasing decisions backed by cryptographic proof
- Works offline — scan and verify anywhere, synced when connected

### 11.4 Islamic Financial Institutions
- 60–80% reduction in halal compliance verification costs through shared infrastructure
- Access to verified halal producers for trade finance and supply chain financing
- Pre-structured compliance data: halal score, supply chain integrity, producer reliability
- Zero re-audit cost — trust the sanad credential as issued
- Reduced financing risk through multi-source verified compliance data
- Takaful underwriting data: compliance history, supplier stability, risk factors

### 11.5 Government Halal Regulators
- Real-time oversight of halal compliance at market scale
- Aggregated compliance data, anomaly reports, market-wide halal integrity metrics
- Reduced enforcement cost — cryptographic verification replaces manual inspection
- Interoperable with any compliant certifier — no vendor lock-in to proprietary systems
- Consumer protection: fraudulent halal claims structurally detectable

---

## 12. Success Metrics & KPIs

### 12.1 Platform-Level Metrics

| Metric | Target | Notes |
|---|---|---|
| TawfPassports Issued | 10,000+ | Producers, certifiers, and institutions onboarded with verified passports |
| Halal Verifiable Credentials Issued | 50,000+ | Cumulative halal compliance credentials on the sanad protocol |
| Supply Chain Links Attested | 100,000+ | Individual supply chain attestations (ingredient, process, logistics) |
| Certified Halal Products | 20,000+ | Products with consumer-verifiable halal QR codes |
| Protocol Trust Score | 99.2% | Accuracy of issued credentials at institutional read point |
| Verification Cost Reduction | 60–80% | Reduction in redundant halal certification costs for partner institutions |
| Certifier Partners | 10+ | Halal certification bodies issuing credentials on sanad |
| Producer Organizations | 50+ | Producer networks and manufacturer associations onboarded |

### 12.2 Producer-Level Success Metrics
- Number of active producer DIDs issued via TawfPassport
- Number of halal compliance Verifiable Credentials in circulation per producer
- Number of certifiers trusting producer credentials without re-audit
- Producer consent events (data shared / data withheld ratio)
- Time from enrollment to first portable credential issuance
- Halal supply chain financing accessed using sanad compliance data

### 12.3 Consumer-Level Success Metrics
- Number of Muzakki passport holders active on consumer verify app
- Number of QR code scans per month
- Products verified per consumer per month
- Community trust contributions (ratings, reports)
- Trust score correlation: community trust vs. protocol trust alignment

### 12.4 Institutional Success Metrics
- Number of API calls per institution per month
- Halal trade finance transactions enabled by sanad compliance data
- Takaful policies written using sanad-verified supply chain data
- Halal compliance verification cost per producer (pre- and post-sanad benchmark)
- Regulatory enforcement actions triggered by sanad anomaly detection

### 12.5 W3C Verifiable Credential Metrics
- W3C VCs issued on-chain via TawfPassport per month
- Credentials revoked per month (issuer invalidation)
- On-chain `isCredentialValid()` lookups by relying parties per month
- Credential verification time (target: single RPC call, <200ms)
- Credentials per holder ratio (average VCs per passport address)

---

## 13. Non-Functional Requirements

| Requirement | Specification |
|---|---|
| **Data Sovereignty** | Producer consent required for every data share event. Technical enforcement via TawfPassport role-based access and consent records on-chain, not policy layer. Producers can revoke consent at any time; revocation is protocol-enforced. |
| **Portability** | All credentials in W3C Verifiable Credential format. No proprietary lock-in. Readable by any compliant global system. Producer can export and migrate credentials without platform permission. |
| **Immutability** | All attestations recorded on-chain. No post-hoc modification of verified halal compliance data. Full lineage from raw evidence to issued credential. |
| **Privacy by Design** | Data minimization at credential level. Institutions receive only what the producer has consented to share. Passport-gated disclosure ensures data is only visible to explicitly authorized parties. |
| **Transparency** | Open protocol. Any party with appropriate passport can audit the trust chain from raw evidence to issued credential. Protocol trust score is published and continuously monitored. |
| **Accessibility** | Mobile-first, offline-capable for low-connectivity production environments. Multi-language (EN/ID/AR/MS). Consumer verification works offline with cached credentials. |
| **Interoperability** | Open standards throughout: W3C VCs, DIDs, ERC-5192. No layer requires proprietary integration. Designed to compose with external halal certification systems and regulatory databases. |
| **Resilience** | No single point of failure at protocol layer. Blockchain-agnostic architecture (EVM + SVM). Sanad operates as neutral infrastructure under Tawf Foundation stewardship — not a critical dependency on any single certifier or regulator. |
| **Auditability** | Full lineage from raw evidence input to verified credential output. Accessible to credentialed auditors, regulators, and Sharia Council members. Every attestation is timestamped, signed, and immutably recorded. |
| **Scalability** | Protocol designed for millions of products and supply chain links. Credential verification via single on-chain `isCredentialValid()` call. Off-chain evidence storage (IPFS) with on-chain hash anchoring for integrity. Consumer verification via QR code with credential hash lookup. |
| **Sharia Compliance** | AAOIFI-aligned architecture. Sharia Council governance. Tayyib (ethical beyond halal) verification signals. Zakat and waqf integration at protocol level. No riba, no gharar, no maysir in any protocol mechanism. |

---

## 14. Governance & Organizational Structure

Sanad operates as a sub-project of the Tawf Foundation, governed through the existing tawf-gov on-chain DAO infrastructure with explicit Sharia Council oversight.

### 14.1 Organizational Structure

```
Tawf Foundation (non-profit)
├── Sharia Council (scholarly oversight)
│   └── Reviews halal standards, adjudicates disputes, approves protocol upgrades
├── Tawf Labs (R&D)
│   ├── tawf-gov → Governance & identity infrastructure (TawfPassport + W3C VCs)
│   ├── tawf-finance → Ethical finance infrastructure
│   ├── tabah-protocol → Emergency response + ziswaf
│   └── sanad → HALAL SUPPLY CHAIN TRUST INFRASTRUCTURE ← THIS DOCUMENT
└── Community DAO (on-chain governance)
    ├── ProposalManager → Protocol upgrades, certifier accreditation
    ├── TawfReputation → Certifier scoring, trust metrics
    ├── VotingNFT → Tiered governance (1/2/3 voting power)
    └── ZakatEscrowManager → Halal supply chain zakat distribution
```

### 14.2 Governance Specifications

| Dimension | Specification |
|---|---|
| Legal Form | Sub-project of Tawf Foundation (non-profit foundation). Not a data broker. Not a platform. Not a certifier. |
| Parent Governance | Governed by and accountable to the Tawf Foundation and its Sharia Council. |
| On-Chain Governance | tawf-gov ProposalManager and VotingNFT for protocol upgrades, certifier accreditation, halal standard updates. |
| Sharia Council Role | Reviews and adjudicates halal compliance standards. Approves certifier accreditation. Resolves disputes on contested halal claims. Holds ShariaCouncil passports with elevated governance privileges. |
| Certifier Governance | Halal certification bodies hold ShariaCouncil passports. Their reputation (TawfReputation) determines credential issuance weight. Accredited certifiers vote on protocol-level halal standard updates. |
| Community Governance | Muzakki passport holders participate in community trust scoring and governance voting via VotingNFT tiered system. |
| Revenue Model | Not publicly disclosed. Likely institutional API access model given Tawf Foundation structure. No per-credential fee to producers. No data monetization. |
| Protocol Upgrade Authority | Tawf Labs (R&D) proposes; Sharia Council reviews; Community DAO votes. Multi-sig execution via tawf-gov multi-sig. |

### 14.3 Passport-Based Access Control Matrix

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

## 15. Open Questions & Gap Analysis

The following items represent open questions for prospective implementation.

### 15.1 Commercial & Operational Model
- Revenue model: how does sanad fund ongoing protocol operations?
- Institutional API pricing: subscription, per-call, or membership-based?
- Does the protocol charge producers for credential issuance, or is it funded by certifier/institutional API fees?
- How are halal certifiers compensated or incentivized for issuing credentials on sanad vs. their proprietary systems?
- What is the minimum viable deployment size for a new certifier partner?

### 15.2 Technical Specifics
- What is the target for credential issuance throughput per certifier per day?
- Should sanad credentials be deployed on Ethereum Sepolia (existing TawfPassport chain), or a new deployment chain?
- What is the IPFS pinning and availability strategy for passport metadata, VC JSON-LD documents, and off-chain evidence?
- Smart contract upgrade mechanism: upgradeable proxies or immutable redeploy?
- VC signing key management: which entity holds the private key that signs Verifiable Credentials as the `issuer` DID?

### 15.3 Halal Certification Standards
- How does the protocol handle differences between halal standards (MUI vs. JAKIM vs. GAC vs. other national standards)?
- Should the VC credential schema encode a specific halal standard, or include a `halalStandard` field for standard-agnostic verification?
- How are cross-standard equivalences handled? Can a MUI-certified product automatically satisfy JAKIM requirements?
- What is the dispute resolution process when one certifier contests another certifier's attestation?

### 15.4 Regulatory & Compliance
- How does sanad interact with mandatory halal certification laws (e.g., Indonesia's BPJPH mandate under Law 33/2014)?
- Does sanad replace or supplement government halal certification? Is it designed as a complement to existing national certification frameworks?
- Data residency: how does the protocol handle jurisdictional data storage requirements (e.g., Indonesia's PDPA)?
- What is the regulatory status of on-chain W3C Verifiable Credentials as halal certification evidence in different jurisdictions?

### 15.5 Scalability & Adoption
- What is the expected time-to-integration for a new halal certification body partner?
- How many supply chain links can a single product credential support before on-chain storage costs become prohibitive?
- What is the strategy for onboarding SME producers who may not hold crypto wallets?
- How does consumer adoption scale? Is there a plan for embedding sanad QR verification in existing halal product labeling standards?

### 15.6 Integration with the Broader Tawf Ecosystem
- How does sanad's compliance data feed into tawf-finance's Baitul Tamwil lending decisions?
- Can a producer's sanad compliance history improve their tawf-finance investment terms?
- How does tabah-protocol's emergency response integrate with sanad supply chain disruption detection?
- Should mustahik verification (zakat eligibility via TawfPassport Mustahik type) integrate with sanad's halal supply chain farmer identity?

---

## 16. Appendix

### A. Platform Layer Summary

| Layer | Components & Output |
|---|---|
| Identity Root · TawfPassport | ERC-5192 soulbound NFT · 4 role types · IPFS metadata · verified flag · 1:1 wallet binding · Native W3C VC issuance & revocation |
| Layer 01 · Intelligence | Lab Testing + Certifier Attestations + Supplier Credentials → verified multi-source halal compliance data stream |
| Layer 02 · Trust | TawfPassport identity root + W3C Verifiable Credentials (on-chain anchored) + Blockchain audit trail → certified halal credentials |
| Layer 03 · Analysis | AI compliance scoring + Cross-contamination risk detection + Financial readiness scoring → actionable halal integrity outputs |
| Layer 04 · Application | Producer console + Consumer verify app + Institutional API → user-facing halal trust surfaces |

### B. TawfPassport Integration Summary

| Passport Feature | sanad Usage |
|---|---|
| ERC-5192 Soulbound | Every ecosystem actor permanently bound to their role; no transfer, no Sybil |
| 4 Role Types | Muzakki=Consumer, Mustahik=Smallholder, Organization=Producer/Institution, ShariaCouncil=Certifier/Regulator |
| IPFS Metadata URI | Producer compliance profiles, certifier accreditation records, consumer identity data; also stores VC documents |
| Verified Flag | Trust gate: controls credential issuance privileges and evidence submission rights |
| AccessControl RBAC | ISSUER_ROLE mints passports + issues VCs; ADMIN_ROLE manages verification, revocation, and issuer DID |
| Renounce/Burn | Exit path; enables re-issuance under new role or after identity reset; auto-invalidates all credentials |
| **setIssuerDID / issueCredential** | W3C VC native issuance — on-chain `credentialHash` anchoring + IPFS VC JSON-LD storage |
| **revokeCredential / isCredentialValid** | On-chain VC revocation — any relying party verifies credential validity in single RPC call |

### C. Key Terminology

| Term | Definition |
|---|---|
| **Sanad** (سَنَد) | Chain of transmission; authenticated lineage. In Islamic scholarship, the chain of narrators that authenticates a hadith. In sanad protocol, the verifiable chain of halal compliance from source to consumption. |
| **Isnad** (إسناد) | The act of establishing a sanad — attributing a claim to its source through a verified chain. |
| **Matn** (متن) | The content or substance of what is transmitted. In sanad protocol, the actual halal compliance data being verified. |
| **Tayyib** (طَيِّب) | Good, pure, wholesome. The Islamic ethical quality standard beyond mere permissibility (halal). Sanad verifies tayyib signals: ethical labor, environmental stewardship, fair trade. |
| **TawfPassport** | ERC-5192 soulbound NFT. Universal identity root for the entire Tawf ecosystem. 1:1 wallet binding. 4 role types determine permissions and capabilities. Native W3C VC issuance and revocation via on-chain `credentialHash` anchoring. |
| **DID** | Decentralized Identifier — a unique identifier controlled by the identity holder, not by any platform. W3C standard. In sanad, each wallet address functions as a `did:ethr` DID resolved via TawfPassport. |
| **Verifiable Credential (VC)** | W3C standard format for cryptographically signed and portable digital credentials. A halal certificate as data, not paper. Issued on-chain via `issueCredential()`; verified via `isCredentialValid()`. |
| **credentialHash** | `keccak256(VC JSON-LD)` — stored on-chain in the TawfPassport contract. Provides tamper-proof anchoring of the off-chain VC document stored on IPFS. |
| **On-Chain Revocation** | VC validity is verifiable on-chain: `isCredentialValid(holder, credentialHash)` returns false once `revokeCredential()` is called. No off-chain revocation list or trusted third party needed. |
| **Sanad Loop** | The three-step product cycle: Producer Submits Halal Evidence → Verified at Protocol → All Parties Trust Everywhere. |
| **Multi-Source Convergence** | At least two independent verification signals (lab + auditor + supplier credential) must agree for a sanad-verified insight. Single-source claims are flagged. |
| **Verified Insight** | A halal compliance data point attested by the sanad protocol at infrastructure level and trusted by all downstream parties without re-verification. |

### D. Tawf Ecosystem Component Map

```
tawf.foundation (non-profit parent)
├── tawf-gov ──────────── Governance & Identity
│   ├── TawfPassport     Identity root + W3C VC issuer for sanad
│   ├── ProposalManager  Certifier accreditation, protocol upgrades
│   ├── TawfReputation   Certifier scoring, trust metrics
│   ├── VotingNFT        Tiered governance voting
│   └── ZakatEscrow      Halal supply chain zakat distribution
├── tawf-finance ──────── Ethical Finance
│   └── Baitul Tamwil    Halal supply chain financing
├── tabah-protocol ────── Emergency Response
│   └── ziswaf           Supply chain aid campaigns
└── sanad ─────────────── HALAL SUPPLY CHAIN TRUST ← THIS PRD
    ├── Producer Console
    ├── Consumer Verify App
    └── Institutional API
```

### E. Contact & Engagement

| Channel | Details |
|---|---|
| General Inquiries | sanad@tawf.foundation |
| Website | sanad.tawf.foundation |
| Parent Organization | tawf.foundation |
| GitHub | github.com/tawf-labs |
| Partner Intake | Submit one-page brief. Response within 14 business days. |
| Inquiry Types | For Certifiers · For Producers · For Institutions · For Data Contributors · For Funders |
| Languages | EN · ID · AR · MS |
| Legal | © 2026 Tawf Foundation |

---

*© 2026 Tawf Foundation · sanad@tawf.foundation *
*Sanad (سَنَد) — Traced to Source. Trusted Everywhere.*
*Built on TawfPassport (ERC-5192 + W3C VCs) · Governed by tawf-gov*
