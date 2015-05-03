# ShExcala documentation

## Usage

ShExcala can be used in the following ways:

* As a standalone command line tool. The binaries include a .zip or .tgz file. Once decompressed, it contains an executable file at folder bin which can be used to execute the tool.

* As a Jar library. Given that it has been implemented as a Scala library, it can be invoked from any JVM lanuage like Scala or Java. The Jars are published in [BinTray](https://bintray.com/weso/weso-releases/shExcala/view)

## Validate a Turtle file

ShExcala can be used as a command line tool to validate RDF graphs against schema files (using ShEx language). Example:

```
shexcala --schema schema.shex --data file.ttl --node iri
```

## Example

A simple schema file `schema.shex` can be:

```
prefix :     <http://example.org/>
prefix foaf: <http://xmlns.com/foaf/0.1/>
prefix xsd:  <http://www.w3.org/2001/XMLSchema#>

:IssueShape {                    # An <IssueShape> has:
 :state (:unassigned :assigned), # state which is
                                 #   unassigned or assigned.
 :reportedBy @:UserShape         # reported by a :UserShape.
}

:UserShape {                         # A :UserShape has:
    (                                # either
       foaf:name xsd:string          #   a FOAF name
     |                               #  or
       foaf:givenName xsd:string+,   #   one or more givenNames
       foaf:familyName xsd:string)   #   and one familyName.
}
```

And a RDF graph file `instance.ttl` can be:

```
prefix : <http://example.org/>
prefix foaf: <http://xmlns.com/foaf/0.1/>

:issue1 :state :assigned ;
    :reportedBy :john .
	
:john foaf:givenName "John" ;
      foaf:familyName "Smith" .
```

After executing:

```
shexcala --schema schema.shex --node http://example.org/issue1 --data instance.ttl
```

The system outputs:

```
Success:
<http://example.org/john> -> (<http://example.org/UserShape> )
<http://example.org/issue1> -> (<http://example.org/IssueShape> )
```

## Validate an Endpoint

ShExcala can be used to validate an IRI in a SPARQL endpoint. 

```
shexcala --schema schema.shex --endpoint endpointIRI --node iri
```


