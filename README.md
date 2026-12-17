# 02 AML Investigations and Real-Time Fraud Detection

Use cases: AML investigations, counter transaction pattern analysis. Typical needs: pattern detection, name matching, CNIC block list.

## 1. Problem framing

Two different jobs, two latency budgets:
- **Real-time fraud (card, wallet, IBFT, RAAST):** score each transaction in under about 50-100 ms, block or step-up.
- **AML (batch, daily):** detect laundering patterns across accounts (fan-in, fan-out, cycles, scatter-gather, mule networks), then investigate the alert and write the case narrative (STR to FMU).

Agentic part: the **investigator agent** pulls KYC, transaction history, graph neighbourhood, sanctions and CNIC list hits, then drafts the narrative. The detector is ML.

## 2. SOTA summary

- **Graph neural networks** on the transaction graph lead the research on AML. Multi-GNN (directed multigraph with reverse message passing, port numbering, ego IDs) is the reference; temporal GNNs (2025) improve on it. Rules + GBTs with graph features remain the strong production baseline.
- **Transaction foundation models** are the new direction for fraud: self-supervised models over transaction sequences (Stripe payments foundation model, Featurespace NPPR, Visa and Mastercard large transaction models, Revolut PRAGMA). A small classifier on the embedding does the real-time decision.
- **LLM agents** are entering alert investigation and SAR/STR narrative drafting, always human-in-the-loop. Direct prompting on raw case data fabricates details; multi-agent designs with validation reduce this.

## 3. Recommended approach

1. Real-time fraud: LightGBM on engineered velocity and device features, served from a feature store; add sequence embeddings later.
2. AML detection: GBT with graph features first, then a Multi-GNN challenger trained on the bank's data, warm-started and tested on IBM AMLworld synthetic data.
3. Name and CNIC screening: deterministic match + Urdu/English transliteration-aware fuzzy match; LLM only to explain near-misses.
4. Investigator agent (autonomy L2): gathers evidence with tools, drafts narrative with citations to transaction IDs; analyst approves.

## 4. Papers

