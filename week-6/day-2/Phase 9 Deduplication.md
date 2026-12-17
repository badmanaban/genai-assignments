# Phase 9: Merge + Deduplicate Candidates

## Objective

Implement **Phase 9 – Merge + Deduplicate Candidates** exactly as defined in the Resume Retrieval Phasewise Implementation Guide.

The purpose of this phase is to create a clean candidate pool for the LLM re-ranking stage by merging BM25 and Vector Search results and removing duplicate candidates.

---

## Context

The retrieval pipeline is already implemented up to Hybrid Search.

Current flow:

```text
BM25 Search Results
        +
Vector Search Results
        ↓
Merge + Deduplicate
        ↓
Candidate Pool
        ↓
LLM Re-Ranking
```

Both BM25 Search and Vector Search are already working and producing candidate lists.

This implementation should only handle candidate merging and deduplication.

---

## Important Constraints

Do NOT modify:

- BM25 Search
- Vector Search
- Query Embedding
- MongoDB Queries
- Hybrid Search Logic
- LLM Re-ranking
- Candidate Summarization
- Existing Search APIs

This phase must only prepare a clean candidate pool for the re-ranker.

---

## File To Create

```text
src/modules/retrieval/utils/deduplicate.ts
```

---

## Candidate Model

Use the normalized candidate structure defined in SearchService.

```ts
interface SearchCandidate {
  resumeId: string;
  name?: string;
  role?: string;
  company?: string;
  skills?: string[];
  snippet?: string;

  bm25Score?: number;
  vectorScore?: number;

  sources: ("bm25" | "vector")[];
}
```

---

## Deduplication Rule

Use:

```ts
resumeId
```

as the only deduplication key.

Candidates having the same `resumeId` must be considered duplicates.

---

## Merge Rules

When duplicate resumeIds are found:

- Merge unique sources.
- Preserve BM25 and Vector scores independently.
- Retain available non-empty values.
- Do not calculate combined scores.
- Do not rerank candidates.

---

## Function Signature

```ts
export function deduplicateCandidates(
  bm25Candidates: SearchCandidate[],
  vectorCandidates: SearchCandidate[]
): SearchCandidate[]
```

---

## Performance Requirements

- O(n) complexity
- Use Map<string, SearchCandidate>
- Support large candidate lists
- Avoid nested loops
- Memory efficient

---

## Unit Tests

1. Duplicate resumeId
2. No duplicates
3. Source merging
4. Score preservation
5. Order preservation
6. Empty BM25 results
7. Empty Vector results
8. Both lists empty
9. Large dataset
10. Metadata merge
