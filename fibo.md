# FIBO — Financial Industry Business Ontology

FIBO (the **Financial Industry Business Ontology**), published by the EDM Council and standardized through the OMG, is organized as a layered set of modular OWL ontologies. It is split along two axes at once: **domain** (what area of finance) and **abstraction level** (how foundational the concepts are).

**Remark:** This file has been mostly LLM-fed, throughout a conversation with Claude about FIBO, following the conversion of rdf/owl files to flyn. The guiding thread is understanding how to go from FIBO ontologies to the business-object model of genaitrix.

## The main organizing dimensions

### 1. Domains (the top-level partition)

The ontology is divided into a handful of **Domains**, each a broad subject area. The stable ones are:

| Domain | Prefix | Covers |
|--------|--------|--------|
| **Foundations** (FND) | `fibo-fnd-*` | Cross-cutting building blocks reused everywhere: agents, organizations, contracts, dates, currency amounts, relations, arrangements |
| **Business Entities** (BE) | `fibo-be-*` | Legal entities, corporations, partnerships, ownership & control, functional entities |
| **Financial Business & Commerce** (FBC) | `fibo-fbc-*` | Financial institutions, products/services in general, markets, exchanges |
| **Securities** (SEC) | `fibo-sec-*` | Equities, debt, funds, securities issuance and listing |
| **Derivatives** (DER) | `fibo-der-*` | Options, futures, swaps, forwards |
| **Loans** (LOAN) | `fibo-loan-*` | Loan contracts, mortgages, credit |
| **Business Process** (BP) | `fibo-bp-*` | Process models for issuance, corporate actions, etc. |
| **Indices and Indicators** (IND) | `fibo-ind-*` | Market indices, interest rates, economic indicators |
| **Corporate Actions & Events** (CAE) | `fibo-cae-*` | Dividends, splits, and similar events |

Foundations (FND) is the keystone — nearly everything else imports from it.

### 2. Modules and "ontology files" inside each domain

Each Domain is subdivided into **Modules**, and each Module contains one or more actual **ontology files** (the `.rdf`/OWL documents). The IRI structure mirrors this hierarchy directly:

```
https://spec.edmcouncil.org/fibo/ontology/FND/Agreements/Contracts/
                                          └┬┘ └────┬───┘ └───┬───┘
                                        Domain   Module    Ontology
```

So the physical/IRI organization is: **Domain → Module → Ontology → terms**.

## The abstraction layering (Maturity + concept level)

Cutting across the domains, FIBO also layers concepts by generality:

- **Foundational/upper concepts** live in FND (e.g. `Autonomous Agent`, `Legal Person`, `Contract`, `Arrangement`).
- **Mid-level concepts** specialize these per domain (e.g. a `Security` in SEC is ultimately a kind of FBC financial instrument, which is a kind of FND contract).
- Classes chain upward through `rdfs:subClassOf` so you can trace, say, a *common share* all the way up to *contract* and *thing*.

FIBO also tags content by **maturity level**, which matters when you query it:
- **Provisional / Informative** — draft or explanatory.
- **Release** — reviewed and stable ("FIBO-Prod" is the production subset).

There's a curated **Production** graph vs. the full **Development** graph — the production version excludes provisional modules and is what you'd typically use for reasoning.

## How the pieces connect (the modeling conventions)

A few patterns you'll see repeatedly when browsing the triplestore:

- **Heavy use of `owl:imports`** — ontologies form an import graph; loading one pulls its dependencies. FND is imported nearly everywhere.
- **Relations as first-class citizens** — FIBO leans on a `Relations` metamodel (`fibo-fnd-rel-rel`) rather than raw ad-hoc properties. Many object properties are organized around reusable relation patterns.
- **Metadata via annotations** — each ontology carries `sm:` (a FIBO-specific metadata vocabulary) annotations for maturity level, editors, provenance, and module membership. These are worth querying to filter by maturity.
- **Reuse of standard vocabularies** — `skos:`, `dct:`, and `rdfs:`/`owl:` are used throughout; `skos:definition` holds the human-readable definitions.

## Commons

Newer FIBO releases factor the most generic upper concepts out into a companion called **Commons** (`omg.org/spec/Commons/…`), which FND now imports — so if your load is recent you'll see a `Commons/` namespace underneath Foundations providing things like the annotation vocabulary, dates/times, and quantities.

## Making an object-oriented model from FIBO

The hard part isn't reading the triples; it's that **OWL and object-oriented models rest on different assumptions**. A naive mapping produces an unusable explosion of classes. The real work is a set of design decisions applied consistently.

### The fundamental impedance mismatch