| Year | Paper | Key point | Tag |
|---|---|---|---|
| 2026 | LineMVGNN, multi-view GNN with line-graph view of money flow, [arXiv 2603.23584](https://arxiv.org/abs/2603.23584) | Tested on Ethereum phishing and an industry payment dataset; covers robustness and regulation | [V] |
| 2026 | "Explainable and Trustworthy AI for AML: A Graph-based Hybrid Framework", [arXiv 2609.37155](https://arxiv.org/pdf/2609.37155) | Graph + explainability for real-world AML. Details not verified | [V] |
| 2026 | SALT-GNN, statistics-aware attention for dense AML neighbourhoods, [arXiv 2607.10131](https://arxiv.org/pdf/2607.10131) | Handles hub accounts. Details not verified | [V] |
| 2025 | Co-Investigator AI: agentic AI for AML compliance narratives, [arXiv 2509.08380](https://arxiv.org/abs/2509.08380) | Multi-agent SAR drafting: planning, crime-type detection, intel gathering, compliance validation; human-in-the-loop | [V] |
| 2025 | Amatriciana: temporal GNNs for money laundering detection, [arXiv 2506.00654](https://arxiv.org/abs/2506.00654) | Reports F1 0.76 and 55% fewer false positives vs prior SOTA | [V] |
| 2025 | TeMP-TraG: temporal message passing for transaction graphs, [arXiv 2503.16901](https://arxiv.org/abs/2503.16901) | About 6% average gain across four GNNs | [V] |
| 2025 | Towards Collaborative AML Among Financial Institutions, [arXiv 2502.19952](https://arxiv.org/abs/2502.19952) | Cross-bank AML without sharing raw data | [V] |
| 2025 | AI Application in AML (survey incl. GenAI/RAG for SAR drafting), [arXiv 2512.06240](https://arxiv.org/abs/2512.06240) | Survey | [V] |
| 2024 | Egressy et al., "Provably Powerful Graph Neural Networks for Directed Multigraphs" (Multi-GNN), AAAI 2024, [arXiv 2306.11586](https://arxiv.org/abs/2306.11586) | Reference GNN design for AML | [F] |
| 2023 | Altman, Egressy et al., "Realistic Synthetic Financial Transactions for AML Models" (IBM AMLworld), NeurIPS 2023 D&B, [arXiv 2306.16424](https://arxiv.org/abs/2306.16424) | Public labelled AML dataset; GNNs competitive without feature engineering | [V] |
| 2023 | Heterogeneous GNNs on DNB bank data, [arXiv 2307.13499](https://arxiv.org/abs/2307.13499) | Early real-bank GNN study | [V] |
| 2019 | Weber et al., Elliptic dataset, [arXiv 1908.02591](https://arxiv.org/abs/1908.02591) | Classic graph AML benchmark | [F] |

Transaction foundation models (industry, not peer reviewed): [Visa "Large Transaction Models" white paper](https://usa.visa.com/content/dam/VCOM/regional/na/us/Solutions/documents/large-transaction-models.pdf), [NVIDIA blog on transaction FMs](https://blogs.nvidia.com/blog/financial-institutions-transaction-foundation-models/), [Thoughtworks: why a language model misses fraud in transaction data](https://www.thoughtworks.com/en-us/insights/blog/why-a-language-model-misses-fraud-in-your-transaction-data), [summary incl. Featurespace NPPR and Stripe](https://mlfrontiers.substack.com/p/from-xgboost-to-foundation-models) [V].

Datasets: IBM AMLworld (HI/LI, small/medium/large), Elliptic, SAML-D.

## 5. Case studies

| Bank | Result (self-reported) | Source |
|---|---|---|
| HSBC + Google Cloud AML AI | About 60% fewer false positives; 2-4x more true financial crime found | [Google Cloud blog](https://cloud.google.com/blog/topics/financial-services/how-hsbc-fights-money-launderers-with-artificial-intelligence), [HSBC](https://hsbc.com/news-and-views/views/hsbc-views/harnessing-the-power-of-ai-to-fight-financial-crime) [V] |
| Danske Bank (deep learning fraud) | Legacy: 40% detection, 99.5% false positives. ML: 20-60% fewer false positives (figures differ by source), +50% true positives; champion/challenger + LIME | [Teradata](https://www.teradata.com/blogs/danske-bank-innovating-in-artificial-intelligence), [Constellation Research](https://www.constellationr.com/research/danske-bank-fights-fraud-machine-learning-and-ai) [V] |
| Stripe payments foundation model | Card-testing detection on large users 59% to 97% | via [ML Frontiers](https://mlfrontiers.substack.com/p/from-xgboost-to-foundation-models) [V] |
| JPMorgan Kinexys + BNY + RBC (PoC) | Federated fraud model beat single-bank models, near pooled-data performance | [JPMorgan](https://www.jpmorgan.com/payments/newsroom/project-aikya-federated-learning-fraud-detection) [V] |
| Askari Bank (Pakistan) | Adopted BPC SmartVista ML fraud management (no metrics) | see [folder 15](https://github.com/msshahzaib777/banking-ai-sota-15-pakistan-banking-context) |

## 6. POC metrics

Fraud: recall at fixed false-positive rate, value detection rate, p99 latency. AML: minority-class F1, alert precision, alerts per analyst-day, investigation time per case, narrative factual accuracy (every claim traceable to a record).

## 7. Risks and open questions

- Label quality: STRs filed vs confirmed laundering.
- Explainability for FMU and SBP.
- Graph scale: account and transaction volumes decide whether GNN training needs multi-GPU.

---
Part of [banking-ai-sota](https://github.com/msshahzaib777/banking-ai-sota): state-of-the-art notes for AI use cases in banking.
