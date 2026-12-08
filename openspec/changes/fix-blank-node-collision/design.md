# Design

## Context

See proposal.md - Why. The pipeline after the crawl:

```
ItemSetCrawler                         DataDumpJob::perform()
  one EasyRdf Graph per resource         mergeTriples($folder)   -> merged_file.nt (byte concat)
  -> <md5(uri)>.nt  (labels _:genid1..)  new Graph(); parseFile(merged_file.nt)   <- ONE parse call
                                         serialise per distribution format
```

EasyRdf (`sweetrdf/easyrdf`, shipped with Omeka core) maps every blank-node label it reads to a fresh graph-level id via `Parser::remapBnode()` → `Graph::newBNodeId()` (`_:genid<counter>`). The label map is reset at the start of each parse call (`resetBnodeMap()` in `checkParseParams()`), while the graph's counter keeps running. A single parse over the concatenated file therefore merges equal labels from different files; separate parse calls into one graph keep them apart.

The job already holds the complete dump in one graph before serialising, so building that graph file by file does not raise peak memory.

## Goals / Non-Goals

**Goals:**
- One parse call per resource file, into one shared graph.
- The merge step is testable without the Omeka job/service container.

**Non-Goals:**
- Skolemization or stable blank-node identifiers across dumps.
- Changing the crawler's per-resource N-Triples files or the crawl scope.
- Streaming / lower-memory dump generation.

## Decisions

### 1. Parse each `.nt` file into the same graph (option A)
Replace `mergeTriples()` + `parseFile($mergedFile)` with a loop: for each `*.nt` file in the crawl folder, `$graph->parse(file_get_contents($file), 'ntriples', <base>)`. The format is passed explicitly instead of relying on file-extension guessing.
- *Why*: uses the library's own per-parse bnode scoping; no text manipulation; smallest change, confined to the job.
- *Alternatives rejected*:
  - **Relabel before concatenating** (the earlier attempt on `fix/globally-unique-blank-node-ids`, `c417421`): `preg_replace('/_:(\w+)/', …)` over the serialised N-Triples also rewrites `_:` sequences inside string literals, and gives no memory benefit because the merged file is loaded into one graph anyway.
  - **Skolemization**: changes the output model (blank nodes become IRIs); not wanted.
  - **Crawler parses JSON-LD straight into one shared graph**: larger refactor across crawler and job for the same result.

### 2. Extract the merge into a small service
Add `LinkedDataSets\Application\Service\TripleMerger` with `merge(string $folder): \EasyRdf\Graph`. It has no dependencies, so the job instantiates it directly (as `ItemSetCrawler` does with `LinkSelector`); no factory or service registration needed. Files are processed in `glob()` order; the order does not affect the resulting graph.
- *Why*: `DataDumpJob` needs the Omeka job infrastructure; the service can be unit-tested on its own with fixture `.nt` files.

### 3. Tests run in the container
EasyRdf is part of Omeka core, not of the module's `vendor/`. The unit test for `TripleMerger` loads Omeka's autoloader when present (`/var/www/html/vendor/autoload.php` relative to the module at `modules/LinkedDataSets`) and is skipped when EasyRdf is unavailable, so the host suite stays green. It is run in the `omekas` container with the module volume-bound.

## Risks / Trade-offs

- [Dumps get more blank nodes and more triples than before] → Intended: the old counts were wrong. Mention in release notes; consumers that (wrongly) relied on the merged nodes see corrected data.
- [Many parse calls are slower than one] → Parse work is the same amount of data; per-call overhead is small compared to the HTTP crawl.
- [Duplicate IRI triples across files] → Unchanged behaviour: the graph deduplicates IRI-based triples as before.

## Migration Plan

No data migration. Regenerate dumps by re-saving the LDS Dataset items. Rollback: revert the module version and regenerate.
