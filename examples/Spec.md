# Using Target Vocabulary Maps

Prelude:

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

## Basic Shapes

This is simply done using dictionary lookups.

### Reducing FOAF to RDFS

Given:

    <> a foaf:Document ;
        dc:title "A" .

Target:

    {"@vocab": "http://www.w3.org/2000/01/rdf-schema#"}

Expect:

    <> a rdfs:Resource ;
        rdfs:label "A" .

Assuming:

    foaf:Document rdfs:subClassOf rdfs:Resource .
    dc:title rdfs:subPropertyOf rdfs:label .

## Using Varying Granularities

This is about where the expressive power of OWL Full can be reduced to simpler
mappings, resulting in efficient runtime performance when mapping vocabularies
of different granularities, by following what can be entailed.

## A Note on Rolification

Some patterns below define a rolification property used in subproperty chain
axioms. The rolification pattern looks like:

    [ owl:onProperty ?a_X ; owl:hasSelf true ;
      owl:equivalentClass ?X ] .

and means that if a thing is of `rdf:type ?X`, it has a `?a_X` relationship *to
itself*.

This can be used in a subproperty chain axiom as a type qualifying
relationship. That pattern looks like:

    ?shorthand owl:propertyChainAxiom ( ?step ?a_X ?step2 ) .

### Structured Values and Shorthand Properties

Given:

    </instance/a>
        bf:identifiedBy [ a bf:Isbn ; rdf:value "12-3456-789-0" ] .

Target:

    {"@vocab": "http://schema.org/"}

Expect:

    </instance/a>
        schema:isbn "12-3456-789-0" .

Assuming:

    schema:isbn
        owl:propertyChainAxiom ( bf:identifiedBy _:a_Isbn rdf:value ) .

    [ owl:onProperty _:a_Isbn ; owl:hasSelf true ;
      owl:equivalentClass bf:Isbn ] .

### Qualified Relations as Restrictions

Given:

    </work>
        bf:contribution [
                bf:agent </person/a> ;
                bf:role lcrel:ill
            ] .

Target:

    {"@vocab": "http://purl.org/dc/terms/"}

Expect:

    </work>
        lcrel:ill </person/a> ;
        dc:contributor </person/a> .

Assuming:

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

### Events as Qualified Relationships

Given:

    </instance/a>
        bf:provisionActivity [ a bf:Publication ;
                bf:agent </org/a> ;
                bf:date "2017" ] .

Target:

    {"@vocab": "http://schema.org/"}

Expect:

    </instance/a>
        schema:publisher </org/a> ;
        schema:datePublished "2017" .

Assuming:

    schema:datePublished
        rdfs:subPropertyOf dc:issued ;
        owl:propertyChainAxiom ( bf:provisionActivity _:a_Publication bf:date ) .

    dc:publisher
        owl:equivalentProperty schema:publisher ;
        owl:propertyChainAxiom ( bf:provisionActivity _:a_Publication bf:agent ) .

    [ owl:onProperty _:a_Publication ; owl:hasSelf true ;
      owl:equivalentClass bf:Publication ] .

