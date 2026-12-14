# MF-QP-002 — Corpus inventory and manuscript coverage
Date: 2026-12-14. Predecessor: MF-QP-001 (17ff775b15f8641953b030b0f78d0173fd8957d9).
Status: selected committed export inventory PASS; original Ubik draft-pair access HOLD; adaptation and alternative manuscript pilots provisionally feasible, not validated.

## Committed export inventory
The works index contains 188 records (blob 65272d6ac91367422026c757d3bba57798b52b95).
- WORK_ubik: [record](../site/public/data/works/ubik.json), blob 10f2e327e08d85c83aaa0bd94fc64e7ebf2f6865. Two related document records, both novels (DOC_ARCH_BOOK_PKD_UBIK and DOC_ARCH_DICK_PHILIP_K_UBIK_2012_HOUGHTON_MIFFLIN); eight biography events; 159 reported author mentions; 104 reported criticism mentions. Counts are export fields, not independent source counts or verified primary evidence. Reading provenance LLM_CANDIDATE/unreviewed.
- WORK_ubik-the-screenplay: [record](../site/public/data/works/ubik-the-screenplay.json), blob 0ba47136f26ab7ec5d26a106538231c9df7392f4. Two document records, both archive PDFs; dates displayed 1985 and Unknown; zero reported author and criticism mentions. Reading provenance LLM_CANDIDATE/unreviewed. 1985 is a publication date, not composition.
- WORK_the-earthshaker-novel-outline: [record](../site/public/data/works/the-earthshaker-novel-outline.json), blob a39a3c60dd0af9e15e27dadd376ec63a42c38489; one document, one reported author mention; unreviewed LLM candidate.
- WORK_radio-free-albemuth: [record](../site/public/data/works/radio-free-albemuth.json), blob 21cd59d987ac95c8b45ec83dce5ac67a65d07d3d; one novel document, zero reported author/criticism mentions; unreviewed LLM candidate.
No evidence of two original Ubik draft states in the inspected work record; other records may exist outside inspected paths. No database runtime or full text verification. No source text copied.

## External custody reconciliation
Sources:
A. McNelly 1975 historical inventory, D5: https://philipdick.com/resources/miscellaneous/the-manuscripts-and-papers-of-philip-k-dick/
B. CSUF 2014 digital humanities project, Special Collections: https://sites.google.com/a/fullerton.edu/philip-k-dick-in-the-oc/special-collections
C. CSUF 2016 manuscript finding aid: https://cdn.calisphere.org/data/13030/5n/c87p915n/files/CSUF%20UASC%20PKD%20Finding%20Aid%202016.pdf
D. CSUF 2018 ArchivesSpace finding aid: https://cdn.calisphere.org/data/13030/73/c8fr0273/files/Philip%20K%20Dick%20papers.pdf
E. Published screenplay introductions and correspondence excerpts (secondary web transcription; verify edition): https://1999pkdweb.philipdick.com/ubik.htm

A lists a 236-leaf manuscript under the working title Death of an Anti-Watcher and a 248-leaf carbon manuscript. These are two cataloged objects, not yet established as ordered distinct versions. B documents estate withdrawal of the original loan and unsuccessful Bancroft transfer in 2009; third-party gifts remained. Neither complete Ubik object has verified current custody. Do not use D5 as a present shelfmark.
C lists Ubik-related publisher/agent letters and production documents, and a four-leaf rough fragment (pp. 64–67) in the Claudia Bush material; the fragment's relationship to the novel versus screenplay or another draft is unknown. D lists the publisher correspondence in document box 3, folder 3. Request current container-level confirmation and permissions; no scans verified. C states restrictions on reproduction/publication. PDF screenshot attempts failed; findings rely on extracted finding-aid text.
E describes Dick's 1974 screenplay and Tim Powers' account of a contemplated film-medium regression ending. This is a documented adaptation lead, not verification that the proposed ending is in the final screenplay. E also records retrospective philosophical interpretation and a letter discussing narrative compression; confirm primary edition and date before asserting motives.

## Pilot selection
1. Ubik original draft genealogy: HOLD. Two full draft objects historically attested but custody, access, ordering and comparability unverified.
2. Ubik novel -> author screenplay: preferred desk-based pilot. Two published manifestations, same author, different medium. Test one operation (world regression vs regression of presentation medium), distinguish implemented screenplay from contemplated variant, and retain rival explanations. Verify lawful access to both texts first.
3. Earthshaker: preferred on-campus outline-to-draft alternative. D, box 4 folder 5, lists outline, notes, corrected chapter draft and chapters 1–2 draft; no published endpoint required to observe construction changes. Verify document order and overlap.
4. Radio Free Albemuth: D, box 7 folders 5–6, lists corrected typescript and inserts under Valisystem A; folder 7 contains a separately described purported/fake excerpt, do not treat as authentic draft without provenance. Compare with published work only after access.
5. The Transmigration of Timothy Archer: D, box 7 folders 1–3, lists corrected pages, 1981 correspondence and revision inserts. Alternate case with potential editorial causation evidence.

## Next gate MF-QP-003
Define a minimal typed, provenance-bearing construction-state and transformation record; pilot using lawful access or public bibliographic evidence only. No inference of authorial motive from diff alone. Keep candidate readings outside canonical archive records. Contact archivist about box 3 folder 3, rough fragment location, current full-draft custody and scanning/reproduction/computational-use policies; ask about Earthshaker box 4 folder 5. Ask Ted Hand about source access, license, and existing novel/screenplay analysis. No outreach sent.
No application code, upstream data, or deployment changed. No empirical transformation claim yet accepted.
