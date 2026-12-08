# Proposal

## Why

Data dumps silently merge unrelated blank nodes. The crawler serialises every resource to its own N-Triples file, and each file numbers its blank nodes from `_:genid1`. `DataDumpJob::mergeTriples()` concatenates these files byte for byte and parses the result in a single parse call, so every file's `_:genid1` becomes the same node. In the `greek-villas` dev dump the whole file has only 6 distinct blank-node labels: `_:genid1` is at once the first property of 3 resource templates (3 alternate labels, `o:is_required true, false`, 2 `o:property` values) and the `o:thumbnail_urls` of 7 media. Anyone querying these structures gets wrong data.

## What Changes

- The data dump job builds the combined graph by parsing each resource's N-Triples file into the same graph with a separate parse call, instead of concatenating the files and parsing them once. The RDF library then gives the blank nodes of each file their own identifiers.
- The concatenated intermediate file (`merged_file.nt`) is no longer produced.
- Blank nodes remain blank nodes in the output (no skolemization). Their labels stay unique within one dump and may differ between dumps.

Out of scope:
- Turning blank nodes into stable IRIs (skolemization).
- Changes to which resources are crawled (see the `dataset-dump` requirements from `fix-crawler-link-scope`).
- The `extracted_text` parse failure (handled in `fix/DataDumpJob-easyrdf-parser-exception`).

## Capabilities

### New Capabilities
<!-- none -->

### Modified Capabilities
- `dataset-dump`: adds a requirement that blank nodes belonging to different resources stay distinct in the dump.

## Impact

- Code: `src/Application/Job/DataDumpJob.php` (`mergeTriples()` and the parse step after the crawl); the merge logic moves into a small service so it can be unit-tested.
- Tests: new unit test that needs EasyRdf, so it runs in the `omekas` container (EasyRdf ships with Omeka core).
- Output: dumps contain more blank nodes (one per actual structure instead of a few shared ones); triple counts change accordingly. Peak memory is unchanged, because the job already loads the complete dump into one graph.
- Independent of `fix/crawler-link-scope`, `fix/prevent-vocab-overwrite` and `fix/DataDumpJob-easyrdf-parser-exception` (none of them touch `DataDumpJob`); can be its own PR from `main`. Supersedes the earlier attempt on `fix/globally-unique-blank-node-ids`.
