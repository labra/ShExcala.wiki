Examples comparing ShEx compact syntax with SHACL
=================================================

Example: items that must have two codes, one with two digits and the other that starts with an uppercase letter.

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
