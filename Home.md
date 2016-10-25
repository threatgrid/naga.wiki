# Naga
Naga is a forward chaining production rules engine, build on graph databases.

## Overview
Naga is a rules engine based on a variation of the [RETE Algorithm](https://en.wikipedia.org/wiki/Rete_algorithm). The variation here is that instead of using memory for the Alpha and Beta memory nodes in the network, it uses database indexes to identify the data associated with the nodes. Counting of pattern resolutions is used to perform "semi-naïve evaluation", evaluating when rules need to be executed, which substitutes for the memory update triggers in the traditional RETE approach.

In practical terms, this means that rules are expressed as queries on a graph database. These queries are pulled apart to identify interdependencies, and this dependencies are checked by performing fast database operations to identify when the entire query needs to be evaluated.
