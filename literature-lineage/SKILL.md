---
name: literature-lineage
description: Build an auditable literature map from a topic or seed paper by combining scholarly search, bidirectional citation snowballing, full-text citation-context reading, and method/application lineage synthesis. Use when the user wants to trace a paper's references and citing work, reconstruct how a research idea evolved, or produce a defensible literature review. Do not use for ordinary web research without scholarly sources.
---

# Literature lineage

Turn a research question or seed paper into a reproducible map of papers, citation edges, evidence passages, and research transitions. Treat “exhaustive” as a reported coverage claim, never as an unqualified promise: the result is exhaustive only with respect to named sources, completed pagination, date boundaries, and successful identity resolution.

## Choose the mode

- **Seed discovery**: find a small, diverse seed set for a topic, then verify each seed through scholarly metadata.
- **Paper trace**: start from one DOI, title, arXiv ID, or PDF and expand both its references and papers that cite it.
- **Area map**: combine several seeds, semantic search, co-citation/bibliographic coupling, and lineage synthesis.

If the seed or inclusion criteria is ambiguous, ask one focused question before expanding the graph. Otherwise begin with read-only retrieval.

## Source routing

Use scholarly APIs for scholarly facts and general search only for discovery of tools or missing public documentation.

- **Identity and metadata**: query Semantic Scholar, OpenAlex, Crossref, and OpenCitations; use DBLP to verify computer-science venues and publication records.
- **Backward edges**: fetch the seed's `references` / `referenced_works` and paginate to completion.
- **Forward edges**: fetch `citations` / `cites` and paginate to completion. Record when a provider cannot supply forward or backward edges.
- **Full text**: resolve legal open copies through arXiv, Unpaywall, CORE, publisher repositories, or user-provided files. Prefer GROBID, PyMuPDF, or Marker for structured extraction.
- **Supplementary discovery**: use keyword, abstract, embedding, co-citation, and bibliographic-coupling searches to find relevant papers that do not directly cite the seed. Mark these as semantic or similarity edges rather than citation edges.

Do not scrape Google Scholar as the default path. It is an optional, explicitly disclosed fallback with delays or a user-operated browser session; never hide rate-limit failures. Do not use pirated copies or recommend bypassing access controls.

## Workflow

1. **Normalize the anchor.** Resolve DOI, arXiv ID, title, authors, year, venue, and version. Save the chosen record and all alternate IDs.
2. **Declare scope.** Record the research question, date cutoff, languages, venue constraints, publication types, and whether preprints, theses, datasets, or software count.
3. **Build the citation frontier.** In each iteration, fetch both directions from included papers, follow every pagination cursor/offset, normalize identities, and retain duplicate discovery paths. Keep unresolved references in a repair queue.
4. **Screen before expanding.** Apply the declared criteria to title/abstract/venue first. Preserve include, exclude, pending, and uncertain states with a short reason. Expand the next iteration only after the current frontier is screened, unless the user explicitly asks for a broad exploratory pass.
5. **Read load-bearing papers.** For the anchor and high-centrality, highly cited, early, recent, or disputed nodes, parse the full text. Locate every in-text citation to the anchor or its key method and save the surrounding passage with page/section/paragraph locator.
6. **Classify citation intent.** For each cited-by relation, label the evidence as one or more of: foundation/background, method adoption, method modification, data/benchmark use, comparison/baseline, application, support, limitation/critique, correction/retraction, survey-only, or incidental mention. Keep the exact passage that justifies the label.
7. **Construct the lineage.** Organize nodes into predecessor foundations → anchor contribution → direct extensions → applications/adaptations → critiques, failures, replacements, and parallel branches. A chronological list is insufficient when method inheritance or problem reframing is the important relationship.
8. **Audit and stop.** Stop only with explicit evidence: all pages/cursors exhausted for each provider; no new included nodes in a declared number of iterations; semantic searches saturated or intentionally bounded; and unresolved/error queues reported. A depth limit alone is not a completeness claim.

## Provenance record

For every node and edge, preserve machine-readable provenance where possible:

```yaml
node: {canonical_id, doi, title, authors, year, venue, version, urls}
discovered_by: {source, query_or_endpoint, parent_id, direction, iteration, retrieved_at}
status: included | excluded | pending | unresolved
edge: {from, to, type: cites|references|semantic|co-citation|coupling|uses|extends|critiques}
evidence: {quote_or_paraphrase, locator, source_url, fulltext_status, confidence}
```

Use DOI or provider IDs as primary keys. Use title/author/year matching only to propose a merge, retain all source IDs, and flag ambiguous merges for review. Never discard a duplicate without retaining its discovery paths.

## Deliverables

Unless the user requests another format, produce:

- `literature-map.md`: research question, scope, search log, synthesis, and limitations;
- `nodes.jsonl` and `edges.jsonl`: deduplicated records with provenance;
- `evidence.md` or an evidence table: citation-context passages and locators for load-bearing claims;
- `coverage.md`: providers, queries, pages/cursors, counts, errors, unresolved identities, stopping reason, and date cutoff;
- an optional GraphML/JSON/HTML graph for exploration.

The narrative must distinguish metadata evidence, abstract-only evidence, full-text evidence, and model inference. Cite the primary paper for a result, the citing paper for a claim about later use or criticism, and the API/documentation for coverage behavior. Do not write “all papers” when the report only searched one provider or one bounded depth.

## Reusable lessons from existing tools

Use snowball-style iteration and human/criteria screening; use full-text retrieval like PaperQA only after graph discovery; use citation-context tracing like citracer when the question concerns a particular concept; and borrow fixed budgets, logs, and explicit failure states from experiment automation. These are complementary components, not evidence that any single tool proves a complete research history. See [references/design-notes.md](references/design-notes.md) for the rationale and source links.