| OWL / RDFS (FIBO) | Object-oriented model |
|---|---|
| **Open world** — unstated ≠ false | **Closed world** — if it's not there, it's false |
| Properties are **first-class**, standalone, with their own IRI; `domain`/`range` are *inferences*, not constraints | Attributes/associations **belong to** a class; types are enforced |
| **Multiple inheritance** is normal and heavy | Usually single inheritance (+ interfaces/mixins) |
| A class can be defined by **restrictions** (equivalentClass, someValuesFrom…) — membership is computed | Classes are declared explicitly; membership is `new`/assignment |
| **Punning** — same IRI as class and individual | A thing is either a type or an instance |
| No notion of an "identity key" beyond the IRI | Objects have identity + primary keys |

A mechanical "one OWL class → one OO class, one property → one field" transform is technically correct but semantically wrong and enormous.

### The core mapping decisions

1. **`owl:Class` → class (mostly).** Decide up front what to do with *anonymous/restriction* classes (blank nodes, `owl:Restriction`, `intersectionOf`…). These are usually **not** OO classes — they're constraints. Fold them into the enclosing class as cardinality/type rules or drop them.
2. **Properties — the big one.** RDF properties float free; OO wants them attached to a class. You must **reattach** each property:
   - Use `rdfs:domain` to decide the owning class, `rdfs:range` for the type.
   - When domain is missing (common in FIBO), infer it, attach to a common superclass, or make it a free association.
   - When domain/range is a *union* (`owl:unionOf`), attach to several classes or to their nearest common ancestor.
   - `owl:DatatypeProperty` → **attribute** (primitive field). `owl:ObjectProperty` → **association/reference** to another object.
3. **Cardinality → multiplicity.** `owl:FunctionalProperty`, `owl:maxCardinality 1`, `owl:someValuesFrom` become `[0..1]`, `[1]`, `[1..*]` on the field — this is where restriction classes earn their keep.
4. **Multiple inheritance.** FIBO uses it heavily. Options: pick a **primary superclass** and demote the others to **interfaces/mixins/roles**; or flatten (copy inherited members down). Apply by rule, not case by case.
5. **Individuals & enumerations.** `owl:oneOf` / `skos:Concept` code lists → **enums**. Named individuals that are reference data → **singletons/instances**, not classes.
6. **Names & modules.** Map the IRI hierarchy (Domain → Module → Ontology) onto **packages/namespaces**. Derive class names from `rdfs:label` (FIBO labels are clean, human-worded) rather than the IRI fragment, and normalize to your naming convention.

### FIBO-specific gotchas

- **The `Relations` metamodel** (`fibo-fnd-rel-rel`): FIBO routes many links through reusable relation patterns instead of plain properties. *Collapse* these back into direct associations, or you'll model the relation machinery instead of the domain.
- **Deep, abstract upper layers** (FND + Commons): a concrete class like *CommonShare* inherits through many abstract intermediates (*Security → FinancialInstrument → Contract → Arrangement → …*). Decide how much of that abstract spine you keep vs. flatten.
- **Restrictions carry real meaning** — much of the actual cardinality/type constraint lives in anonymous restriction classes, not in `domain`/`range`. Ignoring blank nodes loses most of it.
- **Filter by maturity first** — only import `Release`/Production modules unless you want provisional churn.
- **Definitions are gold** — carry `skos:definition` across as doc comments; it's the best documentation you'll get.

### Practical strategy

1. **Reason first, then extract.** Run an OWL reasoner over the loaded graph so inferred `subClassOf` and property attachments are materialized — map the *inferred* model, not just the asserted triples.
2. **Scope aggressively.** Don't convert all of FIBO. Pick a domain (say SEC) plus its FND/Commons dependencies.
3. **Extract an intermediate schema** (classes, attributes, associations, multiplicities, enums, inheritance) as neutral data — *then* emit OO code / `flyn` from that. Don't go OWL→target in one leap; the intermediate is where you enforce your decisions and it's retargetable.
4. **Make the design rules explicit and configurable** (how to resolve multiple inheritance, missing domains, restriction folding) so the transform is repeatable and reviewable.

## Isolating financial products

There is **no dedicated "is-a-financial-product" flag property** in FIBO. You isolate financial products the OWL way — by **class subsumption** against the product hierarchy — not by a marker relation.

### Where "product" lives

- **FND** — `fibo-fnd-pas-pas` (*Products and Services*): the generic `Product` and `Service` classes.
- **FBC** — `fibo-fbc-pas-fpas` (*Financial Products and Services*): `FinancialProduct`, `FinancialService`, etc. `FinancialProduct` is (transitively) a subclass of the FND `Product`.

So the "relation" that isolates them is **`rdfs:subClassOf*`** (transitive subclass) rooted at `fibo-fbc-pas-fpas:FinancialProduct` — every financial product class sits below it. After running a reasoner that closure is materialized, and the set is just "everything `subClassOf` FinancialProduct."

### The important distinction to watch

FIBO deliberately separates three things that beginners lump together:

