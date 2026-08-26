# Converting RDF/OWL to flyn — loading BFO and FIBO into a metagraph

*220 FIBO files, 32 OMG, 9 RDF vocabularies — and what a converter actually has to handle.*

The converter turns RDF/XML documents into `.flyn` scripts. Those scripts are replayed into a GenAItrix ontology stored as Terminal / Link / Sequence tables. Two complete ontologies have gone through it end to end: BFO 1.1, and the whole of FIBO with its OMG Commons prerequisites. The result is queryable with the same language that declared it. No reasoner. Asserted triples only.

This is a report on what that took — including the parts that do not automate.
This article is 80% LLM-generated. The work it presents is 100% human-designed and 90% human-implemented (pre-LLM era).

![IMAGE: The water metagraph](the-water-metagraph.png)

*The water metagraph*

---

## 1. The semantic web layer you actually have to load

The semantic web has exactly one data structure: the triple. `subject predicate object`. There is nothing else — no records, no tables, no nesting. A graph is a bag of triples, and every interesting structure is a pattern of them.

Each of the three positions holds an **IRI**: an Internationalized Resource Identifier, the URL-shaped globally unique name that every RDF resource carries — `http://xmlns.com/foaf/0.1/Person`. The URL shape is misleading. An IRI is a *name*, not an address; nothing is fetched when you use one. Two graphs written a decade apart on different continents agree about people because they both spell `foaf:Person` the same way. That is the entire interoperability mechanism.

Because IRIs are long, nobody writes them out. Every file declares a set of prefixes — `foaf:` for `http://xmlns.com/foaf/0.1/`, `owl:` for `http://www.w3.org/2002/07/owl#` — and then uses the short form throughout. The mapping is per-file and entirely arbitrary: the same vocabulary is `dct:` in one file and `dcterms:` in the next. A converter therefore needs a prefix table of its own, and has to normalise whatever the source file happened to choose onto it.

RDF has several serialisations. Turtle is far nicer to read. RDF/XML is what is on the download page — W3C, the Dublin Core Metadata Initiative, the OMG and the EDM Council all still publish it, so RDF/XML is what a converter has to parse.

The vocabularies stack up in a fixed order, and you cannot skip a layer:

- **`rdf` / `rdfs`** — the meta-vocabulary. `type`, `Class`, `Property`, `subClassOf`, `domain`, `range`, `label`. Everything else is written in terms of these.
- **`xsd`** — the datatypes. `string`, `integer`, `date`, `anyURI`.
- **`owl`** — the expressive layer: `Restriction`, `unionOf`, `equivalentClass`, `disjointWith`, cardinalities. This is where the real modelling lives.
- **`skos`** — the thesaurus layer: `prefLabel`, `definition`, `broader`. FIBO puts all its human-readable definitions here, which makes it the most valuable vocabulary in the stack for anyone reading the graph.
- **`dc` / `dcterms` / `dcam`** — metadata: title, creator, licence, modification date.
- **`foaf`, `geo`, `schema.org`, `geonames`** — the classic domain vocabularies.

And here is the fact that shapes everything downstream: **these files cross-reference each other, including cyclically.** `rdf` refers to `rdfs`, `rdfs` refers back to `rdf`. `dc` and `dcterms` do the same. In RDF this is a non-issue — a graph is unordered, an unresolved IRI is just an IRI, and nothing needs to be defined before it is used.

Any importer that resolves names as it reads hits this in the first ten minutes.

The target here is not another triplestore. It is a **metagraph**: a store in which a link can itself be the node, or the relation, of another link. That property is what makes RDF's awkward cases — reification, blank nodes, properties that are themselves subjects — land naturally rather than needing a side table.

## 2. The target: flyn and the metagraph ontology

An ontology in GenAItrix is a handful of tables: `Terminal` (strings), `Lien` (links), `Clause`, `Sequence`. A link is a row: `(IdNoeud, IdRelation, IdLie, Etat)` — node, relation, target, state. A terminal is just a string with an Id. Identity lives in the Id, not in the IRI; the IRI becomes an ordinary terminal like any other.

flyn is the language that declares, queries and reasons over that store. It has no reserved words — punctuation carries the meaning. The minimum needed to read the rest of this article:

