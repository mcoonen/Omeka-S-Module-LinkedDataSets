# Tasks

## 1. Baseline

- [x] 1.1 Run `composer phpunit` on the host and record the current result (including any pre-existing failures in `test/Application/Service/ItemSetCrawlerTest.php`), so regressions can be distinguished; verify by noting pass/fail counts in the task notes
  - Notes (baseline): deps installed with `composer install --ignore-platform-req=php` (lock pins Laminas to PHP <= 8.2, host is 8.5). `composer phpunit` aborts: `ItemSetCrawlerTest` fatals on missing `Omeka\Test\TestCase` (needs Omeka core; also calls `new ItemSetCrawler()` without the required container and crawls a live lando host) — pre-existing, not runnable on the host. `test/Unit`: 2 tests OK, `GeneralWorkingTest`: 1 test OK; both flagged "risky" only because PHPUnit 9 emits PHP 8.5 deprecation output.

## 2. Link selection logic

- [x] 2.1 Add JSON fixtures under `test/_files/` whose structure is modelled on the roman-villas data, but using only made-up URIs and IDs on the existing test host (e.g. `http://my-lando-app.lndo.site/api/items/97520`, as in the other `test/_files` fixtures) — never URIs of the real Omeka instance: an item with `o:owner`, `o:site`, `o:media`, `o:item_set`, `o:resource_class`, `o:resource_template`, a `resource:item` metadata value (`schema:license`), a `uri` metadata value on the same host, and a literal; a site page with an `o:block` attachment referencing another item; a media with `o:item`; verify the fixtures are valid JSON (`php -r 'json_decode(file_get_contents($argv[1]), flags: JSON_THROW_ON_ERROR);' <file>`)
- [x] 2.2 Implement a pure link-selection unit (per design decision 5) that inspects only top-level keys, follows resource-typed metadata values and the whitelisted `o:*` keys, ignores `@*` keys and all other `o:*` keys, and applies the same-host guard; verify with new unit tests covering each spec scenario of "Explicit metadata links", "Supporting structural resources", "Site and user structures are not crawled" and "Non-resource values are not fetched"
- [x] 2.3 Verify the new code passes `composer phpstan` (level 9), `composer phpcs` and is PHP 8.3-compatible (no 8.4+ syntax or functions)
  - Notes: the locked PHPStan 1.10.8 fatals on host PHP 8.5 (internal reflection type error) and `phpstan.neon` bootstraps Omeka core's autoloader (`../../vendor`), absent on the host. Verified instead with PHPStan 2.4 (installed outside the module) at level 9 with `phpVersion: 80300`: no errors. `phpcs` on the new files: clean.
  - Re-verified in the `omekas` container (PHP 8.3.37, module volume-bound, Omeka core autoloader present): `test/Unit` 20 tests OK without risky flags; module `composer phpstan` (level 9) reports 0 errors in `LinkSelector` and the new tests, and no new errors in `ItemSetCrawler` (404 pre-existing errors elsewhere in the module).

## 3. Crawler integration

- [x] 3.1 Replace the recursive `getRelatedUrisFromItem()` in `ItemSetCrawler` with the new link-selection unit, keeping the existing queue/processed bookkeeping for transitive closure and cycle protection; verify `composer phpunit` passes (including the existing `ItemSetCrawlerTest`) and add a test that a cyclic A → B → A link set terminates with each URI queued once
  - Notes: queue bookkeeping extracted into `registerResource()` so it is testable without EasyRdf (ships with Omeka core, absent on the host); covered by `test/Unit/ItemSetCrawlerLinkTest.php`. The dataset's item set is now queued explicitly after paging (spec: the item sets themselves are dumped, also when empty). `test/Unit`: 20 tests OK. The pre-existing `ItemSetCrawlerTest` still cannot run on the host (see 1.1).
- [x] 3.2 Document the crawl scope (what is and isn't included in a dump) in the module documentation (`doc/Usage.md` §2.1, linked from the README index); verify the section matches the spec requirements

## 4. Integration check

- [ ] 4.1 Developer regenerates the roman-villas dump in the running stack (re-save the LDS Dataset item) and confirms: items 101000, 101001 and 2214 are present; items 6343, 6342, 18646, `sites/27`, `site_pages/*` and `users/*` are absent; verify with `grep -c` on the new dump compared to `temp/roman-villas.ttl`

## Workflow follow-up

- Follow-up change for the blank-node label collision in `DataDumpJob::mergeTriples()` (bug B).
- Archive the change after review.
