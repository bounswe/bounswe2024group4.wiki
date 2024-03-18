## Linked Data

## SPARQL

### What is SPARQL?

SPARQL is a query language for data stored in RDF format specified by W3C.

#### What is W3C?
W3C is a standards organization for World Wide Web.

#### What is RDF?
RDF is **R**esource **D**escription **F**ramework. It is a data model and instead of the usual key-value format, data is stored in the form of triplets: subject - predicate - object.

#### The RDF Triplet

`Subject`: Denotes the resource.

`Predicate`: The relation between the subject and object.

`Object`: Another resource in relation with the subject.

For example in the following Wikidata query:

```sparql
SELECT ?item ?itemLabel
WHERE {
  ?item wdt:P31 wd:Q146 .
  SERVICE wikibase:label { bd:serviceParam wikibase:language "[AUTO_LANGUAGE],en". }
}
```
and let's make it more human readable by removing the Wikidata tags and replace them with the names of these tags:

```sparql
SELECT ?item ?itemLabel
WHERE {
  ?item instance_of human.
  ...
```
Here `item` is the subject, denoting any item on Wikidata.

`instance_of` is the predicate, denoting the relation between the object and subject. (Item is an instance of human)

`human` is the object, which is the destination of this relation.

The powerful aspect of this format of storing data is that an object can be the subject of another relation, forming a graph of triplets. Following toy examples denote this:

`Lebron James is a player of Los Angeles Lakers.`

`Los Angeles Lakers is a participant in NBA.`

In the first relation, `Lebron James` is the subject, while `a player of` is the predicate and the `Los Angeles Lakers` is the object. In the second relation, `Los Angeles Lakers` is the object, `is a participant in` is the predicate and `NBA` is the object.

By capturing these relations in an SQL-like query langauge which is SPARQL, we can query a semantic database for information.

#### Querying with SPARQL

SPARQL has 4 types of queries:

```sparql
ASK
```
Checks whether there is at least one match of the pattern.

```sparql
SELECT
```
Returns either all or some of the matches of the pattern in a table.

```sparql
CONSTRUCT
```

Creates an RDF graph, used by specifying triplets.

```sparql
DESCRIBE
```

Constructs an RDF graph that includes the matches of the pattern.










