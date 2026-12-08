# dataset-dump Specification

## Purpose

Defines which Omeka resources are included in the RDF data dump generated for an LDS Dataset, so that a dump contains exactly the dataset's items and the resources they explicitly or structurally depend on.

## Requirements

### Requirement: Dump includes the dataset's item set members
The data dump of an LDS Dataset SHALL include every item that is a member of an item set the dataset is based on (`schema:isBasedOn`), and the item sets themselves.

#### Scenario: Items of the based-on item set are dumped
- **GIVEN** an LDS Dataset based on item set S containing items A and B
- **WHEN** the data dump is generated
- **THEN** the dump contains the descriptions of S, A and B

### Requirement: Explicit metadata links are followed transitively
The dump SHALL include every Omeka resource that is the target of a resource-type metadata property value (a value linking to another Omeka item, item set or media) of an included resource, applied transitively until no new resources are found.

#### Scenario: Directly linked item is included
- **GIVEN** dataset item A has metadata value `schema:license` linking to item L, and L is not in the dataset's item set
- **WHEN** the data dump is generated
- **THEN** the dump contains the description of item L

#### Scenario: Indirectly linked item is included
- **GIVEN** dataset item A links to item B via a metadata property, and B links to item C via a metadata property
- **WHEN** the data dump is generated
- **THEN** the dump contains the descriptions of B and C

#### Scenario: Link cycles terminate
- **GIVEN** item A links to item B and item B links back to item A via metadata properties
- **WHEN** the data dump is generated
- **THEN** generation completes and each item is described once

### Requirement: Supporting structural resources are included
For every included resource, the dump SHALL include the resources it references through these Omeka structural links: its media, primary media, parent item (for media), item sets it belongs to, resource class, resource template, and the properties and vocabularies these reference.

#### Scenario: Media of an included item are dumped
- **GIVEN** an included item with two media
- **WHEN** the data dump is generated
- **THEN** the dump contains the descriptions of both media

#### Scenario: Item set membership adds description, not members
- **GIVEN** an included item that also belongs to item set T, which is not a dataset item set
- **WHEN** the data dump is generated
- **THEN** the dump contains the description of T
- **AND** the dump does not contain other members of T unless they are included by another rule

### Requirement: Site and user structures are not crawled
The dump SHALL NOT include sites, site pages, page blocks, users or assets reached through an included resource, nor any resource reachable only through them. Triples on included resources that refer to such resources MAY remain.

#### Scenario: Items featured on a site page are excluded
- **GIVEN** dataset item A belongs to site X, whose page P has a block with an attachment referencing item Z, and Z is not otherwise included
- **WHEN** the data dump is generated
- **THEN** the dump does not contain descriptions of X, P or Z

#### Scenario: Owners are not dumped
- **GIVEN** an included item owned by user U
- **WHEN** the data dump is generated
- **THEN** the dump does not contain a description of U

### Requirement: Non-resource values are not fetched
Metadata values that are not Omeka resource links (literals and URI values) SHALL NOT cause any resource to be fetched or included, even when the URI points to the Omeka host.

#### Scenario: Same-host URI value is not crawled
- **GIVEN** an included item has a URI-type metadata value pointing to a page on the Omeka host
- **WHEN** the data dump is generated
- **THEN** that URI is not fetched and nothing is added to the dump for it

### Requirement: Blank nodes of different resources stay distinct
The dump SHALL keep the blank nodes that describe different resources (for example the template properties of two resource templates, or the thumbnail structures of two media) as separate nodes. Blank nodes SHALL remain blank nodes in the output; their labels MUST be unique within one dump and MAY differ between dumps.

#### Scenario: Same blank-node label in two resources
- **GIVEN** resource template A and resource template B each describe their first template property as a blank node
- **WHEN** the data dump is generated
- **THEN** the dump contains two distinct blank nodes, one per template, each with only its own template's values

#### Scenario: Structures of different media are not merged
- **GIVEN** two media in the dump that each have a thumbnail structure expressed as a blank node
- **WHEN** the data dump is generated
- **THEN** each media refers to its own blank node, and no blank node carries values from both media

#### Scenario: Blank nodes are not turned into IRIs
- **WHEN** the data dump is generated
- **THEN** structures that are blank nodes in a resource's own description are still blank nodes in the dump