| Concept | Root class | Meaning |
|---|---|---|
| **Product** | `fibo-fbc-pas-fpas:FinancialProduct` | The thing that is *marketed / offered / sold* |
| **Instrument** | `fibo-fbc-fi-fi:FinancialInstrument` | The tradable thing (a security, etc.) |
| **Contract** | `fibo-fnd-agr-ctr:Contract` | The underlying legal agreement |

A real-world offering is often modeled as all three via different relations (a product *is realized by* an instrument, which *is* a contract). "Isolate financial products" therefore gives a **different set** than "isolate financial instruments." For an OO/`flyn` model you frequently want the **instrument/contract** hierarchies (they carry the structural attributes), with `FinancialProduct` as the commercial/offering wrapper.

### The relations *around* products

The object properties in `fibo-fnd-pas-pas` that connect products to the rest of the graph:

- `offers` / `isOfferedBy` — a provider offers a product
- `provides` / `isProvidedBy` — for services
- `hasProductTerms` and the pricing/`Price` links

These let you walk from a `FinancialServiceProvider` to what it offers, but they don't by themselves *classify* something as a product — membership still comes from the class hierarchy.

## Reading restriction superclasses (subClassOf blank nodes)

When a class like `fibo-der-cr-cds:CreditDefaultSwap` shows up as `subClassOf` **2 named classes and 4 restrictions**, the two named parents give it its place in the taxonomy (a *credit derivative* and a *swap/contract* — "what it is"), while the four restrictions are **anonymous superclasses** (blank nodes of type `owl:Restriction`) that each state a **necessary condition** — "every CreditDefaultSwap must satisfy this." These are the blank-node restrictions that carry the real cardinality/type constraints, and the thing to *fold* into the class rather than turn into a parent.

### Anatomy of one restriction

Each restriction has the same shape — one `onProperty` plus one constraint operator:

```
_:b  a  owl:Restriction ;
     owl:onProperty  <someProperty> ;
     <constraint>    <filler> .
```

The `<constraint>` determines the meaning:

| Constraint predicate | Reads as | OO / flyn meaning |
|---|---|---|
| `owl:someValuesFrom C` | must have **at least one** value of type `C` | association to `C`, multiplicity `[1..*]` |
| `owl:allValuesFrom C` | **if** it has values on this property, they're all `C` | type constraint on the association (no lower bound!) |
| `owl:onClass C` + `owl:qualifiedCardinality n` | **exactly n** values of type `C` | multiplicity `[n]` |
| `owl:minQualifiedCardinality` / `maxQualifiedCardinality` | at least / at most n | `[n..*]` / `[0..n]` |
| `owl:hasValue v` | must be related to the specific individual `v` | a fixed/default value |

A subtle but important point: **`allValuesFrom` alone imposes no existence** (open-world — a class with zero values still satisfies it). Only `someValuesFrom` / `minCardinality ≥ 1` force presence. This decides `[0..1]` vs `[1..1]`.

### What the CDS restrictions encode

For a `CreditDefaultSwap` the four restrictions add the ISDA-shaped essentials that plain `rdfs:domain`/`range` can't express — typically constraints on the properties for its **reference entity / reference obligation**, its **protection buyer** and **protection seller**, and the **credit event(s)** that trigger settlement (and sometimes **notional / premium** terms). Each pins one such property to a type and/or cardinality.

### Folding into the model

The four restrictions are **not** four more parents — collapsing them is the "restriction folding" step. Each becomes an **attribute/association with a multiplicity** on the entity:

- `someValuesFrom X` → association to X, `[1..*]`
- `qualifiedCardinality 1 onClass X` → association to X, `[1]`
- `allValuesFrom X` → association typed X, `[0..*]`

So the rule for such a class is: **named parents → inheritance links; restrictions → typed fields with multiplicities.** To decode a specific one, walk `Class.(rdfs.subClassOf) → ?restriction.(owl.onProperty)` together with `.(owl.someValuesFrom | owl.onClass | owl.qualifiedCardinality)` to recover the property, filler type, and cardinality.

### Worked example — the four `CreditDefaultSwap` restrictions

Named parents: `CreditDerivative` (`fibo-der-drc-bsc`) and `Swap` (`fibo-der-drc-swp`) → inheritance links. The four restrictions decode to:

| onProperty (source module) | Constraint | Filler | Multiplicity | Meaning |
|---|---|---|---|---|
| `hasOccurrence` (`fnd-dt-oc`) | `minQualifiedCardinality 0` | `SettlementAuction` | **`[0..*]`** | *may* have SettlementAuction occurrences |
| `hasContractPrice` (`der-cr-cds`) | `someValuesFrom` | `MonetaryPrice` (`fnd-acc-cur`) | **`[1..*]`** | must have a contract price |
| `hasContractualElement` (`fnd-agr-ctr`) | `someValuesFrom` | `CreditProtectionTerms` | **`[1..*]`** | must carry credit-protection terms |
| `specifies` (`cmns-doc`) | `someValuesFrom` | `TriggeringEvent` | **`[1..*]`** | must specify a triggering (credit) event |

Giving:

