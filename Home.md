<img src="https://raw.githubusercontent.com/sev7enITA/OntoGraph/main/assets/brand/github-cover.png" alt="OnToGraPh and the Aurora 21 case: one rule change, two application decisions." width="900">

[Practical guide, starter models and architecture puzzle](https://github.com/sev7enITA/OntoGraph/wiki/Practical-Guide)

**When a shared rule changes, which applications are actually applying it?**

OnToGraPh links the source excerpt, the affected control, the approval and the delivered version to the results observed in each application. It is designed for data governance, AI governance and operational risk owners who need to close a change across systems with different owners.

OnToGraPh began as the shared ontology layer for PALO Framework and PolicyWatcher. Today it is an independent open-source framework. You can model your own domain, review its rules and test them in your applications. [MIT License](https://github.com/sev7enITA/OntoGraph/blob/main/LICENSE).

OnToGraPh 最初为 PALO Framework 和 PolicyWatcher 提供共享本体层，如今已成为可独立运行的开源框架。你可以为自己的业务领域建模、审核规则，并在自己的应用中验证规则的实际效果。 [MIT 许可证](https://github.com/sev7enITA/OntoGraph/blob/main/LICENSE)。

**Version 0.3.0** adds comparison before approval, SHACL coverage, scoped MCP and rollback evidence. [Product changelog](Product-Changelog) · [Semantic release review](Semantic-Release-Review).

**Studio 0.3.1** allows reviewers to compare observed sources, retain amendments and review changed evidence. [Source review](Source-Review) · [简体中文](Source-Review-zh-Hans).

[Verify an OnToGraPh release](Release-Verification) · [简体中文](Release-Verification-zh-Hans).

## Start here

[Research changelog](https://github.com/sev7enITA/OntoGraph/blob/main/CHANGELOG.md) · [Benchmark methodology and model inventory](https://github.com/sev7enITA/OntoGraph/wiki/Benchmark-Methodology) · [评测方法](https://github.com/sev7enITA/OntoGraph/wiki/Benchmark-Methodology-zh-Hans)

[Download from SourceForge](https://sourceforge.net/projects/openontograph/) · [OnToGraPh on Product Hunt](https://www.producthunt.com/products/ontograph)

- [From hidden risks to verified decisions · 5:18](https://openontograph.org/launch/) · [从隐性风险到可验证的决策](https://openontograph.org/zh/launch/). [WBS 0017 use-case film · 5:00](https://openontograph.org/launch/#wbs-case) · [WBS 0017 案例影片](https://openontograph.org/zh/launch/#wbs-case).

- [Hidden Risks of Vibe Coding](https://openontograph.org/hidden-risks/) · [氛围编程的隐性风险](https://openontograph.org/zh/hidden-risks/). [Field guide](https://github.com/sev7enITA/OntoGraph/wiki/Hidden-Risks) · [中文指南](https://github.com/sev7enITA/OntoGraph/wiki/Hidden-Risks-zh-Hans).
- **Choose a case, try the relevant tools and download a Studio model.** [English](https://openontograph.org/journey/) · [简体中文](https://openontograph.org/zh/journey/) · [Guided journey](https://github.com/sev7enITA/OntoGraph/wiki/Guided-Journey) · [简体中文](https://github.com/sev7enITA/OntoGraph/wiki/Guided-Journey-zh-Hans).
- [Try the interactive pilot](https://openontograph.org/pilot/) or [简体中文](https://openontograph.org/pilot/zh/). Follow the PolicyWatcher-to-PALO case or switch to the standalone scenario.
- [Inspect Aurora 21 evidence](https://openontograph.org/demo/). Compare what the simulated CRM and PMS report with their observed decisions.
- [Run the engine and local Studio](https://github.com/sev7enITA/OntoGraph/blob/main/README.md#run-the-engine-and-studio). Start with the bundled model and inspect individual fields, rules and controls.

## How the framework works

| Principle | What it means in practice |
| --- | --- |
| **O · Operational Ontology** | Dictionaries, taxonomies and typed graph relations connect shared definitions to executable rules and the applications that use them. |
| **T · Traceability to Every Field** | Inspect individual properties and follow their links to source evidence, affected rules and downstream consumers. |
| **G · Governance with Human Authority** | Assigned reviewers approve or object, operators monitor observations, and supervisors can withdraw an activation. |
| **P · Proof of Behavior** | Separate what each consumer declares from what a scoped test observes, including after withdrawal. |

| Page | What it covers |
| --- | --- |
| [Why OnToGraPh exists](https://github.com/sev7enITA/OntoGraph/wiki/Why-OnToGraPh) | The problem, who faces it and the questions the project answers |
| [Market position and standards](https://github.com/sev7enITA/OntoGraph/wiki/Market-and-Standards) | How the project can complement catalogs, knowledge graphs and Git/CI workflows |
| [Visual Studio](https://github.com/sev7enITA/OntoGraph/wiki/Visual-Studio) | [Five-screen product tour](https://openontograph.org/visual-studio/), local setup, scope-aware SQL glossary and draft mappings |
| [Governance hub](https://github.com/sev7enITA/OntoGraph/wiki/Governance-Hub) | Top-down PALO authority, bottom-up PolicyWatcher evidence and the shared OnToGraPh engine |
| [Aurora 21](https://github.com/sev7enITA/OntoGraph/wiki/Aurora-21) | A rule changes, the PMS declares the expected digest and produces a divergent result |
| [Framework](https://github.com/sev7enITA/OntoGraph/blob/main/docs/FRAMEWORK.md) | Roles, accountability, the six PALO phases and the scope of evidence |
| [Protocol and CLI](https://github.com/sev7enITA/OntoGraph/blob/main/docs/PROTOCOL.md) | Formats, operations, PolicyWatcher exchange, observation and withdrawal |
| [Market proposal](https://github.com/sev7enITA/OntoGraph/blob/main/docs/MARKET.md) | Buyer, first pilot and decision criteria |

## How PolicyWatcher and PALO benefit

OnToGraPh runs independently with your own model and evidence. In the three-framework hub, this spin-off of PolicyWatcher and PALO Framework provides dictionaries, taxonomies, typed relationships and versioned controls. PolicyWatcher provides source evidence from the bottom up. PALO provides authority and review gates from the top down. OnToGraPh links both to a version, application and observed outcome. [Three-framework hub](https://github.com/sev7enITA/OntoGraph/wiki/Governance-Hub)

| Project | What it contributes | What OnToGraPh can return |
| --- | --- | --- |
| **PolicyWatcher** | A change record, evidence packet and authorized excerpt to import offline for human review. [PolicyWatcher](https://policywatcher.online/) · [Evidence exchange](https://github.com/sev7enITA/OntoGraph/blob/main/docs/PROTOCOL.md#inputs-and-optional-adapters) | A trace from the source change to affected fields, the approved release and the outcome observed in each application. A future feedback adapter could attach those results to the policy change record. |
| **PALO Framework** | Governance roles, lifecycle gates and evidence requirements. [PALO Framework](https://paloframework.org/) · [Lifecycle and controls](https://github.com/sev7enITA/OntoGraph/blob/main/docs/FRAMEWORK.md#the-six-gates) | An executable semantic-release workflow and exportable records of approval, observation and withdrawal that can support a PALO review. |

A live PolicyWatcher packet passed through a local OnToGraPh release into PALO’s Assessment Path. PALO reopened Measure and Prove for human review. A separate calibration laboratory exercised the same engine offline with its own model. [Run the integration and standalone pilots](https://github.com/sev7enITA/OntoGraph/tree/main/examples/hub_pilot)

Version 0.1 is an offline reference implementation. Aurora 21 demonstrates release and verification with two simulated applications. Validation with real consumers and willingness to pay are goals for a customer pilot.

[Public project site](https://openontograph.org/) · [Repository quick start](https://github.com/sev7enITA/OntoGraph/blob/main/README.md)

## Weighted relationships

Trace a change in a Finance WBS mapping to month-end close. See who assessed each dependency, inspect its evidence, and learn why an incomplete branch blocks release. [Workflow and interactive example](https://github.com/sev7enITA/OntoGraph/wiki/Weighted-Relationships).

## Follow a disagreement through withdrawal

Inspect Finance and PMO claims in the authenticated Studio, then follow the observed results in Beancount and LibreOffice Calc. [WBS pilot in English](https://github.com/sev7enITA/OntoGraph/wiki/WBS-Pilot) · [简体中文](https://github.com/sev7enITA/OntoGraph/wiki/WBS-Pilot-zh-Hans)
