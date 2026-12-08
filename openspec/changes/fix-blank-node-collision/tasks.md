# Tasks

## 1. Baseline

- [ ] 1.1 Run `./vendor/bin/phpunit test/Unit` in the `omekas` container (module volume-bound, PHP 8.3) and record the result; verify by noting the pass count in the task notes

## 2. Merge service

- [ ] 2.1 Add N-Triples fixtures under `test/_files/merge/` with made-up URIs on `http://my-lando-app.lndo.site` only: two resource-template files that both use `_:genid1`/`_:genid2` for their template properties, and two media files that both use `_:genid1` for `o:thumbnail_urls`; include one literal containing the text `_:genid1` to prove literals are untouched; verify each file parses on its own with EasyRdf in the container
- [ ] 2.2 Implement `LinkedDataSets\Application\Service\TripleMerger::merge(string $folder): Graph` (design decisions 1–2: one `parse(..., 'ntriples', ...)` call per `*.nt` file into one graph); verify with a unit test covering each scenario of "Blank nodes of different resources stay distinct": distinct blank nodes per template and per media, no blank node with values from two files, blank nodes still blank nodes, the literal unchanged; the test skips when EasyRdf is unavailable (host) and passes in the container
- [ ] 2.3 Verify the new code and test pass the module's `composer phpstan` (level 9) and `phpcs` in the container, with no new errors

## 3. Job integration

- [ ] 3.1 Replace `mergeTriples()` and `parseFile($mergedFile)` in `DataDumpJob::perform()` with `TripleMerger::merge($folder)`, and remove `mergeTriples()`; verify `test/Unit` passes in the container and `merged_file.nt` is no longer referenced anywhere in `src/`

## 4. Integration check

- [ ] 4.1 Developer regenerates the `greek-villas` dump in the dev stack with this change (re-save the LDS Dataset item) and saves it as `temp/greek-villas_<version>.ttl`; verify against `temp/greek-villas_v0.2-pl3.ttl`: the same IRI subjects are described; each resource template's template properties and each media's `o:thumbnail_urls` point to their own blank nodes; no blank node carries `o:alternate_label`/`o:property` values from more than one template

## Workflow follow-up

- Archive the change after review.