```
CreditDefaultSwap  extends  CreditDerivative, Swap
  hasOccurrence          : SettlementAuction      [0..*]   // optional (min 0)
  hasContractPrice       : MonetaryPrice           [1..*]
  hasContractualElement  : CreditProtectionTerms   [1..*]
  specifies              : TriggeringEvent         [1..*]
```

Two lessons from this example:

- **`minQualifiedCardinality 0` is semantically vacuous** — "at least zero" constrains nothing; every individual satisfies it. FIBO uses it to *record that a property/type pairing is meaningful in this context* (a CDS *can* have `SettlementAuction` occurrences) without requiring it. Map it to an **optional `[0..*]` association**, or flag/drop it as documentation-only — it carries no real cardinality.
- **The properties come from four different modules** (`fnd-dt-oc`, local `der-cr-cds`, `fnd-agr-ctr`, `cmns-doc`) — FIBO reuses generic FND/Commons properties (`hasOccurrence`, `hasContractualElement`, `specifies`) and re-scopes them onto a specific class via restrictions, instead of defining local properties with a `domain`. That is why domain-based reattachment alone misses most fields, and the restrictions must be read.

### Worked example — `LimitedLiabilityCompanyMember` (roles + nested restrictions)

A second case, richer than the CDS one: it shows the **role-playing pattern**, a **nested (qualified-on-a-restriction) restriction**, and the "can be" reading of `minQualifiedCardinality 0`.

```xml
<owl:Class rdf:about="&fibo-be-plc-plc;LimitedLiabilityCompanyMember">
    <rdfs:subClassOf rdf:resource="&fibo-be-oac-cpty;DeJureControllingInterestParty"/>
    <rdfs:subClassOf rdf:resource="&fibo-be-oac-cpty;EntityControllingParty"/>
    <rdfs:subClassOf rdf:resource="&fibo-be-oac-opty;EntityOwner"/>
    <rdfs:subClassOf rdf:resource="&cmns-org;OrganizationMember"/>
    <rdfs:subClassOf>
        <owl:Restriction>
            <owl:onProperty rdf:resource="&fibo-be-oac-cpty;isControllingMemberOf"/>
            <owl:onClass>
                <owl:Restriction>
                    <owl:onProperty rdf:resource="&cmns-rlcmp;isPlayedBy"/>
                    <owl:someValuesFrom rdf:resource="&fibo-be-plc-plc;LimitedLiabilityCompany"/>
                </owl:Restriction>
            </owl:onClass>
            <owl:minQualifiedCardinality rdf:datatype="&xsd;nonNegativeInteger">0</owl:minQualifiedCardinality>
        </owl:Restriction>
    </rdfs:subClassOf>
    <rdfs:subClassOf>
        <owl:Restriction>
            <owl:onProperty rdf:resource="&cmns-rlcmp;isPlayedBy"/>
            <owl:onClass rdf:resource="&fibo-be-le-lp;LegallyCompetentNaturalPerson"/>
            <owl:qualifiedCardinality rdf:datatype="&xsd;nonNegativeInteger">1</owl:qualifiedCardinality>
        </owl:Restriction>
    </rdfs:subClassOf>
    <rdfs:subClassOf>
        <owl:Restriction>
            <owl:onProperty rdf:resource="&cmns-rlcmp;isPlayedBy"/>
            <owl:someValuesFrom>
                <owl:Restriction>
                    <owl:onProperty rdf:resource="&cmns-col;isMemberOf"/>
                    <owl:someValuesFrom rdf:resource="&fibo-be-plc-plc;LimitedLiabilityCompany"/>
                </owl:Restriction>
            </owl:someValuesFrom>
        </owl:Restriction>
    </rdfs:subClassOf>
</owl:Class>
```

First, the key insight: this class is a **role**, not a physical thing. The `cmns-rlcmp:isPlayedBy` property is the giveaway — an abstract role *played by* an underlying party. Every restriction describes the person filling the role.

**Named parents (primitive, necessary):** `DeJureControllingInterestParty`, `EntityControllingParty`, `EntityOwner`, `cmns-org:OrganizationMember` → an owner/controller that is a member of an organization. These become inheritance links (or mixins).

**The three restrictions:**

| onProperty | Constraint | Filler | Multiplicity | Reads as |
|---|---|---|---|---|
| `isControllingMemberOf` | `minQualifiedCardinality 0` | *(anon)* `isPlayedBy some LimitedLiabilityCompany` | **`[0..*]`** | *may* be a controlling member of something played by an LLC |
| `isPlayedBy` | `qualifiedCardinality 1` | `LegallyCompetentNaturalPerson` | **`[1..1]`** | played by **exactly one** legally competent natural person |
| `isPlayedBy` | `someValuesFrom` | *(anon)* `isMemberOf some LimitedLiabilityCompany` | **`[1..*]`** | played by someone who **is a member of some** LLC |

