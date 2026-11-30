---
title: Façade-X Overview
subtitle: A minimalist metamodel for representing heterogeneous data formats in a unified way.
order: 1
---

<section id="abstract">

This page provides an overview of the Façade-X specification documents.
Façade-X is the abstraction of all the basic data structures used to
represent source data formats, combined into a unified model. RDF languages can implement it to
provide users with direct access to external, heterogeneous data structures without requiring
format-specific transformations.

</section>

<section id="sotd">

This document is currently in active development.

</section>

<section class="informative">

## Overview

Modern data landscapes are inherently heterogeneous: CSV files, JSON documents, spreadsheets,
XML, and many other formats each impose their own structural conventions. Façade-X addresses this
fragmentation by identifying the minimal set of structural primitives —
*containers*, *slots*, and *values* — that are sufficient to faithfully
represent any of these formats within a single, coherent model.

The model is intentionally abstract. A container generalises both ordered lists and associative
maps; a slot is the allotted place for a value or a nested container, identified either by a
cardinal number (a *NumberSlot*) or by a string key (a *StringSlot*).
This small vocabulary, together with a precisely stated set of logical axioms, constitutes the
metamodel from which format-specific RDF mappings are derived.

This repository contains three normative specification documents — the formal metamodel; the RDF vocabulary that realises it under the namespace
`http://sparql.xyz/facade-x/ns/`; and the specification of how Façade-X data is accessed and queried
in SPARQL — together with a non-normative *Primer* that introduces the model informally through
worked examples. Readers new to Façade-X should start with the Primer.

</section>

<section>

## Specification Documents

<section>

### [Façade-X Primer](primer.html)

A non-normative, example-driven introduction to Façade-X, intended for developers, implementers,
and users. It motivates the model, walks through how common formats (JSON, CSV, and others) map
onto containers, slots, and values, explains why the model is shaped the way it is, and shows how
to query the resulting RDF with SPARQL. Start here, then move on to the normative documents below.

</section>

<section>

### [Façade-X Schema Vocabulary](schema.html)

This document specifies the RDF realisation of the Façade-X metamodel.
It defines the vocabulary terms under the `fx:` namespace
(`http://sparql.xyz/facade-x/ns/`), including:

- `fx:Container` — the class of containers.
- `fx:Slot`, `fx:SlotNumber`, `fx:SlotString` — the slot hierarchy.
- `fx:Value` — the class of primitive values.
- `fx:Type` — the class of types assignable to containers.
- `fx:Root` — the type of the unique top-level container of a data source.

</section>

<section>

### [Façade-X Engine Vocabulary](engine.html)

This document specifies the options used to configure an engine that builds a Façade-X
representation, under the `fxe:` namespace (`http://sparql.xyz/facade-x/engine/`). It is separate
from the Schema vocabulary so that it can be adopted independently and used outside SPARQL.
It covers source options (`fxe:location`, `fxe:content`, `fxe:media-type`, …) and mapping options
(`fxe:root`, `fxe:namespace`, `fxe:blank-nodes`, …).

</section>
<section>

### [Façade-X Data Access in SPARQL](sparql.html)

This document specifies how a Façade-X view of a resource is obtained and queried from within a
SPARQL query. It defines the `SERVICE` clause, how
[Engine vocabulary](engine.html) options are supplied in a query (in the service IRI or as triples
on `fx:properties`), and the use of `rdfs:member` for traversing container members. The `SERVICE`
IRI scheme, currently `x-sparql-anything:`, is provisional
([issue #52](https://github.com/w3c-facade-x/facade-x-specs/issues/52)).

</section>

<section>

### [Façade-X Concepts and Metamodel](metamodel.html)

This document provides the formal definition of the Façade-X metamodel. It introduces and specifies the following concepts:

- **Resources and Data Sources** — digital artifacts and the data collections they contain.
- **Containers, Slots, and Values** — the core structural primitives of the model, abstracting over lists and maps.
- **Types** — classifications that can be assigned to containers.
- **Root Container** — the unique top-level entry point for each data source.
- **Disjointness** — a complete set of axioms ensuring the concepts are pairwise disjoint.

</section>


<section>

### [Façade-X Format Mappings](mappings.html)

The list of format mappings, and the principles they share. Each mapping specifies how resources
in one source format (CSV, JSON, XML, …) are represented as Façade-X data sources.

</section>

</section>
