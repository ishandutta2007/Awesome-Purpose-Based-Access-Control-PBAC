![Awesome PBAC Banner](assets/banner.svg)

<div align="center">

<a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
<a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
<a href="https://github.com/ishandutta2007/Awesome-Purpose-Based-Access-Control-PBAC/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Purpose-Based-Access-Control-PBAC?style=flat-square&logo=github&color=yellow" alt="Stars"/></a>
<a href="https://github.com/ishandutta2007/Awesome-Purpose-Based-Access-Control-PBAC/network/members"><img src="https://img.shields.io/github/forks/ishandutta2007/Awesome-Purpose-Based-Access-Control-PBAC?style=flat-square&logo=github&color=blue" alt="Forks"/></a>
<a href="https://github.com/ishandutta2007/Awesome-Purpose-Based-Access-Control-PBAC/issues"><img src="https://img.shields.io/github/issues/ishandutta2007/Awesome-Purpose-Based-Access-Control-PBAC?style=flat-square&logo=github&color=red" alt="Issues"/></a>
<a href="https://github.com/ishandutta2007/Awesome-Purpose-Based-Access-Control-PBAC/blob/main/LICENSE"><img src="https://img.shields.io/github/license/ishandutta2007/Awesome-Purpose-Based-Access-Control-PBAC?style=flat-square&color=green" alt="License"/></a>
<img src="https://img.shields.io/badge/PRs-Welcome-brightgreen?style=flat-square&logo=github" alt="PRs Welcome"/>
<img src="https://img.shields.io/badge/Last%20Updated-March%202026-blue?style=flat-square" alt="Last Updated"/>
<a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>

</div>

---

# 🎯 Awesome Purpose-Based Access Control (PBAC)

> **Curated list of SaaS platforms & open-source projects for Purpose Limitation, Intent-Aware Authorization & Data Use Governance** 🛡️

