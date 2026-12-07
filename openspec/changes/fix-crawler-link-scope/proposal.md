# Proposal

## Why

Data dumps of an LDS Dataset contain Omeka items that are not part of the dataset. `ItemSetCrawler::getRelatedUrisFromItem()` recursively follows every same-host `@id` in an item's JSON-LD, including structural links such as `o:site` → `o:page` → `o:block` attachments, so items featured on a site page (and their hundreds of media) leak into the dump. Example: the "roman-villas" dump should contain 2 books (items 101000, 101001) but also contains items 6343, 6342 and 18646, reached via `sites/27` → `site_pages/30,38,48` → block attachments.

## What Changes

- The crawler only follows links from an explicit, bounded set of sources:
  - **Metadata links**: values of vocabulary properties (e.g. `schema:license`, `dcterms:relation`) whose `type` is `resource*` (they carry a `value_resource_id`). These are followed transitively, so an item explicitly linked from a dataset item — and anything it explicitly links to — is included.
  - **Whitelisted Omeka structural keys**: `o:media`, `o:primary_media`, `o:item` (media → parent item), `o:item_set`, `o:resource_class`, `o:resource_template`, `o:property`, `o:vocabulary`.
- The crawler no longer follows any other `o:*` key, notably `o:site`, `o:page`, `o:homepage`, `o:block`, `o:owner`, `o:user`, `o:thumbnail`. Triples pointing to those resources remain in the dump, but the resources themselves are no longer fetched and dumped.
- The crawler no longer recurses blindly into nested JSON structures; it only inspects the values of allowed top-level keys.
- Values of `type` `uri` (or literals) are never fetched, even if they point to the same host.
- **BREAKING (output content)**: dumps become much smaller. Sites, site pages, users, assets and items only reachable via structural links no longer appear in dumps.

Out of scope:
- The blank-node label collision caused by per-resource N-Triples serialisation and raw concatenation in `DataDumpJob::mergeTriples()` (separate follow-up change).
- Making the whitelist configurable through module settings (deferred until a real need appears; a likely future form is a configurable deny-list of metadata properties).

## Capabilities

### New Capabilities
- `dataset-dump`: which Omeka resources are included when a data dump is generated for an LDS Dataset (crawl scope and link-following rules).

### Modified Capabilities
<!-- none: no existing specs -->

## Impact

- Code: `src/Application/Service/ItemSetCrawler.php` (`getRelatedUrisFromItem()` and its callers).
- Tests: new unit tests for the link-selection logic (pure, no database).
- Output: regenerated dumps for existing datasets will differ (fewer resources); consumers relying on site/user/site-page data in dumps would lose it.
- No changes to the API, database, module settings or `DataDumpJob` merge logic.