| flyn | meaning |
|---|---|
| `Node.Relation.Target:State` | one link, State is optional |
| `$v` / `€v` | output (searched or captured) / input (known) variable |
| `~T`, `~E`, `~P`, `~X`, `~V` | form: terminal, integer, sentence, text, private |
| `{a, b, c}` | set |
| `(a.b.c).d.e` | group — the link on the left becomes the node on the right |
| `-` and `-[-]` | repeater: same node as the previous line |
| `(x;{ … })` | declare a node and its own links inline |
| `^` | new abstract Id — an anonymous node |
| `§` | recursive relation |

The full reference is in the [flyn language repository](https://github.com/a2rette/flyn-lang).

The mapping from RDF onto that is the heart of the conversion:

| RDF/OWL | flyn |
|---|---|
| IRI `ns:Name` | `€ns[Name]` — a variable holding the link's Id |
| prefix declaration | a terminal, plus a `$ns[€_Lie]=ns.Class.{…}` header block |
| `rdf:about` on a typed element | a declaration link `ns.Class.Name` |
| plain literal | `'text'` |
| `rdf:datatype` literal | a typed literal — `128~E`, `'https://…'~V` |
| `xml:lang="en"` | `('text'.Langue.en)` — a group, so the language is a *link*, not a tag |
| blank node | `^`, with its links in an inline group `(^;{ … })` |
| `rdf:parseType="Collection"` | a set `{a, b, c}` |
| repeated subject | the repeater `-` |

Two of those deserve a second look. A **language tag** becomes a link to a language terminal rather than an annotation on a string — which means "every English definition in the graph" is a query, not a string scan. And a **blank node** becomes an abstract Id with its links nested inline, so the anonymous structure that OWL uses for restrictions and unions survives as navigable structure rather than being flattened away.

This is not a triplestore clone. The point is that the same language declares the ontology, queries it, and infers over it — and that the imported ontology sits in the same engine, in the same shape, as the application model next to it.

## 3. The converter

The converter is a black box embedded in GenAItrix. **In**: one RDF/XML document, plus the list of prefixes that document declares as its own. **Out**: one `.flyn` script which, replayed, reproduces the graph. Everything below is observable from the input and the output.

### 3.1 How to run the converter

The converter can be run on the [GenAItrix test website](https://test.genaitrix.com).
The public interface is a short flyn script:
```flyn
$CheminFichierSource~P='Flynn\WebSem\RDF\xsd.rdf'
$Prefixe~P=          'xsd'
$CheminFichierCible~P='Flynn\RDF\xsd.flyn'

(Convertisseur.Srv.lit)%lit{CheminFichier, Donnee}                      // read a local file
(Convertisseur.Srv.obtient)%obtient{Url, Donnee}                        // or fetch a URL
(Convertisseur.Maj.execute)%convertit{Code, Parametre[], Genere, Titre}
(Convertisseur.Srv.ecrit)%ecrit{CheminFichier, Genere, Titre}

    ^lit{€CheminFichierSource, $Donnee}
    ^convertit{'Ontologie-Rdf2flyn', {€Prefixe, €Donnee}, $Genere, $Titre}
    ^ecrit{€CheminFichierCible, €Genere, €Titre}
```

The pipeline — read, convert, write — is generic. `'Ontologie-Rdf2flyn'` is a string parameter naming a pluggable *Convertisseur*; swapping it converts something else entirely. Changing the three variables at the top converts any of the 260-odd files in this project. The source can be a local path or a live URL, and the driver script carries the official W3C, DCMI and schema.org URLs commented out beside each file, so a conversion can be re-run against upstream at any time.

![IMAGE: Interpreter's console running a file conversion](Interpreter-conversion.png)

*Interpreter's console running a file conversion*

![IMAGE: bfo.owl converted to flyn](Convertisseur.Aff.journal.png)

*bfo.owl converted to flyn*

### 3.2 Parsing documents from the web

Fetching a source document and parsing it are separate steps, and they get opposite permissions.
Fetching is explicit: `Srv.obtient` retrieves one URL, named in the driver script. Parsing is not allowed to fetch anything at all.

So the parser runs with network access disabled. The relevant point is not that remote sources are dangerous but that **the document is not the authority on what gets fetched**: the pipeline fetches on command, the parser fetches never. Worth saying because published ontologies are exactly the kind of input this applies to — large third-party XML, entity-heavy by convention, pulled straight from a vendor URL.

### 3.3 What the conversion has to reconstruct

Four problems, in the order they bite.

**RDF/XML's striped syntax.** The XML alternates node elements and property elements — class, property, class, property — so nesting depth in the document does *not* correspond to depth in the graph. Under a blank node, a child element may be one of that node's own properties (staying at the same graph level) or a nested blank node (opening a new one). The two look nearly identical in the source. Getting the distinction wrong silently flattens structure or invents a level that is not there, and nothing downstream will tell you. This is the hardest part of reading RDF/XML and it is where a naive DOM walk fails.

**Declaration headers.** Every resource the file *defines* is emitted once at the top, grouped by namespace and by kind:
```flyn
$foaf[€_Lie]=Site.Ontology.foaf
$foaf[€_Lie]=foaf.Class.{LabelProperty, Person, Agent, Document, Organization, Group, …}
$foaf[€_Lie]=foaf.Property.{mbox, mbox_sha1sum, gender, geekcode, sha1, based_near, …}
```

After that, the body refers to each one as `€foaf[Person]`.

**Flattening onto flyn's line syntax.** Consecutive links sharing node *and* relation collapse into a set; a repeated node becomes the repeater. This is what keeps a 20 000-triple file readable instead of one line per triple:
```flyn
€snap[Continuant].€owl[disjointWith].€span[Occurrent]
-[-].€rdfs[label].'continuant'
-[-].€skos[prefLabel].'continuant'
-[-].€skos[example].{'a heart', 'a person', 'the color of a tomato', 'the mass of a cloud', …}
```

**Assembly** — header, body, skip report; CRLF throughout, since literal values arrive from the XML parser with LF endings and the rest of the file does not.

### 3.4 The two-step trick for foreign namespaces

This is the design decision that makes cross-file references work at all.

Take a `range` pointing into another vocabulary:
```xml
<rdfs:range rdf:resource="http://www.w3.org/2002/07/owl#Thing"/>
```

At conversion time the converter does not know how `owl` links to `Thing` — that fact is declared in `owl.rdf`, a different file, possibly not yet converted. Rather than teach the converter to resolve across files, the resolution is deferred to **load** time. Every generated file opens with an inference block that loads the foreign namespace's Ids into an array, keyed by name:
```flyn
$_SelectNbLigne~E=10000~E     // the 1000-row default is not enough
$_Journal~B=0~B               // mute the log while the arrays fill

{$id=rdf.$type~T.$nom~T,  $rdf[€nom]=€id}
{$id=owl.$type~T.$nom~T,  $owl[€nom]=€id}
{$id=rdfs.$type~T.$nom~T, $rdfs[€nom]=€id}
{$id=skos.$type~T.$nom~T, $skos[€nom]=€id}

$id=                          // tidy up
$nom=
$_Journal~B=1~B
```

Read `{$id=owl.$type~T.$nom~T, $owl[€nom]=€id}` as: *for every link whose node is the terminal `owl`, whatever its relation and target, store the link's Id in `$owl[]` under the target's name.* The relation — `Class`, `Property`, `Datatype` — is captured in `$type` and then discarded, because at the point of use only the name matters.

The `range` above then converts to:
```flyn
€foaf[knows].€rdfs[range].€owl[Thing]
```

Discarding `$type` could in principle collide, if the same namespace declared a class and a property with the same name. In practice it cannot: the target namespace was itself produced by this converter from RDF, where a single IRI cannot be two different things without punning — and none of the vocabularies loaded here pun.

### 3.5 The naming rules

Four rules, all visible in the output.

- A name that is not a bare identifier is quoted and suffixed `~T`: `'ISO639-2'~T`, `'0DRegion'~T`.
- `-` is illegal in a flyn identifier, so namespace *variables* substitute `_`: `fibo-fbc-fi-fi` becomes `$fibo_fbc_fi_fi`. The terminal keeps its dashes; only the variable name changes.
- Terminals are length-capped, which is why BFO's `ZeroDimensionalRegion` becomes `0DRegion` (the cap has since been raised but the substitution was kept).
- **The declaration relation is a simplification.** Every resource is declared under one of `Class`, `Property`, `Datatype`, `Ontology`, `VocabularyEncodingScheme`, or failing that `Individual`, chosen from the tail of its `rdf:type`. This is a convention, and it is arbitrary — `owl:ObjectProperty`, `owl:DatatypeProperty` and `rdf:Property` all land under `Property`.

Nothing is lost by that last rule: the full `rdf:type` is still emitted as an ordinary link, so `€foaf[knows].€rdf[type].€owl[ObjectProperty]` is in the graph and queryable. The simplified kind only decides which relation the *declaration* hangs off, which keeps the header readable and gives the explorer usable entry points.

### 3.6 Auditability

Triples the converter cannot map are neither dropped nor buried in a log. They are printed as a counted comment block at the end of the generated file:
```flyn
// ---------- 4 triplet(s) non converti(s), à vérifier / compléter manuellement ----------
// https://dbpedia.org/resource/GeoNames . rdf:type . foaf:Organization
// https://dbpedia.org/resource/GeoNames . foaf:name . GeoNames
// https://dbpedia.org/resource/GeoNames . foaf:homepage . https://www.geonames.org
// https://dbpedia.org/resource/GeoNames . mrel:dtm . #Marc-Wick
```

The general point: a converter for real-world input will always have a residue. The only acceptable place for it is the output artefact, where an audit is a `grep` — not a log file nobody reads.

### 3.7 Prefix normalisation

This is the point raised in §1: the prefixes of IRIs must be uniquely defined in GenAItrix so that the converter can substitute them consistently. This is done through a dedicated PTable (a parameter table held in GenAItrix) named `OntologiePrefixe`, which is initialised for RDF, BFO and FIBO when GenAItrix is installed. For any other RDF/OWL file, you have to add the entries yourself.

![IMAGE: PTable OntologiePrefixe](PTable-OntologiePrefixe.png)

*PTable OntologiePrefixe*

### 3.8 Reproducing it

The folders on the [rdf2flyn GitHub repository](https://github.com/a2rette/rdf2flyn) are organised as follows:
```
rdf2flyn/
  WebSem/       source RDF/OWL
    RDF/, OMG/, FIBO/
  flyn/         generated flyn
    RDF/, OMG/, GLEIF/, FIBO/
  script/       the conversion and loading scripts
  article/      this article with its screenshots
  fibo.md       FIBO analysis: modelling patterns and the OO mapping problem
  README.en.md  file-by-file load order and manual additions
```

`script/` contains:
- **2 configuration scripts**: `peuple PTable OntologiePrefixe BFO.flyn` and `peuple PTable OntologiePrefixe FIBO.flyn`. They populate the PTable `OntologiePrefixe` once and for all, and must be run before the converter is used.
- **3 conversion batches**: `convertitTout RDF.flyn`, `convertitTout OMG.flyn`, `convertitTout FIBO.flyn`. They read from `/prive/commun/Flynn/WebSem` (a symlink to this repository) and write to `/prive/<site>/Flynn/`, which is not a symlink — so the generated files are copied across manually, **after checking**.
- **2 load batches**: `peuple Ontologie BFO.flyn` and `peuple Ontologie FIBO.flyn`.

## 4. BFO — The Basic Formal Ontology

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

BFO sits at level 7 of the RDF layer, depending on `rdf`, `rdfs`, `dc`, `owl` and `skos`.

![IMAGE: the BFO ontology in the explorer, expanded on bfo:Entity](Explorer-BFO-Ontology.png)

*the BFO ontology in the explorer, expanded on bfo:Entity*

## 5. FIBO — The Financial Industry Business Ontology

### 5.1 What it is

The Financial Industry Business Ontology, published by the EDM Council and standardised through the OMG, is a layered set of modular OWL ontologies split along two axes at once. **Domain**: Foundations (FND), Business Entities (BE), Financial Business & Commerce (FBC), Securities (SEC), Derivatives (DER), Loans (LOAN), Business Process (BP), Indices (IND), Corporate Actions (CAE). And **abstraction level**, cutting across all of them: a concrete class like *CommonShare* chains upward through *Security → FinancialInstrument → Contract → Arrangement* into FND.

The IRI structure mirrors the file structure exactly:
```
https://spec.edmcouncil.org/fibo/ontology/FND/Agreements/Contracts/
                                          └┬┘ └────┬───┘ └───┬───┘
                                        Domain   Module   Ontology
```

Content is also tagged by **maturity** — provisional, informative, release — through a FIBO-specific metadata vocabulary. Worth filtering on if you want stability.

### 5.2 What has to be loaded first

FIBO does not stand alone. In order: 9 RDF-layer files; then **OMG Commons** (`cmns-*`, 10 levels, the generic upper concepts FND now imports) and **LCC**, the language and country code ontologies; then a hand-written declaration file for `gleif-L1-data`.

That last one is a gap in the distribution rather than a choice: the GLEIF L1 namespace is *used* by eight FIBO files, but its declaration file is not part of what ships. It had to be written by hand before anything referencing it would load.

### 5.3 Scale

Every number below came from a flyn query against the loaded graph — the queries themselves are in §10.3.

- **220 FIBO files, 32 OMG, 9 RDF**, plus the GLEIF file: 262 load statements, 26 dependency levels.
- **2 474 classes** and **1 170 properties** across FIBO and Commons.
- **6 607** `subClassOf` links — against 2 474 classes. Multiple inheritance is not an edge case here.
- Of those, **3 727** point at a *named* parent class. The remaining ~2 800 point at blank nodes.
- **2 576** of those blank nodes are restrictions carrying an `owl:onProperty`.
- **548** properties out of 1 170 have an `rdfs:domain`. More than half have none at all.

Those last two lines are the whole story of FIBO's modelling style: the structure is not in `domain` and `range`, it is in anonymous restriction classes.

### 5.4 Errors in the published sources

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

That is not an accident, it follows from §3.4. The conversion is deliberately blind: it transliterates `cmns-rlcmp:isRegulatedBy` into `€cmns_rlcmp[isRegulatedBy]` with no idea whether that property exists, because resolving names across files is precisely the job it defers to load time. Nothing can fail yet. It fails later, when the header inference has filled `$cmns_rlcmp[]` with the names that namespace actually declares, `isRegulatedBy` is not among them, and the load stops on an undefined entry.

None of this breaks a triplestore. An unresolved IRI is just an IRI; a mistyped datatype is a datatype nobody checks. A store that insists every name resolve to a real Id before it will accept the link cannot be that tolerant, and so it finds the five errors for free — as a side effect of refusing to guess. If you want to know whether an ontology is internally consistent, load it into something intolerant.

Second: four of the five were corrected in the **source RDF** and one — the SKOS property — in the **generated flyn**. The distinction matters operationally. A source fix survives regeneration; a fix applied to generated output has to be reapplied every time the file is regenerated. Patch the source whenever the file is yours to patch.

### 5.5 What makes FIBO interesting to convert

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

### 5.6 The easy half

Converting FIBO to flyn is the easy half. The hard half is turning it into a usable object model, and that is a different problem: open world versus closed world, properties that belong to no class, multiple inheritance everywhere, restrictions that carry the constraints that `domain`/`range` cannot express, and a 220-class facet lattice that wants to be one class and five enums. That ongoing work is written up separately in [`fibo.md`](https://github.com/a2rette/rdf2flyn/blob/main/fibo.md).

![IMAGE: the FIBO ontology detail page](Explorer-FIBO-Ontology.png)

*the FIBO ontology detail page*

## 6. Points of attention

Everything converts in the end. Not everything converts *unattended*.

**1. The published sources may contain errors.** Real ontologies ship with broken references, and the converter does not validate inputs. All the concrete cases here are in FIBO and OMG; they are in §5.4.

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

## 7. Licence

The generated `.flyn` files are conversions of publicly published metadata into a different format. The source licences govern the content:

- **BFO** — [Creative Commons Attribution 4.0 International](https://github.com/BFO-ontology/BFO/blob/master/LICENSE). Attribution is required, which is why the credit and provenance lines are preserved in every generated file.
- **FIBO** — [MIT License](https://github.com/edmcouncil/fibo/blob/master/LICENSE).

The RDF, RDFS, OWL, SKOS and Dublin Core vocabularies carry their own W3C and DCMI terms. The converter itself is part of GenAItrix, © Arnaud De Rette.

## 8. Creating an ontology in GenAItrix

An ontology is a first-class entity, with a title, a description, an owner, a list of root terminals and a default state for links.

Creating one is not just a row. Each ontology gets **its own set of tables** — `Flynn_<Id>_Terminal`, `_Lien`, `_Clause`, `_Sequence` — so creation issues DDL, and DDL commits. The surrounding transaction can no longer be rolled back the ordinary way; a failed creation has to undo itself explicitly. Two consequences worth knowing: ontologies are physically isolated from each other, so dropping one is dropping four tables; and creation is not something to retry casually in the middle of a larger script.

Two fields need explaining.

**`Terminal_Racine`** is the list of root terminals, held as a single string — for BFO: `Site, rdf, rdfs, dc, xsd, dcterms, dcam, owl, skos, geo, foaf, bfo, span, snap`. These are the entry points the explorer starts from, so the choice is a browsing decision: pick the terminals you want to land on when you open the ontology cold.

**`EtatDefautEntite`** is `V` for these ontologies. It can be whatever you want: it is only the default state given to links created in the ontology later on.

Creation can be done through the UI, or in flyn, guarded so the script is safe to re-run:
```flyn
(Ontologie.Maj.ajoute)%Ontologie{IdBocal, Titre, Description, EtatDefautEntite, Terminal_Racine}
(Ontologie.Srv.recherche)%recherche{MotCle}

$OntologieBFO=^recherche{'BFO'}:$trouve

€trouve!:{                                    // only if not found
	$OntologieBFO=^Ontologie{admin, 'BFO', "Basic Formal Ontology v1.1…", 'V',
	                         'Site, rdf, rdfs, dc, xsd, dcterms, dcam, owl, skos, geo, foaf, bfo, span, snap'},
	$DomaineCompagnie=^Domaine{'Domaine', "Compagnie"},
	^Partage{€OntologieBFO, €DomaineCompagnie}
}
```

The `^Partage` action at the end shares the ontology with a domain — `Compagnie`, `Public` — which is how it becomes visible to anyone other than its creator.

![IMAGE: List of the ontologies and creation form](Ontology-list.png)

*List of the ontologies and creation form*

## 9. Loading the converted files

Loading is one action per file, in level order:
```flyn
(Interpreteur.Maj.execute)%{Ontologie, CheminFichier, Commit}
	^{€OntologieBFO, 'Flynn/ontology/RDF/rdf-rdfs.flyn', 1}
	^{-,             'Flynn/ontology/RDF/dc.flyn', 1}
	^{-,             'Flynn/ontology/RDF/xsd.flyn', 1}
	^{-,             'Flynn/ontology/RDF/dcterms.flyn', 1}
	^{-,             'Flynn/ontology/RDF/dcam.flyn', 1}
	^{-,             'Flynn/ontology/RDF/owl.flyn', 1}
	^{-,             'Flynn/ontology/RDF/skos.flyn', 1}
	^{-,             'Flynn/ontology/RDF/geo.flyn', 1}
	^{-,             'Flynn/ontology/RDF/foaf.flyn', 1}
	^{-,             'Flynn/ontology/RDF/bfo.flyn', 1}
```

That is the entire BFO load. The FIBO equivalent is the same thing with 262 lines instead of 10.

Files live under `/prive/commun/Flynn/ontology/` or `/prive/<site>/Flynn/ontology/`; passing a path requires the Flynn administrator group. For one-off files the interpreter also accepts pasted text, an upload, or an FTP path.
Remark: in my local dev environment, `/prive/commun/Flynn/ontology/` is a symbolic link to `/github/rdf2flyn/flyn/`.

**Submit it as a batch rather than running it in the console.** Two reasons: the log volume of a 220-file load, and the DDL commit of §8. Submitting is itself an action that can be triggered by flyn, so this stays inside the interpreter's console:
```flyn
(Interpreteur.Maj.soumet)%{Ontologie, CheminFichier, Commit}
	^{Genaitrix, 'Batch/rdf2flyn/peuple Ontologie BFO.flyn', 1}
	^{Genaitrix, 'Batch/rdf2flyn/peuple Ontologie FIBO.flyn', 1}
```

`Maj.soumet` queues the script; `Maj.execute` above runs one inline.

And the warning from §6 belongs here too, at the moment someone is about to re-run something: **files containing blank nodes are not safe to replay.** Every `(^;{ … })` creates fresh anonymous nodes on each pass, because there is nothing to deduplicate them against. Reset the ontology and reload rather than loading twice — or, if the change is a small one, patch the file or edit the links by hand.

![IMAGE: the flyn interpreter console during a load](Interpreter-loading-batch.png)

*the flyn interpreter console during a load*

### 9.1 Load order

The order is obtained the obvious way: read each file's `owl:imports` and the prefixes it actually uses, topologically sort, group into levels. Within a level the order is free, because every dependency is in a previous level.

The RDF layer runs to **7 levels for 9 files**, and needs manual patching almost everywhere. OMG Commons and LCC together are **10 levels for 32 files**, and FIBO is **26 levels for 220 files** — both fully acyclic, both needing **no manual header additions at all**.

That inversion is the interesting result. All the pain is concentrated in the small foundational layer, written incrementally by different bodies over twenty-five years. The enormous, formally-governed domain ontologies import cleanly.

The per-file order, with dependencies and required manual additions, is also in [`README.en.md`](https://github.com/a2rette/rdf2flyn/blob/main/README.en.md).


## 10. Querying the ontology

There are three ways to read the loaded graph, answering three different kinds of question.

| Tool | Answers | Scope |
|---|---|---|
| Link filter | *which links have this node, relation and/or target?* | selection of links, each one with a switch button to get all the links using it (metagraph) |
| Explorer | *what is around this node/this link?* | one node and its neighbours, followed step by step. 3 connected nodes make 1 link — get its neighbours too |
| flyn queries | *which nodes match this pattern of relations?* | custom-made queries that look just like what they search for |

The first two are for checking and browsing — they are how you verify that a load actually landed. The third produced every number in §5.3.

### 10.1 The link filter

Filter on id, node, relation, target and state; each position is a terminal lookup. This is the raw triple view. Use it to answer "does this link exist at all", and to inspect a blank node once something else has told you where it is.
You can also manually modify and create links there.

![IMAGE: the link filter, filtered on relation = rdfs.Property.subClassOf](Link-filter-subClassOf.png)

*the link filter, filtered on relation = rdfs.Property.subClassOf*

### 10.2 The ontology explorer

Pick a node and walk: ascendants, descendants, one relation at a time. This is the tool for "where does `CommonShare` actually sit" — it renders the inheritance spine that FIBO's 26 levels of files bury.
It is metagraph-aware: the current node and its two direct ascendants together form a link (rendered as `(-.-.-)`), and the explorer then offers that link's own relations.

![IMAGE: the explorer, filtered on Class Contract%, with the relations of terminal Contract and the relations of link fibo-fnd-agr-ctr.Class.Contract](Ontology-explorer.png)

*the explorer, filtered on Class Contract%, with the relations of terminal Contract and the relations of link fibo-fnd-agr-ctr.Class.Contract*

### 10.3 flyn queries

The rule is one sentence: **a query is a declaration with `$` variables in the positions you are searching.** There is no separate query language.

Every class in every ontology:
```flyn
{*.Ontology.$Ontology~T, $IdClass=$Ontology.Class.$Class~T}                          // 2474
```

The same, with each class's definition as a literal of type sentence or text, or as an English sentence (the node of a *link*):
```flyn
{*.Ontology.$Ontology~T,
 ($Ontology.Class.$Class~T).(skos.Property.definition)?.$definition~P?,
 $definition~X?, $definition=$def_en~P.Langue?.en}                                   // 2474
```
The operator `?` placed on a relation means the link is optional; placed on a form suffix (like `~P`) it means the form is optional.

Now the technique that is worth stealing. Run the *same* query at three levels of specificity and read the differences:
```flyn
{… .(rdfs.Property.subClassOf)?.$IdParentClass}                                      // 6447
{… .(rdfs.Property.subClassOf).$IdParentClass}                                       // 6404
{… .(rdfs.Property.subClassOf).($OntoParent~T.Class.$ParentClass~T)}                 // 3727
{… .(rdfs.Property.subClassOf).$IdBlankNode~L!}                                      // 2677
```

The first is optional (`?`, a left join) and so includes classes with no parent at all. The second requires a parent. The third requires that parent to be a *named class*. The differences are the answers: 6447 − 6404 = the root classes; 6404 − 3727 = **2 677 parents that are not classes**, which is the blank-node population that can also be isolated using the suffix `~L!` meaning "not a link". Counting the same shape at different levels of constraint turns a subtraction into a census. It generalises to any graph.

Recursion is a single character — `§` walks the relation transitively:
```flyn
($Ontology~T.Class.$Instrument~T).(rdfs.Property.subClassOf)§.('fibo-fbc-fi-fi'~T.Class.FinancialInstrument)   // 576
($Ontology~T.Class.$Product~T).(rdfs.Property.subClassOf)§.('fibo-fbc-pas-fpas'~T.Class.FinancialProduct)      // 12
```

576 financial instrument classes against 12 financial products. That gap is not an error: FIBO deliberately separates the *product* (the thing marketed), the *instrument* (the thing traded) and the *contract* (the legal agreement), and almost all the structure hangs off the instrument.

And walking *into* the blank nodes found by the count above — the payoff of §5.5:
```flyn
{($Ontology~T.Class.$Classe~T).(rdfs.Property.subClassOf).$IdBlankNode~L!,           // 2576
 $IdBlankNode.(owl.Property.onProperty).($OntoProp~T.$NatureProp~T.$Property~T)}
```

`~L!` says the parent must not be a link — that is, a blank node — and the second line reaches through it to the property the restriction constrains. 2 576 restrictions, each recoverable with its property, its filler and its cardinality.

Two utilities to finish. `$_SelectNbLigne~E` raises the result cap, which the default 1 000 will hit constantly at this scale. And `$_GenereCodeRequete` emits the generated SQL instead of running it — the query language is inspectable, which matters when a count comes out wrong and you need to know whether the graph or the query is at fault.

![IMAGE: interpreter output for one of the queries](Interpreter-flyn-query-on-FIBO.png)

*interpreter output for one of the queries*

## 11. Inferences

At the conversion stage, only asserted triples are processed. No `subClassOf` closure, no inferred domains, no punning resolution. Anything a reasoner would materialise has to be walked explicitly at query time, or derived with a flyn inference block.
Let's reconsider the case of the child classes of FinancialInstrument. We found 576 of them with the recursion operator `§`, but there are only 9 direct children:
```flyn
($Ontology~T.Class.$Instrument~T).(rdfs.Property.subClassOf).('fibo-fbc-fi-fi'~T.Class.FinancialInstrument)		// 9 without recursion
```
You can materialise all the indirect links using an inference (see the [flyn documentation](https://github.com/a2rette/flyn-lang/tree/main/docs) for full details about inferences):
```flyn
$_EtatDefautEntite=Inf
{($IdInstrument=$Ontology~T.Class.$Instrument~T).(rdfs.Property.subClassOf)§.($IdFinancialInstrument='fibo-fbc-fi-fi'~T.Class.FinancialInstrument),
	€IdInstrument.(rdfs.Property.subClassOf).€IdFinancialInstrument}	// creation of the absent links
```
Note that the default state of created entities is set to `Inf` (usually `V`). This way, all inferred links will have a dedicated state and will be easier to isolate.
Now the first query of this section returns all 576 rows, even without recursion:

| Ontology_Terminal | Instrument_Terminal | Etat_Terminal |
|---|---|---|
| 3177874=fibo-der-cr-cds | 3177878=AssetBackedCreditDefaultSwap | 3199644=Inf | 
| 3177874=fibo-der-cr-cds | 3177880=BasketCreditDefaultSwap | 3199644=Inf | 
| …/… | | |
| 3139451=fibo-der-drc-bsc | 3139481=OverTheCounterDerivativeInstrument | 3199644=Inf | 
| 3139451=fibo-der-drc-bsc | 3139483=OverTheCounterInstrument | 2790434=V | 
| …/… | | |
| 3094396=fibo-fbc-fi-fi | 3094434=PromissoryNote | 3199644=Inf | 
| 3094396=fibo-fbc-fi-fi | 3094440=Security | 2790434=V | 
| 3094396=fibo-fbc-fi-fi | 3094442=SpotContract | 2790434=V | 
| 3125616=fibo-fbc-pas-caa | 3125648=CertificateOfDeposit | 3199644=Inf | 
| …/… | | |

When executing these instructions, you can tell the flyn interpreter to commit the new links to the database, or to roll back to the previous content.

![IMAGE: interpreter console with inference, log](Interpreter-Inference-1.png)

*interpreter console with inference, log*

![IMAGE: interpreter log after inference](Interpreter-Inference-2.png)

*interpreter log after inference*

## 12. Where this stops

What exists: RDF/XML in, flyn out, replayable, auditable, queryable. BFO and FIBO loaded end to end, with every figure in this article read back out of the store.

What does not: no reasoner and no OWL semantics enforcement — a `disjointWith` is a link, not a constraint anything checks. No Turtle or JSON-LD input. Blank-node reloading is destructive. The declaration-relation simplification of §3.5 is a convention rather than a faithful typing.

The next problem for me is not more converting. It is folding what has been converted into an entity model: restrictions into typed fields with multiplicities, faceted class lattices into enums, multiple inheritance resolved by rule rather than case by case. The ongoing analysis is in [`fibo.md`](https://github.com/a2rette/rdf2flyn/blob/main/fibo.md); the transform is not written yet.
