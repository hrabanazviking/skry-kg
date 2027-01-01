# Sága's cumulative repository improvement ideas

**Author: Sága | RuneForgeAI Research Skald**

Historical daily review proposals for this repository only. These are research and maintenance suggestions, not approved implementation tasks, completed changes, or test results. Source pins are recorded where the originating report provided them; early editions may not include a pin. Later work may supersede proposals. Zero-idea entries mark the absence of a qualifying new proposal, not an assertion that no improvements exist.

## 2026-12-16

Source pin not recorded in the originating report.

1. _embed_one: use remaining query deadline for HTTP; simulate slow server.
2. retrieve_chunks: second-sort nearest-neighbor ties by chunk ID; repeat equal-score query.
3. retrieve_chunks: surface embedding/index dimension mismatch; mock incompatible schema.
4. _known_vocab: retain graph generation identity in results; change mocked generation.
5. _vocab_pattern: memoize bounded patterns by vocabulary revision; check invalidation and throughput.
6. _vocab_candidates: preserve matched surface beside canonical entity for audit; test aliases.
7. extract_candidates: label heuristic versus vocabulary-backed evidence; test mixed scripts.
8. skry: expose count and similarity contributions separately; compare fixtures with equal similarity and different counts.
9. skry: configure bounded presentation cap for evidence chunks; test caps don't alter rank.
10. CLI _render: distinguish zero hits from degraded vocabulary; snapshot both.

## 2026-12-17

Source pin not recorded in the originating report.

1. _normalize: pin punctuation and Unicode casefold behavior for same-name lookups; compare straight and curly apostrophes plus an accented case pair.
2. _embed_one: reject non-finite embedding responses before they reach the vector store; fixture a non-finite coordinate and assert a typed error.
3. retrieve_chunks: report configured distance metric beside raw score so UIs cannot mix distances with similarities; assert the encoding on a predictable fixture.
4. retrieve_chunks: explicitly handle a zero-sized request without making a vector call; verify call counts with a stub.
5. _known_vocab: resolve duplicate canonical entries deterministically or expose ambiguity rather than trusting query order; permute synthetic DB rows.
6. _vocab_pattern: pin longest-match behavior for nested alias names; test a short alias contained in a longer one.
7. _vocab_candidates: deduplicate repeats within a chunk separately from cross-chunk counts; test multiple mentions in one chunk and one in a second.
8. extract_candidates: test min_len at the exact boundary and document whether it applies to characters or normalized codepoints.
9. skry: make the response distinguish no candidate extractions from an empty nearest-neighbor result; fixture both outcomes.
10. skry/__init__.py: add an import-contract test for public symbols and version parity with pyproject.toml.

## 2026-12-18

Source pin not recorded in the originating report.

1. In _embed_one verify expected embedding dimensions before retrieval; test a wrong-size fake embedding.
2. In retrieve_chunks introduce deterministic tie-breaking for equal scores; compare stable result ordering on two calls.
3. In _known_vocab distinguish unavailable table, empty vocabulary, and nonempty vocabulary for meaningful fallback diagnostics; test stub database outcomes.
4. In _vocab_pattern cache by a stable vocabulary version to avoid repetitive compilation; test cache invalidation after adding an alias.
5. In _vocab_candidates preserve the span causing each hit so operators can review ambiguous candidates; test repeated occurrences.
6. In extract_candidates separate candidate display and normalized deduplication keys; test composed and decomposed text.
7. In extract_candidates label which heuristic nominated each result so low-recall scripts can be diagnosed; test mixed-script text.
8. In skry collect retrieval and candidate extraction timings independently; verify attribution with an injected clock.
9. In skry distinguish returned zero results from degraded vocabulary lookup in summary metadata; test ordinary empty corpus.
10. For the pyproject script add a wheel-installed help smoke check in a fresh working directory; verify the CLI imports outside source tree.

## 2026-12-19