**Last updated: March 2026** | **Maintainer:** [@ishandutta2007](https://github.com/ishandutta2007) | **Community:** [Discord](https://discord.gg/jc4xtF58Ve) 💬

---

## 📊 Sector Overview & Market Dynamics

| Metric | Details |
|--------|---------|
| **Estimated Market Size (2025)** | **$8.2B** (Authorization & Data Governance convergence) — projected **$18.5B by 2030** (CAGR ~17.5%) |
| **Market Concentration** | **Moderately Fragmented** — No single winner-take-all; distinct tiers: *Purpose-native platforms* (Palantir, Immuta), *Authorization engines with purpose-as-attribute* (Cerbos, Permit, SpiceDB, Oso), *Emerging AI-privacy runtimes* (moriti) |
| **Key Drivers** | Regulatory pressure (GDPR Art. 5/25, DORA, AI Act), AI agent proliferation requiring purpose-bound data access, Zero Trust maturation |
| **Open-Source Maturity** | **Early-stage** — Purpose as first-class primitive only in `moriti` (v0.1); others model purpose as attribute/condition |

---

## 🏢 SaaS / Hosted Platforms

*Sorted by company valuation/revenue (descending). Pricing reflects **starting tier**; free tier/trial limits are **specific**.*

| 🏷️ Product | 💰 Starting Price | 🆓 Free Tier / Trial | 🏢 Company Size (Valuation/Revenue) | 🎯 Purpose Support | 🔗 Link |
|------------|-------------------|----------------------|--------------------------------------|---------------------|---------|
| **Palantir Foundry PBAC** | Contact for pricing · £1.00 Discovery packages available | Trial at Palantir's discretion (typically 30–90 days, scoped POC) | **~$60B market cap** (NYSE: PLTR, 2024 revenue ~$2.5B) | **Native** — Purpose as first-class entity with governance workflows, cell-level markings, audit trails | [🌐 Website](https://www.palantir.com/) |
| **Immuta Intents** | Contact for pricing (enterprise contracts) | **14-day free trial** — fully functional instance, team access | **~$1.2B valuation** (2021 Series E, $100M+ ARR) | **Native** — Intents replace attributes temporarily; cross-purpose prevention, active assurance | [🌐 Website](https://documentation.immuta.com/saas/govern/intents) |
| **Styra DAS** | Contact for pricing (enterprise) | **30-day free trial** of Styra DAS (OPA control plane) | **~$200M valuation** (2022 Series C, $30M+ ARR) | **Attribute-modeled** — Purpose via Rego rules & OPA policies; centralized lifecycle mgmt | [🌐 Website](https://www.styra.com/) |
| **Axiomatics** | Contact for pricing (FSI-focused) | **POC/trial by request** (typically 60–90 days) | **~$50M valuation** (private, profitable, FSI customer base) | **Attribute-modeled** — Purpose as ABAC attribute; regulatory mapping (DORA, GDPR, MiFID II) | [🌐 Website](https://axiomatics.com/) |
| **PlainID** | Contact for pricing | **30-day free trial** (full platform) | **~$100M valuation** (2022 Series B, $20M+ ARR) | **Attribute-modeled** — Purpose via policy rules; Access Graph, MCP Gateway for agents | [🌐 Website](https://www.plainid.io/) |
| **AuthZed (SpiceDB)** | **AuthZed Cloud: ~$0.001/request** (pay-as-you-go) | **Free tier:** 1M requests/mo, 10 schemas, community support | **~$100M valuation** (2023 Series A, $15M+ ARR) | **Caveat/Relationship** — Purpose as relationship (`user#purpose@fraud`) or Caveat condition | [🌐 Website](https://authzed.com/spicedb) |
| **Oso (Oso Cloud)** | **~$0.001/request** (pay-as-you-go) | **Free tier:** 1M requests/mo, 5 environments, Polar rules | **~$100M valuation** (2022 Series A, $10M+ ARR) | **Rule-condition** — Purpose as Polar fact/rule; expressive declarative language | [🌐 Website](https://www.osohq.com/) |
| **Permit.io** | **Team: $18/mo** (1,000 MAU included) · **Business: $180/mo** (10k MAU) | **Free Community:** 1,000 MAU, 20 tenants, 25 roles, 3 envs, **no feature limits** | **~$100M valuation** (2023 Series A, $5M+ ARR) | **Attribute-modeled** — Purpose as ABAC attribute in Rego/Cedar; Edge PDP open-source | [🌐 Website](https://www.permit.io/) |
| **Cerbos (Cerbos Hub)** | **Cerbos Hub: ~$500/mo** (team) · **Enterprise: Contact** | **PDP: Free forever** (Apache 2.0, self-hosted) · **Hub: 30-day trial** | **~$50M valuation** (2023 Series A, $5M+ ARR) | **Attribute-modeled** — Purpose as request attribute/CEL condition; stateless PDP | [🌐 Website](https://www.cerbos.dev/) |
| **Privacera** | Contact for pricing (per-node/data-source) | **No standard free tier** · POC/trial by request (60–90 days) | **~$300M valuation** (2021 Series C, $50M+ ARR) | **Tag/Attribute-modeled** — Purpose via data tags & user attributes; sensitive data discovery | [🌐 Website](https://privacera.com/) |

> **💡 Legend:**  
> - **Native** = Purpose is a governed entity with lifecycle, approvals, audit  
> - **Attribute-modeled** = Purpose passed as attribute/condition in policy request  
> - **Caveat/Relationship** = Purpose modeled via Zanzibar-style relations or Caveats  
> - **Rule-condition** = Purpose expressed in declarative policy language (Polar/Rego)

---

## 🔓 Open-Source GitHub Projects

*Sorted by ⭐ GitHub_Stars (descending). Each badge links to the repo's stargazers page.*

| ⭐ GitHub_Stars | 📦 Project | 📄 License | 🎯 Purpose Support | 📝 Description |
|---------|------------|------------|---------------------|----------------|
| [<img src="https://img.shields.io/github/stars/clawvisor/clawvisor?style=social&label=Star&color=white" alt="clawvisor stars"/>](https://github.com/clawvisor/clawvisor/stargazers) | **[clawvisor](https://github.com/clawvisor/clawvisor)** | NOASSERTION | **Native (API Gateway)** | API gateway for purpose-based authorization for AI agents. Human approval for tasks, AI-native enforcement for agents. |
| [<img src="https://img.shields.io/github/stars/mkbhardwas12/purposemesh?style=social&label=Star&color=white" alt="purposemesh stars"/>](https://github.com/mkbhardwas12/purposemesh/stargazers) | **[purposemesh](https://github.com/mkbhardwas12/purposemesh)** | Apache-2.0 | **Native (Reference)** | Purpose-bound authorization reference: RBAC+ABAC+ReBAC, row/field controls, fidelity gates, lifecycle governance. Tested 100K synthetic-data path. |
| [<img src="https://img.shields.io/github/stars/cerbos/cerbos?style=social&label=Star&color=white" alt="cerbos stars"/>](https://github.com/cerbos/cerbos/stargazers) | **[Cerbos PDP](https://github.com/cerbos/cerbos)** | Apache-2.0 | **Attribute-modeled** | Open-source Policy Decision Point. Stateless, lightweight, AuthZEN-compliant. Purpose as CEL condition/attribute. |
| [<img src="https://img.shields.io/github/stars/permitio/PDP?style=social&label=Star&color=white" alt="permitio stars"/>](https://github.com/permitio/PDP/stargazers) | **[Permit.io Edge PDP](https://github.com/permitio/PDP)** | Apache-2.0 | **Attribute-modeled** | Edge PDP running in your network. RBAC/ReBAC/ABAC via Rego or Cedar. Purpose as policy attribute. |
| [<img src="https://img.shields.io/github/stars/authzed/spicedb?style=social&label=Star&color=white" alt="spicedb stars"/>](https://github.com/authzed/spicedb/stargazers) | **[SpiceDB](https://github.com/authzed/spicedb)** | Apache-2.0 | **Caveat/Relationship** | Google Zanzibar-inspired authz database. Purpose as relationship (`user#purpose@x`) or Caveat. |
| [<img src="https://img.shields.io/github/stars/osohq/oso?style=social&label=Star&color=white" alt="oso stars"/>](https://github.com/osohq/oso/stargazers) | **[Oso (open source)](https://github.com/osohq/oso)** | Apache-2.0 | **Rule-condition** | Authorization engine with Polar declarative language. Purpose as Polar rule/fact. |
| [<img src="https://img.shields.io/github/stars/open-policy-agent/opa?style=social&label=Star&color=white" alt="opa stars"/>](https://github.com/open-policy-agent/opa/stargazers) | **[OPA](https://github.com/open-policy-agent/opa)** | Apache-2.0 | **Attribute-modeled** | CNCF-graduated policy engine. General-purpose; purpose via Rego input data/rules. |
| [<img src="https://img.shields.io/github/stars/cedar-policy/cedar?style=social&label=Star&color=white" alt="cedar stars"/>](https://github.com/cedar-policy/cedar/stargazers) | **[Cedar](https://github.com/cedar-policy/cedar)** | Apache-2.0 | **Attribute-modeled** | AWS policy language. Purpose requires custom schema & policy authoring. |
| [<img src="https://img.shields.io/github/stars/getmoriti/moriti?style=social&label=Star&color=white" alt="moriti stars"/>](https://github.com/getmoriti/moriti/stargazers) | **[moriti](https://github.com/getmoriti/moriti)** | Apache-2.0 | **🥇 Native (First-class)** | **Privacy runtime for agentic AI** — Decides field-by-field what an agent may receive for its *assigned purpose*. Rules propose, guards dispose. YAML policies, no LLM decisions, full audit trail. v0.1.0 |
| [<img src="https://img.shields.io/github/stars/christianstubbe/privacy-engineering?style=social&label=Star&color=white" alt="privacy-engineering stars"/>](https://github.com/christianstubbe/privacy-engineering/stargazers) | **[privacy-engineering](https://github.com/christianstubbe/privacy-engineering)** | MIT | **Native (Toolbox)** | Toolbox for enforcing purpose-based access control in cloud-native applications. |
| [<img src="https://img.shields.io/github/stars/kannancet/open-privacy-protocol?style=social&label=Star&color=white" alt="open-privacy-protocol stars"/>](https://github.com/kannancet/open-privacy-protocol/stargazers) | **[open-privacy-protocol](https://github.com/kannancet/open-privacy-protocol)** | Apache-2.0 | **Native (Protocol)** | Open Privacy Protocol (OPP): privacy context layer for AI. Spec, schemas, catalog for purpose-aware data flow. |
| [<img src="https://img.shields.io/github/stars/phnoniusa-sudo/privacy-engineering-controls-lab?style=social&label=Star&color=white" alt="privacy-engineering-controls-lab stars"/>](https://github.com/phnoniusa-sudo/privacy-engineering-controls-lab/stargazers) | **[privacy-engineering-controls-lab](https://github.com/phnoniusa-sudo/privacy-engineering-controls-lab)** | MIT | **Native (Lab)** | Offline lab testing privacy-engineering controls: purpose-aware access, minimization, redaction, tokenization, deletion, opt-out propagation. Educational. |
| [<img src="https://img.shields.io/github/stars/GoldstonianConcordanceBible/402?style=social&label=Star&color=white" alt="PONS 402 stars"/>](https://github.com/GoldstonianConcordanceBible/402/stargazers) | **[PONS 402](https://github.com/GoldstonianConcordanceBible/402)** | MIT | **Native (Governance)** | Governance, compliance, provenance, audit & human-authorization layer. "CAN THIS ACTION PROCEED?" — Constitutional control for agents/payments. |
| [<img src="https://img.shields.io/github/stars/bodejan/pbac-rag?style=social&label=Star&color=white" alt="pbac-rag stars"/>](https://github.com/bodejan/pbac-rag/stargazers) | **[pbac-rag](https://github.com/bodejan/pbac-rag)** | MIT | **Research** | Master thesis: purpose-based access control + generative AI (RAG). Academic reference implementation. |

> **🔑 Purpose Support Legend:**  
> - 🥇 **Native (First-class)** = Purpose is a governed primitive with guards, lifecycle, audit  
> - **Native (API Gateway/Reference/Toolbox/Protocol/Lab/Governance)** = Purpose-centric but different layer focus  
> - **Attribute-modeled** = Purpose passed as attribute/condition in request context  
> - **Caveat/Relationship** = Purpose via Zanzibar relations or conditional Caveats  
> - **Rule-condition** = Purpose expressed in policy language (Polar/Rego/Cedar)  
> - **Research** = Academic/experimental

---

## 🛠️ How to Contribute

1. **Fork** the repo 🍴
2. **Add/edit entries** in `README.md` (follow existing format) ✏️
3. **Include:** name, link, 1–2 sentence description, SaaS vs open-source, pricing/free tier, GitHub_Stars (for OSS) 📋
4. **Submit PR** with a short explanation 🚀

⭐ **Star the repo** if you find it useful!

---

## ⚠️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement. 📋
- **PBAC is not a standard product category yet:** Palantir and Immuta implement purpose-based access control as features within broader data governance platforms. Most open-source authorization engines (Cerbos, Permit, SpiceDB, Oso) support purpose as an *attribute* you pass in a request, not as a governed entity with its own lifecycle, approvals, and audit trails. 🔬
- **Open-source purpose enforcement is early-stage:** **moriti** is the only project that enforces purpose necessity as a guard that restricts data use beyond access—but it is v0.1.0 and targeted at AI agent workflows, not general enterprise data governance. 🌱
- **Palantir PBAC is platform-locked:** Its purpose-based access controls are integrated into Palantir Foundry; adoption requires deploying the platform. 🔒
- **Licensing varies:** Cerbos PDP, Permit Edge PDP, SpiceDB, Oso, OPA, Cedar, moriti, open-privacy-protocol, purposemesh are **Apache 2.0**. privacy-engineering, privacy-engineering-controls-lab, PONS 402, pbac-rag are **MIT**. clawvisor has **NOASSERTION**. Commercial control planes (Cerbos Hub, Permit Cloud, AuthZed Cloud, Oso Cloud, Styra DAS) are proprietary. ⚖️

---

## ⭐ Star History

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-Purpose-Based-Access-Control-PBAC&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-Purpose-Based-Access-Control-PBAC&type=date&legend=top-left)
[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Purpose-Based-Access-Control-PBAC&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Purpose-Based-Access-Control-PBAC&type=date&legend=top-left)

---

## ❤️ Support

If you find this curated list helpful, please consider:

- ⭐ **Starring** this repository
- 🍴 **Forking** to create your own curated list
- 🔗 **Sharing** with colleagues and peers
- 💡 **Contributing** new entries via PR
- ☕ **Buying a coffee** / sponsoring the maintainer

<a href="https://github.com/sponsors/ishandutta2007"><img src="https://img.shields.io/badge/Sponsor-%E2%98%95-ff69b4?style=for-the-badge&logo=github-sponsors" alt="Sponsor"/></a>

> **Thank you** for your support! Every star, fork, share, and contribution helps make this resource better for the entire community. 🙏

---

<div align="center">

**Made for security architects, data governance teams, and AI engineers evaluating purpose-aware authorization infrastructure.** 🎯

*Let's be honest about the gap between purpose-native governance platforms and open-source policy engines.* 💡

[⬆ Back to top](#-awesome-purpose-based-access-control-pbac)

</div>
