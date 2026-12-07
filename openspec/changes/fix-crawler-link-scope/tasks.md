# Tasks

## 1. Baseline

- [ ] 1.1 Run `composer phpunit` on the host and record the current result (including any pre-existing failures in `test/Application/Service/ItemSetCrawlerTest.php`), so regressions can be distinguished; verify by noting pass/fail counts in the task notes

## 2. Link selection logic

- [ ] 2.1 Add JSON fixtures under `test/_files/` whose structure is modelled on the roman-villas data, but using only made-up URIs and IDs on the existing test host (e.g. `http://my-lando-app.lndo.site/api/items/97520`, as in the other `test/_files` fixtures) — never URIs of the real Omeka instance: an item with `o:owner`, `o:site`, `o:media`, `o:item_set`, `o:resource_class`, `o:resource_template`, a `resource:item` metadata value (`schema:license`), a `uri` metadata value on the same host, and a literal; a site page with an `o:block` attachment referencing another item; a media with `o:item`; verify the fixtures are valid JSON (`php -r 'json_decode(file_get_contents($argv[1]), flags: JSON_THROW_ON_ERROR);' <file>`)
- [ ] 2.2 Implement a pure link-selection unit (per design decision 5) that inspects only top-level keys, follows resource-typed metadata values and the whitelisted `o:*` keys, ignores `@*` keys and all other `o:*` keys, and applies the same-host guard; verify with new unit tests covering each spec scenario of "Explicit metadata links", "Supporting structural resources", "Site and user structures are not crawled" and "Non-resource values are not fetched"
- [ ] 2.3 Verify the new code passes `composer phpstan` (level 9), `composer phpcs` and is PHP 8.3-compatible (no 8.4+ syntax or functions)

## 3. Crawler integration

- [ ] 3.1 Replace the recursive `getRelatedUrisFromItem()` in `ItemSetCrawler` with the new link-selection unit, keeping the existing queue/processed bookkeeping for transitive closure and cycle protection; verify `composer phpunit` passes (including the existing `ItemSetCrawlerTest`) and add a test that a cyclic A → B → A link set terminates with each URI queued once
- [ ] 3.2 Document the crawl scope (what is and isn't included in a dump) in the module README; verify the README section matches the spec requirements

## 4. Integration check

- [ ] 4.1 Developer regenerates the roman-villas dump in the running stack (re-save the LDS Dataset item) and confirms: items 101000, 101001 and 2214 are present; items 6343, 6342, 18646, `sites/27`, `site_pages/*` and `users/*` are absent; verify with `grep -c` on the new dump compared to `temp/roman-villas.ttl`

## Workflow follow-up

- Follow-up change for the blank-node label collision in `DataDumpJob::mergeTriples()` (bug B).
- Archive the change after review.
