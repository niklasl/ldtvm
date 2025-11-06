# Patterns of Target Vocabulary Maps

## Introduction

This is a set of examples, defining RDFS and OWL patterns whose rules
(expressed as ontology axioms) may be precomputed with a target vocabulary in
mind, to produce a simpler set of mappings (the target vocabulary map), from
source terms or patterns to target terms.

The goal is efficient runtime performance when mapping vocabularies, including
those of different granularities.

## Common Conventions

Prelude:
```turtle
prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#>
prefix owl: <http://www.w3.org/2002/07/owl#>
prefix skos: <http://www.w3.org/2004/02/skos/core#>
prefix dc: <http://purl.org/dc/terms/>
prefix foaf: <http://xmlns.com/foaf/0.1/>
prefix schema: <http://schema.org/>
prefix bf: <http://id.loc.gov/ontologies/bibframe/>
prefix lcrel: <http://id.loc.gov/vocabulary/relators/>

base <http://example.org/>
```
### A Note on Rolification

Some patterns below define a rolification property used in subproperty chain
axioms. The rolification pattern looks like:
```sparql
[ owl:onProperty ?a_X ; owl:hasSelf true ]
  owl:equivalentClass ?X .
```
and means that if a thing is of `rdf:type ?X`, it has a `?a_X` relationship *to
itself*.

This can be used in a subproperty chain axiom as a type qualifying
relationship. That pattern looks like:
```sparql
?shorthand owl:propertyChainAxiom ( ?step ?a_X ?step2 ) .
```

## Basic Shapes

These patterns can be reduced to dictionary lookups, with source and target
terms as respective keys and values.

### Reducing FOAF to RDFS

Given:
```turtle
<> a foaf:Document ;
    dc:title "A" .
```
Target:
```jsonld
{"@vocab": "http://www.w3.org/2000/01/rdf-schema#"}
```
Expect:
```turtle
<> a rdfs:Resource ;
    rdfs:label "A" .
```
Assuming:
```turtle
foaf:Document rdfs:subClassOf rdfs:Resource .
dc:title rdfs:subPropertyOf rdfs:label .
```
## Using Varying Granularities

These patterns use more of the expressive power of OWL Full, but can still be
reduced to simpler mappings.

### Structured Values and Shorthand Properties

Given:
```turtle
</instance/a>
    bf:identifiedBy [ a bf:Isbn ; rdf:value "12-3456-789-0" ] .
```
Target:
```jsonld
{"@vocab": "http://schema.org/"}
```
Expect:
```turtle
</instance/a>
    schema:isbn "12-3456-789-0" .
```
Assuming:
```turtle
schema:isbn
    owl:propertyChainAxiom ( bf:identifiedBy _:a_Isbn rdf:value ) .

[ owl:onProperty _:a_Isbn ; owl:hasSelf true ]
  owl:equivalentClass bf:Isbn .
```
### Qualified Relations as Restrictions

Given:
```turtle
</work>
    bf:contribution [
            bf:agent </person/a> ;
            bf:role lcrel:ill
        ] .
```
Target:
```jsonld
{"@vocab": "http://purl.org/dc/terms/"}
```
Expect:
```turtle
</work>
    lcrel:ill </person/a> ;
    dc:contributor </person/a> .
```
Assuming:
```turtle
bf:Contribution
    rdfs:subClassOf [ owl:onProperty bf:role ;
                      owl:hasValue dc:contributor ] .

bf:contribution
    rdfs:range bf:Contribution ;
    rdfs:subPropertyOf rdf:type .

bf:role
    rdfs:domain bf:Contribution ;
    rdfs:subPropertyOf owl:onProperty .

bf:agent
    rdfs:domain bf:Contribution ;
    rdfs:subPropertyOf owl:hasValue .

lcrel:ill
    rdfs:subPropertyOf dc:contributor .
```
### Events as Qualified Relationships

Given:
```turtle
</instance/a>
    bf:provisionActivity [ a bf:Publication ;
            bf:agent </org/a> ;
            bf:date "2017" ] .
```
Target:
```jsonld
{"@vocab": "http://schema.org/"}
```
Expect:
```turtle
</instance/a>
    schema:publisher </org/a> ;
    schema:datePublished "2017" .
```
Assuming:
```turtle
schema:datePublished
    rdfs:subPropertyOf dc:issued ;
    owl:propertyChainAxiom ( bf:provisionActivity _:a_Publication bf:date ) .

dc:publisher
    owl:equivalentProperty schema:publisher ;
    owl:propertyChainAxiom ( bf:provisionActivity _:a_Publication bf:agent ) .

[ owl:onProperty _:a_Publication ; owl:hasSelf true ]
  owl:equivalentClass bf:Publication .
```