Two constraints here are **nested**: the filler is itself an anonymous `owl:Restriction`, not a named class. Restriction 1's `onClass` is "*things that are `isPlayedBy` some `LimitedLiabilityCompany`*"; restriction 3's `someValuesFrom` is "*a player that `isMemberOf` some `LimitedLiabilityCompany`*." When folding, you either introduce the intermediate anonymous type or flatten the path into a compound constraint (`playedBy.isMemberOf → LimitedLiabilityCompany`).

**On `minQualifiedCardinality 0` — it is *not* noise.** Logically it is vacuous ("at least zero" holds for everyone, so a reasoner derives nothing from it and it rules nothing out). But FIBO writes it deliberately to record a **permitted** relationship — it names the property, its qualified range, and that the link is *optional and unbounded*. That is real structure for the object model: it tells you which associations an entity *may* carry. So map it to an **optional `[0..*]` association** ("can be"), don't drop it — separate *logical force* (none) from *modeling intent* (declares an allowed link).

Putting it together:

```
LimitedLiabilityCompanyMember  extends  DeJureControllingInterestParty, EntityControllingParty,
                                        EntityOwner, OrganizationMember
  // role played by:
  playedBy               : LegallyCompetentNaturalPerson   [1..1]   // required, single
  playedBy               : {member of some LimitedLiabilityCompany} [1..*]  // player must belong to an LLC
  isControllingMemberOf  : {played by some LimitedLiabilityCompany} [0..*]  // optional — "can be"
```

Lessons: **`isPlayedBy` marks a role class** — in an OO model you often collapse the role onto the player it points at, or keep it as a first-class role object; the `[1..1] isPlayedBy` is the pivot. And restriction fillers can be **anonymous restrictions**, so the folder must recurse, not assume named classes.

## Faceted classification and class explosion (ISO 10962 / CFI)

The `*-10962` ontologies (e.g. `fibo-sec-eq-10962`) encode **ISO 10962 — the CFI (Classification of Financial Instruments) code**. The CFI code is a 6-character string where each position is an independent **attribute (facet)**, and FIBO enumerates the full code space as classes. The result is a large **combinatorial (faceted) classification**, not a hand-authored taxonomy — e.g. ~220 `*RegisteredShare` classes in the equities ontology.

### What's going on

For equities (category `E`, hence `sec-eq`) the CFI positions are roughly:

| CFI position | Facet | Enumerated values |
|---|---|---|
| 2 — Group | share type | common/ordinary, preferred, convertible, depository receipt, units… |
| 3 | **voting right** | voting, non-voting, restricted-voting, enhanced-voting |
| 4 | **ownership / transfer restriction** | restricted, free |
| 5 | **payment status** | nil-paid, partly-paid, fully-paid |
| 6 | **form** | bearer, **registered**, bearer-or-registered, other |

FIBO turns each attribute *value* into a small class (`NonVotingShare`, `ExchangeablePreferredShare`, `RegisteredSecurity`, …) and each concrete leaf class conjoins one value-class per facet. So `PreferredNonVotingRedeemableExchangeableExtendableFixedIncomeRegisteredShare` is `subClassOf` `ExchangeablePreferredShare`, `ExtendablePreferredShare`, `NonCumulativePreferredShare`, `NonParticipatingPreferredShare`, `NonVotingShare`, `PreferredShareWithFixedRateDividend`, `RegisteredSecurity`. **The multiple inheritance *is* the combination** — that's how OWL expresses a cross-product. The count (~220) is not a clean power-of-two because many combinations are excluded as invalid. The real facet pool is richer than the 6 ISO code positions: FIBO decomposes into many semantic attribute classes in `fibo-sec-eq-eq`, and the `rdfs:label` spells the decomposition out (*"preferred, non-voting, redeemable/exchangeable/extendable, fixed income, registered share"*) — each comma/slash token maps to one parent.

**These are *primitive* classes, not defined classes.** They carry only `rdfs:subClassOf` (`Leaf ⊑ A ⊓ B ⊓ …`, necessary conditions), **not** `owl:equivalentClass`/`owl:intersectionOf` (which would be necessary *and* sufficient). Consequence: **a reasoner will *not* classify an individual into one of these buckets from its facts** — membership must be asserted. The `*-10962` ontology is effectively a **pre-enumerated code list** (one class per valid CFI string), used to tag individuals (`rdfs:isDefinedBy → …/EquityCFIClassificationIndividuals/`).

One genuine constraint does show up as a blank node: a **`rdfs:subClassOf` pointing at an `owl:unionOf`** — a *disjunctive* necessary condition. This is the *"blank nodes Unions — à extraire"* case your flyn count isolates (the 3727-vs-6564 gap), and it reads differently from every other axiom, so it gets its own subsection below.

### Understanding `subClassOf` → `unionOf` (a disjunctive necessary condition)

