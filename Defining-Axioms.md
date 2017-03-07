Axioms are a triple (like those found in the head or body of a rule) without any variables. They are of the form:  
_[entity attribute value]_

## Entities  
The entity value can be either a keyword, or an ID from the Storage API. These are created with the `(naga.store.new-node storage)` function, which is a member of the `naga.store.Storage` protocol, and is store dependent.

## Attributes  
The attribute value needs to be a keyword (depending on storage type, this may need to be pre-defined by the storage).

## Values
Values may be anything accepted by the store. This includes keywords and IDs (i.e. all valid _entity_ values), and may also include strings, numbers, dates, URIs, etc.
