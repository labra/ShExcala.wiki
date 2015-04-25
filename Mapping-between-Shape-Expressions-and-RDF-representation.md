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
</tr>