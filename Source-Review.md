# Review an observed source in Studio

## Authenticated Studio

Sign in with an enrolled Studio account and open **Source review** in [Aurora 21](https://openontograph.org/OntoGraph/decisions/?lang=en&workspace=source-aurora-21#source-review) or [Personal Library](https://openontograph.org/OntoGraph/decisions/?lang=en&workspace=journey-personal-library#source-review). Viewers can compare sources and read proposals. Editors can stage changes, amend proposals and create candidates. Assigned reviewers can approve or object. Activation follows the existing publisher workflow.

Use an active registry release as the baseline for an observed OnToGraPh workbook or release JSON. Open **Source review** in the semantic workspace at `/governance` after launching `python3 -m ontograph studio --registry REGISTRY.sqlite`. Enter a registry role token and choose the observed file, or compare the current Studio draft. Studio shows the activation and release digest used for the comparison.

- **Compare a source.** Changes in definitions, aliases and graph relationships align with model identities. The result identifies potentially affected processes, controls and applications. A changed release effective time alone does not create a proposal.
- **Stage a proposal.** An author records the source reference and exact observed draft. An amendment creates another saved proposal and points to the original. A reviewer can reject a draft with a rationale. An author can create an ordinary release candidate with named reviewers and a quorum. Active SHACL and CI requirements carry forward. A typed change under a SHACL gate may need versioned migration notes.
- **Review changed evidence.** Studio shows the earlier and observed evidence, linked rule and node IDs, and any decision whose assertion basis is stale. An observation-time-only change is labelled separately. The review report identifies differences in the supplied source model. It does not retrieve the source or test application behavior.

## Synthetic pilots

**Aurora 21.** A building definition gains the requirement for a separately identified inspection dossier. The Studio comparison points to the due-diligence process and both participating applications. A correction is recorded as a second proposal and promoted to a candidate. The published baseline remains active during these steps.

**Personal Library.** The handover evidence for a copy adds a staff check. The ontology definition remains identical. Studio displays the revised excerpt alongside its prior evidence and the linked lending rules.

[Examples with Studio screenshots](https://openontograph.org/source-review/) · [Semantic release review](Semantic-Release-Review)

### Authenticated Studio screenshots

These screenshots were captured in authenticated online Studio using synthetic pilot accounts. Each case shows the controls available to its viewer, editor and assigned reviewer.

#### Aurora 21

**Viewer** · The workbook comparison highlights the added technical dossier requirement and the potentially affected process, control and applications.

![Studio shows the approved and observed Building definitions side by side.](https://openontograph.org/source-review/images/online/aurora-viewer.webp)

**Editor** · The revised draft links back to the original proposal. The editor names a reviewer, sets the quorum and can create a candidate.

![The Aurora 21 amendment shows the reviewer, quorum and Create release candidate button.](https://openontograph.org/source-review/images/online/aurora-editor.webp)

**Assigned reviewer** · Studio shows the candidate approval and the option to record an objection. The approved release remains active.

![The Aurora 21 candidate shows an approval and the Approve candidate and Object to candidate buttons.](https://openontograph.org/source-review/images/online/aurora-reviewer.webp)

#### Personal Library

**Viewer** · The handover excerpt now records a staff check. Studio shows the previous and observed evidence and the linked lending rule. The definition stays the same.

![Studio compares the two handover excerpts and lists the lend-copy rule.](https://openontograph.org/source-review/images/online/library-viewer.webp)

**Editor** · The editor stages the evidence correction, retains its link to the original draft and can create a candidate for review.

![The Personal Library amendment shows the evidence proposal link, reviewer and candidate controls.](https://openontograph.org/source-review/images/online/library-editor.webp)

**Assigned reviewer** · The reviewer records approval of the evidence correction. The active baseline and lending definitions remain in place.

![The Personal Library candidate shows a recorded approval and the two review actions.](https://openontograph.org/source-review/images/online/library-reviewer.webp)

[简体中文](Source-Review-zh-Hans)

## Registry API

Call `POST /api/registry` with `Authorization: Bearer …` and an object containing `action` and `arguments`.

| Action | Arguments | Roles |
| --- | --- | --- |
| `source_compare` | `observed` | Administrator, author, reviewer, publisher, auditor |
| `source_stage` | `observed`, `source`, `expected_activation`, optional `amends` | Author |
| `source_list` | Empty object | Administrator, author, reviewer, publisher, auditor |
| `source_draft` | `proposal` | Administrator, author, reviewer, publisher, auditor |
| `source_reject` | `proposal`, `reason` | Reviewer |
| `source_promote` | `proposal`, `reviewers`, `quorum`, `reason`, optional versioned `migration` | Author |

Proposals and dispositions are committed to the existing append-only ledger. Staging and candidate creation check the active baseline inside the write transaction. The candidate manifest links the immutable proposal and still binds the payload. Candidate approval, withdrawal reconciliation and publication use the existing registry procedures.
