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

The production `roman-villas` dump only motivated the change; integration is checked on the representative `greek-villas` dataset in the dev stack (item set 22 with items 20, 21). Dumps are kept in this module's `temp/` folder: `greek-villas_v0.2-pl2.ttl` (production code, v0.2-pl2) and `greek-villas_v0.2-pl3.ttl` (this change).

- [x] 4.1 Developer regenerates the `greek-villas` dump in the running stack with v0.2-pl2 and with this change (re-save the LDS Dataset item), and the two are compared; verify: items 20, 21, item set 22 and media 24–33 (plus templates, classes, properties, vocabularies) are identical in both; `sites/1` and `site_pages/1` are described in the v0.2-pl2 dump but not in the v0.2-pl3 dump (only the `<sites/1> o:id 1` reference stub remains); no `users/*` descriptions in either
  - Notes: confirmed — the only differences are the removed site and site page descriptions (868 → 836 lines). The dev data does not yet exercise the two motivating rules (the Welcome page only has an `html` block; items 20, 21 have no resource-type metadata values), hence 4.2.
- [x] 4.2 Developer extends the `greek-villas` dev data with (a) an Item showcase block on a page of site 1 featuring an item that is not in item set 22, and (b) a resource-type metadata value (e.g. `schema:license` or `dcterms:relation`) from item 20 to an item outside item set 22 that has media, then regenerates the dump with this change; verify: the showcased item is absent, the linked item and its media are present
  - Notes: data added — `site_pages/1` got a `media` block attaching item 34 (item set 36, media 35); item 20 got `schema:license` → `items/4` (type `resource:item`; item 4 is in item set 2, has no media, so the "its media" part is covered by the unit tests only). Dumps regenerated with v0.2-pl2 and this change (`temp/greek-villas_v0.2-pl2.ttl`, 1069 lines; `temp/greek-villas_v0.2-pl3.ttl`, 968 lines). pl3 has item 4 and item set 2, and no item 34, media 35, item set 36 or `site_pages/1` (`sites/1` only as `o:id` stub); pl2 has all of them. All other described resources identical. `resources/20` in both is the `@reverse` reference from item 4, not a crawled resource.

## Workflow follow-up

- Follow-up change for the blank-node label collision in `DataDumpJob::mergeTriples()` (bug B).
- Archive the change after review.
