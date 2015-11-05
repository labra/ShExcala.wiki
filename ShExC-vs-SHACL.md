# Examples comparing ShEx compact syntax with SHACL

## Contents
* [[Groupings and cardinalities|#ExampleGroupingsCardinalities]]
* [[Repeated properties|#RepeatedPropertyCodes]]


## <a name="ExampleGroupingsCardinalities">Example</a>: Groupings and cardinalities

    <Parent> {
      ( :hasSon :., :sonBirthDate xsd:date ) +
    }

Is it possible to represent it in SHACL? See [Issue-57](http://www.w3.org/2014/data-shapes/track/issues/57)

## <a name="RepeatedPropertyCodes">Repeated properties: two codes</a> items that must have two codes, one with two digits and the other that starts with an uppercase letter.

ShExC:

    <item> {
     :code PATTERN "\d{2}", :code PATTERN "^[A-Z]"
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
