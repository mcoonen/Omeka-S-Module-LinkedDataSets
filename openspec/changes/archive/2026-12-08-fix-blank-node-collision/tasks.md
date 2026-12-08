# Tasks

## 1. Baseline

- [x] 1.1 Run `./vendor/bin/phpunit test/Unit` in the `omekas` container (module volume-bound, PHP 8.3) and record the result; verify by noting the pass count in the task notes
  - Notes (baseline): PHP 8.3.37, branch `dev/openspec` volume-bound; `test/Unit`: OK (20 tests, 67 assertions). Omeka core ships `sweetrdf/easyrdf` 1.7.1, whose `Parser` resets its blank-node map per parse call (as assumed in design.md).

## 2. Merge service

- [x] 2.1 Add N-Triples fixtures under `test/_files/merge/` with made-up URIs on `http://my-lando-app.lndo.site` only: two resource-template files that both use `_:genid1`/`_:genid2` for their template properties, and two media files that both use `_:genid1` for `o:thumbnail_urls`; include one literal containing the text `_:genid1` to prove literals are untouched; verify each file parses on its own with EasyRdf in the container
- [x] 2.2 Implement `LinkedDataSets\Application\Service\TripleMerger::merge(string $folder): Graph` (design decisions 1–2: one `parse(..., 'ntriples', ...)` call per `*.nt` file into one graph); verify with a unit test covering each scenario of "Blank nodes of different resources stay distinct": distinct blank nodes per template and per media, no blank node with values from two files, blank nodes still blank nodes, the literal unchanged; the test skips when EasyRdf is unavailable (host) and passes in the container
- [x] 2.3 Verify the new code and test pass the module's `composer phpstan` (level 9) and `phpcs` in the container, with no new errors

## 3. Job integration

- [x] 3.1 Replace `mergeTriples()` and `parseFile($mergedFile)` in `DataDumpJob::perform()` with `TripleMerger::merge($folder)`, and remove `mergeTriples()`; verify `test/Unit` passes in the container and `merged_file.nt` is no longer referenced anywhere in `src/`
  - Notes: `test/Unit` in the container: OK (27 tests, 104 assertions). Counter-check: on the same fixtures the old concatenate-then-parse approach merges the template properties (2 labels on one node) and gives media 30 and 31 one shared thumbnail node. phpstan level 9 on `DataDumpJob`: 30 → 23 errors (the removed `fopen`/`fread` code), none on changed lines; `TripleMerger` and its test: 0 errors, phpcs clean.

## 4. Integration check

- [x] 4.1 Developer regenerates the `greek-villas` dump in the dev stack with this change (re-save the LDS Dataset item) and saves it as `temp/greek-villas_<version>.ttl`; verify against `temp/greek-villas_v0.2-pl3.ttl`: the same IRI subjects are described; each resource template's template properties and each media's `o:thumbnail_urls` point to their own blank nodes; no blank node carries `o:alternate_label`/`o:property` values from more than one template
  - Notes: `temp/greek-villas_v0.2-pl4.ttl` (1026 lines) vs `temp/greek-villas_v0.2-pl3.ttl` (968): identical described IRI subjects; 0 labelled blank nodes (pl3: 6 shared labels), every blank node referenced once and serialised inline; 0 nodes with several `o:property`/`o:alternate_label` values or `o:is_required true, false` (pl3: 6/6/2); 10 media have 10 own `o:thumbnail_urls` nodes (pl3: shared); template properties per template match the API (2: 6, 5: 30, 6: 6). The thumbnail nodes are empty because Omeka's JSON-LD context does not map their keys (pre-existing). Separate observation: EasyRdf's Turtle parser rejects pl2, pl3 and pl4 alike (pre-existing; for pl4 first on `[ ]`, which is valid Turtle).

## Workflow follow-up

- Archive the change after review.
