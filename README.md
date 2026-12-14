# Awesome-Purpose-Based-Access-Control-PBAC

# Top Purpose-Based Access Control (PBAC) Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Purpose Limitation, Intent-Aware Authorization & Data Use Governance*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Purpose-Based Access Control (PBAC)**. These tools go beyond "who are you?" (IAM) and "can you access this resource?" (RBAC/ABAC) to answer a harder question: *should this data be used for this specific purpose, by this actor, right now?* PBAC ties data access to declared purposes—clinical research, fraud investigation, payroll processing—and enforces limits on how data can be used, not just who can see it.

**Examples** include Palantir Purpose-Based Access Controls, Immuta Intents, Privacera, Permit.io, Cerbos, AuthZed (SpiceDB), Oso, PlainID, Styra DAS, Axiomatics, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **growing but early-stage open-source presence**, concentrated at the **policy decision point** layer. **Cerbos**, **Permit.io Edge PDP**, **SpiceDB**, and **Oso** provide open-source authorization engines that can be extended with purpose attributes—but none ship with purpose-based access control as a first-class primitive. The most purpose-native open-source project surfaced is **moriti**, a privacy runtime for AI agents that enforces per-field decisions against declared purposes and legal bases . The gap versus SaaS is purpose modeling and governance workflows: Immuta's Intents and Palantir's PBAC integrate purpose specification into the data platform itself, while open-source engines require you to model purposes as custom attributes and build the governance layer yourself.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Palantir Purpose-Based Access Controls (PBAC)](https://www.palantir.com/)**  
  Purpose-based access control integrated into Palantir Foundry. Users request access to a **purpose** rather than an individual dataset; governance teams define purposes containing only the data necessary to fulfill them. Security markings are applied at granular levels (down to individual cells) and inherited downstream. Data governance teams record justifications for access decisions, creating an audit trail that answers not just who has access to what, but *why* . The benchmark for purpose-native access control within a data platform.

- **[Immuta Intents](https://documentation.immuta.com/saas/govern/intents)**  
  Purpose-based access control feature that enforces permissions based on the user's **specific intent**. Instead of relying solely on birthright groups and attributes, Intents let users temporarily assume an intent (e.g., "Fraud detection") that replaces their default attributes. Policies can prevent cross-purpose access—while working on Clinical Trial A, a user cannot see Trial B data—and prove intent-aligned use through active assurance rather than passive logging . **Best for**: organizations wanting to add purpose context to existing data governance without rebuilding their IAM stack.

- **[Privacera](https://privacera.com/)**  
  Data access governance platform with fine-grained access control, sensitive data discovery, and dynamic masking. While not purpose-native in the Palantir/Immuta sense, Privacera enforces policies based on data tags, user attributes, and group affiliations, with birthright access provisioning for new datasets . **Best for**: multi-cloud data governance where purpose can be modeled as an attribute or tag.

- **[Permit.io](https://www.permit.io/)**  
  Authorization service with RBAC, ReBAC, and ABAC policy models, plus policy-as-code via GitOps. The **Edge PDP is open source** (Apache 2.0), while the control plane is commercial. Free Community plan includes 1,000 MAU, 20 tenants, and 14-day audit log retention . **Best for**: teams wanting a managed control plane with an open-source decision point they can self-host.

- **[Cerbos](https://www.cerbos.dev/)**  
  Open-source Policy Decision Point (Apache 2.0) with a commercial Cerbos Hub control plane and Synapse data enrichment layer. The PDP evaluates authorization requests against policies and runs anywhere—containers, Kubernetes, serverless, edge. Cerbos Hub adds policy authoring, testing, versioning, and audit visibility . **Best for**: teams wanting a lightweight, stateless PDP with the option to adopt a managed control plane later.

- **[AuthZed (SpiceDB)](https://authzed.com/spicedb)**  
  Google Zanzibar-inspired authorization database (Apache 2.0). Defines permissions as relationships and schema; supports Caveats for conditional policy logic . AuthZed Cloud offers managed SpiceDB. **Best for**: relationship-heavy authorization (ReBAC) where purpose can be modeled as a relationship attribute or caveat.

- **[Oso](https://www.osohq.com/)**  
  Authorization-as-a-service powered by open-source Oso and the Polar declarative language. Oso Cloud adds a visual rules editor, globally replicated decision service, and <10ms latency . **Best for**: developers who want an expressive policy language and are willing to model purpose as a Polar rule.

- **[PlainID](https://www.plainid.io/)**  
  Policy-driven access governance platform with an Access Graph and runtime authorization audit. Supports agentic workflows through MCP Gateway and LangChain integration . **Best for**: enterprises needing centralized policy management across applications and AI agents.

- **[Styra DAS](https://www.styra.com/)**  
  Enterprise control plane for Open Policy Agent (OPA). Provides policy lifecycle management across Kubernetes, Terraform, microservices, and gateways using Rego . **Best for**: organizations already using OPA who want centralized policy management and audit.

- **[Axiomatics](https://axiomatics.com/)**  
  Policy-driven authorization for financial services, enforcing fine-grained ABAC policies across applications, APIs, and AI agents. Maps regulatory mandates (DORA, GDPR, PCI DSS, MiFID II) to enforceable policies . **Best for**: regulated financial institutions needing audit-ready, attribute-based authorization.

## Open-Source GitHub Projects

- **[moriti](https://pypi.org/project/moriti/)**  
  Open-source **privacy runtime for agentic AI** (PyPI, v0.1.0) that answers: *should this particular data be used in this particular way for this particular purpose?* Sits between AI agents and enterprise systems, evaluating every data access against full context—agent identity, human principal, **assigned purpose**, data subject, destination, retention—and enforces per-field decisions (ALLOW, DENY, REDACT, MASK, TOKENISE, FILTER, REQUIRE_APPROVAL). **Rules propose, guards dispose**: rules grant access the familiar way, then purpose-necessity guards run afterward and may only restrict, never loosen. Policies are YAML; no LLM makes access decisions. Every decision produces an audit event explaining why, without logging protected values . **Best for**: teams building AI agent workflows where data minimization by purpose is a requirement. **Caveat**: v0.1.0, early-stage, single-maintainer risk.

- **[Cerbos PDP](https://github.com/cerbos/cerbos)**  
  The open-source Policy Decision Point behind Cerbos (Apache 2.0). Stateless, lightweight, high-performance, AuthZEN-compliant. Evaluates authorization requests against policies written in a declarative language with CEL conditions. Runs in containers, Kubernetes, serverless, and at the edge . **Purpose modeling**: purpose must be passed as an attribute or condition in the policy request—not a first-class primitive.

- **[Permit.io Edge PDP](https://github.com/permitio/PDP)**  
  Open-source Edge PDP (Apache 2.0) that runs in your network and answers authorization checks from a local copy of policy pushed by OPAL. Supports RBAC, ReBAC, and ABAC; policy as code via Rego or Cedar . **Purpose modeling**: same as Cerbos—purpose is an attribute you define and enforce in policy.

- **[SpiceDB](https://github.com/authzed/spicedb)**  
  Google Zanzibar-inspired authorization database (Apache 2.0). Defines permissions as relationships; **Caveats** allow conditional logic based on attributes . **Purpose modeling**: purpose can be a relationship (e.g., `user#purpose@fraud_detection`) or a caveat condition.

- **[Oso (open source)](https://github.com/osohq/oso)**  
  Open-source authorization engine with the **Polar** declarative language. Express policies as rules with rich context; Oso Cloud adds a managed service on top . **Purpose modeling**: purpose is a rule condition or fact in Polar.

### Additional Strong Open-Source Options

- **OPA (Open Policy Agent)** — CNCF-graduated policy engine (Apache 2.0) underlying Styra DAS and many others. General-purpose policy decision engine; purpose must be modeled as input data and Rego rules.
- **Cedar** — AWS's policy language (Apache 2.0), used by Permit.io as a policy backend option. Purpose modeling requires custom schema and policy authoring.

**Frameworks for building custom systems**: For **AI agent privacy enforcement by purpose**, **moriti** is the only open-source project that treats purpose as a first-class primitive with guards that restrict data use beyond access . For **general-purpose authorization with purpose as an attribute**, **Cerbos** or **Permit.io Edge PDP** provide mature policy engines where purpose can be passed in the request context . For **relationship-based authorization**, **SpiceDB** models purpose as a relationship or caveat . For **expressive policy rules**, **Oso/Polar** handles purpose as a rule condition . None of these ship with Immuta-style Intents or Palantir-style purpose governance workflows—you build the purpose catalog, approval flows, and audit reporting yourself.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **PBAC is not a standard product category yet**: Palantir and Immuta implement purpose-based access control as features within broader data governance platforms . Most open-source authorization engines (Cerbos, Permit, SpiceDB, Oso) support purpose as an *attribute* you pass in a request, not as a governed entity with its own lifecycle, approvals, and audit trails.
- **Open-source purpose enforcement is early-stage**: **moriti** is the only project that enforces purpose necessity as a guard that restricts data use beyond access—but it is v0.1.0 and targeted at AI agent workflows, not general enterprise data governance .
- **Palantir PBAC is platform-locked**: Its purpose-based access controls are integrated into Palantir Foundry; adoption requires deploying the platform .
- **Licensing varies**: Cerbos PDP, Permit Edge PDP, SpiceDB, and Oso are Apache 2.0. moriti's license should be verified on its repository. Commercial control planes (Cerbos Hub, Permit Cloud, AuthZed Cloud, Oso Cloud, Styra DAS) are proprietary.

---

**Made for security architects, data governance teams, and AI engineers evaluating purpose-aware authorization infrastructure.**  
Let's be honest about the gap between purpose-native governance platforms and open-source policy engines.
