# rdf2flyn

Conversion de fichiers RDF/OWL en flyn.

## Conversion

Script flyn de conversion d'un fichier rdf/owl en flyn : `Site\gntrx-dev\Batch\convertit RDF.flyn`
— à modifier manuellement pour chaque fichier.

Pour convertir plusieurs fichiers en Batch, utiliser :

```flyn
(Interpreteur.Maj.soumet)%{Ontologie, CheminFichier, Commit}
    ^{Genaitrix, 'Batch/convertitTout RDF.flyn', 1}     // tous les fichiers RDF standard et BFO
    ^{Genaitrix, 'Batch/convertitTout OMG.flyn', 1}     // tous les OMG prérequis de FIBO
    ^{Genaitrix, 'Batch/convertitTout FIBO.flyn', 1}    // tout FIBO
```

> **Attention** : des modifications manuelles sont parfois à réaliser :
>
> - Pour les fichiers RDF standard, il y a des références croisées alors que flyn a besoin de déclarer les ressources avant de les utiliser
>   → voir plus bas les ajouts manuels à faire en entête des fichiers générés
> - Dans `owl.flyn`, les datatypes `real` et `rational` sont rajoutés manuellement en fin de fichier. Ce sont des mots réservés d'owl non déclarés dans `owl.rdf`
> - Le fichier FIBO `ACTUSTaxonomy.rdf` utilise `skos:isNarrowerThan` qui n'existe pas
>   → `isNarrowerThan` remplacé par `broader` dans le généré flyn : `fibo-actus-acv.flyn`

## Le convertisseur

Source PHP du Convertisseur : `Site\commun\Convertisseur\Flynn\Ontologie-Rdf2flyn.Script.php`

Exemple de conversion du fichier `foaf.rdf` → `foaf.flyn`

### 1) Principe de conversion pour la définition

```xml
<rdfs:Class rdf:about="http://xmlns.com/foaf/0.1/Document">
```

devient

```flyn
foaf.Class.Document
```

### 2) Pour l'utilisation, c'est moins évident

Dans l'exemple ci-dessous, on ne sait pas quelle est la relation de owl à `Thing` car elle est définie dans un autre fichier :

```xml
<rdfs:range rdf:resource="http://www.w3.org/2002/07/owl#Thing"/>
```

Pour que le convertisseur n'ait pas à s'en soucier, on procède en 2 temps :

- En entête de fichier, chargement de toutes les Id des liens de noeud owl dans des variables par l'inférence :

  ```flyn
  {$id=owl.$type~T.$nom~T, $owl[€nom]=€id}
  ```

  On ne retient pas `$type`, et il pourrait en théorie y avoir des doublons sur `$nom`, mais comme les liens de owl viennent aussi d'une migration depuis rdf/owl, ça prévient cette possibilité.

- Ensuite lors de l'utilisation, on convertit le `rdfs:range` plus haut en :

  ```flyn
  xxx.€rdfs[range].€owl[Thing]
  ```

## Chargement des fichiers convertis