```xml
<owl:Class rdf:about="&fibo-sec-eq-10962;PreferredEnhancedVotingRedeemableExchangeableFixedIncomeRegisteredShare">
    <rdfs:subClassOf>
        <owl:Class>
            <owl:unionOf rdf:parseType="Collection">
                <rdf:Description rdf:about="&fibo-sec-eq-eq;RedeemablePreferredShare"/>
                <rdf:Description rdf:about="&fibo-sec-eq-eq;RetractablePreferredShare"/>
            </owl:unionOf>
        </owl:Class>
    </rdfs:subClassOf>
    ...
</owl:Class>
```

Read it as an implication over the union placed in the **superclass** position:

```
Leaf ⊑ (RedeemablePreferredShare ⊔ RetractablePreferredShare)
```

i.e. *for every* `x`, if `x` is this leaf then `x` is a `RedeemablePreferredShare` **or** a `RetractablePreferredShare` — at least one, but the axiom does **not** say which. It is the mirror image of the ordinary case: several plain `subClassOf` edges combine with **AND** ("all of them at once"); one `subClassOf` edge whose target is a `unionOf` combines with **OR** ("one of them").

| Axiom | Combinator | Meaning |
|---|---|---|
| several `subClassOf` → named classes | **AND** (`⊓`) | must be *all* of them |
| one `subClassOf` → `owl:unionOf(A,B)` | **OR** (`⊔`) | must be *at least one* of them |
| `owl:intersectionOf` (inside `equivalentClass`) | AND, necessary **+** sufficient | reasoner classifies |

So a leaf with six plain parents *and* this union edge means `P1 ⊓ … ⊓ P6 ⊓ (Redeemable ⊔ Retractable)`. Two cautions: the union sits in the **superclass** slot (right of `subClassOf`), wrapped in an anonymous `owl:Class` — a union in the *subclass* slot would mean the opposite ("all these are kinds of…"); and because it is only a necessary condition (primitive, no `equivalentClass`) a reasoner will neither pick a branch nor classify individuals into the leaf.

**Why FIBO writes it:** the two members are *one facet value spelled two ways* — at this CFI position "redeemable" and "retractable" are alternative forms of the same option, so rather than mint a combined class FIBO says "one of these two." The union *is* the enumerated value.

**Folding for rdf2flyn:** map it to an **enum-valued attribute** whose allowed values are the union members — do **not** turn the union into a parent and do **not** materialize the anonymous `owl:Class` node:

```
redeemability : Redeemability {redeemable, retractable}   // one-of, from the unionOf
```

Extraction walk: `Leaf.(rdfs.subClassOf).$blank`, then `$blank.(owl.unionOf).$members` → emit `$members` as an enum, not as superclasses.

### Why it matters — collapse to enums

This is the **class-explosion-from-orthogonal-facets** antipattern — faithful in OWL, disastrous in an OO/`flyn` model. You do **not** want 220 `Share` classes. Collapse the lattice into **one class + one enum per facet**:

```
EquityShare  (or Share)
  group               : ShareGroup           {common, preferred, convertible, depositoryReceipt, …}
  votingRight         : VotingRight          {voting, nonVoting, restrictedVoting, enhancedVoting}
  transferRestriction : TransferRestriction  {restricted, free}
  paymentStatus       : PaymentStatus        {nilPaid, partlyPaid, fullyPaid}
  form                : ShareForm            {bearer, registered, bearerOrRegistered, other}
```

That turns 220 classes into **1 class + ~5 enums**; each former leaf class becomes a *combination of enum values* (an instance-level fact), not a type. This is likely the single biggest reduction anywhere in FIBO — and because the classes are primitive (no sufficient conditions), there is no reasoning logic to lose by dropping them.

### How to detect it automatically

The classes are *primitive*, so `equivalentClass`/`intersectionOf` is **not** the signal here. Use instead:

- **Whole-ontology signal (strongest):** an `*-10962` ontology, and/or `rdfs:isDefinedBy → …CFIClassificationIndividuals` → treat the **entire ontology as a code list**, emit no classes from it.
- **Label structure:** a comma/slash-separated facet phrase in `rdfs:label` → the tokens *are* the facets; use them to name the enum values.
- **Shared parent pool:** leaves drawn from a bounded set of attribute classes (here in `fibo-sec-eq-eq`), recombined many ways → those parents are facet values.
- **Disjointness:** sibling attribute values pairwise `owl:disjointWith` → that facet → an enum.
- **`subClassOf` → `owl:unionOf`:** a disjunctive necessary condition → an **enum-valued attribute** (one of the union members).

## Events on a contract (closure, payments, deliveries…)

FIBO doesn't hang contract events off the contract as a flat list of fields — it uses a few **layered, reusable patterns**. "Closure, payments, deliveries" fall into three different conceptual buckets: *lifecycle events*, *occurrences*, and *discharge of obligations*.

### 1. The generic "something happened" layer — Occurrences

