# Spec Delta

## ADDED Requirements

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
