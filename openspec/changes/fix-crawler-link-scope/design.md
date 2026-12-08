# Design

## Context

See proposal.md - Why. `ItemSetCrawler` pages through `/api/items?item_set_id=X`, then drains a queue (`resourcesToProcess`): each resource is fetched as JSON-LD, saved as `md5(uri).nt`, and `getRelatedUrisFromItem()` adds new URIs to the queue. That method recursively walks the entire decoded JSON (skipping only `@reverse`) and collects every `@id` starting with the Omeka base URL. The queue plus the "already processed" bookkeeping already gives transitive closure and cycle protection; only the link selection is wrong.

Shape of the Omeka JSON-LD that matters:

```
{
  "@id": ".../api/items/101000",
  "o:owner":    {"@id": ".../api/users/1", "o:id": 1},           structural, skip
  "o:site":     [{"@id": ".../api/sites/27", ...}],              structural, skip
  "o:media":    [{"@id": ".../api/media/123", ...}],             structural, follow
  "o:item_set": [{"@id": ".../api/item_sets/101353", ...}],      structural, follow
  "schema:license": [{"type": "resource:item",
                      "@id": ".../api/items/2214",
                      "value_resource_id": 2214, ...}],          metadata, follow
  "schema:url":     [{"type": "uri", "@id": "https://..."}],     metadata, skip (not a resource)
}
```

Must run on PHP 8.3.

## Goals / Non-Goals

**Goals:**
- Link selection is a pure function of one resource's decoded JSON, so it can be unit-tested without HTTP, Omeka services or a database.

**Non-Goals:**
- Blank-node collision in `DataDumpJob::mergeTriples()` (separate change).
- Configurable whitelist (deferred; see Decisions).
- Changing the dataset/item-set paging, file layout or merge steps.

## Decisions

### 1. Inspect top-level keys only; no recursive descent
For each top-level key, decide whether to follow it, then read `@id` from that key's value(s) (a single object or a list of objects). Nested structures are never walked.
- *Why*: the leak came from `@id`s nested deep inside `o:page`/`o:block` attachments. Top-level-only makes the followed set explicit and auditable.
- *Alternative*: keep recursion with a deny-list of keys. Rejected: any new nested structure in a future Omeka version or module could leak again.

### 2. Two rules: metadata values by type, structural keys by whitelist
- A key containing `:` whose prefix is not `o` (i.e. a vocabulary term such as `schema:license`, `dcterms:relation`) is metadata. Follow a value only if its `type` starts with `resource` (`resource`, `resource:item`, `resource:itemset`, `resource:media`, and module-provided variants) and it has an `@id`.
- `o:*` keys are followed only if listed in a class constant whitelist: `o:media`, `o:primary_media`, `o:item`, `o:item_set`, `o:resource_class`, `o:resource_template`, `o:property`, `o:vocabulary`.
- Keys starting with `@` (`@id`, `@type`, `@context`, `@reverse`) are never followed.
- The existing same-host check (`strpos($uri, $this->baseUrl) === 0`) is kept as a final guard.
- *Why type-based for metadata*: the set of vocabularies is open-ended (schema, dcterms, bibo, custom); the value `type` reliably distinguishes Omeka resource links from external URIs and literals.
- Exception to top-level-only: `o:resource_template_property` (on resource templates) is a list of entries whose property reference is nested (`entry['o:property']['@id']`); for this key only, that nested `@id` is followed. Without it, properties would silently disappear from dumps.
- *Why `o:property`/`o:vocabulary`*: resource templates and classes reference them; keeping them preserves the current, useful vocabulary context in dumps. `o:title_property`/`o:description_property` are not added; they point to properties already reachable via the template.

### 3. Transitive closure via the existing queue
The dataset's item set URI is queued explicitly after the item listing, so the item set itself is dumped even when it has no items (previously it was only reached through its members' `o:item_set`).
No depth limit. Newly discovered URIs go into the existing queue, and already-seen URIs are skipped, so cycles terminate.
- *Alternative*: one hop only. Rejected by decision: "explicitly linked" should mean the same at every level, and the dump should be self-contained.

### 4. Whitelist hard-coded, not a module setting
- *Why*: `o:*` keys are Omeka's API model, not installation data; making them configurable would let admins reintroduce the leak (`o:site`). The module also has no settings form yet.
- *Future*: if transitive closure pulls in too much, add a configurable **deny-list of metadata properties** (e.g. `dcterms:relation`) as a separate change.

### 5. Extract the selection logic into a testable unit
Move link selection into a small pure method/class (e.g. `LinkSelector::select(array $json, string $baseUrl): array`) used by `ItemSetCrawler`. Unit-test it with JSON fixtures modelled on the real roman-villas items (site/page/block nesting, owner, resource-typed metadata, uri-typed metadata, media).

## Risks / Trade-offs

- [Dense cross-linking pulls in large parts of a collection via transitivity] → Accepted; monitor dump sizes, add a property deny-list later if needed.
- [Consumers relied on sites/users/site pages being in dumps] → Unlikely for a dataset dump; mention in release notes.
- [Unknown `type` values from other modules (e.g. `resource:annotation`) are followed if they start with `resource`] → Desired: they are explicit resource links; still guarded by same-host check.
- [Dangling references: triples like `o:site <.../sites/27>` point to undumped resources] → Acceptable; they are valid IRIs resolvable via the API.

## Migration Plan

No data migration. After deploying, regenerate dumps by re-saving the affected LDS Dataset items (this dispatches `DataDumpJob`). Rollback: revert the module version and regenerate.
