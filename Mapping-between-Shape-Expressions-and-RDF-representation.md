This page contains a mapping between Shape Expression syntax and RDF representation based

<table>
<tr>
<th>Name</th>
<th>Shape Expression</th>
<th>RDF</th>
</tr>
<tr>
<td>Conjunction
</td>
<td>
```turtle
:X { :a (1)
   , :b (2)
   }
```
</td>
<td>
```Turtle
:X a sh:Shape ;
   sh:property [ sh:predicate :a ;
                 sh:allowedValues 1
               ];
   sh:property [ sh:predicate :b ;
                 sh:allowedValues 2
               ] . 
```
</td>
<tr>
<td>Disjunction
</td>
<td>
```turtle
my:UserShape {
  ( foaf:name xsd:string {1,1}
  | foaf:givenName xsd:string
  )
, foaf:mbox sh:IRI 
}
```
</td>
<td>
```Turtle
# shapes (Turtle)
my:UserShape a sh:Shape ;
    sh:choice [
        sh:property [
            sh:predicate foaf:name ;
            sh:valueType xsd:string ;
            sh:minCount 1 ; sh:maxCount 1
        ] ;
    
        sh:property [
            sh:predicate foaf:givenName ;
            sh:valueType xsd:string ;
            sh:minCount 1
        ] ;
    ] ;                                          
    sh:property [
        sh:predicate foaf:mbox ;
        sh:nodeType sh:IRI ;
        sh:minCount 1
    ] .
```
</td>
</tr>