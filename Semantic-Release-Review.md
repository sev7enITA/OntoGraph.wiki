# Semantic release review

OnToGraPh 0.3.0 adds evidence before approval to the application verification workflow introduced in 0.2.0.

1. Open **Semantic Studio → Semantic review**. Select the active registry release or a saved reference.
2. Compare the draft using a single RDFS or OWL 2 RL profile. Review the asserted and inferred differences, retained entailments, potentially affected applications and probes.
3. Add local SHACL Core shapes. Inspect coverage, violations and nodes outside the evaluated scope. The registry repeats the bound check before approval and publication.
4. Review changed field names, mappings and rule facts. The registry binds a versioned or reversible migration note to structural changes in a SHACL-governed candidate. Physical database changes require separate evidence.
5. For a rollback, name the historical release and repeat its required checks. Fresh consumer receipts and independent observations establish the behavior of the restored activation.

Studio also stages local Turtle and JSON-LD with provenance, queries a pinned release via local SPARQL, and can pair with a read-only MCP server. The server exposes approved application rules and glossary terms authorized for that credential. An optional CLI adapter checks supplied Open Ontologies inference certificate inputs.

[Web changelog and Aurora 21](https://openontograph.org/changelog/) · [Complete local commands](https://github.com/sev7enITA/OntoGraph/blob/main/docs/SEMANTIC-REVIEW.md) · [Reviewer findings and tests](https://github.com/sev7enITA/OntoGraph/blob/main/docs/SEMANTIC-REVIEW-FINDINGS.md) · [Release and signed downloads](https://github.com/sev7enITA/OntoGraph/releases)

## 简体中文

在 Semantic Studio 中选择 **Semantic review**，对比当前发布版本和草稿。报告区分显式变更、推理结果和未评估节点。注册中心在批准和激活时重放同一 SHACL 检查。回滚激活后，需要通过新的应用回执和独立观测验证行为。

[中文更新日志与 Aurora 21](https://openontograph.org/zh/changelog/) · [中文操作指南](https://github.com/sev7enITA/OntoGraph/blob/main/docs/SEMANTIC-REVIEW.zh-Hans.md)
