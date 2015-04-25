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
<pre>
    :X { :a (1)
       , :b (2)
       }
</pre>
</td>
<td>
<pre>
    :X a sh:Shape ;
       sh:property [ sh:predicate :a ;
                     sh:allowedValues 1
                   ];
       sh:property [ sh:predicate :b ;
                     sh:allowedValues 2
                   ] . 
</pre>
</td>
</tr>