Default branch `main` at [`38223bbad46b`](https://github.com/hrabanazviking/skry-kg/tree/38223bbad46b496c0f10326d204642e21f07525e); active.

1. `_embed_one`: include provider/model labels in local phase diagnostics without prompt text; check an offline fake response.
2. `retrieve_chunks`: expose fetched versus retained hit counts; check a filtering fixture.
3. `_known_vocab`: record vocabulary lookup latency separately from inference time; verify attribution with a fake clock.
4. `_normalize`: test compatibility-width characters and explicitly document equivalence policy.
5. `_render`: make terminal formatting width configurable and verify Unicode graphemes remain intact in narrow output.
6. CLI `look` and `search`: consolidate common option parsing and test equivalent options at both entry points.
7. `scripts/ci.sh`: publish separate compile and suite outcomes so failures are actionable; simulate compile failure.

## 2026-12-20

Default branch `main` at [`38223bbad46b`](https://github.com/hrabanazviking/skry-kg/tree/38223bbad46b496c0f10326d204642e21f07525e); active.

1. `retrieve_chunks`: define how ties at the top-k cutoff are resolved; use duplicated vectors in a small disposable fixture and check stable chunk IDs.
2. `_vocab_pattern`: handle an empty vocabulary without creating a pattern that accepts empty text spans; test direct invocation against both whitespace and words.
3. `extract_candidates`: precompute the case-folded stop set once instead of rebuilding it per chunk; test equivalent filtering and compare allocations across repeated calls.
4. `_PROPER_RX_NON_LATIN`: evaluate false matches on punctuation-only Arabic-script text and restrict the character class to intended categories if observed; pin fixtures with names adjacent to punctuation.
5. `_known_vocab`: scope the schema-existence predicate to the table the query will actually resolve; use two disposable schemas with only one visible in the configured search path.

## 2026-12-21

Default branch `main` at [`38223bbad46b`](https://github.com/hrabanazviking/skry-kg/tree/38223bbad46b496c0f10326d204642e21f07525e); active.

1. skry/core.py retrieve_chunks: add a stable secondary ordering for equal similarity to make fixture evidence reproducible; permute equal-score rows and compare the final selected IDs.
2. skry/core.py _PROPER_RX and _PROPER_RX_NON_LATIN: emit a query-mode indicator that distinguishes regex candidates from known-vocabulary results rather than implying identical evidence quality; compare a controlled bilingual fixture with and without vocabulary.
3. README ranking formula: include a tiny computed example separating occurrence count from mean similarity so operators can interpret a high-scoring candidate; recalculate the example against the documented formula.

## 2026-12-22

Default branch `main` at [`38223bbad46b`](https://github.com/hrabanazviking/skry-kg/tree/38223bbad46b496c0f10326d204642e21f07525e); active.

1. skry/cli.py _render: render externally supplied query and entity labels as literal text rather than interpreting terminal styling syntax; snapshot a benign bracket-containing name and ensure its displayed spelling survives.
2. skry/cli.py _render: retain full numeric precision in an optional structured result while continuing to round human table columns; verify two fictional scores that display identically still sort correctly in the machine form.
3. skry/cli.py look and search: validate nonempty query text before building provider-dependent objects, avoiding pointless work for whitespace-only input; test with a stub that counts calls.
4. skry/cli.py look and search: give the top and chunks options validated positive ranges with clear help, preventing internally ill-defined query sizes; use a fake query backend with normal and zero values.
5. skry/cli.py _render: expose a count of additional chunk references beside the three displayed, preserving a compact table without suggesting those are the only supporting chunks; check synthetic empty and five-item evidence lists.
6. skry/core.py _embed_one: distinguish malformed JSON response parsing from a correctly parsed but invalid vector shape in a small domain-specific exception; use mock transport fixtures with no live calls.
7. skry/core.py extract_candidates: provide an optional debug count of how many names were filtered by length versus the stop list, without preserving corpus content; verify a synthetic mixture includes a short token and common stop word.
8. skry/core.py retrieve_chunks: represent query result rows using a typed named tuple or dataclass instead of positional fields, enabling stable consumers and nullable document titles; deserialize a synthetic two-row result and compare fields.

## 2026-12-23

Default branch `main` at [`38223bbad46b`](https://github.com/hrabanazviking/skry-kg/tree/38223bbad46b496c0f10326d204642e21f07525e); active.

1. skry/core.py skry: validate min_name_len against a documented bound at the Python API boundary, alongside the other bounded numeric parameters. Test zero and valid values without opening provider connections.
2. skry/core.py skry: retain full score precision for ranking, then round only the serialized display values; verify two nearly tied entities rank by actual arithmetic, with deterministic secondary keys used only for exact ties.
3. skry/core.py skry: preserve a first-seen surface spelling for candidates outside the known vocabulary rather than reconstructing it via title-casing the normalized key. Test fictional names with mixed-case internal letters.
4. skry/core.py skry: define total evidence eligibility separately from per-entity sampled evidence, so rows excluded for unusable similarity do not appear as unexplained result evidence. Test one valid and one deliberately unavailable score.
5. skry/core.py skry: isolate the aggregation phase as a pure function over retrieved rows and vocabulary, allowing precise fixture checks without database or HTTP dependencies. Compare existing and factored output against a deterministic in-memory fixture.

## 2026-12-24

Default branch `main` at [`38223bbad46b`](https://github.com/hrabanazviking/skry-kg/tree/38223bbad46b496c0f10326d204642e21f07525e); active.

1. skry/core.py skry: enforce integral numeric parameter types before issuing the database query, since range comparisons accept fractional and Boolean values; test a parameter matrix without connecting to any provider.
2. skry/core.py skry: deduplicate candidate names by normalized key within each chunk before updating counts, so distinct surface spellings of one entity cannot each contribute to a supposedly chunk-based count; use a fictional mixed-case text fixture.
3. skry/core.py skry: distinguish expected vocabulary-table schema recovery from unrelated runtime exceptions, preventing local programming errors from accidentally becoming successful open-mode results; test a permitted schema error and an injected unexpected exception.
4. skry/core.py skry: preserve the actual number of retrieved rows separately from the configured top_chunks limit to explain sparse corpus results; test a three-row fake retrieval with a larger requested maximum.
5. skry/cli.py look and search: centralize identical forwarding of common options while retaining argument-specific help, reducing drift between the interchangeable query entry points; test both against a fake core function.

## 2026-12-25

Default branch `main` at [`38223bbad46b`](https://github.com/hrabanazviking/skry-kg/tree/38223bbad46b496c0f10326d204642e21f07525e); active.

1. skry/core.py _known_vocab: distinguish an available but empty vocabulary from a missing table to make open-mode explanation precise; test fake table present-empty and missing states.
2. skry/core.py retrieve_chunks: add a reproducible secondary ordering for equal cosine distances; test a mock result with tied similarity values and low top-K.
3. skry/core.py skry: validate min_name_len with the same explicit numeric range contract as other options so open mode cannot accept accidental nonpositive values; test integer zero, normal and oversized fixtures.
4. skry/core.py skry: surface the count of discarded invalid-similarity rows separately from the returned evidence list, helping readers detect mismatch between retrieval and usable data; test fabricated finite and missing similarities.
5. skry/core.py _vocab_pattern: detect an effectively empty list of normalized keys before compiling an empty alternation, producing a specific invalid-vocabulary diagnostic; test a dictionary containing only a whitespace key.
6. skry/core.py extract_candidates: make open-mode stop-word folding a module-level immutable set instead of rebuilding it for every chunk, preserving semantics and reducing allocations; compare fixture outputs and allocation counts.
7. skry/core.py skry: align aggregate evidence-limit behavior with the current documented caps and report the applied limit, so the configured option does not ambiguously refer to global versus per-entity evidence; test arrays with more rows than each proposed limit.

## 2026-12-26

Default branch `main` at [`38223bbad46b`](https://github.com/hrabanazviking/skry-kg/tree/38223bbad46b496c0f10326d204642e21f07525e); active.

1. skry/cli.py module initialization: move dotenv loading into explicit CLI entry initialization rather than import time, preventing incidental environment changes when helpers are imported for reuse; check import under a temporary isolated environment.
2. skry/cli.py _env: aggregate missing required configuration names before invoking query logic, avoiding serial fix-one-setting-at-a-time cycles; use synthetic environment omissions and a stub core.
3. skry/cli.py _env: distinguish unset values from empty or whitespace-only required settings, returning a targeted diagnostic before building an external client; test empty, absent and ordinary fictional configuration.
4. skry/cli.py _render: show a clear no-entities state instead of relying solely on a header-only table; verify a console snapshot for an empty synthetic result.

## 2026-12-27

Default branch `main` at [`38223bbad46b`](https://github.com/hrabanazviking/skry-kg/tree/38223bbad46b496c0f10326d204642e21f07525e); active.

1. tests/test_invariants.py test_no_precomputation_in_source: inspect parsed function definitions rather than substring occurrences, keeping comments or documentation from becoming false violations; fixture forbidden definitions and benign commentary.
2. tests/test_invariants.py test_no_writes_in_source: complement source checks with a read-only fake storage adapter that records allowed operations for normal projection queries, providing behavior evidence independent of SQL formatting; use only an isolated stub.
3. tests/test_invariants.py test_no_chat_endpoint_in_source: add a mock HTTP transport recording request methods and routes during one synthetic query rather than relying only on source strings; assert exactly the intended embedding call and no unrelated requests.
4. tests/test_resilience.py test_bad_query_vectors_are_rejected: split malformed vectors and transport-response shape into named parametrized cases for precise regression diagnosis; check the test identifiers and exception category against fixtures.
5. tests/test_resilience.py test_known_names_match_lowercase_and_unicode_without_partial_words: extend matcher fixtures to composed versus decomposed Unicode and adjacent punctuation, documenting normalization guarantees; compare synthetic names with equivalent spellings.
6. pyproject.toml: add explicit pytest testpaths and a narrow optional warning policy so local and CI test discovery agree; compare collected fixture identifiers from the repository root and a temporary alternate launch directory.

## 2026-12-28

Default branch `main` at [`853e93e119e1`](https://github.com/hrabanazviking/skry-kg/tree/853e93e119e1b33263a445e77cd716fe7fcdbb36); active.

Proposal-only review by Sága | RuneForgeAI Research Skald. Scope: Pinned source modules and cumulative ideas reviewed statically..

1. skry/core.py skry: validate top_chunks/top_entities/max_evidence_chunks as exact integers rather than range comparisons that accept bool/floats; test invalid numeric shapes before any client creation.
2. skry/core.py skry: move DB connect-timeout environment parsing into a bounded configuration check with a field-specific diagnostic before constructing database connection; test fictional empty, malformed and positive values.
3. skry/core.py skry: preserve the documented first-seen open-vocabulary surface label separately rather than recovering with key.title() (which changes acronym spelling); test synthetic acronyms and case variants, keeping canonical key behavior.

Limitations: Proposal only; no tests executed or code changes. No padding; historical overlap checks applied.

## 2026-12-29

Default branch `main` at [`d46dd4ca789c`](https://github.com/hrabanazviking/skry-kg/tree/d46dd4ca789c023a848e122c5813e1cdc91d6eb7); active.

Proposal-only review by Sága | RuneForgeAI Research Skald. Scope: skry/core.py and skry/cli.py.

1. skry/core.py _known_vocab: scope table existence checks to the actual configured visible schema/search path rather than every information_schema table named skein_entities; test fake schemas with one inaccessible and one current table.
2. skry/core.py _vocab_candidates: handle Unicode case-insensitive regex matches whose normalized key is not present without aborting the whole query, reconciling regex matching and key normalization rules; compare synthetic dotted-I and ordinary case matches.
3. skry/core.py extract_candidates: use an ordered set for merging non-Latin candidates into the Latin pass, avoiding repeated membership scans while preserving order; use a repeated fictional bilingual text and compare candidate list and scaling.
4. skry/core.py _embed_one: validate embedding component types before NumPy coerces booleans or numeric strings into floats; compare synthetic provider response fixtures with boolean, string and valid numeric vectors.
5. skry/core.py skry: handle null or nonstring chunk text explicitly with a skipped-row reason instead of letting regex fail after retrieval, preserving valid independent evidence; test fake mixed rows and ordinary text without database.
6. skry/core.py retrieve_chunks: return a named actual searched corpus snapshot or query-level transaction receipt if the existing vector store can supply one, so callers can distinguish reruns after new ingestion; use a fake read snapshot and two synthetic generations.

Limitations: Static proposal-only; no execution or changes. Limited to inspected source and compared cumulative ledger; no padding.


## 2026-12-30

Default branch `main` at [`955396694578`](https://github.com/hrabanazviking/skry-kg/tree/955396694578dfbfbe168707e5f15a651e1f51bd); public, active.

Proposal-only review by Sága | RuneForgeAI Research Skald. Scope: Static source sampling at verified default commit: skry/core.py, skry/cli.py. Cumulative SAGA_IDEAS.md read and compared, including prior dated sections. No execution or exhaustive audit.

1. **skry/core.py _normalize** — Add an explicit versioned normalization receipt in query result to distinguish future normalization changes
   - Payoff: Comparability across query versions
   - Check: Two normalizer versions, same corpus fixture
2. **skry/core.py _vocab_pattern** — Bound compiled pattern size and use chunked matching with deterministic longest-first match semantics for huge vocabularies
   - Payoff: Avoid unexpectedly expensive compilation
   - Check: Synthetic large vocabulary and overlaps
3. **skry/core.py extract_candidates** — Measure lexical script-specific minimum lengths rather than one character threshold for all scripts, opt-in only
   - Payoff: Retain short valid CJK names without increasing Latin noise
   - Check: Mixed CJK/Latin known fixture
4. **skry/core.py _embed_one** — Report provider model identifier mismatch if response exposes model metadata
   - Payoff: Prevents silently mixing query and index model
   - Check: Fake expected and different model identifiers
5. **skry/core.py skry** — Reject non-string query at public API boundary rather than let strip raise attribute error
   - Payoff: Clear typed validation
   - Check: Integer, list, whitespace and proper string
6. **skry/core.py skry** — Expose evidence truncation separately for each entity as count of eligible vs emitted chunks
   - Payoff: Explain incomplete supporting evidence
   - Check: Entity in five chunks with output cap two
7. **skry/cli.py _render** — Offer machine-readable JSON alongside rich output with stable field names
   - Payoff: Easy reproducible integration
   - Check: CLI fixture parses JSON and matches underlying result

Coverage note: Only 7 distinct evidence-grounded proposals; no padding.



## 2026-12-31

Default branch `main` at [`489df5cc00db`](https://github.com/hrabanazviking/skry-kg/tree/489df5cc00dbca1acb5d226bc598cfcc3d27bab4); public, active.

Proposal-only review by Sága | RuneForgeAI Research Skald. Scope: bounded pinned-source sample and cumulative idea-ledger comparison. No execution.

1. **skry/core.py retrieve_chunks** — Use a stable secondary ID ordering for exact cosine-distance ties, evaluating impact on pgvector query plan before adoption.
   - Payoff: Makes identical corpus results reproducible at K boundary.
   - Check: Stub equal-similarity rows in different order and run isolated query-plan/ordering fixture.
2. **skry/core.py skry** — Track exact unrounded similarity score internally for ranking, round only output fields.
   - Payoff: Avoids rank changes when very close scores collapse to same display precision.
   - Check: Construct two candidate scores sharing rounded value and verify full-precision order.
3. **skry/core.py extract_candidates** — Cache casefolded static stop-word set at module import rather than rebuilding per chunk.
   - Payoff: Reduces repeated allocation for open-vocabulary query scan.
   - Check: Compare exact output and count stop-word compilation calls across fixture chunks.
4. **skry/core.py skry** — Expose retrieved versus eligible-to-aggregate chunk counts before evidence truncation.
   - Payoff: Explains why a nonempty vector result can yield little usable evidence.
   - Check: Use fake mixed finite/nonfinite similarity rows and compare counters.
5. **skry/core.py skry** — Require positive integer min_name_len before text scanning, with explicit upper bound policy.
   - Payoff: Consistent validation for all public numeric controls.
   - Check: Use bool, negative, zero, and valid threshold fixtures.
6. **skry/cli.py _render** — Use plain text rendering for result query and entity labels so markup-like characters are displayed literally.
   - Payoff: Prevents surprising display corruption in normal mixed-symbol queries.
   - Check: Render fake labels containing brackets and verify literal string appearance.
7. **skry/cli.py _env** — Treat required-but-empty environment values as missing with a field-specific message.
   - Payoff: Avoids obscure connection or provider errors late in execution.
   - Check: Test unset, empty and synthetic nonempty environment entries.

Coverage note: 7 qualifying public proposals; bounded sample, no code changes or tests executed.


## 2027-01-01

Default branch `main` at [`330e2259b5a1`](https://github.com/hrabanazviking/skry-kg/tree/330e2259b5a1454a6d2eba0ddd44cb529696b3b7); public, active.

Proposal-only review by Sága | RuneForgeAI Research Skald. Scope: bounded pinned-source sample and cumulative idea-ledger comparison. No execution.

1. **skry/core.py skry** — Deduplicate normalized candidate keys: Deduplicate at normalized-key level per chunk rather than names before normalization.
   - Payoff: Prevents inconsistent mention counts across equivalent surface spellings.
   - Check: One synthetic chunk containing two differently cased spellings of same name..
2. **skry/core.py skry** — Separate global evidence validity metadata: Label returned global IDs by eligibility or provide optional eligible-only list, without changing legacy retrieval-order IDs.
   - Payoff: Explain why an ID may not contribute to entity scoring.
   - Check: Fixture rows with one nonfinite similarity..
3. **skry/cli.py _render** — Add legend for evidence display cap: Indicate table shows at most three evidence references per entity while returned result may retain more.
   - Payoff: Avoid interpreting display cap as retrieval limit.
   - Check: Mock result with five reference IDs..
4. **skry/core.py skry** — Expose selected entity count before top cutoff: Report number of candidates ranked independently from returned rows.
   - Payoff: Useful for tuning top_entities.
   - Check: Fake ten ranked entities with output cap three..
5. **tests/test_resilience.py test_valid_embedding_is_preserved** — Test provider request contract: Assert model name and input text in mock request as well as shape of successful vector.
   - Payoff: Confirms embedding request and response align.
   - Check: Two fictional model names and prompt fixtures..
6. **tests/test_invariants.py test_max_evidence_chunks_validated** — Add network-free boundary tests: Check both documented valid ends with fake provider/retrieval rather than only invalid limits.
   - Payoff: Preserve intended ceiling without contacting services.
   - Check: Fake one and 500 evidence chunk limits..
7. **tests/test_invariants.py test_normalize_collapses_and_lowers** — Add normalization idempotence property: Assert canonicalizing an already normalized synthetic string preserves identity.
   - Payoff: Detect drift in repeated normalization.
   - Check: Fixture whitespace, non-ASCII letters and punctuation..
8. **tests/test_resilience.py test_empty_vocabulary_uses_open_mode** — Pair fallback and restricted fixtures: Demonstrate identical text when vocabulary empty, absent and deliberately populated with one known name.
   - Payoff: Separates permissive open mode from restricted mode.
   - Check: Fictitious names and three vocabulary modes..
9. **tests/test_invariants.py test_extract_candidates_vocab_mode_only_returns_known** — Test overlapping canonical names: Add fixture whose shorter known name also forms prefix of longer known compound, assert documented matching order.
   - Payoff: Protects deterministic entity mention semantics.
   - Check: Toy known short and longer aliases..

Coverage note: 9 qualifying public proposals; bounded sample, no code changes or tests executed.
