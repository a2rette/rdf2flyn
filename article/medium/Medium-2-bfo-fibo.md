# Converting BFO and FIBO ontologies to flyn

*Part 2 of 3 — forty classes that fight back, 2 474 that don't, and five errors in the published sources.*

> **The series.** [Part 1](#) covered the RDF layer, the flyn target format, and the converter itself. This part is the two ontologies that went through it. Part 3 is creating, loading and querying the ontology.
> The whole thing as one document is in the [repository](https://github.com/a2rette/rdf2flyn/blob/main/article/From-rdf-owl-to-flyn.md).

**What you need from part 1.** A converter reads RDF/XML and writes `.flyn`, a declaration language whose scripts are replayed into a GenAItrix ontology — a store where every link is a row `(node, relation, target, state)`, and where a link can itself be the node or the relation of another link. Two properties of that conversion matter below. First, it resolves nothing across files: a reference to a foreign namespace is transliterated blindly into `€prefix[Name]`, and turned into a real Id only at load time, by an inference block in the generated file's header that reads back what that namespace actually declared. Second, the store refuses a link whose names do not resolve. Together those two make the *load*, not the conversion, the thing that finds mistakes.

This article is 80% LLM-generated. The work it presents is 100% human-designed and 90% human-implemented (pre-LLM era).

---

## 1. BFO — The Basic Formal Ontology

The Basic Formal Ontology is an upper ontology: about forty classes, no domain content at all, standardised as ISO/IEC 21838-2 (2020 edition) and used as the top layer of a large part of the biomedical ontology world. Its central move is the split between **continuants** (things that exist in full at any moment they exist — a heart, a person, the colour of a tomato) and **occurrents** (things that happen over time — a process, an interval). The two live in namespaces named `snap` and `span`; version 1.1 is used here.

It is the right first target precisely because it has no data. Forty classes made almost entirely of `owl:unionOf`, `owl:equivalentClass` over anonymous classes, and `owl:disjointWith` matrices — the exact constructs that break naive converters. If BFO round-trips, the hard cases work.

**Three namespaces in one file.** `bfo.owl` defines `bfo`, `snap` and `span` together, so the prefix parameter takes a comma list — `$Prefixe~P='bfo, span, snap'` — with the first prefix being the file's own.

Here is `Continuant` in the source:
```xml
<owl:Class rdf:about="&snap;Continuant">
    <rdfs:subClassOf rdf:resource="&bfo;Entity"/>
    <owl:equivalentClass>
        <owl:Class>
            <owl:unionOf rdf:parseType="Collection">
                <owl:Class rdf:about="&snap;DependentContinuant"/>
                <owl:Class rdf:about="&snap;IndependentContinuant"/>
                <owl:Class rdf:about="&snap;SpatialRegion"/>
            </owl:unionOf>
        </owl:Class>
    </owl:equivalentClass>
    <owl:disjointWith rdf:resource="&span;Occurrent"/>
    <rdfs:label>continuant</rdfs:label>
    …
```

and the same thing after conversion:
```flyn
€snap[Continuant].€rdf[type].€owl[Class]
-[-].€rdfs[subClassOf].€bfo[Entity]
-[-].€owl[equivalentClass].(^;{
	€rdf[type].€owl[Class],
	€owl[unionOf].{€snap[DependentContinuant], €snap[IndependentContinuant], €snap[SpatialRegion]}
	})
€snap[Continuant].€owl[disjointWith].€span[Occurrent]
-[-].€rdfs[label].'continuant'
-[-].€skos[prefLabel].'continuant'
-[-].€skos[definition].'An entity [bfo:Entity] that exists in full at any time in which it exists at all, persists through time while maintaining its identity and has no temporal parts.'
```

Three things are worth pointing at in those nine lines. The **repeater** `-[-]` carries the subject down the block, so the node is written once. The **blank node** — the anonymous `owl:Class` wrapping the union, which has no IRI of its own — becomes `(^;{ … })`, an abstract Id with its own links nested inline; it stays a real node in the store and can be queried like any other. And the `parseType="Collection"` list becomes a plain flyn **set**, `{a, b, c}`, which is both shorter than the source and closer to what it means.

BFO sits at level 7 of the RDF layer, depending on `rdf`, `rdfs`, `dc`, `owl` and `skos` — and almost every one of those seven levels needed a manual header addition before it would load. Forty classes, seven levels of prerequisites, patching nearly everywhere. Hold that against what follows.

![IMAGE: the BFO ontology in the explorer, expanded on bfo:Entity](../Explorer-BFO-Ontology.png)

*the BFO ontology in the explorer, expanded on bfo:Entity*

## 2. FIBO — The Financial Industry Business Ontology

### 2.1 What it is

The Financial Industry Business Ontology, published by the EDM Council and standardised through the OMG, is a layered set of modular OWL ontologies split along two axes at once. **Domain**: Foundations (FND), Business Entities (BE), Financial Business & Commerce (FBC), Securities (SEC), Derivatives (DER), Loans (LOAN), Business Process (BP), Indices (IND), Corporate Actions (CAE). And **abstraction level**, cutting across all of them: a concrete class like *CommonShare* chains upward through *Security → FinancialInstrument → Contract → Arrangement* into FND.

The IRI structure mirrors the file structure exactly:
```
https://spec.edmcouncil.org/fibo/ontology/FND/Agreements/Contracts/
                                          └┬┘ └────┬───┘ └───┬───┘
                                        Domain   Module   Ontology
```

Content is also tagged by **maturity** — provisional, informative, release — through a FIBO-specific metadata vocabulary. Worth filtering on if you want stability.

### 2.2 What has to be loaded first

FIBO does not stand alone. In order: 9 RDF-layer files; then **OMG Commons** (`cmns-*`, 10 levels, the generic upper concepts FND now imports) and **LCC**, the language and country code ontologies; then a hand-written declaration file for `gleif-L1-data`.

That last one is a gap in the distribution rather than a choice: the GLEIF L1 namespace is *used* by eight FIBO files, but its declaration file is not part of what ships. It had to be written by hand before anything referencing it would load.

### 2.3 Scale

Every number below came from a flyn query against the loaded graph — the queries themselves are in part 3.

- **220 FIBO files, 32 OMG, 9 RDF**, plus the GLEIF file: 262 load statements, 26 dependency levels — and, unlike BFO's seven, not one of those 26 levels needed a manual header addition. FIBO and Commons are fully acyclic. All the patching is in the small foundational layer, written incrementally by different bodies over twenty-five years; the enormous, formally-governed domain ontologies import cleanly.
- **2 474 classes** and **1 170 properties** across FIBO and Commons.
- **6 607** `subClassOf` links — against 2 474 classes. Multiple inheritance is not an edge case here.
- Of those, **3 727** point at a *named* parent class. The remaining ~2 800 point at blank nodes.
- **2 576** of those blank nodes are restrictions carrying an `owl:onProperty`.
- **548** properties out of 1 170 have an `rdfs:domain`. More than half have none at all.

Those last two lines are the whole story of FIBO's modelling style: the structure is not in `domain` and `range`, it is in anonymous restriction classes.

### 2.4 Errors in the published sources

This belongs in the FIBO section because every one of them is a FIBO or OMG file. It is a finding about large published ontologies, not a complaint.

- **`skos:isNarrowerThan`** in `ACTUSTaxonomy.rdf` — the property does not exist in SKOS. Replaced with `skos:broader` in the generated `fibo-actus-acv.flyn`.
- **`cmns-dt:hasWndDate`** in the Dow Jones executives example — a straightforward typo for `hasEndDate`:
```xml
<cmns-dt:hasWndDate rdf:resource="&fibo-exmp-le-djiaex;TimCookRetirementDate"/>
```
- **`cmns-rlcmp:isRegulatedBy`** in `FinancialInstitutionExamples` — 38 uses of the `isRegulatedBy` property in one file: 37 written with the `cmns-rlcmp:` prefix, where the property does not exist, and one written correctly as `cmns-rga:`. The correct one is in the same file as the thirty-seven wrong ones.
- **`ACTUSContractTerm-CNTRL`** in `ACTUSContractTermMapping.rdf` — referenced as an individual but never declared. A comment in the file itself admits the gap: *"Note that liability is not defined in FIBO which is a gap and should be added in parallel with asset."* Declaration added by hand in `fibo-actus-actm.flyn`.
- **`rdf:datatype="&xsd;anyURI"`** on a copyright *sentence* in `QuantitiesAndUnits.rdf` — a licence paragraph beginning "Copyright (c) 2011-2024 Thematix Partners LLC…" typed as a URI.

Two things to draw out of that list.

First: **the load is the validator, not the conversion.** All five were found when the generated flyn was replayed into an ontology — none of them at conversion time.

That is not an accident. It follows directly from the deferred resolution described in part 1: the conversion is deliberately blind, and it transliterates `cmns-rlcmp:isRegulatedBy` into `€cmns_rlcmp[isRegulatedBy]` with no idea whether that property exists, because resolving names across files is precisely the job it defers to load time. Nothing can fail yet. It fails later, when the header inference has filled `$cmns_rlcmp[]` with the names that namespace actually declares, `isRegulatedBy` is not among them, and the load stops on an undefined entry.

None of this breaks a triplestore. An unresolved IRI is just an IRI; a mistyped datatype is a datatype nobody checks. A store that insists every name resolve to a real Id before it will accept the link cannot be that tolerant, and so it finds the five errors for free — as a side effect of refusing to guess. If you want to know whether an ontology is internally consistent, load it into something intolerant.

Second: four of the five were corrected in the **source RDF** and one — the SKOS property — in the **generated flyn**. The distinction matters operationally. A source fix survives regeneration; a fix applied to generated output has to be reapplied every time the file is regenerated. Patch the source whenever the file is yours to patch.

### 2.5 What makes FIBO interesting to convert

Three patterns, all of which convert cleanly and none of which are trivial to *use*.

**Restrictions as anonymous superclasses.** `CreditDefaultSwap` is declared `subClassOf` two named classes and four blank nodes. The named parents place it in the taxonomy. The blank nodes are `owl:Restriction`s, each stating a necessary condition:
```flyn
€fibo_der_cr_cds[CreditDefaultSwap].€rdf[type].€owl[Class]
-[-].€rdfs[subClassOf].{€fibo_der_drc_bsc[CreditDerivative], €fibo_der_drc_swp[Swap]}
-[-].€rdfs[subClassOf].(^;{
	€rdf[type].€owl[Restriction],
	€owl[onProperty].€fibo_fnd_dt_oc[hasOccurrence],
	€owl[onClass].€fibo_der_cr_cds[SettlementAuction],
	€owl[minQualifiedCardinality].'0'~E
	})
€fibo_der_cr_cds[CreditDefaultSwap].€rdfs[subClassOf].(^;{
	€rdf[type].€owl[Restriction],
	€owl[onProperty].€fibo_der_cr_cds[hasContractPrice],
	€owl[someValuesFrom].€fibo_fnd_acc_cur[MonetaryPrice]
	})
```

Decoded, the four restrictions read:

| onProperty | from module | constraint | filler | multiplicity |
|---|---|---|---|---|
| `hasOccurrence` | `fnd-dt-oc` | `minQualifiedCardinality 0` | `SettlementAuction` | `[0..*]` |
| `hasContractPrice` | `der-cr-cds` | `someValuesFrom` | `MonetaryPrice` | `[1..*]` |
| `hasContractualElement` | `fnd-agr-ctr` | `someValuesFrom` | `CreditProtectionTerms` | `[1..*]` |
| `specifies` | `cmns-doc` | `someValuesFrom` | `TriggeringEvent` | `[1..*]` |

Note the source modules: four properties from four different ontologies. FIBO reuses generic FND and Commons properties and re-scopes them onto a specific class through a restriction, rather than defining a local property with a `domain`. That is exactly why 548-out-of-1170 domains is not a defect — and why anything that reattaches properties by `domain` alone will miss most of the model.

**`subClassOf` pointing at a `unionOf`.** 325 cases. Several plain `subClassOf` edges combine with AND — the class is all of them at once. One `subClassOf` edge whose target is a `unionOf` combines with OR — the class is at least one of them, and the axiom does not say which. It is the same syntax with the opposite combinator, and it is easy to read wrong.

**Faceted class explosion.** `fibo-sec-eq-10962` encodes ISO 10962 — the CFI classification code, where each character position is an independent attribute. FIBO enumerates the valid combinations as classes, expressing the cross-product through multiple inheritance: around 220 share classes with names like `PreferredNonVotingRedeemableExchangeableExtendableFixedIncomeRegisteredShare`, each inheriting one small class per facet. These are *primitive* classes — necessary conditions only, no `equivalentClass` — so no reasoner will ever classify an individual into one. It is a pre-enumerated code list wearing a class hierarchy's clothes.

### 2.6 The easy half

Converting FIBO to flyn is the easy half. The hard half is turning it into a usable object model, and that is a different problem: open world versus closed world, properties that belong to no class, multiple inheritance everywhere, restrictions that carry the constraints that `domain`/`range` cannot express, and a 220-class facet lattice that wants to be one class and five enums. That ongoing work is written up separately in [`fibo.md`](https://github.com/a2rette/rdf2flyn/blob/main/fibo.md).

![IMAGE: the FIBO ontology detail page](../Explorer-FIBO-Ontology.png)

*the FIBO ontology detail page*

## 3. Points of attention

Everything converts in the end. Not everything converts *unattended*.

**1. The published sources may contain errors.** Real ontologies ship with broken references, and the converter does not validate inputs. All the concrete cases here are in FIBO and OMG; they are in §2.4.

**2. Declare before use.** flyn resolves names as it reads; RDF cycles happily. `rdf` and `rdfs` reference each other so heavily that they are converted and loaded as a single merged file, `rdf-rdfs.flyn`. Every other cycle is broken by adding a small manual header block at the top of the generated file, declaring the handful of foreign resources that would otherwise be used before they exist:
```flyn
$vs[€_Lie]=vs.Property.term_status                          // added by hand
$schema[€_Lie]=schema.Class.{Person, CreativeWork, ImageObject}
$pim[€_Lie]=pim.Property.contact
```

The full per-file list of what each file needs, for RDF, BFO and FIBO, is in [`README.en.md`](https://github.com/a2rette/rdf2flyn/blob/main/README.en.md).

**3. Undeclared reserved terms.** `owl:real` and `owl:rational` are OWL 2 datatypes that do not appear anywhere in `owl.rdf` itself. Added by hand at the end of `owl.flyn`.

**4. Blank nodes stay anonymous.** They convert faithfully and they are fully queryable, but you always reach one through the link that carries it, never by name.

**5. Not idempotent on blank nodes.** Replaying a file containing `(^;{ … })` re-creates those anonymous nodes. An anonymous node has no identity to deduplicate against — that is what anonymous means. Load once, or reset the ontology and reload it.

## 4. Licence

The generated `.flyn` files are conversions of publicly published metadata into a different format. The source licences govern the content:

- **BFO** — [Creative Commons Attribution 4.0 International](https://github.com/BFO-ontology/BFO/blob/master/LICENSE). Attribution is required, which is why the credit and provenance lines are preserved in every generated file.
- **FIBO** — [MIT License](https://github.com/edmcouncil/fibo/blob/master/LICENSE).

The RDF, RDFS, OWL, SKOS and Dublin Core vocabularies carry their own W3C and DCMI terms. The converter itself is part of GenAItrix, © Arnaud De Rette.

---

Part 3 is the other end: creating an ontology in GenAItrix, loading 262 files into it in level order, and the three ways of reading what landed — the link filter, the explorer, and flyn queries. Every count in this article came out of the third one.
