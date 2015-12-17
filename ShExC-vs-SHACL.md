# Examples comparing ShEx compact syntax with SHACL

This page contains some examples comparing ShExC with SHACL. 

## Contents
* [Simple shapes](#user-content-SimpleShapes)
* [Optionals with fixed values](#user-content-OptionalsWithFixedValues)
* [Groupings and cardinalities](#user-content-ExampleGroupingsCardinalities)
* [Repeated properties](#user-content-RepeatedPropertyCodes)
* [Exclusive Or](#user-content-ExclusiveOr)
* [WebIndex data](#user-content-WebIndex)

## <a name="SimpleShapes">Example</a>: Simple shapes

Example: a `:Item` has a `rdfs:label` with value `xsd:string` and an `:code` with value `xsd:integer`

    :Item {
       rdfs:label xsd:string,
       :code xsd:integer
    }

In SHACL

    :Item 
       a sh:Shape ;
       sh:property [
     	  sh:predicate rdfs:label ;
     	  sh:datatype xsd:string ;
     	  sh:minCount 1 ;
     	  sh:maxCount 1 ;
     	] ;
       sh:property [
     	  sh:predicate :code ;
     	  sh:datatype xsd:integer ;
     	  sh:minCount 1 ;
     	  sh:maxCount 1 ;
     	] .

## <a name="OptionalsWithFixedValues">Example</a>: Optionals with Fixed values

Example: a `<UserShape` has a `rdfs:label` with value `xsd:string` and an optional property `ex:role` which in case that appears must have value `ex:User`.

    <UserShape> {
       rdfs:label xsd:string,
       ex:role ( ex:User ) ?
    }

In SHACL the following code doesn't work:

    :UserShape
       a sh:Shape ;
       sh:property [
            sh:predicate rdfs:label ;
            sh:datatype xsd:string ;
            sh:minCount 1 ;
            sh:maxCount 1 ;
        ] ;
        sh:property [
            sh:predicate :role ;
            sh:hasValue :User ;
            sh:minCount 0 ;
            sh:maxCount 1 ;
        ]    .

It can be defined using `filterShape` as:

    :UserShape
       a sh:Shape ;
       sh:property [
            sh:predicate rdfs:label ;
            sh:datatype xsd:string ;
            sh:minCount 1 ;
            sh:maxCount 1 ;
        ] ; 
        sh:property [
            sh:predicate :role ;
            sh:hasValue :User ;
            sh:filterShape [
                sh:property [
                    sh:predicate :role ;
                    sh:minCount 1 ;
                ]
            ] ;        
    	    sh:maxCount 1 ;
        ]    .

Another solution is to use `OrConstraint` as:

    :UserShape a sh:Shape ;
      sh:property [
    	  sh:predicate rdfs:label ;
    	  sh:datatype xsd:string ;
    	  sh:minCount 1 ;
    	  sh:maxCount 1 ;
    	] ;
      sh:constraint [
       a sh:OrConstraint ;
       sh:shapes (
        [ a sh:Shape ;
      	  sh:property [
     	   sh:predicate :role ;
     	   sh:maxCount 0
     	  ]
    	]
    	[ a sh:Shape ;
    	 sh:property [
          sh:predicate :role ;
    	  sh:hasValue :User ;
    	  sh:minCount 1 ;
    	  sh:maxCount 1 ;
    	 ]
    	]
       )
      ] 
    .
You can [Run example in ShEx](http://goo.gl/HBnfj3)

## <a name="ExampleGroupingsCardinalities">Example</a>: Groupings and cardinalities

The following example defines a `<Parent>` shape as nodes that the one or more combination of properties `:hasSon` with any value and `:sonBirthDate` with `xsd:date` value. 

    <Parent> {
      ( :hasSon ., 
        :sonBirthDate xsd:date ) +
    }

Is it possible to represent it in SHACL? See [Issue-57](http://www.w3.org/2014/data-shapes/track/issues/57)

You can [Run the example in ShEx](http://goo.gl/5syrbI)

## <a name="RepeatedPropertyCodes">Repeated properties: two codes</a> 

Define items that must have two codes, one with two digits and the other that starts with an uppercase letter.

ShExC:

    <item> {
     :code xsd:string PATTERN "\\d{2}", 
     :code xsd:string PATTERN "^[A-Z]"
    }

SHACL:

    :ItemShape
    	a sh:Shape ;
    	sh:scopeClass :Item ;
    	sh:property [
    		sh:predicate :code ;
    		sh:qualifiedMinCount 1 ;
    		sh:qualifiedValueShape [ 
    		 sh:constraint [ sh:pattern "^[A-Z]" ;] ]
    	] ;
    	sh:property [
    		sh:predicate :code ;
    		sh:qualifiedMinCount 1 ;
    		sh:qualifiedValueShape [
    		 sh:constraint [ sh:pattern "\\d{2}" ; ]
    		]
    	] ;
    	sh:property [
    	   sh:predicate :code ;
    	   sh:minCount 2 ;
    	   sh:maxCount 2
    	]
    .

## <a name="ExclusiveOr">Example</a>: Exclusive Or

An `:Item` shape must have a property `rdf:type` with value `:Item` and either `:source` with an IRI or a `:computation` with a value of shape `:Computation`.

In ShEx:

     :Item {
       a (:Item), 
       ( :source IRI 
       | :computation @:Computation 
       )
     }

     :Computation { a (:Computation) }

In SHACL:

     :Item a sh:Shape ;
      sh:property [
       sh:predicate rdf:type ;
       sh:hasValue :Item ;
       sh:minCount 1 ;
       sh:maxCount 1
      ] ;
      sh:constraint [
      a sh:OrConstraint ;
      sh:shapes (
     	[ sh:property [
     	  sh:predicate :source ;
     	  sh:nodeKind sh:IRI ;
     	  sh:minCount 1 ;
     	  sh:maxCount 1 ;
     	]]
     	[ sh:property [
     	  sh:predicate :computation ;
     	  sh:valueShape :Computation ;
     	  sh:minCount 1 ;
     	  sh:maxCount 1 ;
     	]]
       ) 
      ] ;
      sh:constraint [
       a sh:NotConstraint ;
       sh:shape [ 
       sh:constraint [
       a sh:AndConstraint ;
       sh:shapes (
        [ sh:property [
     	  sh:predicate :source ;
     	  sh:nodeKind sh:IRI ;
     	  sh:minCount 1 ;
     	  sh:maxCount 1 
        ]]
        [ sh:property [
     	  sh:predicate :computation ;
     	  sh:valueShape :Computation ;
     	  sh:minCount 1 ;
     	  sh:maxCount 1 ;
     	]
        ] 
       )
       ]
       ]
      ] 
     .
     
     :Computation a sh:Shape ;
      sh:property [
       sh:predicate rdf:type ;
       sh:hasValue :Computation ;
       sh:minCount 1 ;
       sh:maxCount 1
     ] .
 

## <a name="WebIndex">WebIndex data model</a> 

The following paper contains a more detailed comparison between ShEx and SHACL applied to describe the contents of a real data portal

* Validating and Describing Linked Data Portals using Shapes, by Jose Emilio Labra Gayo, Eric Prud'hommeaux, Harold Solbrig, Iovka Boneva. Draft under review, submitted to Semantic Web Journal. [PDF](http://www.semantic-web-journal.net/system/files/swj1260.pdf)
* [Schema in ShEx](https://github.com/labra/wiGen/blob/master/schemas/webindex.shex) 
* [Schema in SHACL](https://github.com/labra/wiGen/blob/master/schemas/webindexShapes.ttl)