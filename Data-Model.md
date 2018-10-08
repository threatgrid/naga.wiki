# Graphs
Naga operates exclusively on graph databases (such as Datomic, Asami, or RDF/SPARQL databases). When non-graph data is provided it must be converted into a graph for processing. To work with more general data, Naga provides an API for importing and exporting JSON.

Without the support of a more advanced rule language, an understanding of the imported data structures is needed to write Naga rules.

The following shows data converted into graph structures. Also, rules written in Pabu take the form of Horn clauses with binary predicates, so this format is also shown.

# JSON
Naga imports JSON into a graph format using a structure that can be round-tripped back into the original data. Imported JSON arrives in the form of an array of objects.

The graph format is based on allocating a node identifier for each object, and then generating triples of that ID with attribute/value pairs corresponding to each attribute within a JSON object.

The JSON array of top-level objects given to the Naga API is not guaranteed to be returned in identical order, unless the underlying storage provides this facility. Asami does provide this, which means that JSON stored in Asami is guaranteed to be returned in the original entity order when retrieved.

## Simple Examples
### Single Entity
This simple document may be imported in the API:

```[{"string_data": "A string", "number_data": 5}]
```

The resulting graph tuples will be:

```[:mem/node-0001 :string_data "A string"]
[:mem/node-0001 :number_data 5]
```

The equivalent Pabu assertions are:

```string_data(mem/node-0001, "A string").
number_data(mem/node-0001, 5).
```

### Multiple Entities
A JSON document with 3 simple objects:

```[{"string_data": "A string", "number_data": 5}
 {"string_data": "second entity", "number_data": 6}
 {"id": "0000-1234-5678", "label": "third"}]
```

Graph tuples:
```[:mem/node-0001 :string_data "A string"]
[:mem/node-0001 :number_data 5]
[:mem/node-0002 :string_data "second entity"]
[:mem/node-0002 :number_data 6]
[:mem/node-0003 :id "0000-1234-5678"]
[:mem/node-0003 :label "third"]
```

Pabu:
```string_data(mem/node-0001, "A string").
number_data(mem/node-0001, 5).
string_data(mem/node-0002, "second entity").
number_data(mem/node-0002, 6).
id(mem/node-0003, "0000-1234-5678").
label(mem/node-0003, "third").
```

## Embedded Objects
### Single Entity
Embedded objects are provided with their own IDs, which are then referenced directly.

```[{"string_data": "A string", "number_data": 5, "inner_data": {"value": 1}}]
```

Graph tuples:
```[:mem/node-0001 :string_data "A string"]
[:mem/node-0001 :number_data 5]
[:mem/node-0001 :inner_data :mem/node-0002]
[:mem/node-0002 :value 1]
```

Pabu:

```string_data(mem/node-0001, "A string").
number_data(mem/node-0001, 5).
inner_data(mem/node-0001, mem/node-0002).
value(mem/node-0002, 1).
```
