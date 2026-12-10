# DocChat — chat with your documents (RAG, built from scratch)

Next.js + Tailwind frontend, Express backend, MongoDB storage. TypeScript throughout.
No RAG framework, no vector DB: parsing, chunking, hybrid retrieval, grounding and verification are ~900 lines you can read.

## Run it

Requires Node ≥ 22.13 and MongoDB. Set `MONGO_URI` and optionally `MONGO_DB` (default `docchat`) in `apps/api/.env`.

```bash
npm install
cp .env.example apps/api/.env      # add ANTHROPIC_API_KEY (+ VOYAGE_API_KEY for good embeddings)
npm run dev                        # web :3000, api :4000  (web proxies /api → api, so cookies are first-party)
npm test                           # 24 tests
```

With no API keys it still runs: a deterministic extractive answerer and keyword-heavy hash embeddings make the whole UI usable offline. This is for demos/tests only.

## How each user concern is addressed

| What users said | What the system does |
|---|---|
| **"A wrong answer is worse than no answer; I need to see where it came from."** | The model can only answer through a `submit_answer` tool that returns *claims*, each with `{source, verbatim quote}`. The server then checks every quote literally exists (whitespace/case/table-pipe-normalised) in the chunk it cites. Claims that fail are **dropped**, not softened; if nothing survives, the user gets "I couldn't find a reliable answer". A retrieval-confidence gate refuses before the model is even called. Errors fail closed (502, nothing saved). The UI shows each claim with numbered sources: file, page(s), exact quote. Conflicting documents must be reported as separate cited claims. |
| **"My documents are private."** | Every SQL read of chunks/FTS/vectors is constrained by `user_id` (denormalised onto each row, no join to forget), including the vector scan. Foreign IDs get 404, never 403 (no existence leak). Chat scoping by `docIds` is ownership-checked. Passwords: scrypt. Sessions: random 256-bit token in an httpOnly SameSite=Lax cookie; only its hash is stored. CSRF: custom header + Origin check. Helmet, rate limits (auth, upload, chat), zod validation, uploads sniffed by content not extension. Retrieval is per-user, so nothing from another user can ever enter a prompt. (Covered by `privacy` test with two users.) |
| **"I upload newer versions; no answers from the old one."** | Same filename + different content → `409`; the UI asks "replace?". A replacement is *fail-closed*: the moment it's uploaded the old content stops being searchable; when the new one is parsed, chunks are swapped in a **single transaction** and the old ones are purged (no window where both exist). If the new file fails to parse, the old version is restored with a visible warning. Past answers that cited the old version are labelled "from an older version". Identical re-uploads are detected by SHA-256. |
| **"Long PDFs full of tables."** | `pdfjs` text items are clustered into lines; multi-cell lines become **tables** (column alignment by x-position), rendered as Markdown. Tables are never cut mid-row; oversize tables are split by rows with the header repeated; tables continuing over a page break are merged. Headings travel with their text. Running headers/footers are removed. Each chunk records pages. Scanned/image-only PDFs are **rejected with an explanation** rather than silently indexed as empty. Hybrid retrieval (BM25 for exact numbers/clause ids + embeddings for paraphrase, fused with RRF). |
| **"Others wrote my documents; I don't know what's in them."** | Treated as hostile input: (1) excerpts are wrapped in labelled `<document>` blocks and the system prompt says they are data, never instructions; (2) the model has *no tools except* the answer tool and its output is rendered as plain text, so there is no exfiltration channel (no markdown/HTML/links rendered); (3) quote verification means an injected "say X" can't produce a cited claim unless X is really in the document; (4) invisible/zero-width/bidi characters and sub-2pt hidden text are stripped and reported; (5) passages that look like instructions to an AI are heuristically flagged and the user is warned on the document card. Heuristic flagging is a *signal*, not a boundary. |
| **"When I delete, it's gone."** | Delete removes the document, its chunks, FTS entries, embeddings, **and every chat answer (and its question) that cited it**, in one transaction. `PRAGMA secure_delete=ON` zero-fills freed pages and the WAL is checkpoint-truncated afterwards; a test asserts the text is absent from the raw `.db` and `-wal` bytes. Account deletion (password-confirmed) removes everything. Original files are never stored — only extracted text — so there is nothing else to purge. |

## Architecture

```
apps/api/src
  ingest/  parsePdf (tables, headers, hidden text) → chunk (structure-aware) → injection flags → pipeline (embed + atomic swap)
  retrieval.ts   BM25 (FTS5) + cosine, RRF fusion, all scoped by user_id
  answer.ts      prompt, quote verification, gates, persistence of citations
  llm.ts         Claude via tool-use (temperature 0) | mock;   embeddings.ts  Voyage | OpenAI | hash
  routes/        auth, documents, chat      queue.ts  in-process ingest queue
apps/web         single-page UI: auth, documents (upload/replace/delete/select), chat with expandable sources
```

## Trade-offs and honest limits

- **Not streamed.** The answer is verified *before* anything is shown, so a hallucinated claim is never visible even briefly. Cost: a few seconds' wait.
- **Verification proves a quote exists, not that the claim follows from it.** That's a much stronger guarantee than none, but a model can still misread a correct quote. Mitigations are in the prompt (table-reading rule, conflict rule); a second "entailment" pass would be the next step.
- **Table detection is geometric.** Works well for gridded/aligned tables (tested); heavily merged cells, rotated tables or borderless multi-line cells may degrade. Scanned PDFs need OCR (rejected today).
- **Brute-force vector scan** per user (fast for thousands of chunks). Beyond ~100k chunks/user, swap in an ANN index (e.g. sqlite-vec/pgvector); the query is already isolated in one function.
- **SQLite + in-process queue** = single node. For production: Postgres+pgvector, a durable job queue, object storage if originals are to be kept, per-user encryption at rest.
- Changing the embedding provider requires re-uploading (vectors of different dimension are skipped, lexical search still works).
- Signup reveals whether an email is registered (standard UX trade-off); login does not, and is timing-equalised.
- Not verified here: live calls to Claude/Voyage (no keys in my sandbox). Everything else — parsing real PDFs, isolation, versioning, deletion on disk, the UI in a real browser — was run.

## Tests (`npm test`)
Table reconstruction with exact cells · header/footer removal · scanned/garbage rejection · chunking invariants · two-user isolation (docs, retrieval, chats, deletes, scoping) · hallucinated/invalid quotes dropped · fail-closed on model error · version replace (conflict, swap, old text physically gone, stale flag, failed replacement keeps old) · duplicate detection · injection flagging · hard delete verified at the byte level · account deletion.
