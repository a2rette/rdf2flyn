# Converting RDF/OWL to flyn

*Part 1 of 3 — what a converter actually has to reconstruct*

The converter turns RDF/XML documents into `.flyn` scripts. Those scripts are replayed into a GenAItrix ontology stored as Terminal / Link / Sequence tables. Two complete ontologies have gone through it end to end: BFO 1.1, and the whole of FIBO with its OMG Commons prerequisites — 220 FIBO files, 32 OMG, 9 RDF vocabularies. The result is queryable with the same language that declared it. No reasoner. Asserted triples only.

This is a report on what that took — including the parts that do not automate.

> **The series.** Part 1: the RDF layer, the target format, the converter. **Part 2: Ontologies at scale : BFO and FIBO.** Part 3: creating, loading and querying the ontology.
> The whole thing as one document is in the [repository](https://github.com/a2rette/rdf2flyn/blob/main/article/From-rdf-owl-to-flyn.md).

This article is 80% LLM-generated. The work it presents is 100% human-designed and 90% human-implemented (pre-LLM era).

![IMAGE: The water metagraph](../the-water-metagraph.png)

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

![IMAGE: Interpreter's console running a file conversion](../Interpreter-conversion.png)

*Interpreter's console running a file conversion*

![IMAGE: bfo.owl converted to flyn](../Convertisseur.Aff.journal.png)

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

![IMAGE: PTable OntologiePrefixe](../PTable-OntologiePrefixe.png)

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


## 4. The interesting part is not the converter

Nothing above is exotic. Striped syntax, deferred name resolution, a declaration header per namespace, a skip report — that is the whole of it, and once those four are right the conversion of any single file is uninteresting.

What stays interesting is the ontologies themselves. Part 2 puts two of them through this: BFO, forty classes in one file, which needs seven levels of prerequisites and manual patching in almost every one of them; and FIBO, 220 files and 2 474 classes across 26 dependency levels, which needs no manual patching at all. That inversion — all the pain concentrated in the small foundational layer, none of it in the enormous governed one — is the thing I did not expect. Along with five errors in the published sources, which the conversion did not catch and the load did.

---

*Licence: the generated `.flyn` files are conversions of publicly published metadata. The RDF, RDFS, OWL, SKOS and Dublin Core vocabularies carry their own W3C and DCMI terms. The converter itself is part of GenAItrix, © Arnaud De Rette.*
