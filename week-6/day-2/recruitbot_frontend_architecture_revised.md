# RecruitBot Frontend Architecture (Revised)

## Key Architecture Decision

This implementation follows the existing reference project's behavior.

There are two independent workflows:

1. **Re-ranking** uses backend-driven retrieval and ranking.
2. **Deduplication & Summarization** process results that have already been retrieved and displayed in the UI.

The existing Resume Ingestion, Vector Search, BM25 Search, and Hybrid Search functionality must remain unchanged.

---

# Re-ranking Workflow

## Backend Behavior

Endpoint:

```http
POST /search/rerank
```

Frontend sends:

- query
- limit
- rerankTopK
- filters
- provider
- model

Important:

- Frontend does NOT send candidate documents.
- Backend retrieves candidates directly from MongoDB.

Backend process:

1. Run BM25 retrieval.
2. Run vector retrieval.
3. Merge results using score fusion.
4. Select top candidates using rerankTopK.
5. Send candidates to LLM reranker.
6. Reorder results by relevance.
7. Return original ranking and final ranking.

Default behavior:

- rerankTopK = 50
- LLM batch size = 25

Response includes:

- beforeResults
- afterResults
- originalRank
- newRank
- rerankScore

Fallback behavior:

- Complete LLM failure → lexical/semantic fallback scoring.
- Partial LLM failure → use original retrieval score for unscored candidates.

## UI Requirements

Display:

- Original ranking
- Re-ranked ranking

Show:

- Original rank
- New rank
- Rank movement
- Re-rank score

Users should be able to compare ranking changes side-by-side.

---

# Deduplication Workflow

## Backend Behavior

Endpoint:

```http
POST /search/deduplicate
```

Frontend sends:

- Retrieved search results
- Similarity threshold

Important:

- Endpoint does NOT query MongoDB.
- Deduplication operates on already fetched UI results.

Default threshold:

```text
0.85 (85%)
```

Processing algorithm:

1. Iterate through results in order.
2. Compare each result with already accepted unique results.
3. If similarity exceeds threshold:
   - Mark as duplicate.
4. Otherwise:
   - Keep as unique.

Similarity methods:

Preferred:

- Embedding similarity

Fallback:

- Normalized text comparison

Potential comparison fields:

- title
- description
- summary
- steps
- candidate content

Characteristics:

- Greedy approach
- Order dependent
- First match becomes master record
- No global clustering of duplicates

Response includes:

- uniqueResults
- duplicateResults
- similarityScore
- matchedMasterRecord
- reduction statistics

## UI Requirements

Provide separate tabs for:

1. Original Results
2. Unique Results
3. Removed Duplicates

Display metrics:

- Original Count
- Unique Count
- Duplicate Count
- Reduction Percentage

Duplicate details:

- Duplicate candidate
- Master candidate
- Similarity score

---

# Summarization Workflow

## Backend Behavior

Endpoint:

```http
POST /search/summarize
```

Input:

- Deduplicated results (preferred)
- Original search results (fallback)
- Search query
- Summary style
- Token limit

Processing:

1. Format candidate information.
2. Build summarization prompt.
3. Generate summary using configured LLM.

Token optimization:

- Summarize only first 8 documents when optimization mode is enabled.

Summary modes:

### Concise

- Short overview
- Compact table

### Detailed

- Table
- Candidate analysis
- Additional insights

Response includes:

- summary
- model information
- token information

## Critical Requirement

The frontend MUST pass the user's original search query.

Example:

```json
{
  "query": "java developer",
  "results": [],
  "summaryStyle": "detailed",
  "tokenLimit": 4000
}
```

Do not rely on backend default query values.

---

# Updated Frontend Flow

## Re-ranking

Query
→ POST /search/rerank
→ Backend Retrieval (BM25 + Vector)
→ Score Fusion
→ LLM Re-ranking
→ Return beforeResults + afterResults
→ Display Rank Changes

## Deduplication & Summarization

Query
→ Search (Vector/BM25/Hybrid)
→ Display Results
→ POST /search/deduplicate
→ Unique Results
→ POST /search/summarize
→ AI Summary

---

# Revised Implementation Phases

## Phase 1

Review existing frontend routes and reusable search services.

## Phase 2

Review backend contracts.

## Phase 2A – Backend Contract Verification

Verify:

### Re-ranking

- POST /search/rerank
- Request schema
- Response schema
- rerankTopK behavior

### Deduplication

- POST /search/deduplicate
- Threshold handling
- Response format

### Summarization

- POST /search/summarize
- Query handling
- Summary styles
- Token limits
- Model metadata

## Phase 3

Add routes and navigation.

## Phase 4

Implement re-ranking UI.

## Phase 5

Integrate re-ranking backend.

## Phase 6

Implement deduplication UI.

## Phase 7

Integrate deduplication backend.

## Phase 8

Integrate summarization backend.

## Phase 9

Validation, loading states, candidate details, and error handling.

## Phase 10

Regression testing.

---

# Final Architecture Decision

Re-ranking retrieves candidates from MongoDB, performs retrieval fusion, applies LLM reranking, and returns both original and reranked result sets.

Deduplication and summarization operate on search results already retrieved by the frontend.

Summarization should use deduplicated results whenever available.

The existing application functionality must remain unchanged.
