# User guide

ShExcala is an implementation of the Shape Expressions (ShEx) language defined at: [ShEx homepage](http://www.w3.org/2013/ShEx/). You can find more information on the [ShEx Wiki](http://www.w3.org/2001/sw/wiki/ShEx) about the language.

ShExcala is intended to be used as a command line tool. If you want to play with ShEx as a web service, you can use [RDFShape](http://rdfshape.weso.es), which is based on Shexcala, or any other [ShEx implementation](http://www.w3.org/2001/sw/wiki/ShEx#Implementations).

# ShEx Language Extensions

Our implementation of ShEx contains several extensions to the ShEx language.

## Open and closed Shapes

A Shape surrounded by curly braces `{...}` is considered to be open, while a shape surrounded by square brackets `[...]` is considered to be closed. 

An open shape can match a set of triples even if there are other remaining triples. A closed shape can only match if there are no remaining triples. ShEx only considers open shapes.

## Negations 

The syntax `!` represents the negation of an arc or group. 

## Incoming arcs

The syntax `^` represents a constraint over the incoming arcs of a node

## Relations arcs

The syntax `<>` represents a constraint over an arc where the current node is the predicate.