Script de chargement des fichiers convertis (normalement lancé à l'installation) :

```flyn
(Interpreteur.Maj.soumet)%{Ontologie, CheminFichier, Commit}
    // crée une ontologie nommée BFO et charge BFO et les fichiers RDF nécessaires dedans
    ^{Genaitrix, 'Batch/rdf2flyn/peuple Ontologie BFO.flyn', 1}
    // idem pour FIBO : charge RDF (seulement les fichiers nécessaires), OMG, les déclarations GLEIF, FIBO
    ^{Genaitrix, 'Batch/rdf2flyn/peuple Ontologie FIBO.flyn', 1}
```

---

## RDF — fichiers communs

Fichiers communs regroupés dans RDF :

| Fichier | Contenu |
|---------|---------|
| `rdf-rdfs.flyn` | rdf et rdfs regroupés en 1 seul fichier car de nombreuses références croisées entre les 2 |
| `xsd.flyn` | conversion du fichier `xsd.rdf` généré par LLM à partir des datatype et property les plus courants |
| `bfo.flyn` | conversion de `bfo.owl` en version 1.1 |

### Ordre de chargement des fichiers de RDF

| Niveau | Fichier | Dépendances | Ajouts manuels dans le fichier généré |
|:---:|---|---|---|
| 1 | rdf+rdfs | rdfs, rdf | `dc[description, date, title]`, `owl[Ontology]` |
| 2 | dc | rdf, rdfs | `dcterms[title, publisher, modified, description, issued]`, `skos[note]` |
| 3 | xsd | rdf, rdfs | `dcterms[title, publisher]` |
| 3 | dcterms | rdf, rdfs, dc | `foaf[maker]`, `skos[note]`, `dcam[VocabularyEncodingScheme]` |
| 4 | dcam | rdf, rdfs, dcterms | |
| 5 | owl | rdf, rdfs, dc, xsd | `grddl[namespaceTransformation]` |
| 6 | skos | rdf, rdfs, dcterms, owl | |
| 7 | geo | rdf, rdfs, dc | `foaf[based_near]` |
| 7 | bfo | rdf, rdfs, dc, owl, skos | |
| 8 | foaf | rdf, rdfs, dc, owl, dcterms, skos, geo | `vs[term_status]`, `schema[Person, CreativeWork, ImageObject]`, `pim[contact]` |
| 9 | schema | rdf, rdfs, owl, dcterms, skos, foaf | |
| 10 | gn (geonames) | rdf, rdfs, xsd, dcterms, owl, skos, geo, foaf, schema, adms, cc, vann (manquent les 3 derniers) | |

### Script de chargement

```flyn
(Interpreteur.Maj.soumet)%{Ontologie, CheminFichier, Commit}
    // crée une ontologie nommée BFO et charge BFO et les fichiers RDF nécessaires dedans
    ^{Genaitrix, 'Batch/rdf2flyn/peuple Ontologie BFO.flyn', 1}
```

---

## Ontologies OMG (Object Management Group)

**Prérequis** : les namespaces externes rdf, rdfs, owl, dcterms, xsd, skos et geo doivent déjà être chargés (batch RDF).

Le graphe de dépendances OMG est acyclique : aucune référence croisée, donc **aucun ajout manuel** n'est nécessaire.

Deux familles indépendantes : **CMNS** (Commons) et **LCC** (Languages & Countries Codes) ; `sm` (SpecificationMetadata) est la racine de LCC.

### Correction manuelle

Dans `QuantitiesAndUnits.rdf`, manifestement une erreur :

```xml
<dct:license rdf:datatype="&xsd;anyURI">Copyright (c) 2011-2024 Thematix Partners LLC...
```

Corrigé dans le fichier rdf source en :

```xml
<dct:license>Copyright (c) 2011-2024 Thematix Partners LLC...
```

### Ordre de chargement des fichiers de OMG

Pas d'ajout manuel.

| Niveau | Fichier | Dépendances OMG internes |
|:---:|---|---|
| 1 | sm | – (externes seulement) |
| 1 | cmns-av | – (externes seulement) |
| 2 | cmns-abt | cmns-av |
| 2 | cmns-txt | cmns-av |
| 2 | cmns-dt | cmns-av |
| 2 | lcc-lr | sm |
| 3 | cmns-col | cmns-av, cmns-txt |
| 3 | cmns-dsg | cmns-av, cmns-txt |
| 3 | cmns-mdt | cmns-av, cmns-dt |
| 3 | lcc-cr | sm, lcc-lr |
| 4 | cmns-cls | cmns-av, cmns-col, cmns-dsg |
| 4 | cmns-cds | cmns-av, cmns-col, cmns-dsg |
| 4 | cmns-doc | cmns-av, cmns-col |
| 4 | cmns-id | cmns-av, cmns-col, cmns-dsg |
| 4 | cmns-cxtdsg | cmns-av, cmns-dsg, cmns-dt |
| 4 | lcc-3166-1 | sm, lcc-lr, lcc-cr |
| 5 | cmns-rlcmp | cmns-av, cmns-col, cmns-cxtdsg |
| 5 | cmns-cxtid | cmns-av, cmns-cds, cmns-col, cmns-cxtdsg, cmns-id |
| 5 | cmns-qtu | cmns-av, cmns-cls, cmns-col, cmns-cxtdsg, cmns-doc, cmns-dsg |
| 5 | cmns-lang | cmns-av, cmns-cds, cmns-col, cmns-cxtdsg, cmns-dsg, cmns-id |
| 5 | cmns-strcol | cmns-av, cmns-cls, cmns-col, cmns-doc, cmns-dsg, cmns-dt |
| 5 | lcc-3166-2-us | sm, lcc-lr, lcc-cr, lcc-3166-1 |
| 5 | lcc-3166-2-ca | sm, lcc-lr, lcc-cr, lcc-3166-1 |
| 5 | lcc-3166-2-gb | sm, lcc-lr, lcc-cr, lcc-3166-1 |
| 5 | lcc-3166-2-mx | sm, lcc-lr, lcc-cr, lcc-3166-1 |
| 6 | cmns-loc | cmns-av, cmns-cds, cmns-cls, cmns-col, cmns-dsg, cmns-id, cmns-qtu, cmns-txt (+geo) |
| 6 | cmns-pts | cmns-av, cmns-cxtdsg, cmns-dsg, cmns-dt, cmns-rlcmp |
| 7 | cmns-org | cmns-av, cmns-cls, cmns-col, cmns-cxtdsg, cmns-dsg, cmns-id, cmns-loc, cmns-pts, cmns-rlcmp |
| 8 | cmns-bauth | cmns-av, cmns-cxtdsg, cmns-org, cmns-pts, cmns-rlcmp |
| 9 | cmns-rga | cmns-av, cmns-bauth, cmns-cxtdsg, cmns-doc, cmns-id, cmns-loc, cmns-org, cmns-pts |
| 9 | cmns-ra | cmns-av, cmns-bauth, cmns-col, cmns-cxtid, cmns-doc, cmns-dt, cmns-id, cmns-org, cmns-pts, cmns-rlcmp |
| 10 | cmns-sfc | cmns-av, cmns-cxtdsg, cmns-cxtid, cmns-id, cmns-loc, cmns-org, cmns-rga |

---

## Ontologies FIBO (Financial Industry Business Ontology)

**Prérequis** :

- OMG doit être entièrement chargé avant FIBO (namespaces `cmns-*` et `lcc-*` utilisés massivement), ainsi que les namespaces externes rdf, rdfs, owl, dcterms, skos, xsd (batch RDF).
- `gleif-L1-data` : namespace utilisé par 8 fichiers (fibo-fbc-fct-mkti, -cra, -ireg, -cajrga, -eurga, -usjrga, fibo-exmp-le-djiac, fibo-exmp-le-finst).
  Le fichier de déclarations a été créé manuellement : `GLEIF/gleif-L1-data.flyn`, à charger avant FIBO.

Le graphe FIBO (220 fichiers) est **acyclique** : aucune référence croisée cyclique → il suffit de respecter l'ordre par niveaux ci-dessous. À l'intérieur d'un même niveau, l'ordre des fichiers est libre (leurs dépendances sont toutes dans les niveaux précédents).

### Corrections manuelles

**1. `ACTUSTaxonomy.rdf`** — la ressource `skos:isNarrowerThan` est utilisée alors qu'elle n'existe pas dans skos.
Dans le fichier converti `fibo-actus-acv.flyn`, `€skos[isNarrowerThan]` est remplacé manuellement par `€skos[broader]`.
Voir <https://www.w3.org/TR/skos-reference/#mapping> pour le sens de `broader`.

**2. `EXMP/LegalEntities/DowJonesIndustrialAverageExecutives`** — manifestement une faute de frappe :

```xml
<cmns-dt:hasWndDate rdf:resource="&fibo-exmp-le-djiaex;TimCookRetirementDate"/>
```

Corrigé dans le fichier rdf source en :

```xml
<cmns-dt:hasEndDate rdf:resource="&fibo-exmp-le-djiaex;TimCookRetirementDate"/>
```

**3. `EXMP/LegalEntities/FinancialInstitutionExamples`** — 38 appels à la property `isRegulatedBy` : 37 avec `cmns-rlcmp:` (n'existe pas) et 1 avec `cmns-rga:` (ok).

```xml
<cmns-rlcmp:isRegulatedBy rdf:resource="&fibo-fbc-fct-eurga;EuropeanBankingAuthorityRegulator"/>
```

Corrigé dans le fichier rdf source en :

```xml
<cmns-rga:isRegulatedBy rdf:resource="&fibo-fbc-fct-eurga;EuropeanBankingAuthorityRegulator"/>
```

**4. `ACTUSContractTermMapping.rdf`** — un lien est fait avec `fibo-actus-act:ACTUSContractTerm-CNTRL` qui n'existe pas :

```xml
<owl:NamedIndividual rdf:about="&fibo-actus-act;ACTUSContractTerm-CNTRL">
```

Cf. le commentaire en dessous : *Note that liability is not defined in FIBO which is a gap and should be added in parallel with asset.*
Déclaration ajoutée manuellement dans le généré flyn `fibo-actus-actm.flyn` :

```flyn
// rajouté manuellement car déclaration manquante dans le fichier
$fibo_actus_act[€_Lie]='fibo-actus-act'~T.Individual.'ACTUSContractTerm-CNTRL'~T
```

### Ordre de chargement des fichiers de FIBO

26 niveaux, 220 namespaces. Le préfixe `fibo-` est omis pour les `fibo-*`.

| Niv. | Fichiers |
|:---:|---|
| 0 | fnd-utl-av, prod |
| 1 | actus-acv, actus-mod, be-fct-mod, be-fct-pub, be-ge-mod, be-le-mod, be-oac-mod, be-plc-mod, be-ptr-mod, be-sps-mod, be-tr-mod, bp-iss-mod, bp-prc-mod, cae-ce-mod, der-cr-mod, der-drc-mod, der-rat-mod, der-sbd-mod, exmp-le-mod, exmp-sec-mod, fbc-dae-mod, fbc-fct-mod, fbc-fi-mod, fbc-pas-mod, fnd-aap-mod, fnd-acc-mod, fnd-agr-mod, fnd-arr-arr, fnd-arr-doc, fnd-arr-mod, fnd-dt-fd, fnd-dt-mod, fnd-gao-mod, fnd-law-cor, fnd-law-mod, fnd-oac-mod, fnd-org-mod, fnd-pas-mod, fnd-plc-mod, fnd-pty-mod, fnd-rel-mod, fnd-rel-rel, fnd-txn-mod, fnd-utl-mod, ind-ei-mod, ind-fx-mod, ind-ind-mod, ind-ir-mod, ind-mkt-mod, loan-ln-mod, loan-reln-mod, loan-spc-mod, md-civx-mod, md-dbtx-mod, md-derx-mod, md-temx-mod, sec-dbt-mod, sec-eq-mod, sec-fnd-mod, sec-sec-mod |
| 2 | actus-act, be-mod, bp-mod, cae-mod, der-mod, exmp-mod, fbc-mod, fnd-acc-cur, fnd-agr-agr, fnd-arr-cls, fnd-arr-id, fnd-dt-bd, fnd-dt-oc, fnd-mod, ind-mod, loan-mod, md-mod, sec-mod |
| 3 | fbc-fct-bc, fnd-acc-4217, fnd-acc-csf, fnd-arr-lif, fnd-arr-rep, fnd-gao-obj, fnd-plc-adr, sec-sec-sch, spec |
| 4 | fbc-fct-bci, fnd-plc-uspsa, fnd-plc-uspsai, fnd-plc-vrt, fnd-pty-pty, fnd-utl-alx |
| 5 | fnd-aap-ppl, ind-ind-ind |
| 6 | fnd-agr-ctr, fnd-org-fm |
| 7 | fnd-law-lcap |
| 8 | be-le-lp, fnd-oac-ctl, fnd-oac-own |
| 9 | be-le-fbo, fbc-fct-rga, fnd-arr-asmt, fnd-oac-oac |
| 10 | be-fct-fct, be-le-cb, be-le-lei, be-tr-tr, fbc-fct-eufseind, fnd-arr-rt, fnd-plc-rp |
| 11 | be-oac-opty, fbc-fct-breg, fnd-pas-pas |
| 12 | be-oac-cown, be-oac-cpty, be-sps-sps, fbc-pas-fpas, fnd-pas-psch |
| 13 | be-oac-cctl, be-ptr-ptr, fbc-dae-dbt, fbc-fct-mkt |
| 14 | be-oac-exec, der-drc-ma, fbc-dae-cre, fbc-fct-mkti, fbc-fi-fi, ind-ir-ir |
| 15 | be-ge-ge, be-plc-plc, cae-ce-act, fbc-fi-ip, sec-dbt-ex, sec-sec-cls |
| 16 | be-ge-caj, be-ge-casj, be-ge-cbj, be-ge-ctlaj, be-ge-easj, be-ge-eeuj, be-ge-mxj, be-ge-neuj, be-ge-saj, be-ge-sasj, be-ge-seasj, be-ge-seuj, be-ge-ukj, be-ge-usj, be-ge-wasj, be-ge-weuj, fbc-dae-gty, fbc-fct-fse, fbc-fi-stl, ind-ei-ei |
| 17 | be-ge-euj, fbc-fct-cafse, fbc-fct-cra, fbc-fct-eufse, fbc-fct-ireg, fbc-fct-usfse, fbc-pas-caa, ind-ei-caei, ind-ei-usei, ind-fx-fx, sec-sec-bsk, sec-sec-iss, sec-sec-pls |
| 18 | fbc-fct-cajrga, fbc-fct-eurga, fbc-fct-usjrga, loan-ln-ln, sec-dbt-dbti, sec-sec-lst |
| 19 | der-drc-bsc, exmp-le-djiac, exmp-le-mktex, ind-ir-mdp, loan-reln-mtg, loan-spc-com, loan-spc-stu, sec-dbt-pbs, sec-dbt-tstd, sec-eq-eq, sec-sec-id, sec-sec-rst |
| 20 | der-rtd-rtd, exmp-le-djiaex, ind-ir-cm, ind-mkt-bas, loan-spc-cns, loan-spc-grn, sec-dbt-bnd, sec-dbt-dln, sec-eq-10962, sec-fund-fund, sec-sec-eurst, sec-sec-idind, sec-sec-usrst |
| 21 | der-drc-swp, der-sbd-sbd, loan-spc-crd, sec-eq-dr |
| 22 | der-cr-cds, der-drc-opt, der-drc-str, der-drc-swpind, der-rtd-irswp, der-sbd-eqs, exmp-le-finst, sec-dbt-abs |
| 23 | actus-actm, der-drc-exo, der-drc-ff |
| 24 | der-drc-comm, der-drc-cur |
| 25 | der-drc-raw |

### Script de chargement de FIBO

```flyn
// crée l'ontologie FIBO si elle n'existe pas
(Interpreteur.Maj.soumet)%{Ontologie, CheminFichier, Commit}
    // Charge RDF (seulement les fichiers nécessaires), OMG, les déclarations GLEIF, FIBO
    ^{Genaitrix, 'Batch/rdf2flyn/peuple Ontologie FIBO.flyn', 1}
```
