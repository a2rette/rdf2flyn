# Querying metagraph ontologies in GenAItrix

*Converting RDF/OWL to flyn, part 3 of 3 — creating the store, loading files into it, and querying the store.*

> **The series.** [Part 1](#) covered the RDF layer, the flyn target format, and the converter. [Part 2](#) was BFO and FIBO going through it. This part is the store itself.
> The whole thing as one document is in the [repository](https://github.com/a2rette/rdf2flyn/blob/main/article/From-rdf-owl-to-flyn.md).

**What you need from the earlier parts.** A converter reads RDF/XML and writes `.flyn` — a declaration language in which `Node.Relation.Target` is a statement, `$` marks an output variable and `€` an input one. Those scripts are replayed into a GenAItrix ontology: a store where every link is a row `(node, relation, target, state)`, and where a link can itself be the node or the relation of another link. Two ontologies have gone through it end to end, BFO and the whole of FIBO with its OMG Commons prerequisites — 262 files in all.

This article is 80% LLM-generated. The work it presents is 100% human-designed and 90% human-implemented (pre-LLM era).

---

## 1. Creating an ontology in GenAItrix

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

![IMAGE: List of the ontologies and creation form](../Ontology-list.png)

*List of the ontologies and creation form*

## 2. Loading the converted files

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

**Submit it as a batch rather than running it in the console.** Two reasons: the log volume of a 220-file load, and the DDL commit of §1. Submitting is itself an action that can be triggered by flyn, so this stays inside the interpreter's console:
```flyn
(Interpreteur.Maj.soumet)%{Ontologie, CheminFichier, Commit}
	^{Genaitrix, 'Batch/rdf2flyn/peuple Ontologie BFO.flyn', 1}
	^{Genaitrix, 'Batch/rdf2flyn/peuple Ontologie FIBO.flyn', 1}
```

`Maj.soumet` queues the script; `Maj.execute` above runs one inline.

And one warning from part 2 belongs here too, at the moment someone is about to re-run something: **files containing blank nodes are not safe to replay.** Every `(^;{ … })` creates fresh anonymous nodes on each pass, because there is nothing to deduplicate them against. Reset the ontology and reload rather than loading twice — or, if the change is a small one, patch the file or edit the links by hand.

![IMAGE: the flyn interpreter console during a load](../Interpreter-loading-batch.png)

*the flyn interpreter console during a load*

### 2.1 Load order

The order is obtained the obvious way: read each file's `owl:imports` and the prefixes it actually uses, topologically sort, group into levels. Within a level the order is free, because every dependency is in a previous level.

The RDF layer runs to **7 levels for 9 files**, and needs manual patching almost everywhere. OMG Commons and LCC together are **10 levels for 32 files**, and FIBO is **26 levels for 220 files** — both fully acyclic, both needing **no manual header additions at all**.

That is the inversion part 2 ended on, now with the file counts attached.

The per-file order, with dependencies and required manual additions, is also in [`README.en.md`](https://github.com/a2rette/rdf2flyn/blob/main/README.en.md).


## 3. Querying the ontology

There are three ways to read the loaded graph, answering three different kinds of question.

| Tool | Answers | Scope |
|---|---|---|
| Link filter | *which links have this node, relation and/or target?* | selection of links, each one with a switch button to get all the links using it (metagraph) |
| Explorer | *what is around this node/this link?* | one node and its neighbours, followed step by step. 3 connected nodes make 1 link — get its neighbours too |
| flyn queries | *which nodes match this pattern of relations?* | custom-made queries that look just like what they search for |

The first two are for checking and browsing — they are how you verify that a load actually landed. The third produced every number quoted in part 2.

### 3.1 The link filter

Filter on id, node, relation, target and state; each position is a terminal lookup. This is the raw triple view. Use it to answer "does this link exist at all", and to inspect a blank node once something else has told you where it is.
You can also manually modify and create links there.

![IMAGE: the link filter, filtered on relation = rdfs.Property.subClassOf](../Link-filter-subClassOf.png)

*the link filter, filtered on relation = rdfs.Property.subClassOf*

### 3.2 The ontology explorer

Pick a node and walk: ascendants, descendants, one relation at a time. This is the tool for "where does `CommonShare` actually sit" — it renders the inheritance spine that FIBO's 26 levels of files bury.
It is metagraph-aware: the current node and its two direct ascendants together form a link (rendered as `(-.-.-)`), and the explorer then offers that link's own relations.

![IMAGE: the explorer, filtered on Class Contract%, with the relations of terminal Contract and the relations of link fibo-fnd-agr-ctr.Class.Contract](../Ontology-explorer.png)

*the explorer, filtered on Class Contract%, with the relations of terminal Contract and the relations of link fibo-fnd-agr-ctr.Class.Contract*

### 3.3 flyn queries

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

And walking *into* the blank nodes found by the count above. This is the payoff of the restrictions described in part 2: FIBO states most of its constraints in anonymous restriction classes rather than in `domain` and `range`, so a query that cannot reach through a blank node cannot see the model.
```flyn
{($Ontology~T.Class.$Classe~T).(rdfs.Property.subClassOf).$IdBlankNode~L!,           // 2576
 $IdBlankNode.(owl.Property.onProperty).($OntoProp~T.$NatureProp~T.$Property~T)}
```

`~L!` says the parent must not be a link — that is, a blank node — and the second line reaches through it to the property the restriction constrains. 2 576 restrictions, each recoverable with its property, its filler and its cardinality.

Two utilities to finish. `$_SelectNbLigne~E` raises the result cap, which the default 1 000 will hit constantly at this scale. And `$_GenereCodeRequete` emits the generated SQL instead of running it — the query language is inspectable, which matters when a count comes out wrong and you need to know whether the graph or the query is at fault.

![IMAGE: Interpreter output for one of the queries](../Interpreter-flyn-query-on-FIBO.png)

*Interpreter output for one of the queries*

## 4. Inferences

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

![IMAGE: Interpreter console with inference, log](../Interpreter-Inference-1.png)

*Interpreter console with inference, log*

![IMAGE: Interpreter log after inference](../Interpreter-Inference-2.png)

*Interpreter log after inference*

## 5. Where this stops

What exists: RDF/XML in, flyn out, replayable, auditable, queryable. BFO and FIBO loaded end to end, with every figure quoted across this series read back out of the store.

What does not: no reasoner and no OWL semantics enforcement — a `disjointWith` is a link, not a constraint anything checks. No Turtle or JSON-LD input. Blank-node reloading is destructive. The declaration-relation simplification described in part 1 is a convention rather than a faithful typing.

The next problem for me is not more converting. It is folding what has been converted into an entity model: restrictions into typed fields with multiplicities, faceted class lattices into enums, multiple inheritance resolved by rule rather than case by case. The ongoing analysis is in [`fibo.md`](https://github.com/a2rette/rdf2flyn/blob/main/fibo.md); the transform is not written yet.

*Licence: the generated `.flyn` files are conversions of publicly published metadata. FIBO is [MIT](https://github.com/edmcouncil/fibo/blob/master/LICENSE); BFO is [CC BY 4.0](https://github.com/BFO-ontology/BFO/blob/master/LICENSE), and its attribution requirement is why the credit and provenance lines are preserved in every generated file. The converter itself is part of GenAItrix, © Arnaud De Rette.*