`fibo-fnd-dt-oc` (Foundations / Date-Time / **Occurrences**) is the base. `Occurrence` is anything that happens at/over a time, linked in via **`hasOccurrence`** — the same property seen on `CreditDefaultSwap` (a `SettlementAuction` is an occurrence). It distinguishes:
- **scheduled/expected** occurrences (`ScheduledOccurrence`, dated occurrences) — a payment *due*, a maturity date;
- **actual** occurrences — the thing that *did* happen.

This is the lowest common denominator for any event.

### 2. The structured lifecycle layer — closure, maturity, termination

`fibo-fnd-arr-lif` (Foundations / **Arrangements / Lifecycles**) models the ordered life of an arrangement/contract as **`Lifecycle` → `LifecycleStage` → `LifecycleEvent`**. This is where **formation, effectiveness, maturity, termination/closure** belong — lifecycle events that move the contract between stages. "Closure" is not a boolean on the contract; it is a `LifecycleEvent` (and/or the transition into a "terminated/closed" stage), typically anchored by a **date property** (effective, maturity, termination date).

### 3. Payments & deliveries — obligations and their discharge

Modeled as **obligations created by the contract, then discharged by an event**:

- A contract has **contractual elements / commitments** (`hasContractualElement`; Commons has `Commitment`) — e.g. an obligation *to pay* or *to deliver*.
- **Payments** are cash flows against those obligations: `PaymentSchedule` / `CashFlow` / interest & principal payments, with monetary amounts from `fibo-fnd-acc-cur` (`MonetaryAmount`/`MonetaryPrice`). Mostly in the debt/securities modules (`fibo-fbc-dae-dbt`, SEC).
- **Deliveries / settlement** are modeled on the settlement side — `Settlement`, delivery-versus-payment, settlement instructions/dates (securities issuance & settlement).

So a payment or delivery = an **occurrence that discharges (performs) an obligation** stated in the contract terms. The event and the obligation are separate objects joined by a relation.

### 4. Full choreography — the Business Process domain

For the actual *process* (corporate actions, issuance, a settlement workflow with steps and triggers), that is the **BP domain** (`fibo-bp-*`) — processes, activities, and events. It is heavier and partly provisional, but it is **in scope here**: it supplies the procedural/temporal choreography that the FND lifecycle + occurrence layers only describe statically. Wire BP processes to the same lifecycle events and occurrences (a BP activity *produces* an occurrence / triggers a `LifecycleEvent`) so the process view and the contract-state view stay consistent rather than duplicated.

### Mapping to the model

Four distinct things — keep them separate:

- **an event log** — `Contract` *has many* `Occurrence`/`Event`, each with a **date** and a **type/category** (enum: payment, delivery, closure, maturity…). "What happened."
- **a schedule** — the *expected* events (scheduled occurrences / payment schedule). "What should happen."
- **obligations** — `Contract` *has many* obligations/commitments, each optionally **discharged by** an event. The link saying *this payment satisfied that obligation*.
- **processes** — BP activities/processes that *drive* the above: an activity triggers a `LifecycleEvent` and emits occurrences. This is where the dynamic behaviour lives.

Practically: a `ContractEvent` (or reused `Occurrence`) entity with `eventDate`, an `eventType` enum, and an optional FK to the obligation it discharges; a separate schedule of expected events; and BP process/activity entities linked to the events they produce. Treat the contract's key dates (effective / maturity / termination / settlement) as **pointers to lifecycle events**, not standalone scalar fields.

Confirm the exact local class names (`LifecycleEvent`, the settlement classes, the payment-schedule classes, the BP activity/event classes) with a flyn walk before wiring them — those are the spots most likely to differ by release.





# flyn requests
**Remark:** These section is manually written.

## Classes
{*.Ontology.$Ontology~T, $IdClass=$Ontology.Class.$Class~T} // 2474 (fibo + cmns)
{*.Ontology.$Ontology~T, ($Ontology.Class.$Class~T).(skos.Property.definition)?.$definition~P?, $definition~X?, $definition=$def_en~P.Langue?.en}	// 2474


{*.Ontology.$Ontology~T, ($Ontology.Class.$Class~T).(rdfs.Property.subClassOf)?.$IdParentClass}		// 6447 (héritage multiple !)
{*.Ontology.$Ontology~T, ($Ontology.Class.$Class~T).(rdfs.Property.subClassOf).$IdParentClass}		// 6404 (différence = Classes sans Parent)
{*.Ontology.$Ontology~T, ($Ontology.Class.$Class~T).(rdfs.Property.subClassOf).($OntoParentClass~T.Class.$ParentClass~T)}	// 3727 (différence = blank nodes)
{*.Ontology.$Ontology~T, ($Ontology.Class.$Class~T).(rdfs.Property.subClassOf).$IdBlankNode~L!}		// 2677

