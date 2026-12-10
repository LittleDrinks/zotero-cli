# Design notes and evidence sources

This skill combines two kinds of evidence: the user's Gemini research (read from the shared Gemini conversation on 2026-10-10) and read-only inspection of public GitHub repositories and scholarly API documentation. Gemini's suggestions are leads, not verified claims; recheck volatile quotas, endpoints, and repository behavior before implementation.

## Gemini leads to verify

- Use OpenAlex, Semantic Scholar, Crossref, OpenCitations, and DBLP for metadata and citation edges.
- Use arXiv, Unpaywall, CORE, or institutional repositories for lawful open copies.
- Use GROBID, PyMuPDF, or Marker for PDF-to-structured-text extraction.
- Treat `references` and `citations` as separate directions; use citation contexts to infer whether later work adopts, extends, applies, or critiques the anchor.
- Gemini mentioned `citation-graph`, `academic-mcp`, Academix, and `paper-mcp`; confirm each repository's current source and maintenance status before depending on it.

## GitHub implementations inspected

- [rjglasse/snowball](https://github.com/rjglasse/snowball): bidirectional snowball iterations, source/iteration provenance, screening gates, unresolved references, exports, and non-interactive commands.
- [sr-lab/ProfOlaf](https://github.com/sr-lab/ProfOlaf): seed-based forward/backward iterations, Semantic Scholar's bidirectional coverage, duplicate removal, broken-reference repair, metadata/content screening, and disagreement resolution.
- [LocalCitationNetwork](https://github.com/LocalCitationNetwork/LocalCitationNetwork.github.io): local OpenAlex/Semantic Scholar/Crossref citation graphs with Top/All Cited and Citing exploration.
- [marcpinet/citracer](https://github.com/marcpinet/citracer): concept-focused recursive tracing, citation-context filtering for reverse edges, semantic matching, graph exports, centrality metrics, and a reproducibility manifest.
- [assafelovic/gpt-researcher](https://github.com/assafelovic/gpt-researcher): recursive query breadth/depth and parallel research branches; it is not a citation-closure crawler.
- [Future-House/PaperQA](https://github.com/Future-House/paper-qa): full-text retrieval and page/document evidence; it is not a forward/backward citation graph.
- [SakanaAI/AI-Scientist](https://github.com/SakanaAI/AI-Scientist): bounded novelty-search iterations; it is not exhaustive lineage reconstruction.
- [karpathy/autoresearch](https://github.com/karpathy/autoresearch): fixed-budget experiments and rollback/logging discipline; it has no scholarly retrieval component.

## API facts to recheck at runtime

- [Semantic Scholar Graph API](https://api.semanticscholar.org/api-docs/) exposes paper references and citations with pagination; citation records can include contexts, intents, and `isInfluential`.
- [OpenAlex API](https://help.openalex.org/api/) supports cursor pagination and `cites` / `cited_by` filters; the `cites` direction means works that cite the supplied work.

## Non-negotiable limitations

No inspected project proves that it retrieves every paper in a research history. Coverage depends on provider indexing, pagination, identity matching, rate limits, PDF availability, and whether a citation context was extracted. The skill therefore separates discovery edges from evidence edges and reports unresolved and failed work.
