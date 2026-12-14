# MF-QP-001 — QueryPat architectural and epistemic audit

Date: 2026-12-14
Baseline: 1fc0369e0cd211f53ec7697f47d6fef69acd679d
Status: static inspection complete for selected files; runtime, data and manuscript gates OPEN.
Scope: independent research proposal in the fork; no upstream endorsement implied.

## Findings

1. QueryPat is already an evidence-oriented digital humanities system. Its stable IDs, source-specific evidentiary lanes, review states, date precision, contradictions and source locators should be reused, not replaced.
2. Its existing works/documents junction can associate manifestations with a work but does not, in the inspected definitions, explicitly encode an evidenced transformation between two manuscript states or a causal dependency between construction choices. The topic studies pipeline models claims and contradictions; it is not automatically a manuscript genealogy.
3. Preserve the original five source lanes (fiction, Exegesis, scholarship, synthesis, primary documentation). The studies blueprint also describes a four-lane derived classification that groups sources differently. Before consuming study records, audit the actual mapping and preserve original source lane separately from derived study lane. Neither a lane nor an author's retrospective account establishes causal genesis by itself.
4. The inspected initial documents table does not declare evidentiary_lane, despite its use in the methodology. Check migrations and deployed data before concluding this is a runtime defect.
5. Reproducibility is not yet established: the build orchestrator defaults to C:/ExegesisAnalysis, and the SQLite database, source folders and snapshot payloads are excluded from Git. The snapshot ledger records preservation work but is not a substitute for the payloads. Do not run a destructive fresh rebuild or regenerate curated exports. Inventory committed exports, migrations, source dependencies and rights first.
6. A root LICENSE fetch returned 404. This is not proof that no licensing terms exist elsewhere. Clarify code and data permissions with the maintainer, and manuscript reproduction/computational access separately with the archive. Do not redistribute source texts or deploy derivative data before clearance.

## Proposed research extension (not yet implementation)

Distinguish five objects:
- source artifact: archival identifier, custodian, rights/access, version, page/folio, fixity where permitted;
- construction state: a temporally bounded draft, outline, letter-described version, publication or adaptation;
- problem hypothesis: a proposed constraint or insufficiency, with sources, alternatives and uncertainty;
- transformation assertion: directed, evidenced relation between states (addition, removal, substitution, reordering, dependency change, or unresolved);
- realization hypothesis: what became expressible under the resulting construction, including counterexamples and alternative constructions.

Use existing work_id/doc_id and passage anchors. Keep assertions separate from source objects. Multiple incompatible assertions must coexist. A later statement is not automatically evidence of earlier intent. A textual diff establishes change, not motive. No observed draft must be invented to close a gap.

## Pilot MF-QP-002: Ubik

Question: Can we distinguish the documented construction of a fictional continuity problem from retrospective interpretation of the published novel?

1. Inventory the existing work record, documents, letters, scholarly claims and available excerpts without exporting restricted text.
2. Obtain the CSUF finding-aid container/folder identifiers and ask whether dated draft states, author/editor correspondence, or revisions are accessible and reproducible under library policies.
3. Select one bounded change between two documented states. Record precise locators, temporal uncertainty, observed textual change and independent interpretive hypotheses.
4. Test at least one rival account (e.g., editorial/production constraint rather than conceptual necessity). If a predecessor is absent, mark the relevant edge unobserved.
5. Only after evidence is sufficient, evaluate whether the change enabled a new construction or merely restated an existing one. Do not claim Metaforms is verified by thematic resemblance.

Acceptance gate: an independently checkable source-to-state-to-change trace, alternatives explicitly represented, no unsupported motive, and rights-compliant custody. If the archive does not preserve comparable states, report a negative feasibility result or choose another case with better coverage.

## Inspected file provenance

Baseline links (blob SHA recorded for the key files):
- [PKDontology.md](../PKDontology.md): e0a1ff8a50b3a89ebf0c1ecc8c67304549e851bc
- [QueryPatOverview.md](../QueryPatOverview.md): 4a72e94599b738c2cb22bc6a5f5aaf6011afe567
- [SCHOLARLYVALUES.md](../SCHOLARLYVALUES.md): ebc797344310270e4544fec27370abec58f1418d
- [database/unified_schema.sql](../database/unified_schema.sql): bae9466d148d39ccd2d3937c3cbd7b4ce6acd5e0
- [Documentation/STUDIES_BLUEPRINT.md](STUDIES_BLUEPRINT.md): c1f3ddfc81e234e90a2bd75991ebbbabe663f5ff
- [scripts/build_all.py](../scripts/build_all.py): 6b8ef35d36d41183d3513062f9af10f467fb9781
- [.gitignore](../.gitignore): fac3c690e722deaa69ee0367e7c79173055872f3
- [archive/snapshots/INDEX.md](../archive/snapshots/INDEX.md): 9c60b3aac72da090e3e0343580e70e7ff8e628e4
- [READING_AND_SEARCH_GUIDELINES.md](../READING_AND_SEARCH_GUIDELINES.md): 6dfba0a64145cd27f9fec38ccfcaea513c91e5dc

No runtime execution, primary manuscript inspection, database row-level verification, or rights determination has been performed. No code, existing data, or deployment settings are modified by this audit.