{*.Ontology.$Ontology~T, ($Ontology.Class.$Class~T).(rdfs.Property.subClassOf).$IdBlankNode,	// 325 blank nodes unionOf
//	$IdBlankNode.(rdf.Property.type).($OntoRela~T.$NatureRela~T.$Relation~T),			// tous des owl.Class.Class
	$IdBlankNode.(owl.Property.unionOf).($OntoParentClass~T.Class.$ParentClass~T)		// il y a aussi des unionOf de Blank nodes Restrictions -> voir dans les Properties
}


## Products Instruments and Services
($Ontology~T.Class.$Product~T).(rdfs.Property.subClassOf)§.('fibo-fnd-pas-pas'~T.Class.Product)		// 17	(§ => récursif)
($Ontology~T.Class.$Product~T).(rdfs.Property.subClassOf)§.('fibo-fbc-pas-fpas'~T.Class.FinancialProduct)	// 12
($Ontology~T.Class.$Instrument~T).(rdfs.Property.subClassOf)§.('fibo-fbc-fi-fi'~T.Class.FinancialInstrument)	// 576
($Ontology~T.Class.$Service~T).(rdfs.Property.subClassOf)§.('fibo-fbc-pas-fpas'~T.Class.FinancialService)	// 16


## Properties
{*.Ontology.$Ontology~T, $IdProperty=$Ontology.Property.$Property~T}	// 1170 (fibo + cmns)
{*.Ontology.$Ontology~T, ($Ontology.Property.$Property~T).(skos.Property.definition)?.$definition~P?, $definition~X?, $definition=$def_en~P.Langue?.en}	// 1170

{*.Ontology.$Ontology~T, ($Ontology.Property.$Property~T).(rdfs.Property.subPropertyOf)?.$IdParentProperty} // 1224 (héritage multiple !)
{*.Ontology.$Ontology~T, ($Ontology.Property.$Property~T).(rdfs.Property.subPropertyOf).$IdParentProperty} // 835 (différence = Property sans Parent)
{*.Ontology.$Ontology~T, ($Ontology.Property.$Property~T).(rdfs.Property.subPropertyOf).($OntoParentProperty~T.Property.$ParentProperty~T)} // 835


{*.Ontology.$Ontology~T, ($Ontology.Property.$Property~T).(rdfs.Property.domain).$IdDomaine}	// 548 (domain pas obligatoire)
{*.Ontology.$Ontology~T, ($Ontology.Property.$Property~T).(rdfs.Property.domain).($OntoDomaine~T.Class.$Domaine~T)}	// 533 (que des Class, les autres des blank nodes ci-dessous)
{*.Ontology.$Ontology~T, ($Ontology.Property.$Property~T).(rdfs.Property.domain).$IdBlankNode, $IdBlankNode.(owl.Property.unionOf).($OntoDomaine~T.$NatureDomaine~T.$Domaine~T)}	// 31 Class pour 15 domain

{*.Ontology.$Ontology~T, ($Ontology.Property.$Property~T).(rdfs.Property.range).$IdRange}	// 872
{*.Ontology.$Ontology~T, ($Ontology.Property.$Property~T).(rdfs.Property.range).($OntoRange~T.$NatureRange~T.$Range~T)}	// 860 (649 Class, 211 Datatype)
{*.Ontology.$Ontology~T, ($Ontology.Property.$Property~T).(rdfs.Property.range).$IdBlankNode, $IdBlankNode.(owl.Property.unionOf).($OntoRange~T.$NatureRange~T.$Range~T)}	// 18 Class pour 8 range
{*.Ontology.$Ontology~T, ($Ontology.Property.$Property~T).(rdfs.Property.range).$IdBlankNode, $IdBlankNode.(owl.Property.onDatatype).($OntoRange~T.$NatureRange~T.$Range~T)}	// 4 Datatype pour 4 range (aucun sur FIBO)




{($Ontology~T.Class.$Classe~T).(rdfs.Property.subClassOf).$IdBlankNode~L!,			// 2505
//	$IdBlankNode.(rdf.Property.type).($OntoRela~T.$NatureRela~T.$Relation~T),		// tous des owl.Class.Restriction
	$IdBlankNode.(owl.Property.onProperty).($OntoProp~T.$NatureProp~T.$Property~T)
}

{($Ontology~T.Class.$Classe~T).(rdfs.Property.subClassOf).$IdBlankNode~L!,			// 12
	$IdBlankNode.(owl.Property.unionOf).$IdBlankNode2~L!,
	$IdBlankNode2.(owl.Property.onProperty).($OntoProp~T.$NatureProp~T.$Property~T)
}

$onProperty=owl.Property.onProperty
//$_GenereCodeRequete=Terminal 		// Id

{($Ontology~T.Class.$Classe~T).(rdfs.Property.subClassOf).$IdBlankNode,			// 6453
	$IdBlankNode.(rdf.Property.type).($OntoRela~T.$NatureRela~T.$Relation~T),
	$IdBlankNode.€onProperty?.($OntoProp~T.$NatureProp?~T.$Property~T)
}